---
title: 一次 Streamlit 实验系统的性能优化实录：从 921ms 到 181ms
date: 2026-12-07 17:46:00
updated: 2026-12-07 17:46:00
tags:
  - 性能优化
  - Streamlit
  - PostgreSQL
  - Nginx
---
> 2026-12-07 · 性能优化 / Streamlit / PostgreSQL / Nginx
>
> 文中域名、服务器 IP、学生身份与考试码均已脱敏；所有数字来自当天的本机基准、真实浏览器冒烟和云端实测。

## 摘要

这是一个面向 A-Level 数学练习的实验系统：学生用 iPad 在题目页上手写过程，提交后看到分组反馈，再记录一次情绪感受。系统用 Streamlit 构建，生产环境是 PostgreSQL，部署在一台公网带宽很小的云服务器上。

上线后最直接的抱怨是：反馈按钮点下去要等很久。反馈速度是这个实验的重要指标，因为等待会改变学生的情绪和作答行为。于是我做了一轮从“测量”开始的优化：

1. 点击路径：把提交时同步合成整页 PNG 的工作移出关键路径；
2. 每次 rerun 的固定成本：题目背景改静态 URL、笔画按需下发、进度写入拆分与节流；
3. 云端交付：用 nginx 做 gzip level 9 反代，并限制为仅 IP 访问。

最终，本机 AppTest 的“提交本题”从 921ms 降到 181ms；真实浏览器里点击提交到反馈弹窗约 150–780ms，反馈确认关闭约 120ms；云端首屏静态资源从 2.18MB 降到 0.65MB。

---

## 一、把“慢”拆成可测量的数字

Streamlit 的交互模型很特殊：每一次点击、滑条变化、输入框失焦，都会从头执行一遍脚本。所以按钮本身通常不是瓶颈，慢的是这次点击顺带触发了多少工作。

为了搞清楚，我先写了两个测量工具。

### 1. AppTest 端到端计时

用 Streamlit 自带的 `AppTest` 跑完整流程，在关键点击前后计时。为了接近真实书写量，构造了 120 笔、每笔 40 个点的画布数据。

得到的基线是：

| 场景 | 耗时 |
| --- | --- |
| “提交本题”一次点击 | 921ms |
| 滑条拖动后的 rerun | 46–55ms |
| 文本框失焦 | 33ms |
| 问卷提交 | 118ms |
| “知道了，继续” | 75ms |

921ms 的测试画布比真实板面多了一次缩放，生产环境真实板面的 PNG 渲染加优化约 365–440ms。即便按保守值算，一次提交也要 0.5 秒以上，服务器 CPU 更慢时会超过 1 秒。

### 2. 组件负载计量

这个项目用了 Streamlit Components v2 的自定义画板。每次 rerun，Python 都会把组件参数重新序列化并通过 WebSocket 下发。

我量了一下典型题目的组件负载：

- 题目背景 base64：70–97KB
- 全部笔画 JSON（120 笔）：约 82KB
- 组件 JS/CSS：约 25KB
- 合计：约 180KB / 次 rerun

Streamlit 1.67 还会对同一份 data 做两次 `json.dumps`（一次生成 proto，一次算 identity hash）。数据越大，脚本 CPU 和网络传输都越贵。

### 3. 进度写入

当时每次 rerun 都会无条件把整份进度写进数据库：

- 进度 JSON（含画布）约 82KB
- SQLite 下单次写入 6–14ms
- 滑条、下拉框、弹窗点击都会触发

单看一次不致命，但几十个学生同时在线时，写放大和锁竞争会很明显。

---

## 二、按影响排序的根因

把所有测量放在一起，问题按影响排下来是这样的：

1. 提交类按钮在 rerun 内同步合成整页 PNG：渲染、RGBA 合成、PNG `optimize=True` 全在点击线程里完成。
2. 每次 rerun 重发题目背景和全部笔画：即使学生只是拖了一下滑条，画板数据也会重新走一遍 WebSocket。
3. 每次 rerun 无条件写完整进度：包括画布 JSON。
4. 研究者面板每次 rerun 预生成全部导出：三个 CSV 加全部画布 zip，数据越多越慢。
5. 提交点击伴随额外 rerun 和重复渲染：画板在 capture 阶段先 flush 一次，按钮自身再触发一次；草稿 PNG 与正式 PNG 可能同时抢 CPU。

---

## 三、P0：先把提交路径从 921ms 压下来

### 1. 整页 PNG 改后台合成

原来的提交逻辑是：

