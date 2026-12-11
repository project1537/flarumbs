# Changelog

## 3.10.2 - 2026-12-11

### Changed

- **fof/terms**: the forum strings no longer say „uvjeti korištenja“. The same dialog and alert appear for every policy (rules, privacy policy, age statement), so they now speak of a changed document, and the policy's own name, shown in the dialog, says which one. The update dialog is titled „Obavještenje o izmjenama“; the alert says „Izmijenili smo dokumente platforme…“ and links „Pregledajte i prihvatite izmjene“. The user settings label, the moderators' state button and dialog, and the GDPR export and erasure descriptions follow the same wording. Admin strings are unchanged.

## 3.10.1 - 2026-12-10

### Added

- **MEDRESA.NET Gate**: the description of the `flarum_gate_return` cookie in the fof/cookie-consent preferences dialog (`medresanet-gate.forum.cookie_consent.return_path`). Needs the Gate release that declares the cookie; with an older Gate the key is unused.

## 3.10.0 - 2026-12-09

### Added

- **Flarum core 2.1** (checked against 2.1.0-beta.4): the "Page not found" page (title, text, links, search), the offline page („Nema veze“), the composer's „Odbaci“ / „Nastavi pisati“ / „Vrati“, "mark the filtered discussions as read", „Obriši sve“ notifications, the "via API / connected app" byline of posts, the bounced-email alert, the confirmation dialog buttons, and the generic footer of notification e-mails. With an older release of this pack, these appear in English. The page-not-found text leaves out core's "Here are a couple of ways back in": guests on a Gate wall see one link only.

### Not yet translated

- 137 core keys, almost all for administrators and moderators: admin pages (session lengths, app icon and splash screen, e-mail bounce handling, page sections), the icon picker, image upload messages, the user edit dialog's bounce flag, and two search gambits (`source` for posts, `bounced` for users).

## 3.9.1 - 2026-12-04

### Added

- **medresanet/flarum-gate** 2.1.0: the message shown when the wall's page could not be loaded („Stranica se nije mogla učitati. Provjerite vezu i pokušajte ponovo.“). With an older release of this pack, it appears in English.

## 3.9.0 - 2026-12-02

### Added

- **medresanet/flarum-gate** 2.0 and 2.0.1 (Flarum 2.1): the tabs of the extension page (Ustanove, Tekstovi zida, Pristup) and the Pristup tab, which checks that guests cannot view the forum. Gate 2.0.1 adds no strings; with an older release of this pack, these appear in English.

## 3.8.0 - 2026-11-22

### Added

- **medresanet/flarum-gate**: the name of the institution's sort order in validation messages („Polje redoslijed mora biti najmanje 1.“); the limit of 10 institutions (message of the API, notices on the extension page).

## 3.7.0 - 2026-11-20

### Added

- **medresanet/flarum-gate** 1.1: the admin's "Wall texts" section (per-language texts of the login wall) and its length message; the label of the wall's menu button on phones.

## 3.6.0 - 2026-11-19

### Added

- Translation for **medresanet/flarum-gate**, the login wall of medresa.net (a private extension, so it is listed without a Packagist link and skipped by the weekly upstream check). The extension ships English only; its Bosnian lives here.
- `core.views.unsubscribe_email_error.title`: Flarum 2.0.2 shows this key on the page for an invalid unsubscribe link but does not ship it, so the page showed the raw key.

## 3.5.0 - 2026-10-21

### Changed

- Passwords are now called **šifra** instead of **lozinka** everywhere: log-in, sign-up, password reset, settings and emails (34 places).
- One form per verb: **šifrovati** and **generisati** throughout. Core used šifrirati and generirati in 15 places.
- Placeholders and loading messages use the ellipsis character: "Učitavanje…" instead of "Učitavanje..." (22 places).
- Cancel buttons that only close a dialog say **Odustani**, as most of the pack already did (4 places in fof/badges, fof/byobu and ianm/twofactor). **Otkaži** stays for stopping a running process.
- Smaller wording fixes: "meni" instead of "izbornik", "neobavezno" instead of "opcionalno", "dozvola" instead of "ovlaštenje".

### Added

- [GLOSSARY.md](GLOSSARY.md): the terms and style the pack uses, for anyone adding or fixing a translation.
- Every pull request is checked automatically for invalid YAML, duplicate keys, broken references, broken plurals, wording the glossary avoids, and the dates and relative times from `config.js`.
- A weekly check compares every translation with the latest release of its extension and keeps an issue open listing what needs translating.

## 3.4.0 - 2026-10-20

### Added

- Translations for **flarum/messages**, **flarum/audit**, **flarum/nicknames** and **flarum/emoji**. All four ship with every Flarum 2 install.
- 61 strings added in recent releases of fof/anti-spam, fof/reactions, fof/oauth, fof/upload, fof/split, fof/ignore-users, fof/merge-discussions, fof/drafts, fof/top-posters-widget and ramon/guest-cta.

### Changed

- 5 translations updated where the English wording changed upstream.
- README rewritten, with installation and activation steps and a list of translated extensions that updates itself.
- More search keywords in `composer.json`.

### Removed

- ramon/avocado translation.
- Keys that fof/anti-spam no longer uses.
- The `.github` folder is no longer included in installs.

## 3.3.0 - 2026-10-20

### Fixed

- The flectar/turnstile translation now loads; the file was missing its `.yml` extension.
- `composer.json`: duplicate `support` key removed, homepage corrected, branch alias now points at `main` as `3.x-dev`.
