# ForkKILLET's Blog

The site uses the latest `main` of [Albaz](https://github.com/ForkKILLET/albaz). The deploy workflow checks out Albaz into `.albaz`, installs its locked dependencies, builds the workspace and runs `pnpm export`. Push to `albaz` or manually run the deploy workflow to refresh the renderer.

For local development, link or clone the Albaz workspace into `.albaz`, install and build it, then install the site's dependencies:

```sh
ln -s ../albaz .albaz
pnpm --dir .albaz install --frozen-lockfile
pnpm --dir .albaz build
pnpm install --frozen-lockfile
pnpm preview
```

Both preview and deployment read `albaz.config.yaml` and render Typst in the browser. Link your local blog data to `./data` for preview. Deployment uses the public endpoint without a local data checkout. To preview the public data instead, run `pnpm preview --data-mode direct`.
