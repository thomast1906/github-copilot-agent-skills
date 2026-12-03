# Updating the GitHub Stars profile

Profile: https://stars.github.com/profiles/thomast1906

Prepared on 6 November 2026 from the API documentation supplied with this request. No authenticated API requests or profile changes have been made.

## Local blog inventory

- `blog-posts.md` is the readable review copy.
- `blog-posts.json` is the structured source for preparing contributions.
- Scope: all published posts on thomasthornton.cloud from 6 November 2025 at 00:00 UTC through 6 November 2026 at 08:42:14 UTC, not just GitHub-related posts.
- Titles, publication times, links and excerpts come from the public WordPress REST API. HTML is removed and entities are decoded; excerpts are not AI-generated summaries. A trailing ellipsis means the source excerpt may be truncated.
- Each record has a proposed stable `external_id`: `thomasthornton-cloud:post:<wordpress-id>`. Using the WordPress ID avoids changing identity when a title, slug or permalink changes.
- This JSON is an inventory, **not an upload-ready Stars request body**. Its field names are local conventions.

## Token handling

The Stars token authenticates contribution requests for your own profile. It is not a general GitHub personal access token.

When access is needed, load the token locally into `STARS_TOKEN`, preferably from a password manager or a hidden terminal prompt. Do not paste it into chat, commit it, place it in these files, or include it in logs. Use HTTPS and send it as:

```http
Authorization: Bearer <token>
```

Regenerate the token if it is exposed. Avoid verbose HTTP logging, shell tracing and screenshots containing authorization headers.

## Confirm before writing

The supplied documentation describes endpoints and response conventions, but does **not** specify the contribution request-body schema.

Before creating anything, obtain the official schema or a working example from the authenticated Stars contribution interface. Confirm:

- The API origin. The examples below assume `https://stars.github.com`; verify that the documented relative routes use that origin.
- Exact property names for title, URL, description/excerpt, contribution type and publication date.
- Which properties are required, length limits, accepted date format/time zone, and whether HTML is accepted.
- Whether PUT replaces a complete record or merges supplied properties.
- The batch POST envelope and whether it accepts stable client IDs.
- Any documented rate limits and retry requirements.

Do not substitute guessed names such as `summary`, `date` or `type` into a live request. An authenticated GET can reveal response structure, but response fields alone do not prove the write schema.

## Recommended workflow

1. **Retrieve the existing inventory.** Call `GET /api/contributions?page=1`, then retrieve every remaining page using `pagination.totalPages`. Each page contains 10 contributions, and GET returns only the authenticated user's contributions. Save a local pre-update snapshot without the token.
2. **Check for existing contributions.** Match stable external IDs first, then compare URLs. Account for redirects and canonical URLs: the public profile already lists the GitHub Universe 2025 post using `/2025/11/10/...`, while WordPress currently returns an undated permalink for that same post. Do not treat those as different contributions. Only follow expected public blog URLs, without forwarding the Stars authorization header.
3. **Resolve legacy matches before uploading.** Skip posts already represented under another ID. The supplied API does not describe adopting an old record, deleting duplicates or updating by server-generated ID. Do not assume a new client ID will update an existing URL match; resolve that through documented capabilities or the Stars UI.
4. **Prepare a reviewable dry run.** List proposed creates, updates and skips. Use `BLOGPOST` for selected blog posts and preserve their original publication dates. Review excerpts for truncation and relevance; retain every post in the local export even if it is not selected for the profile.
5. **Confirm one contribution.** After the schema is known and the proposed changes are approved, send one PUT using its stable client ID. Expect `201 Created` for a new contribution or `200 OK` for an update. Check the returned `data` and verify the contribution through GET and the profile.
6. **Apply the remaining approved changes.** Prefer individual idempotent PUT requests. Record each successful server `id`, `externalId`, source WordPress ID and submitted content in a local sync ledger. Reuse the same client ID on every subsequent run.
7. **Verify the final state.** Retrieve all pages again and compare the selected posts' IDs, titles, URLs, descriptions and dates with the approved inventory. Report created, updated, skipped and failed counts; retain failures for safe retry.

### Read-only request example

After confirming the origin and setting `STARS_TOKEN` locally:

```bash
curl --fail-with-body --silent --show-error \
  --header "Authorization: Bearer ${STARS_TOKEN}" \
  --header "Accept: application/json" \
  'https://stars.github.com/api/contributions?page=1'
```

Do not run with `set -x` or `curl --verbose`. The example intentionally does not print or save the token.

### Idempotent writes

```http
PUT /api/contributions/thomasthornton-cloud:post:11559
Authorization: Bearer <token>
Content-Type: application/json

<JSON matching the confirmed official contribution schema>
```

This is a route illustration, not an executable payload. Client IDs must be 1-255 characters containing only letters, numbers, periods, underscores, hyphens or colons. The proposed IDs meet those constraints.

Successful PUT responses contain the contribution in `data`, including both the server-generated `id` and the client-provided `externalId`.

### Batch creation

`POST /api/contributions` creates up to 100 contributions per batch and returns `201 Created`, with records inside `data`.

Prefer PUT for this workflow because stable client IDs make reruns safe. Do not assume POST is idempotent or retry an ambiguous POST automatically; check the resulting inventory first. Confirm the batch request schema before using it, and do not assume a batch is atomic or has a documented partial-failure format.

## Responses and failure handling

| Status | Meaning and action |
|---|---|
| 200 | Existing contribution updated by PUT; validate the returned record. |
| 201 | Contribution created by PUT, or batch created by POST; validate `data`. |
| 400 | Invalid request. Inspect the returned `message`, correct the payload and retry only after correction. |
| 401 | Missing or invalid bearer token, or authentication failed. Stop and fix authentication. |
| 403 | Authentication succeeded but contribution access is not allowed. Stop and resolve account permissions. |
| 500 | Server failure. Retry PUT with the same client ID using bounded exponential backoff; verify state after an ambiguous response. |

GET also returns `pagination` with `page`, `limit`, `total` and `totalPages`. Failed requests include a `message`.

For network timeouts, use bounded retries with the same PUT client ID. If throttling occurs, respect any `Retry-After` header and the official rate-limit policy; the supplied documentation does not define a throttling status or quota. Never retry authentication errors indefinitely.

Available contribution types: `SPEAKING`, `BLOGPOST`, `ARTICLE_PUBLICATION`, `EVENT_ORGANIZATION`, `HACKATHON`, `OPEN_SOURCE_PROJECT`, `VIDEO_PODCAST`, `FORUM`, `OTHER`.

## Sources

- Contribution API documentation supplied in this conversation.
- Public profile: https://stars.github.com/profiles/thomast1906
- Blog inventory: https://thomasthornton.cloud/wp-json/wp/v2/posts

No separate official Stars request-body documentation was located through the documentation lookup. GitHub's general REST API documentation is not a substitute for this Stars-specific API.
