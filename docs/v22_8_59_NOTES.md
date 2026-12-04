# v22.8.59 launch candidate (not deployed)

Local tree: `/workspace/vs-v58`, built from the v22.8.58 legal-cleanup tree (`cef77814390161f41c9a13dfc741c7be`; the security bot cleared an earlier v22.8.58 copy at `e8c510c6057418b58c07016fc1d2e506`). The last v22.8.58 build is kept as `v22_8_58.html` (md5 `cef77814…`).

- **index.html md5:** `e66dfe2457e81f6e5b27ec2522bfa82a`
- **Size:** 2,068,496 bytes
- **VS_APP_VERSION:** v22.8.59 (`index.html` = `VenneySports.html` = `v22_8_59.html`)
- **TERMS_VERSION:** 2026-12-03 (unchanged). **Firestore rules:** unchanged. **Cloud Functions:** unchanged from the v22.8.57 tree and NOT deployed.
- **No deploy, no GitHub push.** Live stays v22.8.55.
- Built with `python3 src/build.py --skip-scores --skip-injuries --skip-tennis` (deterministic: rebuilding gives the same md5).
- CSP and self-hosting Tesseract were skipped, as requested.

## Legal cleanup (owner-approved 1:20 and 1:22 AM CT, Dec 4, 2026) — confirmed in this build

All of the following are done in the built `index.html` and in `src/legal.html` / `src/legal-es.html`:

- Draft banners gone (Privacy, Terms, and Responsible Gambling, EN + ES). `legal.draftNote` i18n strings removed.
- No public lawyer-review mentions (see the exact sentence list below).
- Contact email replaces `[MAILING ADDRESS]`.
- Venue is Shelby County / el condado de Shelby.
- Date label is "Effective date:" / "Fecha de vigencia:" (still December 3, 2026, version 2026-12-03).
- No `[…]` placeholder spans and no `class="ph"` on the legal pages.

### Grep of the built index.html (case-sensitive)