```python
png_path = save_canvas_png(
    drawing_json, background, student_id, qid, canvas_dir
)
```

`save_canvas_png` 会同步渲染、压缩并写盘。现在改成：

```python
png_path = save_canvas_png_async(
    drawing_json, background, student_id, qid, canvas_dir,
    session_id=session_id,
)
```

新的流程是：

1. 同步写一份 `.png.json` 矢量边车（几毫秒）；
2. 如果已有草稿 PNG，复制成占位图；
3. 把全分辨率渲染放进后台线程池；
4. 渲染完成后用临时文件 + `os.replace` 原子覆盖；
5. 成功后再删除边车。

这样点击返回时，数据库里的 `canvas_path` 已经有可用文件，全分辨率图在后台完成。导出压缩包前会：

```python
wait_for_pending_renders()
recover_pending_canvases(canvas_dir)
```

等待未完成任务，并把上次进程中断留下的边车重新渲染成完整 PNG，所以异步没有牺牲数据完整性。

### 2. 修订答案时复用未变化的画布

学生看完标准答案后可以修改答案。原来即使只改文本，也会重新渲染一遍整页 PNG。

现在记录本次提交时的笔迹签名：

```python
saved = st.session_state.get(f"canvas_final_signature_{qid}")
unchanged = saved == drawing_signature(drawing_json)
```

如果笔迹没变，直接复用上一条 attempt 的 `canvas_path`，只插入新的答案记录。修订路径因此不再付 PNG 渲染成本。

### 3. 去掉不必要的整页 rerun

开始练习、问卷提交、保存走神原因、进入下一题、研究者登录等按钮，改成 `on_click` 回调：回调在脚本渲染前执行，改完 `session_state` 后只渲染一遍。

有一个例外：反馈弹窗里的“知道了，继续”必须保留一次 `st.rerun()`。Streamlit 1.67 的 dialog 只有在弹窗内显式 rerun 才会关闭；只改 session state 不调用 rerun，弹窗会一直挂着。这个坑我在真实浏览器里复现过，最后按源码注释的处理方式保留了一次 rerun。

### 4. 降低草稿渲染开销

草稿 PNG 只是进程被杀后的兜底，不是主存储。把它的最大宽度从 1400 降到 1200，PNG 压缩从 `optimize=True` 改成 `compress_level=1`；提交时如果已经有正式图，直接跳过同题的草稿任务。

P0 完成后，本机 AppTest 的“提交本题”从 921ms 降到 181ms，滑条 rerun 从 46–55ms 降到约 19ms。

---

## 四、P1：削减每次 rerun 的固定成本

### 1. 题目背景改静态 URL

原来画板组件的每次 rerun 都会收到一份 base64 WebP。现在改成静态路由：

```python
url = f"/api/questions/{module}/{chapter}/{qid}?v={mtime_ns}"
```

路由只按题库解析题目图，返回文件并带长缓存头：

```http
Cache-Control: public, max-age=31536000, immutable
```

这里踩了一个坑：Streamlit 保留了 `/media/` 前缀，自定义路由用 `/media/...` 会在启动时直接报冲突。改成 `/api/questions/...` 后正常。

另外加了 `scripts/build_display_assets.py`，从题目 PNG 预生成显示用 WebP；没有生成时路由自动回退原 PNG。标准答案图不放在这个公开路由下，避免学生提前拿到答案。

### 2. 笔画只在首次挂载/重连时下发

画板 JS 里本来就有“同一题后续 rerun 忽略 initial”的判断，但 Python 仍然每次都把全部笔画塞进组件参数。

现在改成按需握手：

- 首次挂载时下发一次 `initial`；
- 后续 rerun 传空对象；
- 画板重新挂载（刷新、切 App 重连）且本地为空时，JS 主动发一次 `need_initial`，Python 收到后补发一次。

这样每次 rerun 又省掉约 80KB，而且随书写量增长收益更明显。

### 3. 进度拆成“轻量状态 + 画布”

原来 `progress.state_json` 里既有问卷顺序、答案、EMA，也有整份画布。现在给表加了一列 `canvas_json`：

```sql
INSERT INTO progress (..., state_json, canvas_json, updated_at)
VALUES (..., ?, ?, ?)
ON CONFLICT(session_id) DO UPDATE SET
    state_json = excluded.state_json,
    canvas_json = COALESCE(excluded.canvas_json, progress.canvas_json),
    ...
```

- `canvas_json` 为 NULL 时保留旧画布，不会被小状态更新覆盖；
- 只有笔迹同步、提交、切题才强制写画布；
- 其余 rerun 先算内容签名，未变化就跳过写库。

