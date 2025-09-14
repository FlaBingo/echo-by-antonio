setup - 1:
- `npm install -g pnpm@latest-10` from https://pnpm.io/installation#using-a-standalone-script
- `pnpm dlx shadcn@latest init` from https://ui.shadcn.com/docs/installation/next
- `pnpm add turbo --global` from https://turborepo.com/docs/getting-started/installation
- To know more about packages folder - https://turborepo.com/docs/crafting-your-repository/creating-an-internal-package
- If you update dependencies in package.json, you should re-install the packages by `pnpm install`
- `"dev": "next dev --turbopack --port 3000"` inside script to set strict ports
- I added Input component in apps/web but it installed in packages/ui/src/components