- `lawyer`: **0** hits.
- `Borrador`: **0** hits.
- `abogado`: **1** hit — "honorarios razonables de abogados" in the Spanish indemnity clause (reasonable attorneys' fees). Not a review note; left as requested ("delete only those phrases").
- `Draft`: **44** hits, none a draft banner or "Draft date." They are the sportsbook name **DraftKings**, internal i18n key names (`loyalty.annualDraft`, `loyalty.annualDraftNote`; visible text is "Annual renewal price"), and JavaScript identifiers for an unpublished review (`draftText`, `draftRating`, `validateDraft`). Unused CSS class names `draft-note` / `draft-date` remain in the stylesheet only.

## TERMS_VERSION — unchanged (2026-12-03). Exact legal sentences that changed

These are the only edits to the in-app Privacy Policy, Terms of Service, and Responsible Gambling pages versus the v22.8.57 legal text (which v22.8.58 started from). Nothing else in the legal body was changed. The owner can decide whether this needs a TERMS_VERSION bump.

**English (Privacy, Terms, Responsible Gambling):**

1. Removed the purple banner: "Draft — have a lawyer review before launch. Bracketed items in purple, such as [MAILING ADDRESS], need to be filled in by the owner." (Privacy and Terms.) Removed the shorter "Draft — have a lawyer review before launch." banner on Responsible Gambling.
2. "Draft date:" renamed to "Effective date:" (same "December 3, 2026 (version 2026-12-03)"), on all three pages.
3. Privacy intro: deleted the last sentence "A lawyer should confirm what legally applies to VenneySports." The CCPA/CPRA framing sentences before it are unchanged.
4. Privacy requests: "email Venneysports@gmail.com or write to [MAILING ADDRESS]" became "you can reach us at venneysports@gmail.com."
5. Privacy and Terms contact footers: "VENNEYSPORTS LLC · [MAILING ADDRESS] · Venneysports@gmail.com" became "VENNEYSPORTS LLC · Contact: venneysports@gmail.com."
6. Loyalty paragraph: deleted "and should be reviewed by a lawyer before launch." The sentence now ends "This paragraph is not legal advice." All loyalty numbers and rules are unchanged.
7. Arbitration heading: "Arbitration and class-action waiver (draft — have a lawyer review):" became "Arbitration and class-action waiver:". The rest of the arbitration paragraph is unchanged except item 8.
8. Venue: "the state or federal courts located in [COUNTY], Tennessee" became "the state or federal courts located in Shelby County, Tennessee."

**Spanish (same pages):**

1. Removed "Borrador: que un abogado lo revise antes del lanzamiento…" banners (including the short one on Juego responsable).
2. "Fecha del borrador:" renamed to "Fecha de vigencia:" (same "3 de diciembre de 2026 (versión 2026-12-03)").
3. Privacy intro: deleted "Un abogado debe confirmar qué aplica legalmente a VenneySports."
4. Requests: "escribe a Venneysports@gmail.com o a [MAILING ADDRESS]" became "puedes contactarnos en venneysports@gmail.com."
5. Contact footers: "VENNEYSPORTS LLC · [MAILING ADDRESS] · Venneysports@gmail.com" became "VENNEYSPORTS LLC · Contacto: venneysports@gmail.com."
6. Loyalty: deleted "y un abogado debe revisarlo antes del lanzamiento." The sentence now ends "Este párrafo no es asesoría legal."
7. Arbitration heading: "Arbitraje y renuncia a acciones colectivas (borrador: que un abogado lo revise):" became "Arbitraje y renuncia a acciones colectivas:".
8. Venue: "ubicados en [COUNTY], Tennessee" became "ubicados en el condado de Shelby, Tennessee."

Also (not in the legal articles, but user-facing): Help center "Mailing address: coming soon (P.O. Box pending)" became "Contact: venneysports@gmail.com" / "Contacto: venneysports@gmail.com." The first-run notice short line now names Open-Meteo (see below); that is notice catalog text, not the Terms/Privacy articles.

## v22.8.59 follow-ups

1. **ES `$&` glitch:** `src/i18n-dom-es.js` wrote translations with `raw.replace(t, r)`. JavaScript treats `$&` / `$1` in `r` as substitution tokens, so a Spanish money line like "$1,200 liquidado" could be corrupted. It now uses a function replacer (`raw.replace(t, function () { return r; })`), so those characters stay literal. Unit test covers "$1,200 settled".
2. **Moderation listener restart:** if the Firestore `onSnapshot` errors (network / unavailable), the listener is marked dead and resubscribed with exponential backoff (1s … 30s, max 6). It does **not** retry `permission-denied`, `unauthenticated`, `invalid-argument`, or `failed-precondition`. Sign-out still stops the timer. A successful snapshot resets the backoff. Same-user re-subscribe on a healthy listener is still skipped (no extra reads).
3. **Open-Meteo on the first-run notice:** the short paragraph now ends "This includes Open-Meteo for weather on NFL and college football game pages." (ES equivalent). The long per-service bullets stay off the notice; the "See the full list" link still opens Privacy section 5. The `consent.svc.*` catalog keys were kept.
4. **Referrer meta:** `<meta name="referrer" content="strict-origin-when-cross-origin">` in `<head>`. CSP and self-hosting Tesseract were not done.

Earlier v22.8.58 work (alt lines on hold, work-out injuries, lazy weather research, Spanish DOM map, WCAG AA, Firestore write-skip, duplicated `<head>` fix, etc.) is still in this tree. See `docs/v22_8_58_NOTES.md`.

## Tests

Ported suites in `/workspace/vs-test/` (still named `v22_8_58_*`, pointed at `/workspace/vs-v58/index.html`) were updated to expect v22.8.59. New unit checks cover the four follow-ups and TERMS_VERSION. Full run: `/tmp/run59.log`.
