---
name: github-stars-profile
description: Prepare and safely upload GitHub Stars profile contributions for annual renewal. Use when asked to "prepare my GitHub Stars renewal", "update my Stars profile", "sync my Stars contributions", collect blog posts or public repositories for a Stars submission, or add events and awards to that profile. Supports editable JSON inventories and the Stars contributions REST API. Do NOT use for starring repositories, GitHub profile README updates, or general GitHub contribution graphs.
---

# GitHub Stars Profile Contributions

Collect evidence, prepare editable inventories, obtain approval, then upload and verify contributions using the GitHub Stars API. Use tools available in the current agent environment; prefer `gh` for GitHub repository research and public HTTP requests for source websites.

## When to Use

Use this skill to prepare a GitHub Stars renewal, collect and review profile contributions, or sync approved blog posts, public repositories, events and awards to a Stars profile. Do not use it for starring repositories, editing a profile README, or general contribution graph questions.

For legacy blog-only inventory notes and request examples, read [the Stars API guide](references/stars-api-guide.md) when working from that inventory; follow this skill's current API contract and safety gates if they differ.

## Safety and scope gates

- Treat preparation, read-only API testing and live uploads as separate actions. Obtain explicit approval of the selected entries before writing to the profile. A request to collect or recommend contributions is not upload approval.
- Read the current local JSON files immediately before uploading. The user may have removed entries since collection. Upload only remaining entries; never rebuild an approved list from old exports or silently restore removed items.
- Keep credentials out of chat, skill files, inventories, logs and source control. Accept a locally available environment variable or a user-specified token-file path; never ask the user to paste a token into chat. Do not copy credentials into generated files.
- Send authorization only to the confirmed HTTPS Stars API origin. Disable redirects on authenticated requests so credentials cannot be forwarded elsewhere. Do not use verbose HTTP logging or shell tracing.
- Keep token files outside the project when possible. If one already exists inside it, restrict permissions where supported, warn against committing it and add its exact path to an existing Git ignore mechanism when appropriate. Do not delete the user's token without permission.
- Preserve existing contributions. Do not delete, overwrite legacy records, or create duplicates merely to make every selected item appear newly uploaded.
- State provenance and uncertainty. Never invent award dates, session counts, personal contribution counts or renewal eligibility. Do not encode personal identifiers, awards or access tokens into this reusable skill.

## 1. Establish the contribution period

Use the requested renewal period. If the user says "past year", default to the preceding calendar year through the current date, explicitly state the UTC start and end, and record them in the inventory. Account for leap-day boundaries.

Identify the requested GitHub account, blog and Stars profile from user input or existing project files. Ask only for missing information that changes the result. Inspect existing inventories and sync ledgers without reading or displaying token-file contents.

## 2. Collect source evidence

### Blog posts

Prefer the site's public content API over scraping archive pages. For WordPress, query:

```text
GET https://BLOG_HOST/wp-json/wp/v2/posts
  ?after=START_TIMESTAMP
  &before=END_TIMESTAMP
  &per_page=100
  &page=1
  &orderby=date
  &order=desc
  &_fields=id,date_gmt,link,title,excerpt
```

Follow `X-WP-TotalPages` and reconcile the retrieved count with `X-WP-Total`. WordPress date filters can be exclusive at exact boundaries: inspect boundary posts or query a slightly wider interval and apply the stated inclusive UTC bounds locally. Use publication dates, not modification dates.

Decode HTML entities, strip markup and remove only the excerpt's generated "Read more" link. Preserve meaningful text and source ellipses. Use the original excerpt when available; label it `wordpress_excerpt`. If missing, retrieve article content and write a faithful short summary, explicitly labelled `generated_summary`. Do not claim a generated summary is an original excerpt.

Use the WordPress post ID for stable identity, not a mutable title or permalink: `BLOG_HOST:post:POST_ID`. Filter or transform the host to the allowed client-ID characters if necessary. Collect all requested topics unless the user asks for a narrower selection.

### Public GitHub repositories

Use paginated `gh api` requests to retrieve public repositories owned by the account. Recommend a justified shortlist, not every repository with a recent metadata timestamp.

Prefer non-fork, non-archived projects with reusable community value: tools, educational resources, templates and substantial examples. Do not silently exclude forks or archived projects if the user explicitly wants them; distinguish them and explain selection choices.

