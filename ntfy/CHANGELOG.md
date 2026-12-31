# Changelog

## 2.41.0

### Home Assistant app

- Updated ntfy from v2.40.0 to v2.41.0 (official `binwiederhier/ntfy` image, pinned by digest).

### ntfy upstream changes

#### v2.41.0 (2026-12-30)

Release page: https://github.com/binwiederhier/ntfy/releases/tag/v2.41.0

This release lets server admins ask existing users to accept the terms of service, and to accept them again whenever they change (`terms-last-updated`, `terms-accept-deadline`). The web app now asks for a login when a protected topic is opened by its URL, and shows the server version to admins. It is also a security release: a crafted regular expression in a message template can no longer exhaust the server's memory. Upgrading is recommended.

**Security:**

* Reject message template regular expressions whose instruction count multiplied by their capture group count is too large, so a crafted pattern can no longer make a single publish allocate tens of megabytes and let a short burst exhaust a small server's memory ([GHSA-gmvg-72jh-7qq2](https://github.com/binwiederhier/ntfy/security/advisories/GHSA-gmvg-72jh-7qq2), thanks to @ashwnn for reporting)

**Features:**

* Add `terms-last-updated` and `terms-accept-deadline` options: existing users are asked in the web app to accept the terms of service, and again whenever the terms change. Accounts that have not accepted them by the deadline cannot publish or subscribe until they do. Unset by default, so nothing changes for existing servers. See [terms of service](https://docs.ntfy.sh/config/#terms-of-service) ([#2389](https://github.com/binwiederhier/ntfy/pull/2389))

**Bug fixes + maintenance:**

* Add Prometheus metrics for per-device Firebase delivery: device registrations by result, devices per message, the send queue's depth and wait, and FCM send and device lookup durations ([#2329](https://github.com/binwiederhier/ntfy/pull/2329))
* Web app: ask for a login when opening a protected topic by its URL, instead of showing a topic that never connects; if the logged-in user has no access, say so. Topics that anyone can publish to, but not read, ask for a login as well ([#1502](https://github.com/binwiederhier/ntfy/issues/1502), [#2384](https://github.com/binwiederhier/ntfy/pull/2384), thanks to @TheDcoder for reporting and @ilias-t for the fix)
* Web app: show the server version to admins at the bottom of the sidebar ([#2103](https://github.com/binwiederhier/ntfy/issues/2103), [#2307](https://github.com/binwiederhier/ntfy/pull/2307), thanks to @James-Oakley for reporting and @jsrkamal2002 for the contribution)

## 2.40.0

### Home Assistant app

- Updated ntfy from v2.39.0 to v2.40.0 (official `binwiederhier/ntfy` image, pinned by digest).

### ntfy upstream changes

#### v2.40.0 (2026-12-28)

Release page: https://github.com/binwiederhier/ntfy/releases/tag/v2.40.0

This release adds notification search to the web app and fixes web push for long messages and for Firefox for Android. It is also a security release: password reset links no longer work once the password or the recovery e-mail address has changed, and `ntfy subscribe --poll --from-config` no longer sends one subscription's credentials to the others. Upgrading is recommended.

**Security:**

* Fix `ntfy subscribe --poll --from-config` sending one subscription's token or password to the other subscriptions in `client.yml`, including topics on other servers ([GHSA-8cfh-8jc6-w47r](https://github.com/binwiederhier/ntfy/security/advisories/GHSA-8cfh-8jc6-w47r), thanks to @PettingFishV for reporting)
* Invalidate outstanding password-reset links when the account password is changed, or when the recovery e-mail address is changed or removed, so a link that was already mailed out can no longer be redeemed after the owner has secured the account ([GHSA-m9m8-2vc6-xgv4](https://github.com/binwiederhier/ntfy/security/advisories/GHSA-m9m8-2vc6-xgv4), thanks to @dpfkdlemtp for reporting)

**Features:**

* Web app: search notifications by title, message and tags, in a topic or across all of them, via the search icon or Ctrl+F ([#1207](https://github.com/binwiederhier/ntfy/issues/1207), [#2213](https://github.com/binwiederhier/ntfy/pull/2213), [#2399](https://github.com/binwiederhier/ntfy/pull/2399), thanks to @frederik-hossak for reporting, and @wisssssssz for the contribution)
* Per-device Firebase delivery: a device registration (`POST /v1/devices`) can now carry how many Firebase messages the app received over the last 24 hours, by FCM topic and by device, and the server stores the latest counts with the device, to show whether per-device delivery works ([#2390](https://github.com/binwiederhier/ntfy/pull/2390), [#2394](https://github.com/binwiederhier/ntfy/pull/2394))

**Bug fixes + maintenance:**

* Fix publishing as JSON failing with a 500 error if the message is longer than the message size limit; the message now becomes an attachment, like for a regular publish ([#2341](https://github.com/binwiederhier/ntfy/issues/2341), [#2348](https://github.com/binwiederhier/ntfy/pull/2348), thanks to @linhchicot for the contribution)
* Fix long messages removing the web push subscriptions of all web app users on a topic, by cutting the message in the push to fit the Web Push size limit, and by keeping the subscription if a push does not fit ([#2340](https://github.com/binwiederhier/ntfy/issues/2340), [#2354](https://github.com/binwiederhier/ntfy/pull/2354), thanks to @linhchicot for the contribution)
* Fix web push notifications not arriving in Firefox for Android (HTTP 413 from Mozilla's push service, which also removed the subscription), by using a smaller Web Push record size for Mozilla endpoints, cutting long messages to fit it, and keeping the subscription if a push is too large ([#2202](https://github.com/binwiederhier/ntfy/issues/2202), [#2308](https://github.com/binwiederhier/ntfy/pull/2308), thanks to @Shourai for reporting, and @jsrkamal2002 for the contribution)
* Fix durations with uppercase units, such as `2D`, `1H` or `30 Minutes`, being rejected with "unable to parse duration", e.g. in the `X-Delay` header ([#2259](https://github.com/binwiederhier/ntfy/pull/2259), thanks to @adityajai119 for the contribution)
* Web app: fix the terms of service, privacy policy and legal notice links turning light green once visited (seen in Firefox); they now stay gray, and turn green with an underline on hover
* Apply a subscription's `if:` filters and the configured `default-command` when polling with `ntfy subscribe --poll --from-config`, which previously ignored both. With `default-command` set, `--poll` now runs the command for each message instead of printing the raw JSON

## 2.39.0

### Home Assistant app

- Updated ntfy from v2.38.4 to v2.39.0 (official `binwiederhier/ntfy` image, pinned by digest).

### ntfy upstream changes

#### v2.39.0 (2026-12-22)

Release page: https://github.com/binwiederhier/ntfy/releases/tag/v2.39.0

**Breaking changes / migration (lines from the upstream notes):**

* [Clustering](https://docs.ntfy.sh/config/#clustering) is no longer experimental: the cluster options lost their `experimental-` prefix, e.g. `cluster-listen` instead of `experimental-cluster-listen` (and `NTFY_CLUSTER_LISTEN`); the old names are [deprecated](https://docs.ntfy.sh/deprecations/) but still work ([#2170](https://github.com/binwiederhier/ntfy/pull/2170))

This release makes clustering generally available and adds options for terms of service, privacy policy and legal notice links. It is also a security release: it fixes a template that could crash the server and requires the current password to change the account e-mail address. Upgrading is recommended.

**Security:**

* Require the current password to add, remove, or set the primary account e-mail address, so an access token alone can no longer swap the recovery address and take over an account via password reset ([GHSA-p5hf-29w6-882v](https://github.com/binwiederhier/ntfy/security/advisories/GHSA-p5hf-29w6-882v), thanks to @Yanchon918s for reporting)
* Fix a server crash caused by comparing a self-referencing value with `eq` or `ne` in a message template ([GHSA-c2h8-3v6x-r22r](https://github.com/binwiederhier/ntfy/security/advisories/GHSA-c2h8-3v6x-r22r), thanks to Dickson Wu of SEAL & CertiK for reporting)
* Build with Go 1.27.5, which fixes several vulnerabilities in `net/http`, `encoding/json` and `mime/multipart`

**Features:**

* [Clustering](https://docs.ntfy.sh/config/#clustering) is no longer experimental: the cluster options lost their `experimental-` prefix, e.g. `cluster-listen` instead of `experimental-cluster-listen` (and `NTFY_CLUSTER_LISTEN`); the old names are [deprecated](https://docs.ntfy.sh/deprecations/) but still work ([#2170](https://github.com/binwiederhier/ntfy/pull/2170))
* Web app: show the message's icon (`X-Icon`) in browser notifications instead of the ntfy logo ([#1436](https://github.com/binwiederhier/ntfy/issues/1436), [#2311](https://github.com/binwiederhier/ntfy/pull/2311), thanks to @lingo for reporting, and @jsrkamal2002 for the contribution)
* Add `terms-url` option: when set, signing up requires accepting the terms of service at that URL, and the time of acceptance is stored with the new account. Unset by default, so nothing changes for existing servers. See [terms of service](https://docs.ntfy.sh/config/#terms-of-service) ([#2338](https://github.com/binwiederhier/ntfy/pull/2338), thanks to @costowell for the contribution)
* If `terms-url` is set and payments are enabled, Stripe Checkout also requires accepting the terms of service. The terms URL must be set in the Stripe dashboard, too ([#2339](https://github.com/binwiederhier/ntfy/pull/2339), thanks to @costowell for the contribution)
* Add `privacy-url` and `legal-notice-url` options, and show links to the terms of service, privacy policy and legal notice in the web app ([#1606](https://github.com/binwiederhier/ntfy/issues/1606), [#1735](https://github.com/binwiederhier/ntfy/issues/1735), [#2069](https://github.com/binwiederhier/ntfy/pull/2069), thanks to @michaelschefczyk and @reapply4648 for reporting, and @Deathspeaks for the first implementation)
* Per-device Firebase delivery: apps can register their device (`POST /v1/devices`), and the server can then send messages to the device's Firebase installation ID instead of an FCM topic, including the full content of protected topics. The new `experimental-firebase-default-delivery` option (`topic` or `device`) decides which one newly registered apps are asked to use. It defaults to `topic`, so nothing changes by default. Only relevant if `firebase-key-file` is set. See [Firebase (FCM)](https://docs.ntfy.sh/config/#firebase-fcm) ([#2251](https://github.com/binwiederhier/ntfy/issues/2251), [#2297](https://github.com/binwiederhier/ntfy/pull/2297), [#2322](https://github.com/binwiederhier/ntfy/pull/2322), [#2325](https://github.com/binwiederhier/ntfy/pull/2325), [#2315](https://github.com/binwiederhier/ntfy/pull/2315))
* Add admin API endpoint `POST /v1/users/email/primary` to set a user's primary email address ([#2364](https://github.com/binwiederhier/ntfy/pull/2364))

**Bug fixes + maintenance:**

* Web app: fix topics not loading and new messages not showing up in Firefox 163 and newer, by ignoring the `Priority: i` HTTP header (RFC 9218) it now sends ([#2282](https://github.com/binwiederhier/ntfy/issues/2282), [#2287](https://github.com/binwiederhier/ntfy/pull/2287), thanks to @fooness for reporting, and @B14CK313 for the contribution)
* Accept `Yes`, `TRUE` and other spellings with capital letters in the `X-Email` and `X-Call` headers, like all other boolean parameters ([#2293](https://github.com/binwiederhier/ntfy/pull/2293), thanks to @joshazmy for the contribution)
* Web app: strip the trailing slash from the service URL when adding a user in the settings, so the user's credentials are actually used for subscriptions on that server ([#2301](https://github.com/binwiederhier/ntfy/pull/2301), thanks to @Dominion5254 for the contribution)
* Accept action names with capital letters (e.g. `View` or `HTTP`) in the short `X-Actions` format when the URL or value is passed without a key ([#2292](https://github.com/binwiederhier/ntfy/pull/2292), thanks to @joshazmy for the contribution)
* Reject size limits in `G`, `M` and `K` that are too large, instead of turning them into a negative limit ([#2284](https://github.com/binwiederhier/ntfy/pull/2284), thanks to @Juupeee for the contribution)
* Read the `cache-batch-size` option from `NTFY_CACHE_BATCH_SIZE`, as documented; the old `NTFY_BATCH_SIZE` still works ([#2194](https://github.com/binwiederhier/ntfy/pull/2194), thanks to @reynoldsalec for reporting)
* Accept `P` and `E` size units, and no longer crash `ntfy tier list` and friends on size limits of a petabyte or more ([#2328](https://github.com/binwiederhier/ntfy/pull/2328), thanks to @Juupeee for the contribution)
* Treat a published body of exactly the message size limit (4,096 bytes) as a message instead of an attachment; long emails that are cut to the limit now arrive as text, too ([#2281](https://github.com/binwiederhier/ntfy/pull/2281), thanks to @Juupeee for the contribution)
* Allow spaces in `log-level-overrides` values, e.g. `user_agent=Mozilla/5.0 (X11; Linux x86_64) -> debug` ([#1063](https://github.com/binwiederhier/ntfy/issues/1063), [#2255](https://github.com/binwiederhier/ntfy/pull/2255), thanks to @patanne for reporting, and @zrajesh for the contribution)
* Update web app dependencies

## 2.38.4

### Home Assistant app

- Updated ntfy from v2.38.3 to v2.38.4 (official `binwiederhier/ntfy` image, pinned by digest).

### ntfy upstream changes

#### v2.38.4 (2026-12-08)

Release page: https://github.com/binwiederhier/ntfy/releases/tag/v2.38.4

This is a security release. Web push subscriptions now stop receiving messages as soon as read access to the topic is revoked, and only their own browser or user can change or delete them. It also fixes header injection in e-mail notifications and rate limits e-mail publishers by their own IP address. Upgrading is recommended, especially if you enable web push or e-mail.

**Security:**

* E-mail notifications: fill in the email template in a single pass, so a title like `{message}` can no longer pull the message body (and any line breaks in it) into the email headers, and reject header values containing line breaks ([GHSA-7xx5-g7x3-8c3r](https://github.com/binwiederhier/ntfy/security/advisories/GHSA-7xx5-g7x3-8c3r), thanks to setiabudhi21 for reporting)
* E-mail publishing: rate limit each sender by its own IP address instead of putting all senders into one shared visitor (0.0.0.0) when `behind-proxy` is off, so one sender can no longer use up the e-mail publishing limits of everyone else (thanks to Nikita Bakutov of [Sandboxer](https://sandboxer.ru) for reporting)
* Web push: only the browser that created a web push subscription (proven by its secret `auth` key) or the user it belongs to can change or delete it. Before, knowing the subscription's endpoint URL was enough to delete it or to replace its keys and topics, silently stopping notifications to that browser. Web app tabs opened before the upgrade need a reload before turning off notifications works there without being logged in ([GHSA-c8r6-45rw-g75r](https://github.com/binwiederhier/ntfy/security/advisories/GHSA-c8r6-45rw-g75r), thanks to @leediay153 for reporting)
* Web push: check read access to the topic again before every web push notification, so a subscription stops receiving messages once access is revoked (ACL reset, topic reserved, account deleted). Before, it kept receiving them until it expired, up to 60 days later. Access granted again resumes delivery without re-subscribing ([GHSA-c7vj-j428-357f](https://github.com/binwiederhier/ntfy/security/advisories/GHSA-c7vj-j428-357f), [GHSA-76j2-55xc-h6qr](https://github.com/binwiederhier/ntfy/security/advisories/GHSA-76j2-55xc-h6qr), [GHSA-xx95-qxxg-mxcp](https://github.com/binwiederhier/ntfy/security/advisories/GHSA-xx95-qxxg-mxcp); thanks to @xIllunight, @haxowl, @mega-wave-inc, Ugur Celik ([ucsurf](https://uc.surf)) and Dickson Wu of SEAL & CertiK for reporting)

**Bug fixes + maintenance:**

* Update Go and web app dependencies

## 2.38.3

### Home Assistant app

- Updated ntfy from v2.38.2 to v2.38.3 (official `binwiederhier/ntfy` image, pinned by digest).

### ntfy upstream changes

#### v2.38.3 (2026-11-27)

Release page: https://github.com/binwiederhier/ntfy/releases/tag/v2.38.3

This is a security release. It closes a gap in the web push endpoint check, which let anyone who can read a topic make the server send requests to hosts of their choosing, and adds an option to limit Firebase messages per visitor and topic. Upgrading is recommended if you enable web push.

**Security:**

* Web push: check endpoints against the parsed URL host instead of the raw string, so endpoints like `https://attacker.example?x.mozaws.net/` that only look like an allowed push service are rejected; such endpoints that were already stored are removed, and redirects are no longer followed ([GHSA-j5px-666m-5p3f](https://github.com/binwiederhier/ntfy/security/advisories/GHSA-j5px-666m-5p3f), [GHSA-h4w9-5cmv-92hv](https://github.com/binwiederhier/ntfy/security/advisories/GHSA-h4w9-5cmv-92hv), thanks to @jpabeem and @brennocm for reporting)

**Bug fixes + maintenance:**

* Add `experimental-firebase-limit` option to limit Firebase messages per visitor and topic for users without a paid plan (this option will go away in a future release) to stay within FCM's hourly fanout budget, which recently caused about half of all Firebase messages to fail ([#2249](https://github.com/binwiederhier/ntfy/issues/2249))

## 2.38.2

### Home Assistant app

- Updated ntfy from v2.38.1 to v2.38.2 (official `binwiederhier/ntfy` image, pinned by digest).

### ntfy upstream changes

#### v2.38.2 (2026-11-24)

Release page: https://github.com/binwiederhier/ntfy/releases/tag/v2.38.2

This is a security release. It upgrades the SMTP server library used for e-mail publishing, which fixes a memory exhaustion attack, and closes two holes in topic reservations, where a user could reserve topics covered by an admin's wildcard access entry, or reserve topics at all on a tier without reservations. It also stops clients behind proxies like HAProxy from spoofing their IP address to get around rate limits. Upgrading is recommended if you enable e-mail publishing, reservations, or run ntfy behind a proxy.

**Security:**

* E-mail publishing: upgrade the SMTP server library ([go-smtp](https://github.com/emersion/go-smtp)) from v0.17.0 to v0.26.0, which fixes unbounded memory allocation when a client sends a command between two `BDAT` chunks ([GO-2026-7029](https://pkg.go.dev/vuln/GO-2026-7029)); incoming mail now has to use CRLF line endings, as required by the SMTP standard
* Reservations: wildcard access entries with an underscore (e.g. `mytopic_*`) now block reservations of topics they cover, so users can no longer reserve a topic inside such a namespace and become its owner (thanks to @DogukanK for reporting)
* Reservations: users on a tier with a reservation limit of 0 can no longer reserve topics (the limit was treated as unlimited) (thanks to @DogukanK for reporting)
* Rate limiting: read all `X-Forwarded-For` (or configured proxy header) lines, not just the first, so clients behind proxies like HAProxy can no longer spoof their IP address to bypass the per-IP rate and login limits (thanks to @immanuel-lam for reporting)

**Bug fixes + maintenance:**

* Web app: the config hash is now the same on all nodes of a cluster, so the web app no longer asks for a refresh when a version check lands on another node, and it no longer covers the database and S3 URLs (which can contain credentials)
* Firebase: log the HTTP status, `Retry-After` header and response body of failed sends, to help diagnose quota errors ([#2222](https://github.com/binwiederhier/ntfy/pull/2222))
* E-mail publishing: line breaks in messages published by e-mail no longer contain a carriage return (`\r`) from the mail's CRLF line endings
* Update Go and web app dependencies

## 2.38.1

### Home Assistant app

- Updated ntfy from v2.38.0 to v2.38.1 (official `binwiederhier/ntfy` image, pinned by digest).

### ntfy upstream changes

#### v2.38.1 (2026-11-16)

Release page: https://github.com/binwiederhier/ntfy/releases/tag/v2.38.1

This is a security release. It hardens message templating against a set of denial-of-service attacks, where a crafted template could crash the server, exhaust its memory or outrun the execution deadline in a single request. It also stops slow S3 attachment uploads and unresponsive web push endpoints from tying up memory, connections and goroutines, and applies the web push subscription limit per IP prefix. **Upgrading is strongly recommended**.

**Security:**

* Message templating: values are now checked before they are printed or JSON-encoded, so a template can no longer crash the server by printing a value that references itself, or build a huge string by printing a list of many references to one value
* Message templating: `printf` only accepts plain directives (no explicit argument indexes or `%p`) and no lists or dicts as arguments, and the `html`, `js` and `urlquery` functions are no longer allowed
* Message templating: the execution deadline is now also enforced inside a single template action, so a long pipeline or deeply nested function calls can no longer outrun it
* Message templating: the `regexMatch`, `regexFind`, `regexFindAll`, `regexReplaceAll`, `regexReplaceAllLiteral` and `regexSplit` functions (and their `must` variants) now reject patterns longer than 1024 bytes or that compile to more than 5000 instructions, so a template can no longer make the server compile and run a huge regular expression
* Message templating: limit the result size of the `cat`, `toPrettyJSON`, `concat` and `keys` functions, and the list size of `uniq`, `without` and `has`, so a small template can no longer build a huge string or list in a single call
* Message templating: apply the iteration limit of `until`, `untilStep` and `seq` to decreasing sequences too, so a negative step can no longer build an unbounded list
* Attachments: buffer S3 uploads of unknown size in small chunks as data arrives, instead of allocating a full 5 MB part up front (and a second one for multipart uploads), so that slow or stalled uploads no longer pin 5-10 MB of memory each
* Web push: use a timeout for deliveries and always close the push service response, so slow or unresponsive push endpoints can no longer leak connections and goroutines; a timeout or network error no longer removes the subscription
* Web push: count the subscription limit per IP prefix (the same IPv6 /64 or configured prefix as all other limits) instead of per full IP address, so rotating addresses within one prefix no longer bypasses it

**Bug fixes + maintenance:**

* Stripe billing: when an abandoned checkout expires (`incomplete_expired`) after the user paid for another subscription, the webhook no longer replaces the paying subscription with the expired one ([#2199](https://github.com/binwiederhier/ntfy/pull/2199))
* Message templating: errors in an inline message template (`X-Message` with `X-Template: yes`) now name the message parameter instead of the priority parameter

## 2.38.0

### Home Assistant app

- Updated ntfy from v2.36.0 to v2.38.0 (official `binwiederhier/ntfy` image, pinned by digest).

### ntfy upstream changes

#### v2.38.0 (2026-11-14)

Release page: https://github.com/binwiederhier/ntfy/releases/tag/v2.38.0

This release shares every visitor's rate limits across the nodes of a cluster: a client spread over several nodes is now limited once instead of once per node, and a node that restarts or crashes takes the limits over from its peers instead of forgetting them. It also fixes a denial-of-service bug in message templating, where a crafted template could build an oversized string and crash the server, and builds ntfy with Go 1.27.4 (security fixes).

**Features:**

* Cluster: the nodes share every visitor's rate limits (requests, failed logins, signups and password resets, topic creation, e-mails, attachment bandwidth, Firebase pauses) over the mesh every second, so a client spread over several nodes gets its limits once, not once per node; a node that restarts or crashes takes the limits over from its peers before it serves ([#2182](https://github.com/binwiederhier/ntfy/pull/2182))

**Bug fixes + maintenance:**

* Message templating: the `replace`, `regexReplaceAll` and `join` functions now cap the size of the string they build, so a template can no longer amplify small inputs into a multi-gigabyte string and crash the server with an out-of-memory error (thanks to Robert Flosbach of Neodyme for the responsible disclosure)
* WebSocket subscribers that a node closes while draining are no longer counted and logged as internal server errors (HTTP 500, ntfy error 50001); on ntfy.sh, each node's drain counted ~18k of them and tripped the 5xx alert, although clients never saw an error ([#2171](https://github.com/binwiederhier/ntfy/pull/2171))

**Security:**

* Build with Go 1.27.4, which includes security fixes to cgo, the go command, the compiler, the linker and `net/http`

#### v2.37.2 (2026-11-04)

Release page: https://github.com/binwiederhier/ntfy/releases/tag/v2.37.2

**Changelog**
* 05109571fd0931affb6f92b17bbfd62c4d2ea68a Merge pull request #2169 from binwiederhier/release-2380

#### v2.37.1 (2026-11-02)

Release page: https://github.com/binwiederhier/ntfy/releases/tag/v2.37.1

This release fixes a database slowdown in v2.37.0 when using `visitor-subscriber-rate-limiting` with a user database: the subscriber activity of UnifiedPush topics was written far too often.

**Bug fixes + maintenance:**

* With `visitor-subscriber-rate-limiting` and a user database, write a UnifiedPush topic's subscriber activity every one to two hours instead of every 5 minutes, spread over time, and not at all when a poll or reconnect only repeats the same subscriber; on ntfy.sh, v2.37.0's writes of ~45k topics every 5 minutes, all due in the same minute, slowed down the database ([#2151](https://github.com/binwiederhier/ntfy/pull/2151))

#### v2.37.0 (2026-11-02)

Release page: https://github.com/binwiederhier/ntfy/releases/tag/v2.37.0

This release makes UnifiedPush work across several servers: the subscriber who pays for a topic's pushes is shared through the database, and app servers are told with `410 Gone` when a subscription has been abandoned for 4 days. It also adds `Retry-After` and the draft `RateLimit` headers to rate limit responses, and frees the memory of one-off visitors sooner.

**Features:**

* With `visitor-subscriber-rate-limiting`, the subscriber of a UnifiedPush topic (who pays for its pushes) is kept in the user database and shared by all servers, so a push to any server is billed to the subscriber instead of answered with 507 ([#2136](https://github.com/binwiederhier/ntfy/pull/2136); see [subscriber-based rate limiting](https://docs.ntfy.sh/config/#subscriber-based-rate-limiting))
* Send a `Retry-After` header with HTTP 429 responses that are caused by a rate limit with a known wait, e.g. the request, e-mail or daily message limits ([#2142](https://github.com/binwiederhier/ntfy/pull/2142); see [rate limiting](https://docs.ntfy.sh/config/#rate-limiting))
* Send the IETF draft `RateLimit-Policy` and `RateLimit` headers with publish responses (and with every 429 caused by a limit with a quota), for the request and daily message limits ([#2143](https://github.com/binwiederhier/ntfy/pull/2143); see [rate limiting](https://docs.ntfy.sh/config/#rate-limiting))
* New metric `ntfy_topics_unifiedpush_total`: the UnifiedPush topics whose subscriber state a server keeps in memory ([#2136](https://github.com/binwiederhier/ntfy/pull/2136))

**Behavior changes:**

* With `visitor-subscriber-rate-limiting`, a UnifiedPush push to a topic that has had no subscriber (subscribe, poll or open stream) for 4 days is answered with `410` (error code 41002) instead of `507`, so app servers like Mastodon remove the expired subscription ([#664](https://github.com/binwiederhier/ntfy/issues/664), [#2136](https://github.com/binwiederhier/ntfy/pull/2136)); a Matrix push to such a topic gets its pushkey rejected (before: after 12 hours without a subscriber on the server that got the push)
* With `visitor-subscriber-rate-limiting`, UnifiedPush messages are counted against the subscriber's account only while it has a tier, and against the subscriber's IP address otherwise (also after the account lost its tier or was deleted); a tier change applies to the next message ([#2136](https://github.com/binwiederhier/ntfy/pull/2136))
* Ban feed: weights may be fractional (down to `0.001`), auth failures (`42909`) now weigh 2 instead of 10, and a UnifiedPush push without a subscriber (`50701`) or to an abandoned topic (`41002`) weighs 0.05, so app servers pushing to many offline phones are not banned for it ([#2147](https://github.com/binwiederhier/ntfy/pull/2147))
* The rate limit state of a visitor is forgotten about a minute after it has fully recovered (all buckets refilled) instead of after a day without use, which frees the memory of one-off visitors such as floods of new IPs. The `visitors` stat and the `ntfy_visitors_total` metric therefore count the visitors of roughly the last minute, not of the last day ([#2126](https://github.com/binwiederhier/ntfy/pull/2126))
* Topics without subscribers are dropped from memory after 6 hours without use instead of 16; a publish to such a topic recreates it (and counts against `visitor-topic-creation-limit-burst`) ([#2136](https://github.com/binwiederhier/ntfy/pull/2136))

**Bug fixes + maintenance:**

* With PostgreSQL and several servers, daily usage a server counted in the last seconds of a visitor's 24-hour period is no longer added to the next period (a double count); it is dropped instead ([#2136](https://github.com/binwiederhier/ntfy/pull/2136))
* Cluster: a forwarded message for a topic without subscribers on the receiving node now counts as wasted (`ntfy_cluster_messages_wasted_total`) and no longer keeps that idle topic in memory ([#2140](https://github.com/binwiederhier/ntfy/pull/2140))

## 2.36.0

### Home Assistant app

- Updated ntfy from v2.35.0 to v2.36.0 (official `binwiederhier/ntfy` image, pinned by digest).

### ntfy upstream changes

#### v2.36.0 (2026-10-31)

Release page: https://github.com/binwiederhier/ntfy/releases/tag/v2.36.0

**Breaking changes / migration (lines from the upstream notes):**

**Upgrade notes:**

This release keeps the daily limits across restarts and, with PostgreSQL, shares them between servers, so a visitor gets one daily allowance in total. Each visitor's day now starts at its own time instead of midnight UTC. It also adds an experimental local admin socket.

**Features:**

* Daily limits (messages, e-mails, phone calls) are stored in the user database, so they survive restarts; with PostgreSQL, all servers share them. Each visitor's day starts at its own time instead of midnight UTC, and the account page and `/v1/account` (`stats.reset_at`) show when it resets ([#2131](https://github.com/binwiederhier/ntfy/pull/2131), see [message limits](https://docs.ntfy.sh/config/#message-limits))
* Experimental local admin socket (`experimental-listen-admin-unix`, off by default) that serves the admin API without credentials to whoever can open it; the shipped systemd unit sets `RuntimeDirectory=ntfy` for it (see [admin socket](https://docs.ntfy.sh/config/#admin-socket))
* Export `ntfy_db_up` per PostgreSQL pool, and health-check the primary like the replicas ([#2133](https://github.com/binwiederhier/ntfy/pull/2133))

**Upgrade notes:**

* Everyone's daily counts start over at the upgrade: the `stats_*` columns of the user table are zeroed and no longer used
* Servers that share a PostgreSQL database must keep their clocks in sync (NTP)
* Visitors without a tier have a daily e-mail limit again (24h / `visitor-email-limit-replenish`)
* The whole server config is checked again when `base-url` or a `message-size-limit` above 4K is set, so an invalid config that used to start now fails at startup ([#1969](https://github.com/binwiederhier/ntfy/pull/1969), thanks to @mikejgray for the contribution)

**Bug fixes + maintenance:**

* Web app: Messages replayed by a poll or a reconnect no longer bring back deleted notifications, lose their read state or notify again ([#2098](https://github.com/binwiederhier/ntfy/issues/2098), [#2090](https://github.com/binwiederhier/ntfy/issues/2090), thanks to @mattford63, @arminus and @tobykaspar79 for reporting)
* CLI: `ntfy pub --wait-pid` now waits for processes owned by other users instead of failing with "not running" ([#1710](https://github.com/binwiederhier/ntfy/pull/1710), thanks to @bekoeppel for the contribution)
* Admin API (internal): manage other users' tokens, tiers and password reset links, return 4xx instead of 500 for invalid input, and remove a deleted user's web push subscriptions

## 2.35.0

### Home Assistant app

- Initial release of the ntfy Home Assistant app, packaging ntfy v2.35.0 (official `binwiederhier/ntfy` image, pinned by digest).
- Server on LAN port `8093`, persistent data in `/data`, access control defaulting to `deny-all`, optional iOS upstream forwarding.

### ntfy upstream changes

#### v2.35.0 (2026-10-30)

Release page: https://github.com/binwiederhier/ntfy/releases/tag/v2.35.0

This release keeps what a user already spent when their tier changes, and makes a tier's daily email limit a hard cap. It also fixes intermittent 403s under concurrent requests from the same IP, and the Matrix push gateway storing messages under a protected topic on SQLite.

**Security:**

* Reject Matrix push gateway requests whose push key does not name a valid topic. Publishing strips NUL bytes and invalid UTF-8 from the topic after authorization, so an anonymous push key like `/sec%00ret` was authorized against an unmatched topic and then stored under the protected topic `secret` (SQLite only; on PostgreSQL the request was denied; thanks to [Efe Çam](https://github.com/the-arma-of-owl) for reporting)

**Features:**

* A tier change (an upgrade, a downgrade, or a tier edited in place) applies on the user's next request and keeps what was already spent; before, it refilled the request, email and attachment bandwidth limits ([#2104](https://github.com/binwiederhier/ntfy/pull/2104), [#2105](https://github.com/binwiederhier/ntfy/pull/2105))
* A tier's daily email limit is a hard cap; before, the tier's email burst came on top of it, so a user could send more emails a day than the tier allows

**Bug fixes + maintenance:**

* Fix intermittent 403s and panics in the account handlers under concurrent requests from the same IP: a login or logout could change the user under another request, so a request with valid credentials was treated as anonymous, or the other way around. Every request now gets its own visitor ([#1051](https://github.com/binwiederhier/ntfy/issues/1051), [#2113](https://github.com/binwiederhier/ntfy/issues/2113), [#2118](https://github.com/binwiederhier/ntfy/pull/2118), thanks to @ivanetinajero for reporting)
* A tier with a daily email limit of zero sends no emails; before, it could still send the server's email burst (`visitor-email-limit-burst`)
* An attachment upload rejected at a size limit is no longer charged to the attachment bandwidth limit for the part that went over
* Rate limits live in one shared limit service, keyed by `ip:<prefix>` or `user:<id>`, instead of in each visitor, which uses less memory per visitor and takes a global lock off the request path
* Accept terabyte units (e.g. `1T`) in size settings such as attachment and tier limits, matching how sizes are displayed ([#2078](https://github.com/binwiederhier/ntfy/pull/2078), thanks to @cangen185-sudo for the contribution)

