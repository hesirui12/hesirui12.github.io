# hesirui12.github.io

Source of <https://hesirui.apexyun.cn/>, built with [Hexo](https://hexo.io/) and
[Hexo Theme Redefine](https://github.com/EvanNotFound/hexo-theme-redefine) v2.9.0.

## Local development

Requirements: [Bun](https://bun.sh/).

```bash
bun install
bun run server   # http://localhost:4000
bun run build    # output in public/
bun run clean
```

Write new posts in `source/_posts/`:

```bash
bunx hexo new "Post title"
```

## Configuration

- `_config.yml` – Hexo site configuration.
- `_config.redefine.yml` – overrides for the Redefine theme (the rest comes from
  the theme defaults shipped with `hexo-theme-redefine@2.9.0`).
- `source/CNAME` – custom domain published with the generated site.

## Deployment

Pushing to `main` triggers `.github/workflows/deploy.yml`: Bun installs the
dependencies, Hexo generates `public/`, and the result is deployed to GitHub
Pages. The repository holds the pre-build sources; generated files are ignored.
