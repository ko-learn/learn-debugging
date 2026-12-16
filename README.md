# Learn Debugging

An English-language website: Mencari dan memperbaiki bug. Each chapter provides a concise explanation, small runnable examples together with their expected output, and a summary.

Built with [Astro](https://astro.build) and [Starlight](https://starlight.astro.build). The site is published at https://ko-learn.github.io/learn-debugging/.

## Running locally

```bash
npm install
npm run dev             # http://localhost:4321/learn-debugging/
npm run build           # output in dist/
npm run preview
npm run lint            # checks the lessons (structure, length, register, links)
npm run check:examples  # runs the examples in the lessons and compares their output
```

`check:examples` requires Node.js 22.13 or later and Bash.

## Content structure

The lessons are located in `src/content/docs/`, with one folder per section:

| Folder | Topics |
|---|---|
| `getting-started/` | The Debugging Mindset, Reading a Stack Trace |
| `logs/` | Useful Logs, The Node Debugger, Reading Production Logs |
| `isolate/` | Minimal Reproduction, Finding the Culprit Commit with git bisect |
| `kinds/` | Async Bugs and Race Conditions, Data Bugs and Boundary Values, Memory Leaks |
| `review/` | Reading Diffs to Find the Cause, Being Suspicious of AI-Written Code, Debugging with an AI Agent |
| `discipline/` | Writing a Bug Report for an Agent, Regression Tests, One Change at a Time |

The order of chapters in the sidebar is controlled by `sidebar.order` in each file's frontmatter.

## Deploying to GitHub Pages

1. Push this repository to GitHub under the name **`learn-debugging`**. The name must match `base` in `astro.config.mjs`.
2. In the repository settings, go to **Settings > Pages > Build and deployment** and set **Source** to **GitHub Actions**.
3. Every push to the `main` branch runs `.github/workflows/deploy.yml`, and the site is published at `https://ko-learn.github.io/learn-debugging/`.
