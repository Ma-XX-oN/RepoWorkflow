# GitHub tracker adapter: limits and batching

Status: implementation notes for the GitHub implementation of
`.rwf/repo/tracker`. The measurements behind these rules, with the scripts and
their output, are in
[Workflow in a Nutshell - preliminary feature testing](Workflow_in_a_Nutshell_-_preliminary_feature_testing.md#github-tracker-api-batching-and-limits).
GitHub can change its limits without notice, so the adapter must still handle
rejections at runtime.

## Use GraphQL and batch requests

Use GitHub's GraphQL API rather than one REST call per ticket. One GraphQL
request can carry many operations, each under its own alias, so a batch costs
one connection and one round trip instead of one per ticket. Reading 20
tickets this way took 0.64 s, against 8.92 s one at a time (see the
[measurements](Workflow_in_a_Nutshell_-_preliminary_feature_testing.md#reading-20-ticket-descriptions)).

Writes are batched the same way, for example several aliased `createIssue`,
`addBlockedBy` or `addComment` mutations in one request:

```graphql
mutation {
  a: createIssue(input: {repositoryId: "...", title: "...", body: "..."}) { issue { number } }
  b: createIssue(input: {repositoryId: "...", title: "...", body: "..."}) { issue { number } }
}
```

The response maps each alias to its result. For ticket creation this gives the
placeholder-to-ticket-ID mapping directly. `repositoryId` is GitHub's internal
repository ID, not `owner/name`; look it up once and cache it.

GitHub processes the mutations in a request one after another, at roughly
0.2–0.3 s each, so batching writes saves connection overhead but not GitHub's
own processing time.

## Limits

| Limit | Value | Evidence |
| --- | --- | --- |
| Per-request time | About 10 s; GitHub stops the request after that | [Creating 90 tickets in one request](Workflow_in_a_Nutshell_-_preliminary_feature_testing.md#creating-90-tickets-in-one-request) |
| Created content per minute | 80 items, counted per item, not per request. Only created content counts (tickets, comments); edits, dependency links and closing or reopening don't | [Three back-to-back batches of 30 comments](Workflow_in_a_Nutshell_-_preliminary_feature_testing.md#three-back-to-back-batches-of-30-comments), [What counts toward the 80 a minute](Workflow_in_a_Nutshell_-_preliminary_feature_testing.md#what-counts-toward-the-80-a-minute) |
| Created content per hour | 500, assumed to be counted per item like the per-minute limit | GitHub's documentation; not measured |
| Hourly points | 5,000 per hour for a personal login; each request cost 1 point, however many mutations it held | The `X-Ratelimit-Used` headers in the same tests |
| Write time | Creating takes about 0.2–0.3 s per item, editing about 0.5 s, closing or reopening about 0.68 s | [What counts toward the 80 a minute](Workflow_in_a_Nutshell_-_preliminary_feature_testing.md#what-counts-toward-the-80-a-minute) |

GitHub's documented limits also apply: at most 100 items per page of a list,
at most 500,000 nodes per request, at most 100 concurrent requests, and at most
2,000 points per minute (a read request costs 1, a request containing
mutations costs 5).

## Adapter rules

- Send at most about 20 creating writes (tickets, comments) per request, and at
  most about 10 edits, closes or reopens, to stay well clear of the per-request
  time limit. A timed-out request loses its response although its changes may
  have been made, so check the tickets' state before retrying it; it also costs
  extra points for the next hour.
- Create at most about 70 items per rolling minute and about 450 per rolling
  hour across all requests (tickets, comments and any other created content),
  below the limits of 80 and 500. Edits, dependency links and state changes
  don't count toward either.
- When a limit is reached, stop cleanly, report what was done, and leave the
  rest for a later run: ticket creation resumes from the breakdown file's
  "creation attempted" marks, and comment posting skips comments already on
  the ticket.
- Wait at least 1 second between write requests, as GitHub recommends for bulk
  writes.
- Read up to 100 tickets per request. Reads need no pacing.
- Read every alias's result. Partial success and rate-limit rejections are
  returned as per-item errors inside an HTTP 200 response, not as 403/429
  status codes, and `gh` may exit non-zero while still returning the items
  that succeeded.
- Treat a "was submitted too quickly" item as not yet done, not as a failure:
  record what succeeded, wait until the minute has passed, then resubmit only
  the rejected items.

## Who is charged

Limits are charged to the credential making the request:

| Credential | Charged to | Hourly points |
| --- | --- | --- |
| Personal login or token | That user account, across all repositories | 5,000 |
| GitHub App installation | That installation | 5,000, up to 12,500 for larger organizations |
| Actions `GITHUB_TOKEN` (CI) | The repository | 1,000 documented; 5,000 reported by a run on `Disposable-001`. Assume 1,000 |

The created-content limit also counts actions the same user takes in the
GitHub web interface, across all their repositories. A large local sync can
therefore block the user's own GitHub activity for up to an hour.

In CI, content is posted as `github-actions[bot]`, which has its own 80 a
minute, separate from the user's: 50 comments from each, posted at the same
moment, were all accepted. Running large syncs in CI (`--remote`) therefore
leaves the user's own allowance alone. Because CI's comments carry no person's
name, RWF states the full claimant in the comment text (see the
[Contact Adapter](Workflow_in_a_Nutshell.md#contact-adapter)). The evidence is
in [Content Limits for Changes and for CI](Workflow_in_a_Nutshell_-_preliminary_feature_testing.md#github-content-limits-for-changes-and-for-ci).

## Not yet measured

- Whether the 500-an-hour limit counts per item or per request.
- Whether the bot's content allowance is per repository or shared across
  repositories.
- Why a CI run reported 5,000 points an hour where the documentation gives
  1,000.

## Sources

- [Rate limits and query limits for the GraphQL API](https://docs.github.com/en/graphql/overview/rate-limits-and-query-limits-for-the-graphql-api)
- [Best practices for using the REST API](https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api)
- [Issues mutations](https://docs.github.com/en/graphql/reference/issues)
