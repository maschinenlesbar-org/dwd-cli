# Developing & integrating

This document covers `dwd-cli` as a **TypeScript library**, plus its
architecture, testing and release setup. If you just want to use the
command-line tool, start with the **[README](README.md)** and
**[Usage.md](Usage.md)** instead.

The package ships both a CLI (`dwd`) and a typed API client (`DwdClient`) for the
[DWD Warnwetter app API](https://dwd.api.bund.dev/) (`app-prod-ws.warnwetter.de`
and the static S3 bucket).

**Design goals**

- **Zero runtime HTTP dependencies** — built on Node's built-in `http`/`https` (no axios, no fetch polyfill).
- **One small dependency** for the CLI: [`commander`](https://github.com/tj/commander.js).
- **Strongly typed** — typed client surface and feed envelopes.
- **Transparent gzip** — the warning feeds are served gzip-encoded; the transport decompresses them automatically (gzip/deflate/brotli).
- **Well tested** — unit tests on Node's built-in test runner (`node --test`), every HTTP response mocked.

## Build from source

```bash
npm install
npm run build        # compiles every workspace (tsc -b) to its dist/
```

Run the locally built CLI without a global install:

```bash
node apps/cli/dist/src/cli/index.js --help    # or: npm start -- --help
# or, after `npm link --workspace apps/cli`:
dwd --help
```

## Library usage

```ts
import { DwdClient, DwdApiError, decodeStationOverview, missingStationIds } from "@maschinenlesbar.org/dwd-cli";

const client = new DwdClient(); // live + static defaults; no auth required

const overview = await client.weather.stationOverview(["10865"]);
// Tenths of a unit as delivered (temperature 97); decoded: 9.7 (°C). Once, never twice.
const real = decodeStationOverview(overview);
const nowcast = await client.warnings.nowcast("de");
const gemeinde = await client.warnings.gemeinde("en");
const crowd = await client.crowd();

// An unknown station id is not an error: the API answers {} (and drops unknown
// ids from a multi-id request). missingStationIds names them (the CLI prints a
// stderr note from it).
const unknown = await client.weather.stationOverview(["nope"]); // {}
for (const id of missingStationIds(["nope"], unknown)) console.error(`no such station: ${id}`);

// A non-2xx status (the service down, a feed missing) throws DwdApiError.
try {
  await client.crowd();
} catch (err) {
  if (err instanceof DwdApiError) console.error(err.status, err.detail);
}
```

### Client options

```ts
new DwdClient({
  baseUrl: "https://app-prod-ws.warnwetter.de",          // live web service
  staticBaseUrl: "https://s3.eu-central-1.amazonaws.com/app-prod-static.warnwetter.de",
  timeoutMs: 15_000,
  maxRetries: 3,              // 429 / 503 are retried (Retry-After, else linear backoff)
  maxResponseBytes: 50 << 20, // abort responses larger than 50 MiB (0 = unlimited)
  userAgent: "my-app/1.0",
  transport: customTransport, // inject your own HTTP transport
  bigIntegerKeys: new Set(["_version_"]), // members whose numbers may pass 2^53: delivered as strings
  onWarning: (message) => console.warn(message), // text in an answer replaced with U+FFFD
});
```

**Exact answers.** A number a double can't carry exactly is a `DwdParseError`, never a changed
value (see "Decoding" below). A member named in `bigIntegerKeys` (a set or list of non-empty
member names, copied; default none, and the DWD API needs none: its numbers are scaled integers
and epoch-ms times far below 2^53) is the one exception: its number value is delivered as its
exact literal, as written, as a JSON string (`"1858054135406919680"`, `"5"`), whatever its size,
so its type is stable. The engine does both in one linear scan of the text before `JSON.parse`
(`scanNumbers`, which quotes the declared values in place; no reviver).

Every option is optional and typed `?: T | undefined`: an option given as `undefined`
means its default, as an omitted one does, so `{ baseUrl: process.env.DWD_BASE_URL }`
compiles under `exactOptionalPropertyTypes` too.

### Resource groups

`client.weather.stationOverview(ids)`, `client.warnings` (`.nowcast(lang)` / `.gemeinde(lang)` / `.coast(lang)`),
and `client.crowd()`. The arguments are checked before any request, as the CLI
does: `lang` must be `"de"` or `"en"` exactly (`langProblem`; else a `DwdValidationError`,
which the CLI's `--lang` parser turns into a usage error). `ids` are trimmed and in NFC
(`normalizeStationIds`, with `normalizeToken`, so `" 10865 "` is sent as `10865`) and must then be a
non-empty list (`listProblem`, which names the item: `item 2 of 3: …`) of non-blank ids without
commas, whitespace, `;`, control or invisible characters (`stationIdProblem`, which runs
`tokenProblem`: no Cc, no Cf such as a zero-width space, a word joiner, a soft hyphen or a
bidi mark, no lone surrogate; a value of only such characters is blank); anything else rejects
with a `DwdValidationError` (an empty slot in `stationIds`, `10865 10147` sent as one id, or
`10865` with a zero-width space copied along from a web page, would come back as `{}`, like an
unknown station). A refused value is quoted visibly (`quoteValue`: `"10865\u200b"`). The CLI
only splits an `--id` value on commas (`splitList`) and whitespace; commander's own echo of a
rejected value is escaped the same way (`escapeCommanderError` in `run.ts`).

The warning feeds come back as DWD published them. `staleFeedProblem(time, now?, maxAgeMs?)`
says whether one is stale — its `time` more than `STALE_FEED_MS` (60 minutes) old — as a
sentence, or `undefined` (also for a `time` that is no time: not finite, or beyond the
±8.64e15 ms a Date can hold; it never throws). The CLI's `warnings` commands print the feed with a `staleFeed`
boolean added after DWD's keys and, for a stale one, a note on stderr (an `INFO`
record of `dwd.api`, `<feed> warnings: <sentence>`); the library adds no field.

The station data is copied, never changed in place: `stationOverview()` turns the
missing-value marker into `null` (`replaceMissingValues`) and `decodeStationOverview` divides the
scaled fields. Both walk the data with a work list, not recursion (`copyTree` in `client.ts`), so
an answer nested thousands deep (only a broken or hostile mirror sends one) can't overflow the
stack: the library returns it, and the CLI prints it with `--compact` or refuses it with an
`ERROR` record of `dwd.output`. A member named `__proto__` stays an ordinary member of the copy.

## Authentication internals

These endpoints require **no API key** — they are open, read-only, and
unauthenticated. `DwdClient` sends no credential headers. The CLI has no `--api-key`
option.

The one credential the client can send is the userinfo of a base URL you set
(`https://user:pw@mirror/`, for a proxy or mirror behind a login). The engine never
puts it into the URL a transport sees: it sends it as an `Authorization: Basic` header
per hop. A redirect to the same origin (scheme, host and port), with a relative or an
absolute `Location`, keeps it; one that crosses an origin boundary has the sensitive
headers (`Authorization`/`X-API-Key`/`Cookie`) stripped before following, and a
`401`/`403` from the target then says so ("the server redirected http→https, which
dropped the base URL's credentials; use an https base URL"). Userinfo in a `Location`
is never used. Transports are told `redirect: "manual"` (`HttpRequest.redirect`): the
engine follows redirects itself, and a response whose `HttpResponse.url` lies on
another origin (a fetch transport that followed one) is rejected as a
`DwdNetworkError`. A server can echo the credential in a `Location` (in its path or query,
raw or percent-encoded): every message about the request after a redirect (too many
redirects, an error answer, a reset, the size cap, `onRetry`'s `url`) and the target of a 3xx
not followed name the URL as shown, the `Location` scrubbed as sent before it is resolved
(`redirectTarget`; resolving first would write `'` as `%27`, a spelling no scrub matches),
userinfo redacted. The request itself goes to the `Location` as sent.

## Architecture

The repository is an **npm workspace** with two folders: `apps/` holds the programs it
publishes, `packages/` the libraries they are built from.

```
package.json         # private workspace manifest: no version, never packed
apps/cli/            # @maschinenlesbar.org/dwd-cli — the published package
  package.json       # its version, bin, files (no workspace package in dependencies)
  src/index.ts       # library entry: re-exports @maschinenlesbar.org/dwd-client
  src/cli/           # the CLI (below)
  test/              # CLI tests and every conformance-*.test.ts
packages/client/     # @maschinenlesbar.org/dwd-client — private, shipped inside the CLI's tarball
  src/               # the API client (below)
  test/              # tests that only touch the client, + the transport helpers
tools/pack/          # prepack/postpack: ship the client (dist/node_modules) and commander in the tarball
tools/bump.mjs       # version bump + commit + tag (npm run bump)
tsconfig.docs.json   # TypeDoc only: the package entry, with the client read from its sources
```

- **The client is its own package** so a later MCP app can share it with the CLI. It is
  never published on its own: `apps/cli`'s `prepack` copies it into
  `apps/cli/dist/node_modules/`, where the CLI's imports find it, and the tarball ships it
  as plain files — so npm lists only commander (bundled) as a dependency, never the
  private client. `apps/cli/package.json` therefore doesn't name the client; prepack finds
  it through `apps/cli/tsconfig.json`'s project references. The library
  entry re-exports the client's `"."`, so `import { DwdClient } from
  "@maschinenlesbar.org/dwd-cli"` is unchanged.
- **The client's exports:** `"."` is the public library surface (`src/index.ts`);
  `"./internal/*"` maps to any module (`…/dwd-client/internal/engine`) for what the
  CLI needs beyond that; `"./test/*"` reaches the client's test helpers from the CLI's
  tests (not bundled). Only `"."` is part of the library.
- **Dependencies point one way:** the app depends on the client, the client on nothing
  in the workspace.
- **The version lives in `apps/cli/package.json`.** The root has none; a plain
  `npm version` at the root is refused. Release with `npm run bump -- <patch|minor|major>`,
  which bumps the app, commits (the bare version as the message) and tags `vX.Y.Z`.
- **TypeScript:** `tsconfig.base.json` holds the compiler options; every workspace has a
  `tsconfig.json` (`src/`) and a `tsconfig.test.json` (`test/`), and the root
  `tsconfig.json`/`tsconfig.test.json` reference them, built with `tsc -b`.

The client (`packages/client/src/`) and the CLI (`apps/cli/src/`):

```
packages/client/src/
    enums.ts     # Lang (de|en) value set (runtime + type)
    types.ts     # feed envelopes (station overview / warnings exposed as JsonObject)
    query.ts     # dependency-free query-string builder
    http.ts      # the Transport interface + node:http/https transport with gzip/deflate/br decoding
    engine.ts    # URL building, retry/backoff, redirects, JSON decoding, error mapping
    errors.ts    # DwdError / DwdApiError / DwdNetworkError / DwdParseError / DwdValidationError
    validate.ts  # input rules (Problem functions) + assertValid, shared with the CLI
    client.ts    # DwdClient — two engines (live ws + static bucket) over one transport
    index.ts     # the client's public surface (the library entry re-exports it)
apps/cli/src/cli/
    io.ts        # injectable I/O seam (stdout/stderr/file), the logger and the clock
    log.ts       # the stderr log: records with ts, level, topic; --log-format text|jsonl
    shared.ts    # option parsers, global-option resolver, JSON renderer
    commands/    # station-overview / warnings / crowd
    program.ts   # assembles the commander program from injectable deps
    run.ts       # parses argv -> exit code (no process.exit; testable)
    index.ts     # #! bin shim
```

**Design notes**

- The HTTP layer is a single `Transport` function (`(req) => Promise<HttpResponse>`). The default
  uses `node:http`/`node:https` and transparently decompresses gzip, deflate (both zlib-wrapped and raw
  DEFLATE) and brotli bodies; decoding runs asynchronously (off the event loop) and the decompressed
  output is bounded by `maxResponseBytes` so a small compressed body cannot expand into an
  out-of-memory "decompression bomb". It joins the body's chunks as they arrive (at most 1024 or
  64 KiB wait unjoined), so its memory follows the bytes received, not the number of chunks a
  server sends (a Buffer per one-byte chunk held ~210 bytes of heap each). Tests inject a mock.
- The client runs two `RequestEngine` instances (live + static host) sharing the same options/transport,
  so the two-host topology is invisible to callers. Redirects are followed up to `maxRedirects`; the
  base URL's credentials go along to the same origin only: if a redirect crosses to a different
  origin, sensitive headers (`Authorization`/`X-API-Key`/`Cookie`) are stripped so credentials issued
  for one host are never forwarded to another.
- The CLI is built around injectable `CliDeps` (client factory + I/O), so the whole program can be
  driven in-process by tests with a mocked client and captured output — no subprocesses.

### Library / technical terms

**API client.** [`DwdClient`](packages/client/src/client.ts) — the typed, resource-grouped
wrapper over the API. Usable as a library independently of the CLI. Runs two
`RequestEngine` instances (live web service + static bucket) over a single
transport, so the two-host topology is invisible to callers.

**Resource group.** A cohesive set of client methods for one part of the API
(`client.weather`, `client.warnings`) plus the standalone `client.crowd()`, and
the matching top-level CLI commands.

**Transport.** A single function `(HttpRequest) => Promise<HttpResponse>`
([`http.ts`](packages/client/src/http.ts)). The default uses Node's built-in
`http`/`https` and transparently decompresses gzip/deflate/brotli; tests inject a
mock. This is the only HTTP seam.

**Request engine.** [`RequestEngine`](packages/client/src/engine.ts) — builds URLs,
serialises queries, applies retry/backoff, follows redirects, decodes JSON and
maps errors. Sits between the client's resource methods and the transport.
`DEFAULT_BASE_URL` is `https://app-prod-ws.warnwetter.de`.

**Query-string builder.** [`buildQueryString`](packages/client/src/query.ts) — a
dependency-free serialiser: `undefined`/`null` omitted, arrays become repeated
keys, booleans become `"true"`/`"false"`, `Date`s become ISO-8601, spaces encoded
as `%20`.

**CliDeps / CliIO.** The dependency-injection seam for the CLI
([`io.ts`](apps/cli/src/cli/io.ts)): a client factory plus an I/O object. Lets the whole
CLI run in tests with a mocked client and captured output — no subprocess.

**Error types.** [`errors.ts`](packages/client/src/errors.ts): `DwdApiError` (non-2xx,
carries `status`/`detail`/`isRetryable`), `DwdNetworkError` (transport
failure/timeout), `DwdParseError` (bad/non-JSON body), `DwdValidationError` (an
input the library rejects before any request), all extending `DwdError`.
Whatever an injected transport throws becomes a `DwdNetworkError`
(`GET <url> failed: <reason>`, the original as `cause`). No error and no client shows
the base URL's password: the engine keeps the base URL in a real `#private` field
(so `console.log(client)`, `util.inspect` and `JSON.stringify` don't reveal it), every
URL in a message goes through `redactUrl`, and the base URL's userinfo (raw and
percent-decoded), and the forms a server echoes it back in (the `Basic` value, the decoded
`user:password`, the password alone from 4 characters: `echoedCredentialForms`; a userinfo
without a password, `https://TOKEN@mirror/`, is a token: its Basic value of `TOKEN:`, `TOKEN:` and
the token itself), are
scrubbed from error bodies and details, transport error text and the `cause` chain. Server
text is scrubbed decoded too: an error `detail` after `JSON.parse` and a parse error's reason
(V8 quotes a short body), since a JSON escape (`\u002B`, `\/`, `\u0064`) hides a credential
from the scrub of the body as sent; and `err.body`, which stays the body as sent unless a
credential hides behind an escape in it: then it is the decoded JSON written again
(`JSON.stringify`) and scrubbed. So `err.message`, `err.detail`, `err.body` and `err.cause`
are clean for library callers too. The
CLI replaces the same forms: the `Basic` value and the pair on stdout and stderr, the
password alone on stderr only, since it may well occur in the data.
The CLI maps a `DwdValidationError` to the usage exit code `2` (an ERROR record of `dwd.cli`
and the INFO record pointing at the command's help, as for commander's own usage errors), `404` to exit
code `4`, other API statuses to `5`, network failures to `6`, parse failures to
`7`, and any other error to `1`.

**Input validation.** Every rule about what a request may contain lives in the
library, in [`validate.ts`](packages/client/src/validate.ts) or next to the option it
guards, as an exported `…Problem(value)` function that returns the reason a value
is invalid (or `undefined`). The library enforces it with `assertValid(name,
value, problem)`, which throws `DwdValidationError` with the message
`Invalid <name>: <reason>` before any request (methods that return a promise
reject; constructors throw). The CLI's option parsers call the same functions and
turn the reason into a usage error, so the CLI keeps no rules of its own. Tests
check this with the `parity()` helper in `apps/cli/test/helpers.ts`, which sends one input
through `run()` and through the library on one recording mock transport.

**Engine options.** The numeric options (`timeoutMs`, `maxRetries`,
`retryDelayMs`, `maxRedirects`, `maxResponseBytes`) must be integers within their
documented range (`0` = off for the timeout and the size cap); anything else — a
negative, fractional, `NaN`, oversized or non-number value — makes the constructor
throw a `DwdValidationError` naming the option; so does a `transport` or `sleep` that
isn't a function. Server text in a message (an error `detail`, a redirect target, an
echoed Content-Type or charset, a transport's reason) goes through `sanitizeServerText`
(engine): it reads at most the first 16 384 characters, drops whole terminal escape sequences
(CSI, OSC and the other control strings, not just their control bytes), then the remaining C0
and C1 controls, DEL and every Unicode format character (bidi controls, zero-width characters,
the soft hyphen), and folds every run of whitespace, line breaks included, into one space, each
step one linear regex replace (a hostile 16 MB detail costs neither seconds nor the heap). The
message keeps 500 characters of the result (`MAX_SERVER_TEXT_LENGTH`), never cut inside a
surrogate pair (`cutText`), so it stays well-formed; `DwdApiError.body` keeps all of it. The
engine's own rewrites of an answer (the lone-surrogate repair, the quoting of declared big
integers) collect their pieces in a `TextBuilder` (`errors.ts`), joined in batches, so millions
of repairs stay within a small heap. A value an own message quotes from the
user's input is cut too: a rejected `lang` or station id (quoted visibly by `quoteValue`), a
base URL's scheme and the base URL the `/v30`/`/v16` hint suggests at `MAX_QUOTED_LENGTH` (200,
`cutForMessage`, in `errors.ts`), so `err.message` stays bounded for a library caller.

`userAgent` is checked there too, with the same rule as the CLI's `--user-agent`
(`headerValueProblem`, also exported as `assertHeaderValue(name, value)`): a blank
value, a control character other than tab (CR/LF would inject a header), DEL or a
character above U+00FF throws a `DwdValidationError` before any request, whatever
the transport. Only an omitted `userAgent` selects the default `dwd-cli`.

`baseUrl` and `staticBaseUrl` are checked in the constructor as well, with the same
rule as the CLI's `--base-url` / `--static-base-url` (`baseUrlProblem`, also exported
as `validateBaseUrl(raw, name)`): a blank value, surrounding or inner whitespace or
control characters, an unparseable URL, a scheme other than `http:`/`https:`, a
query or fragment, a backslash (WHATWG reads it as `/` and ends the host there, so
`https://u:pw@a.example\@b.example` sent the login to a.example while a reader of the text saw
b.example), a scheme not followed by exactly `//` and the host (`http:host`, `http:/host`,
`http:///host`, which WHATWG repairs silently into another reading), or a `%` in the user name
or password that doesn't start an escape (write a literal `%` as `%25`) throws a
`DwdValidationError` ("Invalid baseUrl: …" /
"Invalid staticBaseUrl: …") before any request. It is a configuration error, not a
`DwdNetworkError`. Userinfo (`https://user:pw@proxy/`) is allowed and sent as Basic
auth. The engine keeps the base URL as WHATWG parses it (`new URL(…).href`: host lower-cased, a
default port dropped), the reading every check makes, and scrubs its userinfo in both spellings,
as typed and as the parser percent-encodes it. `credentialsIn` reads a userinfo as WHATWG does:
after the slashes and backslashes a special scheme skips (`http:///u:pw@h`, `https:\\u:pw@h`),
up to a backslash too. The reasons never repeat the value, nor a part of it: a scheme is
named (`Unsupported scheme "ftp:"`) only when the value spells `<scheme>://`, since a scheme-less
`user:password@host` parses with the user name, lower-cased, as its scheme. The CLI also redacts on output: `run.ts`
(`redactionFor`, `withRedactedOutput`) takes the exact userinfo of every URL argument
(`credentialsIn`, exported; a base URL is read as a URL however its scheme is typed,
`typedUrlCredentials`: missing, `alice:pw@host`, or mistyped, `http//alice:pw@host` with the
colon left out, whose userinfo is everything between the first slashes and the last `@`) and replaces it with `***` in everything it prints —
commander's usage errors, which echo rejected values, and its own messages (unknown
command) — so a password with spaces, quotes, `#`, `?` or `/` is caught as well as an
ordinary one. Behind the exact strings, the userinfo of every URL in what it prints is replaced
by `***` too (`redactUrlUserinfo`, client, `errors.ts`), in one linear pass: a URL glued onto the
one before it (`https://host://u:p@h`) included, and an answer of `a.a.a.…`, on which the scheme
regex it replaces took seconds, costs milliseconds. Only a URL with a scheme counts (a bare `a:b@c` is a station
id, a User-Agent or a typed value as often as a credential), except as the `--base-url`
or `--static-base-url` value, where a `user:password@host` typed without its scheme is
still a credential. A URL is found wherever it starts inside an argument (`urlsWithin`):
padded, after a dash, after a comma in an `--id` list or inside a phrase; each `://` is found
with `indexOf` and its scheme by walking back, so the search stays linear in a long argument,
and at most 64 URLs are read from one argument. Its percent-encoded form with the `@`
(`bob%3Apw%40`), as the request URL of an error record carries it, is replaced too. The log replaces it in each record's *message*, before the record is
cut and escaped, and writes to the raw stderr: the frame (time, level, topic) is never
touched, and a password with DEL, C1 or bidi characters is matched in its raw form. `redactUrl` falls
back to the same text-based cut (`redactCredentials`, exported) for a value that doesn't
parse as a URL. Only an omitted value selects the default host. The client adds the version
segment itself (`WS_VERSION` `/v30`, `STATIC_VERSION` `/v16`), so a value whose path
ends in it throws a `DwdValidationError` with a hint (`serviceBaseUrlProblem`):
`Invalid baseUrl: Leave out /v30: the client adds /v30 itself (try https://app-prod-ws.warnwetter.de).`
A URL with a login keeps it in the suggestion, shown the way every message shows it
(`redactUrl`): `https://alice:pw@proxy/api/v30` gets `(try https://***@proxy/api)`.