Verify at least one default-branch commit within the requested period. A recent `updated_at` can reflect metadata or stars, and `pushed_at` can reflect another branch; neither alone proves a qualifying default-branch update.

For several repositories, batch GitHub GraphQL aliases selecting README text, public/fork/archive flags and:

```graphql
defaultBranchRef {
  target {
    ... on Commit {
      history(first: 1, since: "START_UTC", until: "END_UTC") {
        totalCount
        nodes { oid committedDate messageHeadline }
      }
    }
  }
}
```

Exclude candidates with zero commits from a shortlist requiring this evidence. Read READMEs to describe the actual project; repository descriptions may be stale. Label stars/forks as lifetime snapshots, not annual gains. Commit totals include reachable merges and automation, not exclusively the owner's work.

Use `github:repository:NUMERIC_REPOSITORY_ID` as the stable client ID. Record the latest verified commit date, a summary, priority and a concrete recommendation reason. Do not imply that public visibility proves an open-source licence; mention missing licensing when relevant rather than claiming unrestricted reuse.

### Events, awards and other contributions

Use the event or recognition website for dates and facts, and user-provided information for their role. Ask for the latest award or renewal date when absent. A JavaScript-only profile may not expose evidence through a simple fetch; acknowledge this rather than claiming independent verification.

Create year-specific client IDs for genuinely distinct annual events or awards, such as `community-event:2027` or `recognition:2027`. Preserve older editions. The same event URL can legitimately appear across different years. Do not copy a previous edition's attendance/session figures into a new one.

## 3. Save reviewable local inventories

Use the user's established schema and filenames when present. Otherwise use these conventions:

| File | Array | Purpose |
|---|---|---|
| `blog-posts.json` | `posts` | Selected blog contributions |
| `github-repos.json` | `repositories` | Recommended public projects |
| `events.json` | `events` | Event organisation |
| `other-contributions.json` | `contributions` | Awards and other recognition |

Use these shared local fields:

```json
{
  "external_id": "example-blog:post:123",
  "title": "Contribution title",
  "url": "https://example.org/contribution",
  "summary": "Source excerpt or evidence-based description.",
  "published_at": "2027-03-09T00:00:00Z",
  "contribution_type": "BLOGPOST"
}
```

For repository entries, allow `latest_commit_at` instead of `published_at`; explain that the commit date represents activity, not project creation. Record sources, period bounds and relevant provenance in top-level metadata or per-entry fields. Include no `count` unless requested; if one already exists, treat it as informational and compute actual totals from the arrays.

Optionally create a readable Markdown blog inventory, but identify JSON as the upload selection. Tell the user they can remove unwanted entries from the arrays. Removing a local entry does not delete a previously uploaded contribution.

Validate JSON syntax, required nonempty fields, supported contribution types, HTTPS URLs, dates, source completeness and unique client IDs. Detect duplicate URLs with contribution-type/year context rather than rejecting legitimate annual events. Stop with a useful error rather than proceeding with malformed entries.

## 4. Use the confirmed Stars API contract

The following contract was verified in November 2026. Recheck current official documentation or user-supplied examples if responses differ; do not substitute the general GitHub REST API.

Origin: `https://stars.github.com`

Authentication: `Authorization: Bearer TOKEN`

### Read existing contributions

```text
GET /api/contributions?page=1
```

The authenticated user's records are in `data`. Pagination includes `page`, `limit`, `total`, `totalPages`, with 10 records per page. Retrieve every page, handle an empty inventory and reconcile the total. Save a local pre-write snapshot without credentials.

Records contain `id`, `externalId`, `title`, `description`, `date`, `type`, `url`. Older records may have a null `externalId`.

### Create or update idempotently

```http
PUT /api/contributions/CLIENT_ID
Content-Type: application/json
Authorization: Bearer TOKEN
```

```json
{
  "description": "Contribution description",
  "date": "2027-03-09T00:00:00.000Z",
  "type": "BLOGPOST",
  "url": "https://example.org/contribution",
  "title": "Contribution title"
}
```

Map local `summary` to `description` and `contribution_type` to `type`. Put the stable client ID in the route, not a guessed body field. IDs must match `[A-Za-z0-9._:-]{1,255}`.

