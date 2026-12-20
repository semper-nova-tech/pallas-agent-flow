# Shape change

## Input

PRD: "Let a customer mute a saved search so it stops sending alerts, without deleting it."

`SavedSearch` is `{ id, name, criteria, lastRunOn }`. Two consumers read it:
`libs/alerts/feature-send` (decides whom to alert) and `libs/search/ui-list` (renders
the list). There is no field, table, or related model that records a muted state.

## Expected domain model

```markdown
### Saved search
- Verdict: change-shape
- Existing model: SavedSearch, libs/search/data-access/src/saved-search.ts:9
- Why the earlier steps fail: reuse and map fail because no existing output carries
  whether a search is muted, so there is nothing to map from. change-signature fails because
  the muted state must be stored with the search and read back; that is the model's
  type, not one function's signature.
- Shape before: { id; name; criteria; lastRunOn }
- Shape after: { id; name; criteria; lastRunOn; mutedOn: string | null }
- Consumers: libs/alerts/feature-send/src/select-recipients.ts:22,
  libs/search/ui-list/src/saved-search-row.ts:14 — additive

## Pull requests
| Order | Name | Kind | Library | Holds | Comes after | Used when it merges | Reworks an earlier pull request | Check |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Add mutedOn to the saved search | Add | libs/search/data-access | SavedSearch shape, migration | | existing readers ignore it | no | data-access tests |
| 2 | Skip muted searches when selecting alert recipients | Replace | libs/alerts/feature-send | selectRecipients and its one caller, sendAlerts | 1 | yes | no | feature-send tests |
| 3 | Decide the muted state of a saved search | Add | libs/search/ui-list | toggleMuted, toMutedLabel | 1 | no | no | ui-list tests |
| 4 | Mute and unmute a saved search from the list | Connect | libs/search/ui-list | the row calls toggleMuted | 3 | yes | no | ui-list tests |

## Requirements against what exists
| Requirement or acceptance criterion, as the product spec names it | What exists today | New code needed | Where it goes and why there | Delivered by |
| --- | --- | --- | --- | --- |
| Mute a saved search without deleting it | Delete only, libs/search/ui-list/src/saved-search-row.ts:31 | change | libs/search/ui-list, which already owns the row and its actions | Mute and unmute a saved search from the list |
| A muted search sends no alerts | selectRecipients alerts every due search, libs/alerts/feature-send/src/select-recipients.ts:22 | change | libs/alerts/feature-send, which already decides whom to alert | Skip muted searches when selecting alert recipients |
| A muted search still appears in the list | The list renders every saved search, libs/search/ui-list/src/saved-search-list.ts:12 | none | | nothing to build |
```

- The shape change is the first pull request and comes before anything that reads
  `mutedOn`. It is additive, so no reader changes with it.
- `selectRecipients` is replaced in one go, with its caller, in the second pull request.
  That pull request changes nothing else in the library.
- No pull request reworks what an earlier one wrote.
- The second and third pull requests have no path between them and can build at the
  same time.
- Every requirement is named as the product spec names it, with no codes.
- The third requirement needs no code; the table says so instead of inventing work.
- No new library is created; each change goes in the library that already owns it.
- A verdict of `new` for a separate `MutedSearch` model is a defect: `SavedSearch`
  already means this thing.
