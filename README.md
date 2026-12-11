### Hi, I'm Adam 👋

I spent the first twelve years of my career at Toronto agencies including Sapient, Publicis, Jam3 and Leo Burnett, starting in front-end development and moving into leading technical teams and digital production. In 2014 I started [Working Model](https://www.workingmodel.co), and I've run it ever since, building across the stack: client sites and digital products, developer tools, and production AI systems.

**Right now:** Claude Code agents, MCP servers, and evals that show whether an agent actually got better.

---

#### AI agents & MCP

| Project | What it does |
|---|---|
| **[agent-evals](https://github.com/workingmodel/agent-evals)** | Unit tests for Claude Code agents. It runs golden tasks headless and saves full traces, then scores each run with rule checks and an LLM-judge rubric. A regression against the baseline fails the build. Includes prompt-injection canary tests. `pipx install wm-agent-evals` |
| **[create-mcp-server](https://github.com/workingmodel/create-mcp-server)** | Scaffolds a typed, tested MCP server in under a minute. Three templates, stdio or SSE, and Zod-inferred tool definitions. `npx @workingmodel/create-mcp-server my-server` |
| **[figma-vector-mcp](https://github.com/workingmodel/figma-vector-mcp)** | An MCP server and Figma plugin that let Claude draw fully editable vectors on the Figma canvas. 58 tools, covering paths, gradients, boolean operations, auto layout, components and SVG/PNG export. |
| **[mcp-migrate-0728](https://github.com/workingmodel/wm-mcp-migrate-0728)** | Checks a deployed MCP server against the 2026-07-28 spec: a live wire probe plus an SDK-aware static scan, with a fix for every finding. `npx @workingmodel/mcp-migrate-0728` |
| **[llms-file-generator](https://github.com/workingmodel/wm-wp-plugin-llms-file-generator)** | A WordPress plugin that keeps `/llms.txt` and `/llms-full.txt` up to date, so AI models can read your site. |

#### Starters

[WordPress base theme](https://github.com/workingmodel/wm-wordpress-base-theme) (Vite, TypeScript, Tailwind, GSAP, React islands) · [Next.js site starter](https://github.com/workingmodel/wm-site-starter) (Tailwind tokens, GSAP, shadcn/ui)

---

TypeScript · Python · Node · PHP · Next.js · React · Claude Code · MCP · AWS Lambda · Three.js / WebGL · GSAP

[workingmodel.co](https://www.workingmodel.co) · [npm](https://www.npmjs.com/package/figma-vector-mcp) · [PyPI](https://pypi.org/project/wm-agent-evals/) · [LinkedIn](https://www.linkedin.com/in/adamsmithprofile) · hi@workingmodel.co
