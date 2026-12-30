# Best Free Developer Tools: Free Tools for Programmers by Category (2027 Guide)

The best free tools for developers, organized by category: code editors, terminals, command-line tools, Git clients, API testing, databases, hosting and free tiers, containers, CI/CD, monitoring, testing, security, documentation, diagrams, AI coding assistants and handy web utilities. If you searched for "best free developer tools", "free tools for programmers" or "free tier hosting for developers", this is a curated, checked list with a best pick per category and honest notes on limits, so you know what is truly free, what is open source, and what is a free tier that can change.

> **Last reviewed: December 2026.** Free tiers change often. Where we quote a limit, it was read from the provider's own pricing page in late 2026. Always re-check pricing pages before building something important on a free tier.

---

## Table of Contents

- [Quick Picks](#quick-picks)
- [How We Label Tools](#how-we-label-tools)
- [Code Editors and IDEs](#code-editors-and-ides)
- [Terminals and Shells](#terminals-and-shells)
- [Modern Command-Line Tools](#modern-command-line-tools)
- [Version Control and Git Clients](#version-control-and-git-clients)
- [Package and Runtime Managers](#package-and-runtime-managers)
- [Linters, Formatters and Code Quality](#linters-formatters-and-code-quality)
- [API Development and Testing](#api-development-and-testing)
- [Databases and Database GUIs](#databases-and-database-guis)
- [Free Hosting and Cloud Free Tiers](#free-hosting-and-cloud-free-tiers)
- [Containers and Local Environments](#containers-and-local-environments)
- [Online IDEs and Playgrounds](#online-ides-and-playgrounds)
- [CI/CD and Automation](#cicd-and-automation)
- [Monitoring, Errors and Analytics](#monitoring-errors-and-analytics)
- [Testing Tools](#testing-tools)
- [Security Tools](#security-tools)
- [Documentation and Diagrams](#documentation-and-diagrams)
- [AI Coding Tools With Free Options](#ai-coding-tools-with-free-options)
- [Networking and Tunnels](#networking-and-tunnels)
- [Handy Web Utilities](#handy-web-utilities)
- [Productivity and Desktop Utilities](#productivity-and-desktop-utilities)
- [Starter Kits by Developer Type](#starter-kits-by-developer-type)
- [Free Tier Survival Tips](#free-tier-survival-tips)
- [FAQ](#faq)
- [Where to Go Next](#where-to-go-next)
- [Contributing](#contributing)
- [More free resources](#more-free-resources)

---

## Quick Picks

| Category | Best free pick | Why |
|---|---|---|
| Code editor | [Visual Studio Code](https://code.visualstudio.com/) | Free, huge extension ecosystem, works for every language |
| Terminal editor | [Neovim](https://neovim.io/) | Fast, scriptable, open source |
| Terminal (macOS/Linux) | [Ghostty](https://ghostty.org/) | Fast, native, open source |
| Fuzzy finder | [fzf](https://github.com/junegunn/fzf) | Makes every list in your shell searchable |
| Search code | [ripgrep](https://github.com/BurntSushi/ripgrep) | Very fast recursive search that respects `.gitignore` |
| Git UI in terminal | [lazygit](https://github.com/jesseduffield/lazygit) | Staging, rebasing and branching with keystrokes |
| API client | [Bruno](https://www.usebruno.com/) | Open source, stores collections as plain files in Git |
| Database GUI | [DBeaver Community](https://dbeaver.io/) | Free, connects to almost any database |
| Static hosting | [Cloudflare Pages](https://pages.cloudflare.com/) or [GitHub Pages](https://pages.github.com/) | Free static hosting with custom domains |
| Free Postgres | [Neon](https://neon.com/pricing) | Generous free plan with branching |
| Containers | [Podman](https://podman.io/) or [Docker Desktop](https://www.docker.com/products/docker-desktop/) | Podman is fully open source; Docker Desktop is free for personal use and small businesses |
| CI/CD | [GitHub Actions](https://github.com/features/actions) | Free on standard runners for public repos |
| Error tracking | [Sentry](https://sentry.io/pricing/) | Free developer plan |
| Uptime monitoring | [Uptime Kuma](https://github.com/louislam/uptime-kuma) | Self-hosted, open source |
| E2E testing | [Playwright](https://playwright.dev/) | Free, cross-browser, great tooling |
| Diagrams | [Excalidraw](https://excalidraw.com/) | Hand-drawn style, instant, free |
| Docs site | [Docusaurus](https://docusaurus.io/) or [Starlight](https://starlight.astro.build/) | Open source, deploy free |
| Local LLMs | [Ollama](https://ollama.com/) | Run open models locally, free |
| Regex | [regex101](https://regex101.com/) | Explains every part of a pattern |
| Data decoding | [CyberChef](https://gchq.github.io/CyberChef/) | Encode, decode, convert and analyze data in the browser |

---

## How We Label Tools

| Label | Meaning |
|---|---|
| **OSS** | Open source; free forever and you can self-host or fork it |
| **Free** | Free to use, but not open source |
| **Free tier** | A hosted service with a free plan that has limits and can change |
| **Freemium** | Useful free version, important features paid |

---

## Code Editors and IDEs

| Tool | Label | Platforms | Best for | Notes |
|---|---|---|---|---|
| [Visual Studio Code](https://code.visualstudio.com/) | Free (built on OSS) | Win, macOS, Linux | Everyone | The default choice; Remote SSH, Dev Containers and WSL extensions are excellent |
| [VSCodium](https://vscodium.com/) | OSS | Win, macOS, Linux | VS Code without Microsoft telemetry/branding | Uses the Open VSX extension registry, so a few Microsoft extensions are unavailable |
| [Neovim](https://neovim.io/) | OSS | All | Keyboard-first developers | Pair with [LazyVim](https://www.lazyvim.org/) for a ready-made setup |
| [Vim](https://www.vim.org/) | OSS | All | Editing on any server | Installed almost everywhere |
| [Helix](https://helix-editor.com/) | OSS | All | Modal editing with zero config | Built-in LSP and tree-sitter |
| [Zed](https://zed.dev/) | OSS | macOS, Linux, Windows | Speed, collaboration | Native Rust editor with AI features (AI usage has paid plans) |
| [GNU Emacs](https://www.gnu.org/software/emacs/) | OSS | All | Endless customization | Org mode alone is worth a look |
| [JetBrains IDEs](https://www.jetbrains.com/idea/) | Freemium | All | Java, Kotlin, Python, JS | IntelliJ IDEA and [PyCharm](https://www.jetbrains.com/pycharm/) downloads are free and start with a 30-day trial of paid features; several JetBrains IDEs (such as WebStorm, Rider, CLion and RustRover) are free for non-commercial use. Check JetBrains' pricing pages for the current split |
| [Sublime Text](https://www.sublimetext.com/) | Freemium | All | Lightweight speed | Unlimited free evaluation; license is paid |

**Best pick:** VS Code for most people. Learn basic Vim keys too; you will need them on servers.

---

## Terminals and Shells

| Tool | Label | Platforms | Notes |
|---|---|---|---|
| [Ghostty](https://ghostty.org/) | OSS | macOS, Linux | Fast, native UI, sensible defaults |
| [WezTerm](https://wezterm.org/) | OSS | All | GPU-accelerated, configured in Lua, built-in multiplexer |
| [kitty](https://sw.kovidgoyal.net/kitty/) | OSS | macOS, Linux | GPU-based, image support, very scriptable |
| [Alacritty](https://alacritty.org/) | OSS | All | Minimal and fast |
| [iTerm2](https://iterm2.com/) | OSS | macOS | Feature-rich classic |
| [Windows Terminal](https://github.com/microsoft/terminal) | OSS | Windows | The modern Windows terminal |
| [WSL](https://learn.microsoft.com/en-us/windows/wsl/) | Free | Windows | Real Linux on Windows; essential for Windows devs |
| [Oh My Zsh](https://ohmyz.sh/) | OSS | macOS, Linux | Zsh plugins and themes |
| [Starship](https://starship.rs/) | OSS | All | Fast prompt for any shell |
| [tmux](https://github.com/tmux/tmux) | OSS | macOS, Linux | Persistent sessions, splits, works over SSH |
| [Zellij](https://zellij.dev/) | OSS | macOS, Linux | Friendlier terminal multiplexer |
| [Atuin](https://github.com/atuinsh/atuin) | OSS | All | Searchable shell history, optional encrypted sync |

---

## Modern Command-Line Tools

Small open-source tools that save minutes every day.

| Tool | Replaces / does | Try |
|---|---|---|
| [ripgrep](https://github.com/BurntSushi/ripgrep) | `grep -r` | `rg "TODO" src/` |
| [fd](https://github.com/sharkdp/fd) | `find` | `fd "\.py$"` |
| [fzf](https://github.com/junegunn/fzf) | Interactive fuzzy finder | `Ctrl-R` for history search after setup |
| [bat](https://github.com/sharkdp/bat) | `cat` with syntax highlighting | `bat main.go` |
| [eza](https://github.com/eza-community/eza) | `ls` with colors and Git status | `eza -la --git` |
| [zoxide](https://github.com/ajeetdsouza/zoxide) | Smarter `cd` | `z proj` |
| [jq](https://jqlang.org/) | JSON processor | `curl ... \| jq '.items[].name'` |
| [yq](https://github.com/mikefarah/yq) | jq for YAML | `yq '.services' compose.yaml` |
| [delta](https://github.com/dandavison/delta) | Better `git diff` output | Set as Git pager |
| [btop](https://github.com/aristocratos/btop) / [htop](https://github.com/htop-dev/htop) | `top` | Process and resource monitor |
| [dust](https://github.com/bootandy/dust) / [gdu](https://github.com/dundee/gdu) | `du` | Find what is filling your disk |
| [tldr](https://tldr.sh/) | `man` for humans | `tldr tar` |
| [just](https://github.com/casey/just) | `make` for project commands | `just test` |
| [watchexec](https://github.com/watchexec/watchexec) | Rerun commands on file change | `watchexec -e py pytest` |
| [hyperfine](https://github.com/sharkdp/hyperfine) | Command benchmarking | `hyperfine 'cmd1' 'cmd2'` |
| [tokei](https://github.com/XAMPPRocky/tokei) | Count lines of code | `tokei` |
| [ShellCheck](https://www.shellcheck.net/) | Lint shell scripts | `shellcheck deploy.sh` |
| [direnv](https://direnv.net/) | Per-directory environment variables | `.envrc` files |
| [xh](https://github.com/ducaale/xh) / [HTTPie](https://httpie.io/) | Friendly `curl` | `xh get api.example.com/users` |
| [curl](https://curl.se/) | The universal HTTP tool | `curl -sS -D - URL` |
| [lazydocker](https://github.com/jesseduffield/lazydocker) | Docker TUI | Manage containers with keys |
| [k9s](https://k9scli.io/) | Kubernetes TUI | Navigate clusters fast |

**Install tip:** on macOS use [Homebrew](https://brew.sh/); on Linux most of these are in your distro's package manager.

---

## Version Control and Git Clients

| Tool | Label | Notes |
|---|---|---|
| [Git](https://git-scm.com/) | OSS | The standard; the free Pro Git book is on the same site |
| [GitHub](https://github.com/pricing) | Free tier | Unlimited public and private repos on the free plan |
| [GitLab](https://about.gitlab.com/pricing/) | Free tier / OSS core | Built-in CI, can be self-hosted |
| [Codeberg](https://codeberg.org/) | Free (nonprofit) | Community-run hosting for open source projects, built on Forgejo |
| [GitHub CLI](https://cli.github.com/) | OSS | PRs, issues and Actions from the terminal |
| [lazygit](https://github.com/jesseduffield/lazygit) | OSS | Terminal UI for Git |
| [GitHub Desktop](https://github.com/apps/desktop) | OSS | Simple GUI, good for beginners |
| [SourceGit](https://sourcegit-scm.github.io/) | OSS | Cross-platform GUI client |
| [Sourcetree](https://www.sourcetreeapp.com/) | Free | Windows and macOS GUI |
| [pre-commit](https://pre-commit.com/) | OSS | Run linters and checks before each commit |

---

## Package and Runtime Managers

| Tool | For | Notes |
|---|---|---|
| [mise](https://mise.jdx.dev/) | Many languages | Manage Node, Python, Go and more versions per project, plus tasks and env vars |
| [uv](https://github.com/astral-sh/uv) | Python | Very fast installer and project manager |
| [pnpm](https://pnpm.io/) | JavaScript | Fast, disk-efficient package manager |
| [Bun](https://bun.sh/) | JavaScript | Runtime, bundler, test runner and package manager in one |
| [Deno](https://deno.com/) | JavaScript/TypeScript | Secure runtime with built-in tooling |
| [Node.js](https://nodejs.org/) | JavaScript | Use an LTS version |
| [Homebrew](https://brew.sh/) | macOS/Linux | The standard macOS package manager |

---

## Linters, Formatters and Code Quality

| Tool | Language | Notes |
|---|---|---|
| [Ruff](https://docs.astral.sh/ruff/) | Python | Linter and formatter, extremely fast |
| [Biome](https://biomejs.dev/) | JS/TS/JSON/CSS | Formatter and linter in one fast binary |
| [Prettier](https://prettier.io/) | Web languages | The standard formatter |
| [ESLint](https://eslint.org/) | JS/TS | The standard linter |
| [ShellCheck](https://github.com/koalaman/shellcheck) | Shell | Catches real bugs in scripts |
| [Semgrep Community Edition](https://semgrep.dev/) | Many | Pattern-based static analysis |

---

## API Development and Testing

| Tool | Label | Notes |
|---|---|---|
| [Bruno](https://www.usebruno.com/) | OSS (paid extras) | Offline-first, collections stored as files in your repo |
| [Hoppscotch](https://hoppscotch.io/) | OSS | Browser-based, self-hostable |
| [Insomnia](https://insomnia.rest/) | OSS core + paid plans | REST, GraphQL, gRPC |
| [Postman](https://www.postman.com/pricing/) | Free tier | Most popular; the free plan has team and usage limits |
| [Hurl](https://hurl.dev/) | OSS | Write HTTP tests in plain text, great for CI |
| [Mockoon](https://mockoon.com/) | OSS | Mock APIs locally |
| [Prism](https://stoplight.io/open-source/prism) | OSS | Mock server from an OpenAPI file |
| [Swagger Editor](https://editor.swagger.io/) | OSS | Write and preview OpenAPI specs |
| [httpbin](https://httpbin.org/) | Free | Echo service for testing HTTP clients |
| [Webhook.site](https://webhook.site/) | Free tier | Inspect incoming webhooks |
| [JSONPlaceholder](https://jsonplaceholder.typicode.com/) | Free | Fake REST API for prototypes |
| [mitmproxy](https://mitmproxy.org/) | OSS | Inspect and modify HTTP(S) traffic |
| [HTTP Toolkit](https://httptoolkit.com/) | OSS (paid Pro) | Intercept and debug HTTP traffic |
| [Wireshark](https://www.wireshark.org/) | OSS | Packet-level network analysis |
| [Public APIs list](https://github.com/public-apis/public-apis) | Free | Huge list of free APIs for projects |

**Best pick:** Bruno for teams that want API collections in Git; Hurl for API tests in CI.

---

## Databases and Database GUIs

### Databases you can run free

| Database | Notes |
|---|---|
| [PostgreSQL](https://www.postgresql.org/) | The default relational database for new projects |
| [SQLite](https://www.sqlite.org/) | Zero-config embedded database; perfect for small apps and tests |
| [Valkey](https://valkey.io/) | Open source (BSD) fork of Redis, governed under the Linux Foundation |
| [Redis](https://redis.io/) | In-memory store; check its current license terms for your use |

### Hosted database free tiers (limits read from pricing pages, late 2026)

| Service | Free plan highlights |
|---|---|
| [Neon](https://neon.com/pricing) | Serverless Postgres; free plan lists up to 100 projects, 1 GB storage per project (20 GB total), 100 CU-hours per project per month, branching |
| [Supabase](https://supabase.com/pricing) | Postgres + auth + storage; 2 active free projects, 500 MB database per project, free projects pause after 1 week of inactivity |
| [MongoDB Atlas](https://www.mongodb.com/pricing) | Free shared cluster tier |
| [Turso](https://turso.tech/pricing) | Hosted SQLite (libSQL) with a free plan |

### Database GUIs

| Tool | Label | Notes |
|---|---|---|
| [DBeaver Community](https://dbeaver.io/) | OSS | Supports almost every SQL and many NoSQL databases |
| [Beekeeper Studio](https://www.beekeeperstudio.io/) | OSS community edition | Clean, simple UI |
| [pgAdmin](https://www.pgadmin.org/) | OSS | Official PostgreSQL admin tool |
| [DB Browser for SQLite](https://sqlitebrowser.org/) | OSS | Inspect and edit SQLite files |
| [MongoDB Compass](https://www.mongodb.com/products/tools/compass) | Free | Official MongoDB GUI |
| [Redis Insight](https://redis.io/insight/) | Free | Official Redis GUI |
| [MySQL Workbench](https://www.mysql.com/products/workbench/) | OSS (Community) | Official MySQL tool |
| [TablePlus](https://tableplus.com/) | Freemium | Polished native app; free version has limits on open tabs and connections |

---

## Free Hosting and Cloud Free Tiers

| Service | Best for | Free plan notes (late 2026) |
|---|---|---|
| [GitHub Pages](https://pages.github.com/) | Static sites, docs, portfolios | Free for public repos; custom domains and HTTPS |
| [Cloudflare Pages](https://pages.cloudflare.com/) | Static and full-stack sites | Free plan with generous static hosting |
| [Cloudflare Workers](https://workers.cloudflare.com/) | Serverless functions at the edge | Free plan with a daily request allowance |
| [Netlify](https://www.netlify.com/pricing/) | Static sites, functions | Free plan with usage limits |
| [Vercel](https://vercel.com/pricing) | Next.js and frontend apps | Hobby plan is $0; you are limited to usage caps and cannot buy extra usage on it |
| [Render](https://render.com/pricing) | Web services, Postgres | Free web service (512 MB RAM) and free Postgres (256 MB RAM) with usage limits; see Render's free tier docs for spin-down and expiry rules |
| [Fly.io](https://docs.fly.io/about/pricing) | Containers close to users | Pay-as-you-go; read the pricing page for any current allowances |
| [Railway](https://railway.com/pricing) | Quick full-stack deploys | Trial and low-cost plans; check current terms |
| [Oracle Cloud Free Tier](https://www.oracle.com/cloud/free/) | Always-free VMs | Includes always-free compute; capacity in popular regions can be scarce |
| [Google Cloud Free Tier](https://cloud.google.com/free) | Learning GCP | Trial credit for new customers plus always-free usage of some products |
| [AWS Free Tier](https://aws.amazon.com/free/) | Learning AWS | New accounts get up to $200 in credits (free plan account closes after 6 months or when credits run out) plus 30+ always-free services within monthly limits |
| [Azure free services](https://azure.microsoft.com/en-us/pricing/free-services) | Learning Azure | Free services list plus new-account credit |
| [Hugging Face Spaces](https://huggingface.co/spaces) | ML demos | Free CPU Spaces for Gradio/Streamlit/static apps |
| [Coolify](https://www.coolify.io/) | Self-hosted "Heroku" | OSS; run it on your own server for free |

**Best pick:** static frontends on Cloudflare Pages or GitHub Pages; small APIs on Cloudflare Workers; databases on Neon or Supabase. Set billing alerts on any cloud account before experimenting.

---

## Containers and Local Environments

| Tool | Label | Notes |
|---|---|---|
| [Docker Desktop](https://www.docker.com/products/docker-desktop/) | Free for eligible users | The free Personal plan is for one user; Docker's terms limit free commercial use to small businesses, so larger companies need a paid plan ([pricing](https://www.docker.com/pricing/)) |
| [Podman](https://podman.io/) | OSS | Daemonless, Docker-compatible CLI, Podman Desktop GUI |
| [Colima](https://github.com/abiosoft/colima) | OSS | Lightweight container runtime on macOS/Linux |
| [Rancher Desktop](https://rancherdesktop.io/) | OSS | Containers and Kubernetes on the desktop |
| [OrbStack](https://orbstack.dev/) | Free for personal use | Fast Docker and Linux VMs on macOS; commercial use is paid |
| [nektos/act](https://github.com/nektos/act) | OSS | Run GitHub Actions locally |

---

## Online IDEs and Playgrounds

| Tool | Label | Notes |
|---|---|---|
| [GitHub Codespaces](https://github.com/features/codespaces) | Free tier | Monthly free core-hours for personal accounts |
| [StackBlitz](https://stackblitz.com/) | Free tier | Full Node environments in the browser |
| [CodeSandbox](https://codesandbox.io/) | Free tier | Sandboxes and dev environments |
| [CodePen](https://codepen.io/) | Freemium | Frontend snippets and demos |
| [JSFiddle](https://jsfiddle.net/) | Free | Quick HTML/CSS/JS tests |
| [Replit](https://replit.com/) | Freemium | Browser IDE with hosting; free plan is limited |
| [Google Colab](https://colab.research.google.com/) | Free tier | Jupyter notebooks with free (limited) GPU access |
| [Kaggle Notebooks](https://www.kaggle.com/code) | Free | Notebooks with weekly free GPU/TPU quotas |

---

## CI/CD and Automation

| Tool | Free offer | Notes |
|---|---|---|
| [GitHub Actions](https://github.com/features/actions) | Standard runners free for public repos; GitHub Free accounts get a monthly included amount (stated as $12 of compute) for private repos, per [GitHub's billing docs](https://docs.github.com/en/billing/concepts/product-billing/github-actions) | Huge marketplace of actions |
| [GitLab CI/CD](https://about.gitlab.com/pricing/) | Free tier compute minutes; unlimited on your own runners | Built into GitLab |
| [act](https://github.com/nektos/act) | OSS | Test workflows locally before pushing |
| [pre-commit](https://pre-commit.com/) | OSS | Catch problems before CI |
| [Dependabot](https://docs.github.com/en/code-security/dependabot) | Free on GitHub | Automatic dependency update PRs |
| [Zipline](https://zipline.fast/pricing) | Free tier: 12,000 vCPU-minutes every month, no card needed (checked 2026-12-28) | Runs GitHub Actions jobs on hosted Linux machines when the included minutes are not enough |

---

## Monitoring, Errors and Analytics

| Tool | Label | Notes |
|---|---|---|
| [Sentry](https://sentry.io/pricing/) | Free tier + OSS self-host | Error and performance monitoring; free developer plan for one user |
| [Grafana Cloud](https://grafana.com/pricing/) | Free tier | Metrics, logs and traces with a free tier |
| [Uptime Kuma](https://github.com/louislam/uptime-kuma) | OSS | Self-hosted uptime monitoring with status pages |
| [UptimeRobot](https://uptimerobot.com/pricing/) | Free tier | Hosted uptime checks |
| [PostHog](https://posthog.com/pricing) | Free tier + OSS | Product analytics, session replay, feature flags |
| [Umami](https://umami.is/) | OSS | Privacy-friendly web analytics, self-hostable |
| [Plausible](https://plausible.io/) | OSS (hosted is paid) | Privacy-friendly analytics; self-host the community edition free |

---

## Testing Tools

| Tool | Type | Notes |
|---|---|---|
| [Playwright](https://playwright.dev/) | E2E browser tests | Chromium, Firefox and WebKit; codegen and trace viewer |
| [Vitest](https://vitest.dev/) | JS/TS unit tests | Fast, Vite-native, Jest-compatible API |
| [Jest](https://jestjs.io/) | JS unit tests | Long-time standard |
| [pytest](https://docs.pytest.org/) | Python tests | Simple asserts, rich plugins |
| [k6](https://grafana.com/docs/k6/latest/) | Load testing | Scripts in JavaScript, OSS |
| [hyperfine](https://github.com/sharkdp/hyperfine) | CLI benchmarking | Statistical command timing |
| [Hurl](https://hurl.dev/) | API tests | Plain-text HTTP tests |

---

## Security Tools

| Tool | Label | Use |
|---|---|---|
| [gitleaks](https://github.com/gitleaks/gitleaks) | OSS | Find secrets committed to Git |
| [Trivy](https://trivy.dev/) | OSS | Scan containers, filesystems and IaC for vulnerabilities |
| [ZAP](https://www.zaproxy.org/) | OSS | Web app security scanner |
| [Semgrep CE](https://semgrep.dev/) | OSS | Static analysis rules |
| [Snyk](https://snyk.io/plans/) | Free tier | Dependency and code scanning |
| [Dependabot](https://docs.github.com/en/code-security/dependabot) | Free on GitHub | Vulnerable dependency alerts |
| [Let's Encrypt](https://letsencrypt.org/) | Free | Free TLS certificates |
| [Bitwarden](https://bitwarden.com/) | OSS, free tier | Password manager with a free plan |
| [KeePassXC](https://keepassxc.org/) | OSS | Offline password manager |

---

## Documentation and Diagrams

| Tool | Label | Notes |
|---|---|---|
| [Docusaurus](https://docusaurus.io/) | OSS | React-based docs sites |
| [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) | OSS | Markdown docs, Python ecosystem favorite |
| [Starlight](https://starlight.astro.build/) | OSS | Astro-based docs, fast by default |
| [Mermaid](https://mermaid.js.org/) | OSS | Diagrams from text; renders in GitHub Markdown |
| [Excalidraw](https://excalidraw.com/) | OSS | Hand-drawn style whiteboard |
| [diagrams.net (draw.io)](https://app.diagrams.net/) | OSS | Full diagram editor, saves to your storage |
| [Penpot](https://penpot.app/) | OSS | Open source design and prototyping |
| [Figma](https://www.figma.com/pricing/) | Free tier | Design and handoff; free Starter plan has limits |
| [Obsidian](https://obsidian.md/) | Free for personal use | Markdown notes stored as local files |
| [readme.so](https://readme.so/) | Free | README editor with templates |
| [Shields.io](https://shields.io/) | OSS | Real status badges for READMEs |
| [Choose a License](https://choosealicense.com/) | Free | Pick an open source license |
| [gitignore generator](https://www.toptal.com/developers/gitignore) | Free | Generate `.gitignore` files |
| [Keep a Changelog](https://keepachangelog.com/) / [SemVer](https://semver.org/) / [Conventional Commits](https://www.conventionalcommits.org/) | Free specs | Conventions for changelogs, versions and commit messages |

---

## AI Coding Tools With Free Options

| Tool | Label | Free offer |
|---|---|---|
| [GitHub Copilot Free](https://github.com/features/copilot/plans) | Free tier | 2,000 completions per month, limited chat and agent use, entry-level models |
| [Ollama](https://ollama.com/) | OSS | Run open-weight models locally; free apart from your hardware |
| [Continue](https://continue.dev/) | OSS | Open source assistant you can point at local or hosted models |
| [Cline](https://cline.bot/) | OSS | Open source coding agent for VS Code; bring your own model or API key |
| [Aider](https://aider.chat/) | OSS | Terminal pair programmer that edits files in your Git repo; bring your own model |

Note: Google's free Gemini Code Assist for individuals and Gemini CLI consumer access stopped serving requests in June 2026, according to [Google's deprecation notice](https://developers.google.com/gemini-code-assist/docs/deprecations/code-assist-individuals). Free AI tiers change quickly; check before you rely on one.

---

## Networking and Tunnels

| Tool | Label | Notes |
|---|---|---|
| [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/) | Free | Expose a local service without opening ports |
| [ngrok](https://ngrok.com/pricing) | Free tier | Quick public URL for a local server |
| [Tailscale](https://tailscale.com/pricing) | Free tier | Private network between your devices; free personal plan |
| [Mailpit](https://github.com/axllent/mailpit) | OSS | Catch outgoing emails in development |

---

## Handy Web Utilities

| Tool | What it does |
|---|---|
| [regex101](https://regex101.com/) | Build, test and explain regular expressions |
| [CyberChef](https://gchq.github.io/CyberChef/) | Base64, hashing, encoding, decoding and data recipes |
| [jwt.io](https://jwt.io/) | Decode and inspect JWTs (do not paste production secrets) |
| [transform.tools](https://transform.tools/) | Convert JSON to TypeScript, Go structs, Zod schemas and more |
| [crontab.guru](https://crontab.guru/) | Explain cron expressions |
| [explainshell](https://explainshell.com/) | Explain each part of a shell command |
| [DevDocs](https://devdocs.io/) | Many API docs in one fast, offline-capable search |
| [Can I use](https://caniuse.com/) | Browser support tables |
| [Bundlephobia](https://bundlephobia.com/) | Cost of adding an npm package |
| [Squoosh](https://squoosh.app/) | Compress and convert images in the browser |
| [Carbon](https://carbon.now.sh/) / [ray.so](https://ray.so/) | Pretty code screenshots |

---

## Productivity and Desktop Utilities

| Tool | Platform | Label | Notes |
|---|---|---|---|
| [Raycast](https://www.raycast.com/) | macOS | Freemium | Launcher with developer extensions |
| [Rectangle](https://rectangleapp.com/) | macOS | OSS | Window snapping |
| [PowerToys](https://github.com/microsoft/PowerToys) | Windows | OSS | FancyZones, launcher, many utilities |

---

## Starter Kits by Developer Type

| You are... | Install these first |
|---|---|
| Beginner | VS Code, Git, GitHub Desktop, GitHub Pages, regex101 |
| Frontend developer | VS Code, pnpm, Biome or Prettier + ESLint, Playwright, Vitest, Cloudflare Pages, Can I use, Squoosh |
| Backend developer | VS Code or Neovim, Docker/Podman, Bruno, DBeaver, PostgreSQL, Hurl, Sentry |
| Python developer | uv, Ruff, pytest, VS Code, Jupyter via Colab |
| DevOps / SRE | tmux, k9s, lazydocker, Trivy, act, Uptime Kuma, Grafana Cloud |
| Terminal lover | Ghostty or WezTerm, Neovim + LazyVim, fzf, ripgrep, fd, zoxide, lazygit, Starship |

---

## Free Tier Survival Tips

1. **Set billing alerts and budgets** on every cloud account on day one.
2. **Read what happens at the limit**: does the service stop, slow down, pause, or charge you?
3. **Expect inactivity rules**: some free databases pause after a period without use (Supabase says one week).
4. **Keep infrastructure as code** so you can move providers if a free tier disappears.
5. **Back up your data** from free databases regularly.
6. **Prefer open source** for anything you cannot afford to lose; you can always self-host it.
7. **Never commit API keys.** Use environment variables and run gitleaks.

---

## FAQ

### What are the best free tools for developers?

For most developers: VS Code, Git with GitHub, a modern terminal, fzf and ripgrep, Bruno for APIs, DBeaver for databases, Docker or Podman, Playwright for testing and GitHub Actions for CI. All free.

### Is VS Code free for commercial use?

Yes, Visual Studio Code is free for personal and commercial use.

### Is Docker Desktop free?

Free for personal use, education, non-commercial open source and small businesses; Docker's terms require a paid subscription for larger companies. Podman, Colima and Rancher Desktop are fully open source alternatives.

### What is the best free Postman alternative?

Bruno (collections as files in Git), Hoppscotch (browser-based, self-hostable) and Insomnia.

### Where can I host a website for free?

GitHub Pages, Cloudflare Pages, Netlify and Vercel's Hobby plan all host static sites free with HTTPS.

### What is the best free database hosting?

Neon and Supabase have the most useful free Postgres plans; MongoDB Atlas has a free cluster. Check pause and size limits.

### Is GitHub Copilot free?

There is a free plan with 2,000 completions per month and limited chat. Verified students, teachers and maintainers of popular open source projects may qualify for free access to paid plans; check GitHub's terms.

### Is the AWS free tier still 12 months?

Not for new accounts. As of late 2026 AWS's page describes credits (up to $200) on a free plan that lasts up to six months, plus always-free services within monthly limits.

### Are open source tools safe to use at work?

Generally yes, if they are actively maintained. Check the license, recent releases and whether your company has an approved tools list.

---

## Where to Go Next

- Learn your tools deeply with [MIT's Missing Semester](https://missing.csail.mit.edu/).
- Browse [awesome lists on GitHub](https://github.com/public-apis/public-apis) for APIs to build projects with.
- See the other guides in the [Ralpberry Labs collection](https://github.com/Ralpberry-Labs): free coding courses, coding practice sites and newsletters.

---

## Contributing

PRs welcome:

- Tools must be free or have a genuinely useful free tier; label them honestly (OSS, Free, Free tier, Freemium).
- Quote limits only from the provider's own pricing page and include the date you checked.
- No affiliate links or referral codes.
- One line per tool on why it is worth using.

If this helped you, a star helps others find it.

---

Content licensed under [CC BY 4.0](LICENSE). Tool names and trademarks belong to their owners; this is an independent list, not affiliated with any vendor.

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