### 4. 初始化与导出缓存

- `init_db()` 原来在 SQLite 下每次 rerun 都执行整套 DDL；现在按数据库路径缓存 `_READY`。
- 研究者面板的统计、三个 CSV 和画布 zip 加 `st.cache_data`，zip 生成前等待后台渲染任务；需要最新数据时手动点“刷新统计与导出”。

---

## 五、回归要跑 PostgreSQL，不能只在本地 SQLite 上自嗨

生产环境是 PostgreSQL，所以这次强制用 PG 跑测试。

本机用 Docker 起了一个 PostgreSQL 16：

```bash
docker run -d --name p2-postgres-test \
  -e POSTGRES_PASSWORD=... -e POSTGRES_USER=... -e POSTGRES_DB=p2_test \
  -p 55432:5432 postgres:16-alpine
```

测试用一个 autouse fixture，在每个用例前清理业务表：

```sql
TRUNCATE progress, offtask_events, attempts, scale_items, sessions
RESTART IDENTITY CASCADE;
```

并且加了一道保护：数据库名不包含 `test` 就直接拒绝运行，避免误连生产库。

结果：

- SQLite 与 PostgreSQL 两套后端各跑 22 项测试，全部通过；
- 新增测试覆盖异步整页图与边车恢复、修订复用画布、题目静态路由与缓存头、进度画布拆分、按需下发 initial、管理面板导出缓存；
- `ruff` 通过。

真实浏览器冒烟也做了：

- 题目背景从 `/api/questions/...` 加载；
- 合成 Apple Pencil 事件写入笔迹；
- 提交后反馈弹窗出现，PG 中 attempt、canvas_path、solution_viewed_at 正确；
- 后台生成的整页 PNG 为 2382×3368，边车自动清理；
- 刷新后答案与笔迹恢复，已确认的反馈不重复弹出。

---

## 六、云端迁移：生产本来就是 PostgreSQL

云端部署时确认了一件事：服务器本来就用 PostgreSQL，不是 SQLite。所以这次不用换数据库，只是把新结构搬上去：

1. 迁移前 `pg_dump` 整库备份；
2. 启动时自动给 `progress` 加 `canvas_json` 列；
3. 一次性把 10 行旧 `state_json.canvas` 搬进 `canvas_json`；
4. 核对：18 个会话、189 条作答、18 行进度均未变；10 行画布 JSON 合法；旧字段残留 0；12 个未完成会话完整保留；
5. 历史 SQLite 里的 11 个会话经比对已全部存在于 PG（11/11），无需重复迁移。

这里真正要守的是顺序：先备份，再停服，再迁移，再启动。异步渲染和画布拆分都涉及数据，不能一边跑一边改。

---

## 七、为什么云端还是慢：带宽和压缩

代码优化完成后，云端首屏仍然慢。继续测量后发现，问题不在 PG，也不在 Streamlit 脚本：

- 首页 HTML TTFB 约 40–80ms，服务器负载 0.1；
- 但首屏 HTML 引用了 61 个静态 JS/CSS 文件，合计 2.18MB；
- 服务器完全没有 gzip/br，`Content-Encoding: identity`；
- 公网单流速度只有约 130–220KB/s（约 1–1.5Mbps）；
- 按 2.18MB 估算，首次访问光下载前端就要 13–17 秒。

Streamlit 1.67 自带的 `SelectiveGZipMiddleware` 会故意跳过 `/static/` 和根页面的 gzip，它假设服务器带宽充足。在这台小带宽 ECS 上，这个默认策略非常吃亏。

### 解决：nginx 反代 + gzip level 9

把 Streamlit 退到 `127.0.0.1:8501`，nginx 监听 8085：

```nginx
server {
    listen 8085;
    server_name <server-ip> 127.0.0.1;

    gzip on;
    gzip_comp_level 9;
    gzip_min_length 256;
    gzip_proxied any;
    gzip_vary on;
    gzip_http_version 1.1;
    gzip_buffers 16 8k;
    gzip_types
        text/plain text/css text/xml text/javascript
        application/javascript application/x-javascript
        application/json application/xml application/xml+rss
        application/manifest+json image/svg+xml;

    location = /_stcore/stream {
        proxy_pass http://127.0.0.1:8501;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_buffering off;
        proxy_read_timeout 3600s;
    }

    location / {
        proxy_pass http://127.0.0.1:8501;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 3600s;
    }
}
```

效果：

