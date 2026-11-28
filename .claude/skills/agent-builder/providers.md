# Provider adapters

Used by `agent-setup` and `agent-builder`. Each adapter maps the workflow's generic operations to a provider. Read the chosen provider from `.claude/agent-builder.config.json`.

Tool names for MCP connectors differ per install: find them with the tool search and match by name fragment, not by exact id.

## Documentation operations

The workflow needs four generic operations: **create_page**, **append_event**, **update_final**, **get_link**.

| Provider | Connector (match tool names containing) | create_page | append_event / update_final | Fallback |
|---|---|---|---|---|
| Superhuman Docs | `url_convert`, `page_create`, `content_modify`, `tool_guide` | `page_create` as a child of `docs.parent_uri` (decode `docs.parent_url` with `url_convert` if the URI is empty); only use `document_create` if no parent page is configured | `content_modify` on the page | file |
| Confluence | Atlassian/Confluence tools (`createConfluencePage`, `updateConfluencePage` or similar) | create a page titled `Agent Build: <name>` in the configured space | update the page body (read current version first) | file |
| Google Docs | Google Drive/Docs tools (`create_file`, `update_file`, or a Docs-specific skill) | create a Doc titled `Agent Build: <name>` in the configured folder | update the doc (read current content first) | file |
| file | none | create `agent-builds/<name>/BUILD_LOG.md` | append / rewrite the file | n/a |

Every page uses the same layout: Brief, Design rounds, Build events, QA cycles (verdict + findings), Human review, Final spec and file tree, PR/MR link.

If the connector is missing or a call fails, use the **file** fallback, tell the user, and keep going.

## Git operations

The workflow needs: **branch**, **commit**, **push**, **open_review** (pull/merge request), **clone**.

| Provider | CLI | clone | open_review | Auth check |
|---|---|---|---|---|
| GitHub | `gh` | `gh repo clone <o>/<r>` | `gh pr create --title ... --body-file ...` | `gh auth status` |
| GitLab | `glab` | `glab repo clone <o>/<r>` | `glab mr create --title ... --description ...` | `glab auth status` |
| Bitbucket | none official; `git` + API via `curl` only if the user supplies auth themselves | `git clone <url>` | give the user the web URL to open the PR, or call the API if they configured it | `git ls-remote <repo-url>` |
| Other | plain `git` | `git clone <url>` | print the branch name and the host's compare/new-request URL if known; otherwise say so | `git ls-remote <repo-url>` |

Plain `git` handles branch, commit and push for every provider:
`git switch -c agent/<name>`, `git add <only the agent files>`, `git commit`, `git push -u <repo-url> agent/<name>`.

`<repo-url>` is **always the repository the user names at publish time** (see `agent-builder` step 7). Never take it from config, `git remote`, or a previous build.

## Adding a provider

New providers are added by the self-adjust flow (see `agent-builder` > Self-adjust): add a row to the relevant table above plus a checklist entry in `agent-setup`, in a local clone, through design, build, QA and human approval.
