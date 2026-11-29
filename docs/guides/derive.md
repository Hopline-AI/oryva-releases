# A spec from an existing SDK

If a generator wrote your SDK, the SDK still holds most of your API's spec: every endpoint, its
parameters, the models, auth and pagination. `oryva derive` reads it back out as OpenAPI 3.1, so
you can generate from a spec even when the one the SDK came from is lost or out of date:

```sh
oryva derive ../pantry-python --out pantry --check
```

```text
Read ../pantry-python as a Stainless Python SDK: 8 methods in 4 resources, 9 models, 1 auth scheme, 2 environments.
Wrote pantry/openapi.yaml and pantry/oryva.yml.

Not recovered (each is an x-oryva-derived note in the spec):
- API: the SDK doesn't name its security schemes; each is named after the client argument it reads
- API: `recipes.cook` makes no request of its own (a helper written by hand), so it is left out
- POST /assistant/answers: also streams `AnswerChunk` as server-sent events when `stream` is true; the spec keeps the JSON response
- API: the API's title and version aren't in the SDK; the version is the SDK's own, 0.3.0
- API: parameter and field defaults, error responses and examples aren't in the SDK
- API: a response field the SDK types `Optional[X] = None` is written as optional; whether the API also sends null there isn't in the SDK

Checking the SDK oryva generates from the spec against the original:

# API changes

## Breaking (1)

- recipes.cook: method removed

## Minor (20)

- recipes.photo_to_file: method added
...

Methods unchanged: 8 of 9
```

It reads Python and TypeScript SDKs that Stainless generated, and needs an oryva key. It runs none
of the SDK's code: it parses the Python with `ast` and the TypeScript with the TypeScript compiler
(fetched by `npx` the first time), so `python3` or `npx` must be on `PATH`.

## What it writes

Two files in `--out` (default: here). It refuses to overwrite either.

- `openapi.yaml`, an OpenAPI 3.1 spec that `oryva generate` reads. It names resources and methods
  as the SDK does, nested ones too (`x-oryva-resource: recipes.reviews`), so the SDKs oryva
  generates keep the old calls.
- `oryva.yml`, with the SDK's package, client class and, for Python, distribution name. Add the
  other targets you want, then run `oryva generate`.

From the SDK's source it recovers:

- the client's environments, its credentials, the header or query parameter each one is sent in,
  and the variable it is read from;
- every method's verb and path, its path, query and header parameters, and its body, JSON or
  multipart;
- what each field is called on the wire (`prepMinutes`, not `prep_minutes`), its type, whether it
  is required, whether it can be null, and its enum values;
- the models, unions, and in Python the field that tells a union's variants apart;
- cursor, offset and page pagination, binary downloads and streamed responses;
- descriptions from the docstrings.

What the SDK doesn't say, derive doesn't guess. It writes an `x-oryva-derived` note on the
operation, model or field concerned, or on `info` for the whole API, and prints the same list. The
SDK never holds the API's title or version, defaults, examples or error responses. A method the
SDK's authors wrote by hand, such as a `poll` helper, makes no request of its own, so it has no
endpoint to recover. Python models can't say whether an optional field may also be null.
TypeScript has one number type and no dates. When two methods call the same endpoint, the spec
keeps one operation and notes the other.

## The check

`--check` generates an SDK in the same language from the derived spec, compares it with the
original the way [`oryva compat`](stainless.md#compare-with-the-old-sdk) does, and prints how many
of the original's methods callers can keep calling unchanged. It exits with 1 when something
breaks. In the example, the one break is `recipes.cook`, the helper written by hand.

## On real SDKs

Each public Stainless SDK below was derived and checked without its spec or its Stainless config.
The OpenAI SDKs, with 274 methods and about 1,100 models, each take under 3 seconds and under
300 MB.

| SDK | Methods unchanged | Breaks |
|---|---|---|
| Browserbase 1.0, Python | 18/18 | 0 |
| Browserbase 2.0, TypeScript | 18/18 | 8 |
| Cerebras, Python | 4/4 | 2 |
| Cerebras, TypeScript | 4/4 | 11 |
| OpenAI, Python | 243/320 | 81 |
| OpenAI, TypeScript | 239/306 | 91 |

Measured against each API's published spec, the derived specs have every operation in the SDK at
the right verb and path, and nothing else. [Stainless compatibility
results](../reference/stainless-compat.md#specs-derived-from-the-sdks) has the field-by-field
numbers and what each break is.
