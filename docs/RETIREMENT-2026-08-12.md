# CSBrainAI retirement receipt

Status: **retired**

Decision date: **2026-08-12**

Decision: preserve repository-only proof; do not restore a standalone site

## Owner decision

David Ortiz explicitly selected retirement because CSBrainAI is no longer in
use. The repository remains useful as an inspectable source archive, but it is
not an active product, hosted demo, monitored service, or supported API.

Retirement is intentionally reversible at the source level: the Git history and
historical branches remain preserved. Restoring service would require a new,
explicitly approved recovery packet with current privacy, security, dependency,
provider, data-retention, deployment, and hosted-behavior evidence.

## Verified closeout evidence

The following was observed on 2026-08-12 before retirement:

- GitHub default branch: `main` at
  `8fced52ea0359f1dece6d31d97a1c296ed5f1eca`.
- Open pull requests: zero. Open retirement tracker: issue `#29`.
- GitHub retained ten branches, zero tags, zero releases, and historical Vercel
  deployment records.
- `https://csbrainai.vercel.app/` returned `404 DEPLOYMENT_NOT_FOUND`.
- The last recorded production deployment URL for the default-branch commit
  returned HTTP `410`.
- `https://csbrainai.com/` did not resolve in the retirement probe.
- Authenticated Vercel team inventory for `razs-projects-29d4f2e6` returned no
  project named or matching `csbrainai`; exact project inspection returned
  `project_not_found`.
- The latest scheduled GitHub run, `31561821642`, reported success only because
  it skipped evaluation when all six required evaluation secrets were absent.
  It did not build, start the application, run evaluations, or call providers.
- GitHub exposed one repository secret name, `GITLAB_MIRROR_TOKEN`; no value was
  read or emitted.
- No current OpenAI, Supabase, Sentry, Upstash, GitLab, registrar, or DNS account
  state was inferred from source or historical deployment metadata.

## Retirement actions

The retirement packet removes the scheduled evaluation workflow, the GitLab
mirror workflow, and the GitLab CI definition from active source. After the
packet is accepted on `main`, the repository workflows are disabled, issue
`#29` is closed with the exact receipt, the stale GitHub homepage URL is
cleared, and the GitHub repository is archived. The repository-scoped
`GITLAB_MIRROR_TOKEN` secret name remains retained but unusable by the removed,
disabled mirror path because its ownership and reuse outside this project were
not proven; no value was read.

The repository is archived rather than deleted. No source branch, Git history,
GitHub Actions log, historical deployment record, database, provider project,
customer data, domain, or external account is deleted by this packet.

## Public and operational boundary

- Do not link visitors to a CSBrainAI website or API.
- Do not describe the historical Vercel deployment as available or monitored.
- Do not schedule evaluations or enable the old mirror.
- Do not reuse historical secrets, provider identifiers, or data stores without
  fresh inventory and rotation.
- Historical architecture, privacy, operations, and go-live documents remain
  for provenance. Their active-service language is superseded by this receipt.
- Other sites may mention CSBrainAI only as retired historical work when that is
  relevant and clearly labeled; they must not route users to a dead deployment.

## Recovery boundary

Recovery requires all of the following before any public claim or provider
effect:

1. a new owner decision and exact scope;
2. current dependency and security remediation;
3. current provider/data inventory without exposing secret values or raw user
   queries;
4. accepted privacy, retention, deletion, and failure-mode behavior;
5. a new deployment target with rollback;
6. exact build, test, evaluation, accessibility, responsive, header, API, and
   hosted smoke evidence;
7. updated README, runbooks, canonical URL, and cross-site links.

Until that work is completed, the only accepted state is the archived source.
