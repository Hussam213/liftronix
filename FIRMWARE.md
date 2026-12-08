# Liftronix panel — what the firmware serves

Three static files, no build step on the board, no CDN, no external fonts, no
network calls except `/api`.

## Files for LittleFS

| path | size | gzip | content type |
|---|---|---|---|
| `/index.html` | 549 B | 344 B | `text/html; charset=utf-8` |
| `/app.js` | 90.7 KB | 22.3 KB | `text/javascript` |
| `/app.css` | 24.3 KB | 4.7 KB | `text/css` |

About 115.6 KB raw, 27.3 KB gzipped — well inside the 1.4 MB budget. If you
serve pre-gzipped copies, send `Content-Encoding: gzip` at the same paths.

`index.html` loads `./app.js` and `./app.css` with relative paths. Tabs are hash
routes (`#/`, `#/enrol`, `#/cards`, `#/log`, `#/settings`, `#/report`), so the SPA fallback
to `index.html` for unknown paths is enough.

## Routes the panel uses

Same origin, no base URL, no CORS. `Cache-Control: no-store` on `/api/*`.

Auth: every request except `/api/auth` carries `X-Device-Code: <code>`; answer
`401` when it is wrong or missing and the panel stays locked with an Arabic
error. There is no demo data and no offline fallback: a failed call is shown as
a failure.

| method | path | body / notes |
|---|---|---|
| POST | `/api/auth` | `{"code"}` -> `{"ok":true}`, 401 when wrong |
| GET | `/api/status` | `{"serial","fw","uptime_s","ip","rssi","relay":{"open","remaining_ms"},"fp":{"ok","slots_used"},"card":{"ok","cards"},"fault"}` |
| POST | `/api/open` | `{"seconds","method","name"}` -> `{"ok":true}`; `seconds:0` closes early; >300000 clamps to 5 min |
| GET | `/api/users` | `{"users":[{"id","name","role","pin","slot","active"}]}` |
| POST | `/api/users` | `{"name","role","pin","active"}` -> `{"id","slot"}` |
| PATCH | `/api/users/{id}` | partial user -> `{"ok":true}` |
| DELETE | `/api/users/{id}` | -> `{"ok":true}` |
| POST | `/api/enroll` | `{"id"}` -> `{"job":true}` |
| GET | `/api/enroll` | `{"state":"waiting|touch1|touch2|touch3|touch4|stored|timeout|mismatch","slot"}` |
| GET | `/api/cards` | `{"cards":[{"id","uid","name","user_id","active"}]}` |
| POST | `/api/cards` | `{"uid","name","user_id","active"}` -> `{"id","uid"}`; sent without `uid` -> `{"job":true}` and a 15 s tap window |
| POST | `/api/cards/enroll` | `{"name","user_id"}` -> `{"job":true}` |
| GET | `/api/cards/enroll` | `{"state":"idle|waiting|stored|duplicate|timeout","uid"}` |
| PATCH | `/api/cards/{id}` | `{"active"}` / `{"name"}` -> `{"ok":true}` |
| DELETE | `/api/cards/{id}` | -> `{"ok":true}` |
| DELETE | `/api/cards?uid=...` | -> `{"ok":true}`; `?name=...` also accepted |
| GET | `/api/log?limit=50` | `{"events":[{"ts","name","method","ok"}]}`, `method` is `fingerprint|pin|phone|test|manual|card` |
| GET | `/api/settings` | `{"open_ms","fail_mode","enroll_mode"}` |
| POST | `/api/settings` | same shape -> `{"ok":true}` |

## How the panel uses the contract

- PIN: the door has no keypad, so the panel looks the PIN up in `GET /api/users`
  itself (active users only) and then posts
  `/api/open {"seconds": open_ms/1000, "method":"pin", "name":<person>}`. A PIN
  that matches nobody is refused on the phone and never reaches `/api/open`.
- Test open and the technician's own open send `method:"manual"`, `name:"panel"`.
- Log: `ts` is seconds since boot, so rows read as "قبل ٤ دقائق" with a footnote
  that the unit only knows real time once it joins a router with NTP. Nothing is
  shown as a clock time.
- Enrolment: `POST /api/enroll` then `GET /api/enroll` every 500 ms for up to
  45 s. `timeout` is treated as idle and keeps polling, so a never-started
  enrolment does not look like an error; only the deadline does.
- Users: the panel caps at 16 and says so when full. It shows the slot returned
  by `POST /api/users` as reserved, and `fp.slots_used` as the number actually
  enrolled.
- Settings: `open_ms` is edited as seconds, `fail_mode` as fail-safe /
  fail-secure, `enroll_mode` as panel / device / remote.
- Cards: adding a card runs the tap window. `POST /api/cards/enroll` then
  `GET /api/cards/enroll` every 400 ms, while a 15 s countdown runs on the phone
  with "قرّب الكارت من القارئ". `waiting` and `idle` keep polling; `stored`
  returns the uid and confirms; `duplicate` says "الكارت ده متسجل قبل كده";
  `timeout` says the 15 s ran out and asks for the card again. A missing answer
  after 20 s is reported as the unit not answering.
- Card list: deactivate is `PATCH /api/cards/{id} {"active":false}`, delete is
  `DELETE /api/cards/{id}` after a confirm step. Error codes are shown in Arabic:
  `bad_uid`, `missing_uid_or_name`, `no_card`, `no_user`, `duplicate_uid`,
  `no_room`, `reader_not_connected`.
- Diagnostics card reads `fault`, `fp.ok`, `fp.slots_used`, `card.ok`,
  `card.cards` and `rssi`; the cards screen shows `card.ok` as القارئ متصل /
  القارئ مش متصل.
- Connection card shows `ip` from `/api/status` and tells the technician the
  hotspot is `FingerLock` / `12345678`, panel at `http://192.168.4.1`
  (`fingerlock.local` where mDNS resolves).

## No endpoint for these, so the panel does not offer them

- Changing the device code: the settings screen explains it is set on the unit
  at install time. Add `POST /api/code` if it should be changeable later.
- Closing the relay early from a button: the panel shows `relay.remaining_ms`
  counting down instead.
- Handover report fields (building, lift, technician, date, notes) are kept in
  the phone's localStorage; the board has no endpoint for them.
- Typing a card's printed uid: `POST /api/cards {"uid","name","user_id"}` exists
  and works, but the panel only offers the tap window, so a card can be added
  only by presenting it to the reader. Say the word and the manual uid field is
  a small addition.