**Plain `http:`.** `cleartextProblem(baseUrl, secrets = [])` (engine, exported) says whether
requests to a base URL travel unencrypted: `undefined` for `https:`, an unparseable URL and a
loopback host (`localhost`, `127.0.0.0/8`, `::1`), otherwise one sentence naming `url.host` and,
when the URL carries userinfo, "the base URL's credentials" (never the password). The DWD API
takes no key, so the CLI passes no `secrets`. The CLI's `action()` wrapper (`shared.ts`) checks
the base URL of the host the command talks to (`--base-url` for `station-overview`,
`--static-base-url` for the feeds) and logs the sentence as a `WARN` record of `dwd.http` on stderr once, before the
client is built; help, version and usage errors never reach it.

**Retry / backoff.** Transient `429` (rate limit) and `503` responses are
retried automatically, up to `--max-retries` (`0`–`10` in the CLI). Each retry waits
`retryDelayMs * attempt` (200 ms, 400 ms, …), or longer if the response's `Retry-After`
— delay-seconds or an IMF-fixdate HTTP-date, parsed by `parseRetryAfter` — asks for it,
never shorter: `Retry-After: 0` or a date in the past still waits the backoff, so
retries never burst. A `Retry-After` longer than `MAX_RETRY_AFTER_MS` (30 s) is not
retried: the `DwdApiError` surfaces at once, and its message names the requested wait
("the server asked to wait 120 s (Retry-After), longer than the 30 s the client waits;
retrying sooner won't help"). `DwdApiError` exposes `isRetryable` (true for
`429`/`503`). A reset connection (`ECONNRESET`/`EPIPE`/`ECONNABORTED`, or undici's
`UND_ERR_SOCKET`, anywhere in the error's `cause` chain — `isTransientNetworkError`)
is retried with the linear backoff too, whichever transport reported it. Only `GET`
and `HEAD` are retried; a timeout is not.
Each retry is announced: the engine option `onRetry(event: RetryEvent)` (exported type:
`{ retry` (1-based), `maxRetries`, `delayMs`, `status?` (absent for a reset), `url` (userinfo
redacted) `}`) is called once per retry right before the sleep, never when there is none, and
a throw in it is swallowed (both engines of `DwdClient` get it). The CLI's `action()` sets it
to log one `WARN` record of `dwd.http`, `HTTP 503 from <host>: retry 1 of 3 in 2 s`
(`retryMessage`; host only, whole seconds, ms under 1 s). Tests: `packages/client/test/engine.test.ts`,
`apps/cli/test/retry-log.test.ts`.

**Transport contract.** The engine enforces its limits for every transport, not only
the built-in one: each call runs under the `timeoutMs` deadline (the request carries
an `AbortSignal` in `HttpRequest.signal`, aborted with the timeout error as its reason,
which the built-in transport honours, and the engine rejects at the deadline whether the
transport stops or not; the built-in transport stops with the signal's reason, and for a
signal some other caller aborted (the MCP server's tool call: its deadline, a cancellation)
it says "Request aborted by its caller before it finished", never a timeout it didn't have),
and the body it
gets back is checked against `maxResponseBytes`. It accepts any `ArrayBuffer` view
(`Buffer`, a fetch `Uint8Array`, a `DataView`) or `ArrayBuffer` as the body, from any
realm, and reads headers from a plain object in any case, a `Headers` object or a
`Map`. A malformed response (no status, no headers, a string body) and anything a
transport throws become a `DwdNetworkError`.

**maxResponseBytes.** A cap on the response body size in bytes — applied to both
the wire bytes and the *decompressed* output by the built-in transport, and to the
body any transport returns by the engine (`0` = unlimited; default 100 MiB), guarding
against decompression bombs and unbounded responses. The message names the option and
the CLI flag: `Response exceeded the size limit of <n> bytes (maxResponseBytes;
--max-response-bytes on the CLI)`.

**Feed envelopes (typed response shapes).**

- **`StationOverview`.** `{ [stationId: string]: JsonObject }` — the station-overview response keyed by station id.
- **`WarningsFeed`.** The common envelope of the nowcast and gemeinde feeds: `{ time: number; warnings: JsonObject[]; binnenSee?: JsonValue }`.
- **`CoastWarningsFeed`.** The coast feed envelope: `{ time: number; warnings: JsonObject; vorabInformation?: JsonObject }` — `warnings` (and `vorabInformation`) keyed by coastal zone.
- **`CrowdOverview`.** The crowd feed envelope: `{ start?, end?, windowsSizeHours?, highestSeverities?, meldungen: JsonObject[] }`.
- **`JsonObject` / `JsonValue`.** General JSON value types used where a payload is large and DWD-specific enough that a hand-written interface would be a guess.

**Shape check.** The client (`getChecked` in `client.ts`) checks only the top
level the types promise — a JSON object for the station overview, a `warnings`
array (nowcast/gemeinde), a `warnings` object (coast), a `meldungen` array (crowd),
a numeric `time` on the three warning feeds and, when present, a numeric `start`/`end`
on the crowd feed, each epoch milliseconds a Date can hold (within ±8.64e15) — never the
records inside. Anything else throws `DwdParseError` with the text
`GET <url>: unexpected response shape: expected <what>.`, naming the request (`describeUrl`:
the full URL, without userinfo, cut at 200 characters), so a message says which of the two
hosts sent the bad answer.

**Decoding.** A JSON body is decoded by the Content-Type's `charset` (UTF-8 when
none is given; a leading byte-order mark is dropped); an unknown charset is a
`DwdParseError` (`GET <url>: unsupported response charset "…".`). Text is never changed
silently: bytes that are not valid in the charset, and lone surrogates written as JSON escapes
(`\ud800`, which `jq` refuses), are replaced with U+FFFD, so the result is well-formed, and the
engine option `onWarning` is told once per answer, naming the request: `GET <url>: 2 characters
of the answer were not valid text (invalid bytes or a lone surrogate) and replaced with
U+FFFD.` The CLI logs it as a `WARN` record of `dwd.api`. One bad character never sinks a
whole answer. A body too large to become one string (512 MB and more, possible only with
`maxResponseBytes: 0` or `--max-response-bytes 0`) is a `DwdParseError`, `GET <url>: the answer
is too large to read as text (N bytes; the longest string is 536870888 characters).`, not a
plain `Error` ("Unexpected error" in the CLI); an error status with such a body keeps its
`DwdApiError`, without the body. An empty body (or one of
whitespace only) is `GET <url>: empty response body.`, never "nothing found". A body that does
not parse raises `DwdParseError` `GET <url>: the answer is not valid JSON: <the parser's
reason>`. A body that parses
but holds a number `JSON.parse` cannot carry exactly — past 2^53 one that prints as a
different number, in any written form (`12345678901234567890`, which prints as
`12345678901234567000`, `…890.0`, `9007199254740993e0`, `9007199254740992.5`), out of a
double's range (`1e400`), non-zero and too small (`1e-400`, which becomes 0), or a subnormal
(below 2.2250738585072014e-308) that does not print as written (`3e-324`, which becomes
`5e-324`) — raises
`DwdParseError` `GET <url>: the number <N> cannot be represented
exactly.` rather than returning a changed value (`scanNumbers`, a linear scan of the
text before `JSON.parse` that skips strings). Below 2^53 and above the subnormal range a
decimal fraction keeps a double's precision, as JSON means it. Past 2^53 and below the normal
range the check compares the number as written with the number as printed (`String(value)`), not with the double's exact binary value: a double a
server printed in its shortest form (`1E23`, `1.7976931348623157E308`) reads back as the same
double, prints as the same number and passes. The station data's missing-value marker `32767` and the
epoch-ms times are far below 2^53: the marker handling after the parse is unchanged.

**Content-Type guard.** A `200` response whose `Content-Type` is clearly not JSON
(e.g. a captive-portal HTML page) is reported as a `DwdParseError` naming the
actual type (`GET <url>: expected a JSON answer, got Content-Type "text/html".`), rather than
being fed to `JSON.parse`.

**JSON rendering.** The CLI prints the answer pretty (two spaces) or with `--compact` on one
line (`renderJson` in `shared.ts`). An answer that can't be printed is an `OutputError`, an
ERROR record of `dwd.output` (exit 1) that names the cause, never a stack trace: "nested too
deeply" (the stack overflowed) or "too large (more than 536870888 characters of JSON)" (V8's
longest string, `Invalid string length`). "; try --compact" is added only when the compact form
of that very answer prints (`compactPrints`, probed, not assumed from the Node version). `--compact` takes
V8's fast path (`JSON.stringify(value)`), the only one that prints very deep nesting on Node 26,
unless the answer holds a string or key of 64 Mi characters or more (`holdsHugeString`, an
iterative walk without an allocation per value): the
fast path aborts the process on Node 26 on a ~250 MB string from `JSON.parse`, so such an
answer goes through the gap path with an empty gap, which prints the same text. The printed
JSON is terminal-safe: `escapeControlChars` writes what `JSON.stringify` leaves raw although a
terminal acts on it — DEL, the C1 range U+0080–U+009F and the bidi controls (`isBidiControl`,
exported by the library: U+061C, U+200E, U+200F, U+202A–U+202E, U+2066–U+2069) — as `\uXXXX`
escapes, so a right-to-left override in a warning text prints as `\u202e` and can't reorder
the line on screen. The result parses to the same value. It measures the escaped length first (past V8's longest
string the answer is "too large to print (N characters once its control characters are
escaped)", an `OutputError`) and builds the text in 64 Ki chunks, so an answer full of DEL
characters prints within memory.

## Testing

```bash
npm test          # builds, then runs `node --test` over each workspace's dist/test
npm run coverage  # the same tests in one run, with a coverage report
node --test apps/cli/dist/test/cli.test.js   # one file, after a build
```

The client's tests are in `packages/client/test/` (`query`, `http`, `engine`, `client`, `types`),
everything that drives the CLI is in `apps/cli/test/`.

- **`query.test.ts`** — query-string serialisation.
- **`types.test.ts`** — a consumer compiled by `tsc` with `exactOptionalPropertyTypes` (it
  starts a process, so it has 30 s), and every option given as `undefined` meaning its default.
- **`http.test.ts`** — the default transport against a real loopback `http.createServer`: gzip/deflate
  (zlib + raw)/brotli decoding, malformed-body handling, the decompressed-size cap, and the timeout path.
- **`engine.test.ts`** — URL building, JSON decoding, error mapping, 429/503 retry, redirect following,
  `maxRedirects` exhaustion, and cross-origin credential stripping — mocked transport.
- **`client.test.ts`** — host routing (live vs static), URL/query mapping, language suffixes — mocked transport.
- **`cli.test.ts`** — end-to-end command parsing, validation and exit codes — mocked client.
- **`log.test.ts`** — the record helpers of `apps/cli/src/cli/log.ts` on their own (`escapeForRecord`,
  `formatLogRecord`); the CLI-level checks are P23's.
- **`conformance-p*.test.ts`** — the checks shared across the `*-cli` repos (fix plan
  `.reviews/2026-10-05-exploratory/fix-plan.md` in the workspace), one file per pattern, the same
  code in every repo apart from an adapter block at the top: P1 credential redaction in CLI output,
  P2 in library objects and errors, P3 credentials across redirects, P4/P19 base-URL validation,
  P5 the transport contract (timeout, size cap, body types, header shapes, resets), P6 the retry
  floor, P7 pipes and exit codes (spawns the built bin), P8/P9/P13 charset, 2xx body shapes and
  error classes, and from the follow-up round (`.reviews/2026-10-06-followup/round.md`) P20 the
  stderr warning for a plain-`http:` base URL and P21 README links: README.md ships in the npm
  tarball and shows on npmjs.com, so a relative link in it may only point to a file the
  `files` allowlist ships; other documents are linked by their GitHub URL
  (`https://github.com/maschinenlesbar-org/dwd-cli/blob/main/<path>`), P23 the log format, and
  from the kit rollout (`.reviews/2026-10-21-kit-rollout/plan.md`) P24 the input corpus (every
  text filter, token and list canonicalised or refused, CLI and library alike, a refusal showing
  an invisible character escaped; dwd has no text filter, its token is `--lang` and its list
  the station ids, `--id`) and P25 the response corpus (a
  number the answer can't carry exactly, and an empty answer, are a parse error, never a changed
  value, and every answer error names the request; its adapter sets dwd's parse exit `7`), and
  from the fix round `.reviews/2026-10-21-exploratory/fix-plan.md` P27 big and odd answers (a
  large flat answer, one full of DEL characters and one in two million one-byte chunks print
  within a small heap, or past V8's
  longest string are one ERROR record of `dwd.output`; a lone surrogate or invalid bytes are
  replaced with U+FFFD and reported in a WARN of `dwd.api`; it starts the built bin, so 30 s),
  and P26 output integrity: dwd has no `-o`, so its adapter sets `HAS_OUTPUT_OPTION = false` and
  only the stdout case runs (stdout redirected to a file and cut short under `ulimit -f` exits 1
  with an ERROR record of `dwd.output`, never 0; `stdoutWriter` in `io.ts` writes every byte to a
  regular file or reports the failure).
  Their adapters use `kitParity`, `parity` with the library's error named by its class.
  From the security audit `.reviews/2026-10-27-security-audit/`: P28 hostile error answers (a
  number with a long run of zeros and server text bound for a message are handled in linear time
  and within memory; the base URL's credentials are scrubbed from decoded error text and from a
  redirect's `Location`; dwd quotes no value of a 2xx answer, so that case is skipped, and a 302
  answered forever ends at the redirect limit, `Too many redirects`), P29 base-URL credentials (a
  token userinfo scrubbed, a backslash or a repaired scheme refused, requests to the parsed host,
  the stdout redaction linear), P30 output links (dwd has no `-o`: `HAS_OUTPUT_OPTION = false`,
  every case skipped) and P31 the release pipeline (release.yml's three jobs, the SBOM tool locked
  in `tools/sbom/`). P28's bin runs start a process (30 s).

## Continuous integration

GitHub Actions workflows under `.github/workflows/`:

- **ci.yml** — type-check, build and test on Node 22/24/26 for every push and PR; then pack each
  published app (the CLI and the MCP server), check the pack left nothing behind, install it
  globally with the registry out of reach and run its bins; `interop` runs the MCP server against
  the official client. **images.yml** builds, smoke-tests and scans both container images on every
  push and weekly (see [Container image](#container-image)).
- **release.yml** — on a `v*` tag (made by `npm run bump`), three jobs: `pack` (read-only token:
  verify the tag matches `apps/cli/package.json`, the changelog, test, `npm pack --workspace
  apps/cli`; the tarball's and the notes' sha256 become job outputs), `sbom` (read-only token: the
  two CycloneDX SBOMs, scoped to the `apps/cli` workspace, made by the tool locked in
  `tools/sbom/` and installed with `npm ci --ignore-scripts --prefix tools/sbom`) and `release`
  (the only `contents: write` job: no checkout, no npm; it checks the downloaded tarball and notes
  against the pack job's digests, then runs only `gh` to create the GitHub Release with the
  tarball, both SBOMs and the notes). To update the SBOM tool, change its version in
  `tools/sbom/package.json` and run `npm install --package-lock-only --ignore-scripts` there;
  don't chain its install into an npm script (the `tools/docs/` rule).
- **publish.yml** — manual dispatch from the release tag (`gh workflow run publish.yml --ref vX.Y.Z`; the version is the tag's): both release tarballs to npm via OIDC **Trusted Publishing** (no stored `NPM_TOKEN`) with provenance, and both image archives to ghcr.io (see [Container image](#container-image)).
- **docs.yml** — build the project website (`site/`, English and German) with the TypeDoc API docs
  under `/api/`, and deploy both to GitHub Pages on each `v*` tag.
  TypeDoc runs from the isolated, lockfile-pinned `tools/docs/` toolchain because it
  needs the TypeScript 6 compiler API, which TypeScript 7 no longer ships; locally,
  run `npm ci --prefix tools/docs` once before `npm run docs`.

## MCP server (apps/mcp)

`apps/mcp` is the second published app, `@maschinenlesbar.org/dwd-mcp` (bin
`dwd-mcp`), released in lockstep with the CLI: `npm run bump` bumps every
published app under `apps/` together, one version, one tag. Its npm README is the root
`MCP.md` (prepack packs `<APP>.md` for an app that has one).

| Module | Role |
|---|---|
| `packages/client/src/operations.ts` | The skills' use cases as library functions (getWarningBriefing, getWarningAreas, getStationForecast, checkCrowdReports), with their traps built in: DWD's level is the feeds' level minus 1, the short forecast series are end-aligned, a day's sunshine is summed from the series, crowd reports keep no exact position, time or photo link. Public API of both packages. |
| `packages/log` | The log records (text/jsonl), shared by both apps; `createLogger({ program })`. |
| `src/mcp/tools.ts` | This repo's: the six tools (flat input schemas with limits, no root combinators; one object output schema each; descriptions under 2000 characters), the instructions, the licence, the hints the server's messages give. |
| `src/mcp/api.ts` | This repo's: how the kit reaches the client (`DwdError` as `ClientError`, …, `apiBase`). Its `Client` is a `DwdClient` whose `baseUrl` serves the static bucket too: the server's one `--base-url` names a mirror of both hosts (the web service's `/v30` and the bucket's `/v16` under one base); without it, or with the default service in another spelling (`https://APP-PROD-WS.warnwetter.de:443`, compared as WHATWG parses it), each host is its default. The static tools' `source` is the bucket's URL (`staticSource`): a tool's source may be an absolute URL. This client is built without credentials, so it exports no `CHECK_CLIENT_OPTIONS`: `config.ts` builds one at start to check `--base-url` and `--user-agent`, so a value the client's constructor refuses (a base that already ends in the version path, `/v30` or `/v16`) is a usage error (exit 2), never a crash. |
| `src/mcp/server.ts` | The McpServer factory, the tool types, `callTool`: deadline (`--call-timeout`, after which a tool has a moment to answer with the part it has read) plus the client's cancellation, cleaned (a text over 2000 characters cut with a mark and `truncated`; a tool that passes long text on purpose allows more with `maxFieldLength`) and fitted answers, `source` naming another origin a redirect fetched the answer from (the limiter notes each hop of this client, which follows redirects), failures as `isError` results (an upstream answer over the 16 MiB read limit says that narrower options don't help, not the result cap's `SIZE_HINT`). |
| `src/mcp/result.ts` | `cleanStrings` (control, bidi, zero-width, tag and other invisible characters dropped in values and keys, an emoji's joiners kept), `fitResult` (answers fitted under `--max-result-chars`: the page's entries dropped first, then long texts cut further, then other lists' entries, which `reason` names; `nextOffset` only for a page that lost entries; a list keeps its first entry, `notes` stay whole, and so do the lists or objects a tool names in `keepWhole` (a snapshot or a dictionary, of which a part would be wrong data; not the page); a tool error when that is not enough, naming the kept ones). |
| `src/mcp/limiter.ts` | One per process around the upstream transport: 2 in flight, 120 a minute, a pause of at most 30 s on 429 for the origin that sent it, a bounded queue; a request they would hold past its deadline refused at once. |
| `src/mcp/http.ts` | node:http adapter for the SDK's `createMcpHandler`: POST /mcp, /healthz, Host and Origin checks (the SDK does neither) and CORS for an allowed origin, 1 MiB body, 8 requests at once, timeouts. |
| `src/mcp/stdio.ts` | stdio that answers the requests it has read when stdin ends, and a line that isn't JSON-RPC with an error (-32700, -32600) and a WARN record. |
| `src/mcp/config.ts`, `run.ts`, `index.ts` | Options (`node:util` parseArgs), argv -> exit code, the bin (console into log records, SIGINT/SIGTERM, stdin's end). |
| `src/mcp/credentials.ts`, `auth.ts` | The credentials hook (api.ts's `findCredentials`; this API needs none) and the secrets redacted from results and records (`Secrets`: a value under 16 characters only as a whole occurrence, not inside a run of letters and digits of any script; a longer one, a token, wherever it stands); the HTTP bearer token of `--auth-token-file` (read once at start: no link, owned by the server's user, mode 600, one token of at least 32 characters, a regular file opened non-blocking, so a FIFO is refused at once instead of blocking the start). |

The protocol is the SDK's: `@modelcontextprotocol/server` 2.5.0, bundled with its core, zod and `@opentelemetry/api` (telemetry stays off)
(prepack). It serves the 2026-07-28 revision and the 2025 handshake (2025-11-25, 2025-06-18)
statelessly, on stdio (`serveStdio`) and HTTP. The SDK bundles AJV 8.18 into its own code to
validate tool arguments against the input schemas; an SBOM doesn't list that copy.

Accepted SDK behaviour on stdio: a client that sends `notifications/initialized` and a request
before the answer to its `initialize` (the MCP lifecycle says it must wait) gets its answers
late, at the next event on the connection, because `serveStdio` decides the protocol era from
the opening exchange. Real clients wait (the official one: three concurrent calls in ~10 ms), so
nothing is worked around here.

**The kit.** Everything in `apps/mcp` but `tools.ts`, `api.ts`, `test/helpers.ts`,
`test/tools.test.ts` and the conformance tests' adapter blocks, plus `packages/log`,
`apps/cli/src/cli/limits.ts`, `tools/image/` (but `smoke.json`), `tools/interop/` (but
`interop.json`), `tools/bump.mjs`, `tools/pack/` and the workflows `ci.yml`, `images.yml`,
`release.yml` and `publish.yml`, is the kit of `create-cli-template` (in the api-cli workspace),
the same in every repository with an MCP server: a fix lands there first and comes here with
`npm run sync-kit -- ../dwd-cli` (run in create-cli-template; `--check` lists the
drift).

Tests (`apps/mcp/test`) run in-process over the SDK's InMemoryTransport with raw JSON-RPC (the kit's
`harness.ts`). The rules every server follows are the shared conformance tests `conformance-m1-…` to
`conformance-m12-…` (protocol and tool rules, HTTP, Host and Origin, stdio with the built bin,
config, limiter, result shaping, drain, call errors, MCP.md, credentials, the HTTP bearer token of
`--auth-token-file`: `auth.ts`, required where `api.ts` exports `HTTP_NEEDS_AUTH_TOKEN = true`, for
an API called with a personal account), each with an adapter block naming this repo's calls and mock
answers (this API needs no credentials, so the credentials tests are skipped); `tools.test.ts` holds
this server's own (the six tools, the traps; the mock API and the recorded answers are the client's
`test/fixtures.ts`). The stdio tests start the built bin (30 s each). `tools/interop/` checks the
built server against the official client 2.5.0 (stdio and HTTP; legacy, auto and pinned 2026-07-28)
in ci.yml's `interop` job; it has its own lockfile and is never installed by the workspace, release
or publish runs; the calls it makes and the mock's answers are in `tools/interop/interop.json`.

## Container image

`tools/image/` builds both apps' images (Dockerfile targets `cli` and `mcp`) from their release
tarballs (`npm pack` output), never from source: `ADD` unpacks it onto distroless Node 24 (Debian 13, `nonroot`, uid 65532), so the image
holds exactly the files npm users get. The base, BuildKit, the test registry, skopeo (local runs
only), syft and grype are pinned in `pins.json`; bump them in the deps round. A Node or Debian
security fix reaches the image only through a new base digest, so it means a patch release.

| Script | What it does |
|---|---|
| `build.mjs` | Multi-arch OCI archive (amd64, arm64), reproducible: no provenance or SBOM attestation, timestamps from `SOURCE_DATE_EPOCH` (default: the HEAD commit's time). Two builds give the same index digest; compare index digests, not files. |
| `push.mjs` | Copies the archive to a registry with skopeo (`--all --preserve-digests`) and checks the digest the registry serves. Used for the local test registry and for ghcr.io. |
| `smoke.mjs` | First checks the image as it ships: its configured user, and the process's uid and gid without `--user`, must be 65532 (the Dockerfile's own `USER 65532:65532`, which holds even on a base without that user). Then runs it read-only, without capabilities, as an arbitrary uid: `--version`, `--help`, a network error, one request to a mock upstream (`smoke.json`), and `docker stop`, which must end a waiting call with 143 in under 5 s. |
| `sbom.mjs` | One CycloneDX SBOM per platform with syft, and with `--gate true` grype over them: a fixable high or critical finding fails. Accepted findings go into `.grype.yaml` with a reason. CI only. |

Locally (colima; the scripts never read your docker config, so no credential helper is asked):

```bash
export DOCKER_HOST=unix://$HOME/.colima/default/docker.sock
npm pack --workspace apps/cli --pack-destination dist-artifacts
node tools/image/build.mjs --app cli --tarball dist-artifacts/<tarball>.tgz --out dist-artifacts/cli.oci.tar
docker run -d -p 127.0.0.1:5000:5000 <registry pin from pins.json>
node tools/image/push.mjs --archive dist-artifacts/cli.oci.tar --to 127.0.0.1:5000/dwd-cli:dev
node tools/image/smoke.mjs --app cli --image 127.0.0.1:5000/dwd-cli@<index digest>
```

In CI: `images.yml` does all of it on every push and weekly, with the arm64 image smoke-tested on
an arm64 runner and the vulnerability gate. In `release.yml` the job `image` builds from the
checked tarball and records the archive's digest, `image-sbom` makes the SBOMs (no gate: the
scanner's database changes daily), `attest` signs build provenance for the tarball, the archive
and the image index, and the release attaches the archive, the image SBOMs and `SHA256SUMS`.
`publish.yml` publishes the release's own files: both tarballs to npm and both archives to
`ghcr.io/maschinenlesbar-org/dwd-cli` and `…/dwd-mcp` (with the run's `GITHUB_TOKEN`), each checked
first against the immutable release (`gh release verify-asset`) and the provenance `release.yml`
signed for that tag (`gh attestation verify`).
`apps/cli/test/conformance-p32-image-pipeline.test.ts` (shared) pins these rules.

As PID 1 the bin shim listens for SIGINT, SIGTERM and SIGHUP (`exitOnSignalsAsPid1`): without
a listener the kernel drops them, and `docker stop` would wait 10 s and kill.

## Website

The project website — <https://maschinenlesbar.org/dwd-cli/> in English and
<https://maschinenlesbar.org/dwd-cli/de/> in German — is built from `site/` with
[Jekyll](https://jekyllrb.com/), [banira](https://sebs.github.io/banira/) web components and
[Fylgja](https://fylgja.dev/) CSS, and deployed by `docs.yml` together with the TypeDoc API
reference under `/api/`. Its content comes from this repository: the README intro and quick
start, the command tree of the built CLI (`site/scripts/cli-reference.mjs`), `Usage.md`,
`GLOSSARY.md` and its German version `GLOSSARY.de.md`, the skills, and the skill examples in
`EXAMPLE.md` and `EXAMPLE.de.md`. The only repo-specific files are `site/_config.yml` (which
also says where the published manifest and the built program are: `manifest:
apps/cli/package.json`, `program: apps/cli/dist/src/cli/program.js`) and
`site/_data/project.yml` (the German intro and the access requirements); the rest of `site/` is
identical in every maschinenlesbar.org CLI. Its originals are in `kit/` of the organisation
website's repository (`maschinenlesbar-org.github.io`): change them there and copy them into
every CLI with `node kit/sync.mjs`. `site/kit.json` holds the kit's version and the
checksums; the site build stops if a shared file was edited here. When the README intro
changes, update the German intro in `site/_data/project.yml`.

The build also writes `sitemap.xml`: every page in both languages, and `/api/`. Crawlers
find it through `robots.txt` at the root of maschinenlesbar.org, which only the
organisation website can serve; its `site/_data/sites.yml` lists every site's sitemap, so a
new CLI gets a line there.

Every page carries a description and Open Graph tags for link previews, and the home
pages schema.org JSON-LD (`SoftwareApplication`); the preview image and the icons are the
organisation website's. `site/404.html` is this site's not-found page, in both languages.

```bash
npm run build                        # the CLI, for the command reference
cd site && npm ci && bundle install  # once (Node >= 22.12, Ruby 3.4, Bundler)
npm run serve                        # http://127.0.0.1:4000/dwd-cli/
```

## License

Licensed under **[AGPL-3.0-or-later](LICENSE)** — see
**[LICENSING.md](LICENSING.md)**. This project does **not** accept external code
contributions; see **[CONTRIBUTING.md](CONTRIBUTING.md)**.

## The log on stderr

Every diagnostic line on stderr is a log record (`apps/cli/src/cli/log.ts`): a timestamp, a level
(`ERROR`, `WARN`, `INFO`) and a topic, `dwd.<area>`. `--log-format text` (the default)
writes it log4j style, `<ISO 8601 UTC> <LEVEL padded to 5> [<topic>] <message>`;
`--log-format jsonl` writes one JSON object per line with exactly `ts`, `level`, `topic`
and `msg`. A record is always one line: `formatLogRecord` runs `escapeForRecord` over
the message (text) or the whole JSON object (jsonl), which writes CR and LF as `\r`/`\n`,
every other C0 control but TAB, DEL and C1 as `\u00XX`, and U+2028, U+2029 and the bidi
controls as `\uXXXX`, so no text that reaches a record, by whatever path, can split it,
forge another one or steer the terminal. Before that a lone surrogate (half a character,
which jq rejects, stopping the whole stream) becomes U+FFFD (`toWellFormed`), and a message
longer than `MAX_RECORD_MESSAGE` (4000 characters, exported) is cut at a code point and ends
in `… (N more characters)` (a long id list in the unknown-station note, a request URL with
thousands of ids). The library's error messages hold a server's text on one line already
(`sanitizeServerText` folds its line breaks into spaces); the record escapes whatever else
reaches it. The
areas are `cli` (usage errors, commander's messages, unexpected errors), `api` (the
API's answers: HTTP errors, text replaced with U+FFFD (a WARN), the unknown-station note, the stale-feed note, and a malformed
answer, a `DwdParseError`: bad JSON, the wrong shape or content type, an unknown charset), `http` (the connection: network errors, the cleartext
warning) and `output` (a failed or cut-short write to stdout, an answer too deeply nested or too large to
print). Code logs through `logOf(deps)` and never writes diagnostics with `io.err`
directly. `run()` builds the logger from argv before commander parses it
(`logFormatFromArgv`, used only for the records of a parse error: the last `--log-format`
counts, a second one being itself a usage error (`forbidRepeatedOptions`: every single-value
option, and a boolean that can be switched both ways (`--x [bool]`, `--x`/`--no-x`, none in dwd
today), may be given once, `--x may be given only once.`; `--id` is declared `repeatable`), and the value of one of the program's own value options is skipped, as commander reads it; a
`preAction` hook then sets the format commander parsed, so `--user-agent --log-format=jsonl`
logs text), so commander's own usage errors are records too (`writeCommanderErr`): its `error: …` an ERROR of `cli`
(a `(Did you mean …?)` line joined to it), followed by an INFO record pointing at the
command's help, `(run "dwd crowd --help" for usage)` (`showHelpAfterError` with a one-line
text, set per command in `configureTree`, rather than the whole help); anything else
commander writes to stderr is one INFO record per line, after an ERROR "missing command"
should there be no `error:` line, so every failed run has an ERROR record. The log is
built with the run's redaction (`withRedactedOutput`),
which replaces a secret in the message only, before it is escaped: the frame is never
touched, and a secret is kept out of the log in either format. `CliDeps.now` makes the timestamps testable. stdout
carries data only. When stdout is a regular file, `defaultIO.out` writes every byte itself
(`stdoutWriter`, a loop over `writeSync`): a write cut short (EFBIG, ENOSPC) is emitted as
stdout's `error` rather than lost with exit 0. A failed write to stdout other than a closed pipe (`handleOutputErrors`,
in the bin shim, outside `run()`) is an ERROR record of `dwd.output` (`Could not write to
stdout: …`), in the format argv asks for (`processLogger`). Node's own process warnings
(`NODE_TLS_REJECT_UNAUTHORIZED=0`) are WARN records of `dwd.cli` too: the bin shim installs
`installWarningLog`, which removes Node's default `warning` listener and logs
`(node) <name>: <message>` through the same logger. In `defaultDeps` a record waits for
stdout (`stderrAfterStdout`): it is held while stdout has a backlog and written, in order,
once it is gone, so with `2>&1 |` and a slow reader it never lands inside the data.
Conformance test P23 checks all of this, and its body is shared across the
*-cli repos.
