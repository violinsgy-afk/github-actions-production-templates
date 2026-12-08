# GitHub Actions Production Templates — Free Mini Pack

**Copy-paste GitHub Actions workflows that are written for real projects, not demos.**
Three production-oriented templates, heavily commented, with the least-privilege
permissions and the sharp edges already handled. Free.

> This is the **free mini pack**. A larger paid edition is in development —
> see [Join the waitlist](#full-version--waitlist) below.

## Who this is for

- Solo developers and small teams who keep rewriting the same CI setup for every new repository.
- Anyone whose current workflow is "the one from a tutorial" — unpinned, over-privileged, and quietly rotting.
- People who want CI, container publishing, and security scanning **without** adopting a platform or a framework.

## What's included

| File | What it does | You need |
| --- | --- | --- |
| [`workflows/node-ci.yml`](workflows/node-ci.yml) | Node.js CI: `npm ci` → lint → type-check → test → build, on Node 20 **and** 22. Steps for scripts you don't have are skipped automatically. | npm project with `package-lock.json` |
| [`workflows/docker-build-push.yml`](workflows/docker-build-push.yml) | Builds your Dockerfile and pushes to **GitHub Container Registry (GHCR)** on pushes to `main` and on `v*` tags. PRs build only — nothing is published. Layer caching included. | A working `Dockerfile` at the repo root |
| [`workflows/security-scan.yml`](workflows/security-scan.yml) | **CodeQL** analysis on push, PRs, and weekly; **Dependency Review** that fails PRs introducing dependencies with HIGH+ known vulnerabilities. | A CodeQL-supported language (JS/TS by default) |

Every file starts with a header comment block: what it does, how to use it,
prerequisites, and the permissions it needs and why. Read that before copying —
the assumptions are written down, not hidden.

## Quick start

1. Copy the workflow file(s) you want into your repository under `.github/workflows/`
   (keep the file name, or rename it — the name inside the file is what shows in the Actions tab).
2. Adjust the obvious knobs: Node versions, CodeQL language, branch names.
3. Commit and push. Watch the **Actions** tab.

## Design principles

- **Least privilege by default.** Every workflow declares an explicit `permissions:` block. Nothing gets write access it doesn't use.
- **Pinned to maintained majors** (`@v4`, `@v6`, …) — new enough to be supported, stable enough not to churn weekly.
- **No secrets to configure** for the included workflows. Authentication uses the automatic `GITHUB_TOKEN` where needed.
- **Honest failure modes.** Checks that must not silently pass say so in the comments, with the exact line to change (e.g. removing `--if-present`).
- **Concurrency guards** cancel superseded runs instead of burning your runner minutes.

## What this pack is *not*

- Not a deployment system: nothing here SSHes into your servers or touches your cloud accounts. Publishing stops at a container image in GHCR.
- Not a guarantee: these templates encode widely used, documented patterns, but **test them in your own repository before relying on them**. Your project layout may differ from the stated assumptions.
- Not affiliated with GitHub, Inc. "GitHub" and "GitHub Actions" are trademarks of GitHub, Inc.

## Full version & waitlist

A paid full edition is in development. Planned scope (subject to change based on waitlist feedback):

- More stacks: Python (pip/uv/Poetry), Go, Rust, PHP, Ruby
- Release automation: changelog generation, semantic-version releases, npm/PyPI publishing
- Reusable workflows & composite actions so a whole org shares one CI definition
- Deployment examples: Fly.io, Render, VPS over SSH, AWS
- A setup checklist for repository security settings (branch protection, secret scanning, Dependabot)

**Join the waitlist** — open an issue with the waitlist form (no email, no external service):

👉 **[Join the waitlist](../../issues/new?template=waitlist.yml)**

Tell us which stack or workflow you want first; that directly decides what gets built.
Planned price for the full edition is in the **US$19–29** range, one-time.

## Contributing

Found a bug or an outdated action version? Open an issue or a pull request.
Corrections are welcome — accuracy matters more than pride here.

## License

[MIT](LICENSE) — use these in personal and commercial projects, modify them, ship them.
Attribution is appreciated but not required.

---

## 日本語サマリー

GitHub Actionsの本番向けワークフローテンプレート集（無料ミニパック）です。

- `node-ci.yml` — Node.jsのCI（lint／型チェック／テスト／ビルド、Node 20・22のマトリクス）
- `docker-build-push.yml` — DockerイメージをビルドしてGHCRへ公開（PRではビルドのみ）
- `security-scan.yml` — CodeQLと依存関係レビューによるセキュリティスキャン

各ファイル冒頭に「前提条件・必要な権限・使い方」を明記しています。コピーして `.github/workflows/` に置くだけで使えます。
有料の完全版（対応スタック追加、リリース自動化、再利用可能ワークフロー等）を製作中で、価格は **$19〜29（買い切り）** を予定しています。
完全版の先行案内をご希望の方は、[ウェイトリスト用Issueフォーム](../../issues/new?template=waitlist.yml)からご登録ください（メールアドレス不要）。
ライセンスは MIT です。