| 指标 | 优化前 | 优化后 |
| --- | --- | --- |
| 首屏静态资源 | 2.18MB | **0.65MB** |
| 主 JS | 480KB | **147KB** |
| 841KB 的 protobuf 包 | 4.7–6.2s | **0.45s / 99.6KB** |
| 主 JS 下载 | 3.1s | **1.0s** |

真实浏览器首次打开（含 375KB 图标字体）总传输约 1.18MB，页面约 7.3s 出现，DCL 约 4.0s。资源带 `immutable` 缓存，第二次访问会明显更快。

### 只允许 IP 访问

按需求，8085 只允许 IP，不允许域名访问：

```nginx
server {
    listen 8085 default_server;
    server_name _;
    return 444;
}
```

加上 IP 的 `server_name` 后：

- `http://<server-ip>:8085/` 正常 200；
- `http://<old-domain>:8085/` 连接被关闭（444）；
- 原有 8080 HTTPS 主站不受影响。

代价是旧域名的个人链接全部失效。所以我把四个 `links-chN.csv` 的 Host 从域名批量替换成 IP，每份 36 行，考试码和顺序保持不变，并保留了 `.bak-domain-*` 备份。

---

## 八、最终结果

| 场景 | 优化前 | 优化后 |
| --- | --- | --- |
| AppTest “提交本题” | 921ms | **181ms** |
| 滑条 rerun | 46–55ms | **19ms** |
| 问卷提交 | 118ms | **69ms** |
| 反馈确认关闭 | 5.6s+（dialog 未关闭） | **121–127ms** |
| 单次 rerun 组件负载 | 约 180KB | 首次挂载后不再重发笔画 |
| 进度写库 | 6–14ms + 82KB / 次 | 仅变化时写，画布独立 |
| 云端首屏静态资源 | 2.18MB | **0.65MB** |
| 云端主 JS | 480KB | **147KB** |

需要说明的是：本机 AppTest 只测服务端脚本时间，真实 iPad 上还要加上网络 RTT 和浏览器绘制。云端约 1–1.5Mbps 的带宽仍然是硬上限，gzip 已经把能压的压到极限，下一步只能升带宽或上 CDN。

---

## 九、踩坑清单

1. Streamlit 每次交互都会整页 rerun。优化要从“这次 rerun 做了什么”入手，而不是盯按钮样式。
2. 提交类按钮不要同步做重活。渲染、压缩、导出都应异步化，但必须有边车、原子写和导出前屏障。
3. Streamlit 保留 `/media/` 路由前缀，自定义静态路由用 `/api/...`。
4. `st.dialog` 关闭必须 `st.rerun()`，只改 session state 不够。
5. 组件参数就是网络负载。背景图、全量笔画、大 JSON 都应该按需下发。
6. 进度表不要每次写全量画布。拆列加内容签名，能省掉大量写放大。
7. Streamlit 默认会跳过静态资源 gzip。在小带宽服务器上，nginx 反代加 gzip 9 是性价比最高的一刀。
8. 域名限制会影响已发出去的链接。改访问策略前先盘点链接来源，批量替换并保留备份。
9. 测试要跑生产同款数据库。PostgreSQL 和 SQLite 的占位符、连接行为、批量写入都不一样。
10. 任何数据迁移先备份、再停服、再迁移。异步渲染和 schema 变更尤其不能边跑边改。

---

## 十、下一步

- 用 `st.fragment` 把“答案区 + 反馈 + EMA + 下一题”包成局部 rerun，进一步减少画板重绘；
- 在真实 iPad 上验证切 App 后的画板重连握手；
- 如果学生网络仍然慢，升级公网带宽或把 `/static/` 放 CDN；
- 继续观察真实课堂并发下的数据库写入和后台 PNG 渲染队列。

---

## 附录：可复用的检查清单

- [ ] 先测量：点击 → 脚本 → 数据库 → 网络 → 浏览器，分段计时
- [ ] 列出每次 rerun 的固定成本：组件参数、图片、写库、导出
- [ ] 把提交路径上的同步重活移到后台，并设计失败恢复
- [ ] 静态资源用 URL + 长缓存，不要塞进组件参数
- [ ] 大字段拆列或按需写，内容未变就跳过
- [ ] 用生产同款数据库跑回归
- [ ] 云端先量带宽和压缩，再决定是否上 nginx/CDN
- [ ] 改访问策略前先处理已分发的链接
- [ ] 所有迁移先备份，保留回滚路径

把“感觉慢”拆成一组可重复测量的数字之后，剩下的工作就是按成本排序，一项一项拿掉。真正难的是第一步：先知道慢在哪。
