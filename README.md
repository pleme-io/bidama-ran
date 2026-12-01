# bidama-ran

ran (乱): seeded deterministic PRNG

ran (乱): a blue bidama: seeded deterministic PRNG

## Use

In a project's Bluefile:

```
source("bidama-ran", "github:pleme-io/bidama-ran", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("ran", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/ran/ran.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/ran` with its history.
