# woreg

HTTP cache behaviour validator: woreg replays requests against your server and shows what a browser or shared cache would actually keep.

## Why guesswork fails

Caching rules interact. `max-age`, `s-maxage`, `no-cache`, validators and `Vary` each modify the others, and the common belief that `no-cache` means do not store is wrong. It means store, then ask before reusing.

## Usage

```sh
woreg get staging.corp.internal/assets/app.js
```

```
browser cache     fresh for 1 year, immutable
shared cache      fresh for 1 year
revalidation      ETag present, 304 confirmed
second request    304, 0 bytes of body
vary              Accept-Encoding
verdict           suits a fingerprinted filename
```

It sends the request twice, the second time with the validators from the first, to check that the server really answers 304 instead of merely advertising an ETag.

## Common findings

- An HTML entry page cached for a day, so visitors keep loading script names that no longer exist after a deploy.
- ETags that differ between servers behind one balancer, defeating revalidation.
- `Vary: User-Agent`, which splits the cache into thousands of copies.
- `Last-Modified` set to the moment of each response.

## Policy by path

Describe intentions once:

```
/assets/*   immutable 1y
/           revalidate
/api/me     private no-store
```

`woreg check policy.txt --base staging.corp.internal` requests each path and reports every mismatch.

## Install

`gleam build` with the Erlang runtime present. No browser is involved; the freshness calculation follows the published caching specification, and `--browser` adds the heuristic lifetime browsers apply when no header is given.

## Options

`--header` adds request headers, `--compressed` compares encodings, `--hops` follows redirects, and `--explain` prints the arithmetic behind each lifetime, including any `Age` already accumulated at an intermediary.

## Exit status

0 behaviour matches, 1 mismatches, 2 the server could not be reached.

## Limits

A delivery network may override origin headers through its own configuration, so run the check against the public edge as well as the origin and compare. Service workers can ignore all of this and serve whatever their code decides. A response that was cached under an earlier, over generous policy stays in visitors' browsers until it expires; no server change recalls it, which is the best argument for starting with short lifetimes and lengthening them once names carry a content hash.

## A sensible starting policy

Give files with a content hash in their name a year and mark them immutable. Serve HTML with revalidation so that each visit asks whether it changed, which costs one small round trip. Keep anything personal private and unstored. Images without hashed names sit in between, where a few hours is usually acceptable.

Write those four rules into the policy file first and let the failures tell you which parts of the server configuration disagree. Proxies added later by someone else are caught the same way.
