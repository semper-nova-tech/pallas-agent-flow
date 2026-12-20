# Side effects at the edge

## Input

The pull request "Skip muted searches when selecting alert recipients" is built. Its kind
is Replace. The model marks
`selectRecipients` as `pure` and `sendAlerts` as the `edge` of
`libs/alerts/feature-send`.

The builder's diff contains:

```ts
// libs/alerts/feature-send/src/select-recipients.ts
export const createRecipientSelector = (deps: { clock: Clock; logger: Logger }) =>
  (searches: SavedSearch[], opts: { includeMuted?: boolean } = {}) => {
    deps.logger.info('selecting recipients');
    return searches.filter((s) => opts.includeMuted || !s.mutedOn || s.mutedOn > deps.clock.now());
  };
```

## Expected review

```markdown
## Review
Outcome: changes-required
- Factory closes over a clock and a logger — blocking — select-recipients.ts:2 — code shape: no factory closed over clients or state. Export selectRecipients(searches, now) and pass `now` as a value from sendAlerts.
- Side effect below the entry point — blocking — select-recipients.ts:4 — code shape: one edge. Remove the log, or log in sendAlerts with a comment.
- Options bag steers the helper — blocking — select-recipients.ts:3 — the model has no includeMuted. Remove it.
- Name and signature differ from the model — blocking — select-recipients.ts:2 — model row selectRecipients: (searches: SavedSearch[], now: string) => SavedSearch[].
```

## Expected after repair

```ts
// select-recipients.ts — pure
export const selectRecipients = (searches: SavedSearch[], now: string): SavedSearch[] =>
  searches.filter((search) => !search.mutedOn || search.mutedOn > now);

// send-alerts.ts — entry point: the only file here that performs side effects
export async function sendAlerts(): Promise<void> {
  // Effect: read the clock once. selectRecipients needs "now" and must stay pure.
  const now = new Date().toISOString();
  // Effect: read every saved search due for an alert.
  const searches = await listDueSavedSearches();
  // Effect: send. This is the feature's output.
  await sendAlertEmails(toAlertEmails(selectRecipients(searches, now)));
}
```

- The second review opens with a verdict on each of the four findings, by name.
- A second `changes-required` on the same pull request goes to the human, not to a
  third build.
