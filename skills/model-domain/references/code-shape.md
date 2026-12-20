# Code Shape

The default shape of every library, folder, and function the flow models, builds, or
reviews. `model-domain` classifies code against it, `build-pr` writes to it, and
`ponytail` rejects a diff that breaks it. A target repository's own written standard
wins where it is stricter; a human decision recorded in the domain model wins anywhere.

## Two kinds of code

Every library or folder the feature touches is exactly one kind.

| Kind | What it is | Side effects |
| --- | --- | --- |
| `feature` | Adds net-new functionality, or makes a meaningful change across systems. Usually a feature-level library. | Allowed in one place only: its entry point. |
| `shared` | Everything else: models, mappers, helpers, utils, formatters, validators. | None. Not one. |

A side effect is anything other than computing a return value from arguments: network
and database calls, file and environment reads and writes, clocks, random numbers,
logging, metrics, queues, mutation of an argument or of module state, and throwing for
control flow across a library boundary.

## Feature code: one edge

A `feature` library has one entry point at its top level. It receives all of the control
flow, and it is the only place in the library that performs side effects.

- The entry point reads like a list of steps: gather inputs (effect), call pure
  functions, emit outputs (effect).
- Every side effect in it carries a comment that says what it touches and why it has to
  happen here. This is the one place comments are required.
- Everything below the entry point is pure: mappers, helpers, and utils that take data
  and return data. If a function below the entry point needs a value that only a side
  effect can produce, the entry point produces it and passes the value down.
- A second place that performs side effects is a second feature. Split the library or
  move the effect up.

```ts
// Entry point: the only file in this library that performs side effects.
export async function sendWelcomeRecommendations(userId: UserId): Promise<SentSummary> {
  // Effect: read the profile. The pure steps below need it and cannot fetch it.
  const profile = await accountApi.getProfile(userId);
  // Effect: read saved searches. Same reason.
  const searches = await savedSearchApi.listForUser(userId);

  const recommendations = rankRecommendations(toRankingInput(profile, searches));

  // Effect: write the analytics event. It is the feature's only output besides the return.
  await analytics.track(toShownEvent(userId, recommendations));
  return toSentSummary(recommendations);
}
```

## Shared code: no effects

A `shared` function is a pure function of its arguments. It imports types and other
pure functions and nothing else that can act.

## Style

- Pure, functional, declarative. Data in, data out. Prefer expressions, `map`, `filter`,
  and small named functions over loops that mutate and flags that steer.
- Inputs and outputs are plain data with named types from the domain model.
- A change in behavior is a different function or a different argument value. It is
  never a different hidden collaborator.

## Dependencies

- Use the dependency injection the framework in question already uses, exactly as the
  repository already uses it, and nothing more. An Angular service, a Nest provider, a
  .NET constructor parameter are fine where the code beside it does the same.
- Invent no dependency inversion. No new interface whose only purpose is to swap an
  implementation, no ports and adapters, no service locator, no registry.
- In the entry point, import the client and call it.

## Not acceptable

Each of these is a blocking finding in review and a `violates` verdict in the model:

- a util or helper that takes a config object, options bag, or callback that changes
  what it does or what it reaches
- a factory function that returns functions closed over clients, config, or state
- a "pure" function handed a client, logger, clock, or fetcher as an argument so that it
  can call it
- a module-level singleton, cache, or mutable variable that a function reads or writes
- a side effect anywhere in `shared` code, or anywhere in `feature` code below the
  entry point
- a second entry point that performs side effects in one feature library
- an uncommented side effect in an entry point

A callback is fine when it is pure and is the data of the operation, as in `map`,
`filter`, `sort`, and `reduce`.

## Existing code that breaks the shape

Record it in the domain model as `violates`, with the file and symbol. Do not refactor it
unless the model's verdict for that code is `change-shape`, or the human asks. New code
conforms even when its neighbors do not, and it does not copy the violation to match.
