# ForkKILLET's Blog

The site uses the latest `main` of [Albaz](https://github.com/ForkKILLET/albaz). The deploy workflow checks out Albaz into `.albaz`, installs its locked dependencies, builds the workspace and runs `albaz export` with `albaz.deploy.yaml`. Push to `albaz` or manually run the deploy workflow to refresh the renderer.

For local development, link or clone the Albaz workspace into `.albaz`, install and build it, then install the site's dependencies:

```sh
ln -s ../albaz .albaz
pnpm --dir .albaz install --frozen-lockfile
pnpm --dir .albaz build
pnpm install --frozen-lockfile
pnpm preview:static
```

The local `data` directory points to the blog data, while deployment uses the public data endpoint configured in `albaz.deploy.yaml`.
