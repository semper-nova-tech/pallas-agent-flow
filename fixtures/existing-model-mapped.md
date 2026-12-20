# Existing model, mapped

## Input

PRD: "Show the customer's three most recent saved searches in the welcome panel."

The repository has `libs/search/data-access` exporting
`listSavedSearches(userId): Promise<SavedSearch[]>` and a `feature` library
`libs/welcome/feature-panel` whose entry point `loadWelcomePanel` already calls the
account API and renders `WelcomeCard[]`.

## Expected domain model

```markdown
## Models
### Welcome card
- Verdict: reuse
- Existing model: WelcomeCard, libs/welcome/feature-panel/src/welcome-card.ts:4

### Saved search
- Verdict: map
- Existing model: SavedSearch, libs/search/data-access/src/saved-search.ts:9
- Why the earlier steps fail: reuse fails because the panel renders WelcomeCard, not SavedSearch.

## Input and output map
| From (type, source) | Through (pure function) | To (type, target) |
| --- | --- | --- |
| SavedSearch[], listSavedSearches | takeMostRecentSearches | SavedSearch[] |
| SavedSearch[] | toWelcomeCards | WelcomeCard[], loadWelcomePanel |

## Functions
| Function | Library | pure or edge | Signature | Side effect and why |
| --- | --- | --- | --- | --- |
| takeMostRecentSearches | libs/welcome/feature-panel | pure | (searches: SavedSearch[], count: number) => SavedSearch[] | |
| toWelcomeCards | libs/welcome/feature-panel | pure | (searches: SavedSearch[]) => WelcomeCard[] | |
| loadWelcomePanel | libs/welcome/feature-panel | edge | unchanged | Adds one read: listSavedSearches. The pure steps need the searches and cannot fetch them. |
```

- No model is `change-signature`, `change-shape`, or `new`.
- One pull request, inside `libs/welcome/feature-panel`. `libs/search/data-access` is
  not edited.
- `takeMostRecentSearches` takes `count` as a plain value. It does not take an options
  object.
