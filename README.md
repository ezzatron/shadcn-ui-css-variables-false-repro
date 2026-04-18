# Reproduction for shadcn/ui with `tailwind.cssVariables: false` setting

The repo demonstrates that usage of `tailwind.cssVariables: false` setting in
`components.json` is broken, causing scaffolded components to use classes that
look like:

```
bg-oklch(0.205 0 0) text-oklch(0.985 0 0)
```

instead of:

```
bg-neutral-100 text-neutral-900
```

## Steps to reproduce

This repo was made by running the following commands:

```bash
pnpm create next-app
pnpm dlx shadcn@latest init --no-css-variables
```

You can look at the generated source for [`components/ui/button.tsx`] to see
the issue.

[`components/ui/button.tsx`]: ./components/ui/button.tsx

## No workaround

Unfortunately, there is no workaround for this issue. Not even rolling back to
an older version of `shadcn/ui` works, as the issue is caused by a change in
the default repository used by `shadcn/ui` to scaffold components.
