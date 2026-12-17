# Z-Library for DeepSeek Harness

A DeepSeek Harness (DSH) plugin that connects the [zlib](https://github.com/heartleo/zlib) Z-Library CLI to DSH agents. It adds:

- **15 MCP tools** under the server name `zlib`: `mcp__zlib__search_books`, `get_book`, `download_book`, `get_saved_books`, `get_recommended_books`, `get_most_popular_books`, `get_download_history`, `get_profile`, `check_domains`, `delete_download_history`, `send_to_kindle`, `import_to_weread`, `read_metadata`, `lookup_metadata` and `edit_metadata`.
- **Three skills**: `zlib` (search, browse and download books), `kindle` (send a local e-book by SMTP) and `metadata` (look up and edit local e-book metadata).

The plugin is a configuration-only bundle. `cordis.patch.yml` inserts one `@deepseek-ai/dsh-mcp-client` row that runs `zlib mcp` over stdio and one `@deepseek-ai/dsh-skill-filesystem` row that publishes the bundled skills in the global skill layer, so every agent preset sees them. No additional code runs in the DSH Host; the MCP server is the upstream `zlib mcp` executable.

## Requirements

- The `zlib` CLI, version 0.0.17 or newer. On Windows:

  ```powershell
  winget install --id heartleo.zlib --exact
  ```

  Open a new terminal afterwards so `zlib` is on `PATH`.
- DSH launches `zlib` from `PATH` by default. To pin a specific executable, set the `ZLIB_CLI_PATH` environment variable to its full path before starting DSH.
- Your own Z-Library login. Run the login yourself in a terminal, never in chat:

  ```powershell
  zlib doctor
  zlib login --domain https://zlib.bz
  ```

  Replace `https://zlib.bz` with a healthy mirror from `zlib doctor` (on this machine `https://zlib.bz` answered healthy). The session is stored locally in `%USERPROFILE%\.config\zlib\session.json`; the agent uses it and never asks for your password.
- Network access to a reachable Z-Library mirror, or a configured proxy (`ZLIB_PROXY`).

If DSH was already running when you installed `zlib`, restart DSH so it picks up the updated `PATH`. Alternatively set `ZLIB_CLI_PATH` to the full path of the `zlib` executable (for example the winget package path) before starting DSH.

Optional setup:

- **Kindle** — configure SMTP and your Kindle address in a terminal (`zlib kindle config`, or `zlib config kindle`; see the `kindle` skill and its setup reference).
- **WeRead** — run `zlib weread login` in a terminal and scan the QR code with WeChat/phone before using import.
- **Read-only mode** — add `'--read-only'` to `args` in `cordis.patch.yml` (for example `args: ['mcp', '--read-only']`), or add `env: { ZLIB_MCP_READ_ONLY: 'true' }` to the `zlib-mcp` row. `--allowed-dir <dir>` confines downloads, Kindle attachments, WeRead imports and metadata tools to one folder.

## Use

Ask in a session, for example:

- "Use zlib to search for Dune in EPUB and list the first five results."
- "Show my remaining daily downloads."
- "Send the book in my workspace to my Kindle."
- "Look up and fix the metadata of `book.epub`."

The agent chooses between the `mcp__zlib__*` tools and the `zlib` CLI following the skills. `zlib doctor --json` and `mcp__zlib__check_domains` need no login.

## Paths, downloads and data

- The **`zlib` CLI** runs in the session working directory: `zlib download ...` and `zlib meta ./book.epub` resolve relative paths there.
- The **MCP server** runs in your user Downloads folder by default (`%USERPROFILE%\Downloads` on Windows, `~/Downloads` on macOS/Linux) and falls back to your home directory if that folder does not exist. Set `ZLIB_MCP_CWD` before starting DSH, or edit `cwd` in `cordis.patch.yml`, to choose another directory: `mcp__zlib__download_book` without `dir`, and metadata tools with a relative `file_path`, resolve there. Pass an absolute path, or `dir`/`--dir`, when the destination or file matters.
- Downloading overwrites an existing file with the same name. Metadata editing rewrites a local file in place and can rename it; no copy is kept.
- Metadata lookups send the book's title and authors to online catalogues. Default sources follow the user's settings and the book's language (Douban for Chinese books, Open Library otherwise, plus Google Books when a key is set). WeRead is asked only when named; Goodreads only when the user enabled it.
- Kindle delivery reads a local file and sends email through your SMTP settings. WeRead import uploads a local file and counts toward WeRead's import limits.
- The tool-call timeout is 5 minutes (`toolCallTimeoutMs`) so large downloads can finish; the MCP start timeout is 20 seconds. MCP download progress is not shown in the chat transcript; a successful call returns the saved path.
- `--read-only`, the `--disable-*` flags and `--allowed-dir` are guardrails, not a sandbox; the real limits are your account, file permissions and DSH's approval flow.
- Turning the plugin off removes the MCP tools and skills; the `zlib` CLI, the saved login and downloaded files stay.
- When installed from a local checkout with a `link:` dependency, moving or deleting that checkout breaks the link. The MCP command is `zlib`, resolved from `PATH`, and its working directory is the user Downloads folder with a fallback to the home directory. Set `ZLIB_CLI_PATH` / `ZLIB_MCP_CWD` or edit `command` / `cwd` in `cordis.patch.yml` for machine-specific paths, then reload the row.

## Source, license and local adaptations

The MCP server and the `zlib`, `kindle` and `metadata` skills come from [heartleo/zlib](https://github.com/heartleo/zlib) (MIT); the bundled `LICENSE` is the upstream license. Local adaptations: the DSH bundle wiring, display metadata, README and icon are original to this plugin; the `zlib` and `metadata` skills carry a short DeepSeek Harness path note; and the `zlib meta` flag table in `metadata/references/cli.md` was corrected against `zlib` 0.0.17 (`-t`/`--title` and `-a`/`--authors` set fields; `--title-sort`/`--author-sort` set sort keys).

## 中文说明

本插件把 [zlib](https://github.com/heartleo/zlib)（Z-Library 命令行工具）接入 DeepSeek Harness：新增 15 个 `mcp__zlib__*` 工具和 `zlib`、`kindle`、`metadata` 三个技能。

使用前需要：

1. 安装 CLI：`winget install --id heartleo.zlib --exact`，然后新开一个终端。DSH 默认从 `PATH` 调用 `zlib`；如需固定可执行文件路径，可在启动 DSH 前设置环境变量 `ZLIB_CLI_PATH`。
2. 在**终端**自行登录（不要把密码发到对话里）：先运行 `zlib doctor` 找到可用域名，再运行 `zlib login --domain https://zlib.bz`（本机检测到 `https://zlib.bz` 可用）。
3. 直接说：“用 zlib 搜索《沙丘》的 epub 并列出前五条结果”“看看我今天的下载额度”“把工作区里的 book.epub 用 zlib 改一下元数据”。

路径与数据：

- `zlib` 命令在会话工作目录下运行；MCP 工具默认在用户下载目录（Windows 下为 `%USERPROFILE%\Downloads`，macOS/Linux 下为 `~/Downloads`；若该目录不存在则回退到用户主目录）下运行。可在启动 DSH 前用环境变量 `ZLIB_MCP_CWD` 覆盖，或修改 `cordis.patch.yml` 的 `cwd`。给 MCP 传文件时请用绝对路径，或用 `dir` / `--dir` 指定目录。
- 下载会覆盖同名文件；修改元数据会直接改写原文件并可能重命名，不保留副本。
- 元数据查询会把书名和作者发送到在线书目网站；WeRead 只有在明确指定时才查询，Goodreads 仅在用户启用时查询。
- 发送到 Kindle 会通过你的 SMTP 发邮件；导入微信读书会上传文件。微信读书需先在终端运行 `zlib weread login`，Kindle 需先配置 SMTP（`zlib kindle config` 或 `zlib config kindle`）。
- 只读模式：在 `cordis.patch.yml` 的 `args` 中加入 `'--read-only'`，或在该行加 `env: { ZLIB_MCP_READ_ONLY: 'true' }`；`--allowed-dir <dir>` 可把文件写入限制在一个目录内。
- 关闭插件会移除 MCP 工具和技能，但保留 CLI、登录状态和已下载文件。通过本地源码以 `link:` 方式安装时，移动或删除该目录会导致插件链接失效。默认通过 `PATH` 查找 `zlib` 命令，MCP 工作目录为下载目录并回退到主目录；如本机路径不同，可设置 `ZLIB_CLI_PATH` / `ZLIB_MCP_CWD` 或修改 `cordis.patch.yml` 的 `command` / `cwd` 后重载该行。

来源与许可：MCP 服务及 `zlib`、`kindle`、`metadata` 技能来自 [heartleo/zlib](https://github.com/heartleo/zlib)（MIT，见 `LICENSE`）；DSH 插件接线、显示信息、README 和图标为本插件新增。本地适配：两个技能各加了一段 DeepSeek Harness 路径说明；`metadata/references/cli.md` 的 `zlib meta` 参数表按 0.0.17 的实际帮助修正（`-t/--title`、`-a/--authors` 设置字段，`--title-sort`/`--author-sort` 设置排序键）。
