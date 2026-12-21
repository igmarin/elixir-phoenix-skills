# Elixir Phoenix Skills

34 Elixir, Phoenix, Ecto and OTP skills for coding agents (Claude Code, Codex, Cursor, Cline and others) that read `SKILL.md` files, for people who want the agent to follow the conventions of the app in front of it.

Install them with the `elixir-phoenix` profile from [agnostic-planning-skills](https://github.com/igmarin/agnostic-planning-skills):

```sh
git clone https://github.com/igmarin/agnostic-planning-skills.git
cd agnostic-planning-skills
bash scripts/setup-profile.sh elixir-phoenix
```

The profile installs the planning foundation plus all 34 skills into `~/.agents/skills`. No profile combines this pack with the Ruby or Rust packs. For Claude Code, `npx skills`, or a [project-level install](https://github.com/igmarin/agnostic-planning-skills/blob/main/docs/profile-migration.md#project-level-install) that differs from your user profile, follow the [planning repo's install section](https://github.com/igmarin/agnostic-planning-skills#install).

## How a skill gets loaded

The agent reads each skill's one-line description and loads the full file only when the task matches. This pack has no router or workflow of its own; the workflow (`intake`, `heads-down`, `ship-gate`) lives in [agnostic-planning-skills](https://github.com/igmarin/agnostic-planning-skills). `heads-down` loads `elixir-essentials` when `mix.exs` is the project marker nearest the changed files. Domain skills inherit that baseline and add only domain rules, so a change can load `elixir-essentials` and a domain skill together.

```mermaid
flowchart TD
  task["Change in a project with mix.exs"] --> hd["heads-down"]
  hd --> base["elixir-essentials: shared baseline"]
  task --> match{"Task matches a domain skill description?"}
  match -->|"yes"| domain["That domain skill, for example ecto-migration"]
  match -->|"no"| base
  domain --> work["Code and focused tests"]
  base --> work
```

`elixir-essentials` tells the agent to use the project's Elixir version, formatter, dependencies and module boundaries, and to check library behavior against the checked-out version before relying on an API.

## Skills

The groups match `skills.sh.json`.

### Elixir

| Skill | Use when |
|---|---|
| `elixir-essentials` | Elixir or OTP work with no narrower skill. The shared baseline: pattern matching, pure core with effects at the edge, tagged tuples, parsing at the boundary. |
| `otp-essentials` | Writing GenServer, Supervisor, Task, Agent, Registry or ETS code. |
| `typespec-dialyzer` | Adding `@spec`/`@type` or setting up Dialyzer with Dialyxir and CI PLT caching. |

### Phoenix

| Skill | Use when |
|---|---|
| `phoenix-liveview-essentials` | Building or changing a LiveView, event handler, form, navigation flow or LiveView test. |
| `liveview-streams` | Rendering large or paginated collections with streams or infinite scroll. |
| `phoenix-channels-essentials` | Channels or WebSockets for non-LiveView clients: socket auth, topic authorization, Presence. |
| `phoenix-json-api` | JSON API controllers, API pipelines, FallbackController errors, pagination, `/api/v1` versioning. |
| `phoenix-pubsub-patterns` | PubSub subscribe, broadcast and `handle_info` for real-time updates. |
| `phoenix-uploads` | File uploads or file serving: `allow_upload`, validation, safe filenames. |
| `apply-phoenix-controller-conventions` | Controllers, router scopes, plug pipelines, strong params, fallback controllers. |
| `phoenix-authentication` | `phx.gen.auth`, LiveView session identity, or moving from `current_user` to the Phoenix 1.8 `Scope`. |
| `phoenix-authorization-patterns` | Permission checks, policy modules, roles, scoped queries and IDOR fixes. |

### Data

| Skill | Use when |
|---|---|
| `ecto-essentials` | Schemas, queries, changesets, associations, preloads and transactions. |
| `ecto-changeset-patterns` | Changesets beyond CRUD: one per operation, `cast_assoc`, conditional validation. |
| `ecto-nested-associations` | Multi-table writes with `cast_assoc`, `cast_embed`, `Ecto.Multi`, cascades and FK indexes. |
| `ecto-migration` | A migration that needs a rollback plan, a migrate-rollback-migrate check or expand-contract steps. |

### Operations

| Skill | Use when |
|---|---|
| `oban-essentials` | Oban workers: return values, queues, idempotency, unique, cron jobs, `Oban.Testing`. |
| `broadway-data-pipelines` | Broadway or GenStage pipelines consuming SQS, Kafka or RabbitMQ. |
| `deployment-gotchas` | `config/`, `runtime.exs`, `rel/`, Dockerfiles, releases, release migrations, health checks. |
| `cachex-caching` | Cachex TTLs, cache-aside with `Cachex.fetch`, warmers, invalidation. |
| `req-http-client` | HTTP calls with Req: retries, timeouts, `Req.Test`, replacing HTTPoison or Tesla. |
| `swoosh-emails` | Sending email with Swoosh: mailer setup, templates, adapters, tests. |
| `gettext-i18n` | Translations with Gettext: pluralization, locales, `.po`/`.pot` workflow. |
| `benchee-profiling` | Benchmarking or profiling with Benchee, `:fprof` or `:eprof` before optimizing. |
| `telemetry-essentials` | Logger calls, structured logging, `:telemetry` handlers, metrics, LiveDashboard. |

### Quality

Use the smallest skill that fits. Run the checks the project already configures; do not make optional analysis or a full-suite run a gate for an unrelated change.

| Skill | Use when |
|---|---|
| `testing-essentials` | Writing or changing ExUnit tests: DataCase, ConnCase, fixtures, async safety. |
| `property-based-testing` | Covering many input combinations with StreamData and ExUnitProperties. |
| `security-essentials` | Auth, tokens, redirects or user input; atom exhaustion, SQL injection, XSS, CSRF, Sobelow. |
| `code-quality` | A targeted pass with Credo, the formatter or static analysis. |
| `elixir-review` | Reviewing an Elixir or Phoenix diff or pull request for concrete defects. |
| `respond-to-review` | Addressing review comments; each suggestion is checked against the code first. |
| `refactor-code` | Changing structure without changing behavior, starting from passing characterization tests. |

`respond-to-review` names `elixir-review` as the step before it and `refactor-code` as the step after it.

### Extensions

| Skill | Use when |
|---|---|
| `ash-framework` | Adopting or building with Ash: resources, actions, policies, AshPostgres, AshPhoenix. |
| `mix-tasks-generators` | Custom Mix tasks, Phoenix generators, or `mix.exs` aliases and dependencies. |

## Repository layout

```text
skills/<name>/SKILL.md   one skill; 11 skills also ship templates and checklists next to it
agents/                  long-form reference guides (testing, LiveView, Ecto, project structure)
directory.json           registry of skill paths, read by the validator and the profile installer
skills.sh.json           display groups used by installers
scripts/                 catalog validator, its unit tests, rs-guard install and smoke scripts
```

## Contributing

Add a skill as `skills/<name>/SKILL.md` with a frontmatter `name` equal to the folder name, register it in `directory.json` and one `skills.sh.json` group, and add it to the `elixir-phoenix` profile in agnostic-planning-skills' `profiles.json` if it should be installed. Then run:

```sh
python3 scripts/validate-catalog.py                       # registry, names, groups, local links and assets in every .md
python3 -m unittest discover -s scripts -p 'test_*.py'    # validator unit tests
```

CI (`.github/workflows/catalog-validate.yml`) runs only the first command. `.github/workflows/rs-guard-review.yml` reviews non-draft pull requests with rs-guard, using `.github/review-prompt.md`.

## Migration

Skills removed or renamed in 4.0.0 and 5.0.0 and what replaces them:

| Old skill | Use |
|---|---|
| `elixir-skill-router`, shared `work-router` | `heads-down` from agnostic-planning-skills |
| `apply-ecto-conventions` | `ecto-essentials` |
| `apply-phoenix-liveview-conventions`, `liveview` | `phoenix-liveview-essentials` |
| `code-review-playbook`, `code-review` | `elixir-review` |
| `credo-config`, `quality` | `code-quality` |
| `tdd`, `bug-fix`, `setup`, `background-job` | `heads-down` plus the matching domain skill |
| `phoenix-scopes`, `phoenix-auth-customization`, `phoenix-liveview-auth` | `phoenix-authentication`; authorization stays in `phoenix-authorization-patterns` |

## Credits

Skill content and the `agents/` guides are adapted from [elixir-phoenix-guide](https://github.com/j-morgan6/elixir-phoenix-guide) by Joseph Morgan (MIT). See [ACKNOWLEDGEMENTS.md](ACKNOWLEDGEMENTS.md).

## License

[MIT](LICENSE)
