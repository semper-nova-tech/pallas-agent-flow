# Pull Request Kinds

Every pull request is exactly one kind. The kinds exist to prevent rework: each pull
request does one thing, does nothing extra around it, and is written in its final form
so no later pull request has to come back and change it.

A pull request does not have to deliver a working piece of the feature. Pure code that
nothing calls yet, or an endpoint nobody uses yet, is a good pull request. A complete
slice that a later pull request has to reopen is a bad one.

## The matrix

| Kind | It holds | It never holds | Used by anything when it merges? | Why nothing comes back to change it |
| --- | --- | --- | --- | --- |
| **Add** | New pure code for one seam (models, mappers, pure functions) with tests of inputs against outputs, or a field or type added to an existing model with its migration. | Any side effect. Any call from existing code into the new code. A removed or renamed field. | No. Only its own tests use it; existing readers ignore an added field. | Its signatures and types are the ones in the approved model, and it depends on nothing that can act. |
| **Add an entry point nobody calls** | The feature's entry point, endpoint, handler, or job, wired to the pure code, with every side effect commented. | A caller, a route in a menu, a schedule, or anything else that makes it run for a user. | No. It is reachable only from its own tests. | It is the complete edge. Turning it on is a separate, smaller pull request. |
| **Replace** | One existing function, field, or path deleted and its replacement put in its place, in one go, with every caller and reader updated to match. | Anything the swap does not require: a tidy-up of the callers, a rename nearby, a second replacement, new behavior beyond what the model gives the replacement. | Yes. The callers use the replacement as soon as it merges. | The replacement is the modeled one, and every caller already uses it. |
| **Connect** | The one change that makes new code live: the screen calling the endpoint, the route registered, the job scheduled, the entry point calling the new pure function. | New logic. A change to the code it connects. | Yes. This is often the first moment a user can notice. | It only adds a call. Reverting it turns the feature off and leaves everything else in place. |

## Rules that hold for every kind

- **Nothing extra.** A pull request holds what its kind holds and what the model gives
  it, and nothing in the middle or around that. No refactor on the way past, no
  formatting, no opportunistic fix. This is the rule that matters most.
- **Write once.** A pull request does not rework what an earlier pull request in the same
  run wrote. Connect may add a call to it. If the order needs a later pull request to
  reopen an earlier one, the order is wrong or the model is: merge the two, or fix the
  model.
- **Leave it working.** After each pull request merges, every check passes. Behavior
  changes only in Replace and Connect, and only as the model says.
- **One library.** A pull request stays inside one library, except a Replace, which
  carries its callers and readers wherever they live.
- **One kind.** A pull request that needs two kinds is two pull requests.

## Order

A pull request comes after every pull request that produces a type or function it uses.
In practice that is Add first, then the entry point nobody calls, then Replace and
Connect. Pull requests with nothing between them can be built at the same time.

Not every feature needs every kind. A change met by a mapper alone is one Add and one
Connect. A change to how one existing function behaves may be a single Replace.

## A visible slice first

Only when the human asks to see something working early: cut the thinnest path from one
input to one visible output, and order the pull requests of that path first. Each of
them still has one kind and still follows the rules above.