PUT returns `201` for creation or `200` for an update using the same client ID. The saved record is inside `data`, with both `id` and `externalId`. The service was observed normalising dates to midnight UTC; validate the intended calendar date, not preservation of time of day.

Use original publication dates for posts and confirmed event/award dates. For repositories, use the latest verified commit date only after stating this policy; honour any date explicitly selected by the user.

Supported types: `SPEAKING`, `BLOGPOST`, `ARTICLE_PUBLICATION`, `EVENT_ORGANIZATION`, `HACKATHON`, `OPEN_SOURCE_PROJECT`, `VIDEO_PODCAST`, `FORUM`, `OTHER`.

### Batch creation

`POST /api/contributions` accepts up to 100 records in `{"data": [...]}` using the same contribution fields, returning `201` with records in `data`. Prefer PUT for safe reruns. Stable client IDs in POST, batch atomicity and partial-failure behaviour were not confirmed; do not assume them or retry an ambiguous POST automatically.

## 5. Preview, deduplicate and upload approved selections

1. Retrieve the full existing inventory immediately before writing. Classify selected entries as create, unchanged, update or legacy match; show totals and important ambiguities.
2. Match `externalId` first. Compare URLs and titles as secondary evidence, allowing confirmed canonical redirects. A blog may change from `/YYYY/MM/DD/slug/` to `/slug/`; verify identity before treating these as the same article. Do not blindly strip date paths on unrelated sites.
3. Distinguish annual editions for events/awards sharing a URL. For projects already listed under older records, default to skipping rather than creating duplicate listings. Explain that this does not add their recent activity to the renewal year; ask if the user specifically wants an annual update entry.
4. If a legacy record matches but has no compatible `externalId`, do not assume PUT using a new ID or the server `id` will adopt it. The verified contract does not describe that operation. Preserve it and resolve intentional updates through documented capabilities or the Stars UI.
5. Compare payload fields for entries already using the stable ID. Skip identical content; update changed content only when the user's upload approval covers those changes. Avoid rewriting unrelated contributions.
6. On first live use, upload one approved new contribution, verify it through GET, and pause before bulk uploading unless approval explicitly includes the full run. Make clear this test creates a real, visible contribution.
7. PUT each remaining approved entry. Save a persistent local ledger after every response, including source identity, submitted fields, server ID, external ID, status and verification state. Never include request authorization.
8. Re-fetch every page. Require exactly one record per submitted stable ID and compare title, URL, description, type and UTC calendar date. Confirm skipped records remain unchanged and totals reconcile. Persist the final ledger and report created, updated, skipped and failed counts.

On reruns, reuse IDs and ledgers. Reconcile remote state after ambiguous failures before deciding a request failed or retrying it.

## 6. Handle API failures without losing progress

- `400`: inspect the non-secret `message`, correct invalid fields and stop guessing the schema.
- `401` or `403`: stop the run and resolve token validity or account permissions; do not loop.
- `500`, timeouts or connection failures: reconcile by GET, then use bounded backoff for retries of the same PUT client ID. Do not retry POST blindly.
- If throttled, honour `Retry-After` and any current documented limits. The supplied contract did not define a quota.
- If verification fails after a successful write, report it as created but not fully verified, retain its server/client IDs and stop dependent uploads. Investigate the mismatch rather than creating another record.
- Stop after repeated failures, save partial progress and state exactly what remains. Do not claim completion based only on HTTP success.

For Python versions that reject ISO timestamps ending in `Z`, parse with `datetime.fromisoformat(value.replace("Z", "+00:00"))`. This avoids depending on a newer Python installation for date validation.

## Example requests and expected outcomes

**"Prepare my GitHub Stars renewal using my blog posts from the past year."** Retrieve every source page, save titled/linked/excerpted posts with stable IDs and UTC bounds, and produce reviewable JSON. Make no authenticated writes.

**"Recommend my public repos updated this year for my Stars submission."** Check default-branch commits, read project documentation and save a prioritised JSON shortlist with evidence-based summaries. Do not mistake recent stars or branch pushes for qualifying updates.

**"I've checked the JSON files; upload the remaining entries and add this year's event."** Use the edited arrays, confirm any missing event facts, retrieve the existing profile, test one entry if not already tested, upload approved nonduplicates and save verified results. Preserve historical event editions and report legacy project skips explicitly.
