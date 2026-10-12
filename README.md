# TechwareTz

TechwareTz is a standalone website and order-management system. It uses its own PHP routes, configuration and database; it does not depend on ELIMUTAIFA application code or database. Local development is in `C:/xampp/htdocs/techwaretz`; production is deployed on the `techwaretz.elimutaifa.co.tz` subdomain.

Open through Apache: http://localhost/techwaretz/

## Maelezo ya kina ya mradi

TechwareTz ni tovuti ya kuonyesha huduma na mifano ya miundo ya website, kisha kupokea na kufuatilia maombi ya website au software kutoka kwa wateja. Si website builder inayochapisha tovuti ya mteja moja kwa moja: templates ni mifano ya muonekano, na oda hupitiwa na mmiliki kabla ya scope, gharama na muda kuthibitishwa.

### Mtiririko wa mteja

1. Mteja huvinjari kurasa za huduma, bei na templates 50; ni mifano ya muonekano, si huduma zilizounganishwa na mifumo ya nje.
2. Mteja huunda akaunti au kuingia kwa email/password au Google. Usajili mpya unahitaji kukubali masharti ya huduma na Privacy Policy.
3. Kabla ya kutuma oda ya kwanza, email ya akaunti lazima ithibitishwe kwa OTP. Kuunganisha Google na akaunti iliyopo hutumia OTP tofauti ya mara moja.
4. Fomu ya hatua sita hukusanya aina ya mradi, lengo, hadhira, kurasa, features, muonekano, maudhui na taarifa za muda/bajeti. Draft huhifadhiwa kwenye browser; haitumiwi mpaka mteja akague na ku-submit.
5. `api.php` hukagua session, CSRF, email iliyothibitishwa, ridhaa, ukubwa wa ombi na thamani za fields. Oda pamoja na kazi za email na Sheets huandikwa kwenye database kwa transaction moja.
6. Mteja hupokea reference na private tracking token. Oda pia huonekana kwenye account na kwenye admin request desk. Tracking ya token huonyesha reference, tarehe na status pekee.

### Architecture

- **Frontend:** HTML, CSS na JavaScript ya kawaida; lugha za English/Kiswahili, light/dark/system theme, responsive navigation na fomu ya hatua nyingi.
- **Backend:** PHP 8.2 na PDO. PHP hutoa API endpoints za akaunti, Google OAuth, OTP, oda, tracking na admin.
- **Database:** SQLite ni rahisi kwa development. Production cPanel imewekwa kutumia MySQL; majedwali huanzishwa na programu kwenye database tupu. Kuhamisha SQLite records kwenda MySQL ni kazi tofauti, si sehemu ya deployment ya kawaida.
- **Notifications:** kila oda huunda kazi mbili za outbox: email kwa mmiliki na sync ya Google Sheets. Mfumo hujaribu kuzituma baada ya kuhifadhi oda; zilizoshindwa hubaki pending kwa retry kupitia admin au `worker.php`.
- **Admin:** `admin.php` huruhusu mmiliki kuona oda, kubadilisha status na kujaribu tena notifications. Haina default password; admin hash lazima iwekwe kwa usalama.

### Database

Database ina majedwali haya:

- `tw_users`: akaunti, email na password hash.
- `tw_orders`: reference, status, tarehe, customer ID na brief ya mradi ndani ya `details_json`.
- `tw_jobs`: hali, retries na error ya delivery kwa kila channel ya oda.
- `tw_email_verification`: OTP hash, expiry, attempts na hali ya uthibitishaji.
- `tw_google_identities`: uhusiano kati ya Google `sub` na TechwareTz user.
- `tw_limits`: counters za rate limiting.

Mahusiano ya akaunti/oda na jobs hutumia `user_id` na `order_id`; schema ya sasa haitangazi foreign-key constraints za SQL. Google Sheet ni nakala ya oda kwa ajili ya kazi za mmiliki, si database kuu ya akaunti.

### Integrations

- **Email/OTP:** PHPMailer hutuma OTP kwa mteja na taarifa za oda kwa mmiliki kupitia SMTP. OTP ni ya tarakimu sita, inahifadhiwa kama hash, inaisha baada ya dakika 10 na ina rate limits.
- **Google sign-in:** OAuth Web application client hutumika kwa kuingia na kujisajili. Production callback ni `https://techwaretz.elimutaifa.co.tz/google-auth.php`.
- **Google Sheets:** hutumia service-account JSON tofauti na OAuth client. JSON huhifadhiwa nje ya public roots; `google_service_account_file` ni absolute filesystem path ya server. Sheet hushirikishwa kwa email ya service account kwa ruhusa ya Editor.
- **Configuration:** `storage/config.php` ina settings binafsi na haipaswi kuwekwa kwenye Git au ZIP ya public files. Setup ya cPanel, SMTP fields na examples ziko [SETUP.md](SETUP.md).

### Faili muhimu

| Faili | Kazi |
| --- | --- |
| `index.html`, `templates.html`, `pricing.html` | Kurasa za huduma, templates na mipango |
| `account.php`, `auth.php`, `google-auth.php` | Akaunti, authentication na Google callback |
| `request.php`, `api.php`, `orders.php` | Fomu ya oda, ku-submit na historia ya oda |
| `admin.php`, `worker.php` | Usimamizi wa oda, retry na delivery jobs |
| `includes/backend.php` | Database connection, schema na core order helpers |
| `includes/verification.php`, `includes/google-completion.php` | OTP za email na kukamilisha Google sign-in |
| `includes/notifications.php` | SMTP, Google Sheets na outbox dispatcher |
| `storage/config.example.php`, `SETUP.md` | Mfano wa settings na maelekezo ya setup |

### Mipaka ya sasa

Password recovery, uploads za wateja, content editor, malipo ya mtandaoni, booking, provisioning ya domain/subdomain na AI generation havijaunganishwa. Kitufe cha AI Generation kimezimwa; templates ni demos za muonekano. Privacy retention ni ya utaratibu wa mmiliki, si automatic deletion. Tazama `SETUP.md` kwa mahitaji ya production na checks.

Includes 50 illustrative templates, sandboxed demos, category filters, English/Swahili, light/dark/system, customer registration/login, browser-local drafts, database-backed orders, customer order history and private-token tracking. PHP 8.2, PDO SQLite (or configured MySQL), cURL, OpenSSL and mbstring are required. A dedicated SQLite database is initialized inside protected storage; no ELIMUTAIFA database is used.

Requests and accounts are database records in storage/techwaretz.sqlite. Apache denies all HTTP access to storage, includes and tests. For any other server, explicitly deny these directories or move storage outside the document root before launch. Never serve with a generic static server exposing storage. Preserved legacy JSON requests can be imported with migrate-legacy.php without queuing messages.

The owner request desk is at admin.php and is locked by default. Set the TECHWARETZ_ADMIN_HASH server environment variable to a password_hash() value generated securely by the owner; never put the password or hash in tracked source. It supports request review and progress updates, CSRF protection, 30-minute inactivity expiry and an IP-based five-attempt/15-minute login limit. There is no default password. One synthetic local QA request was created during verification.

Email and Google Sheets delivery use a retryable database outbox. See SETUP.md for current local readiness and hosting configuration. This version has no uploads, customer content editor, live capacity counter, password recovery or provisioning of customer websites/subdomains. Templates are illustrative style previews. Google Fonts requires internet; system fonts are fallbacks.

Google sign-up/sign-in uses a separate Web application OAuth client, not the Sheets service account. The local credentials are configured and the Google authorization-code exchange and userinfo response were verified on 11 October 2026. The exact local callback is `http://localhost/techwaretz/google-auth.php`; hosting needs its own registered HTTPS callback. Configure the three `google_oauth_*` settings from `storage/config.example.php` without replacing unrelated settings.

Google authentication never requests a TechwareTz password. A previously linked Google `sub` signs into its customer account directly. Login never requires accepting the Privacy Policy again; an unknown Google login offers voluntary signup instead of forcing policy consent. Registration requires accepting the service terms and Privacy Policy before either email signup or starting Google signup. Google signup uses the profile from Google and does not require filling email, name or password in the local form. An existing email account requires a one-time email OTP before its first Google link; email matching alone never grants access or transfers orders. This linking code is separate from order-verification codes, session-bound, hashed, expires after 10 minutes and permits five attempts. A short-lived consent-only completion view remains available for already pending signup flows. New Google users still need the existing email OTP before ordering. Pending Google completion does not authenticate a customer, and can be cancelled. The isolated Google authentication, completion and HTTP tests use synthetic identities and mock email, without reading live configuration or contacting Google.

Local verification on 12 October 2026: the real Google login callback reached the existing-account linking screen, with no visible password field or policy-consent requirement. The account owner received the Google-link OTP and completed it successfully. The browser confirmed a signed-in customer session, a verified email, a consumed linking challenge and no visible authentication form. A separate real sign-out/sign-in repeat was not performed; returning-subject login is covered by isolated tests. Desktop/mobile checks passed for the shared sidebar, static header, Privacy Policy and Contact page, including Kiswahili and dark mode. Eight public pages returned HTTP 200; protected configuration, includes and the fixture router returned 403 to HEAD requests.

`setup-sheets.php` is a CLI-only operator utility for local credential validation, saving an existing service-account JSON path, and checking Sheets metadata access. It never prints keys or customer data and does not initialize the database. See SETUP.md for commands; access checks do not prove successful order delivery. Isolated coverage is in `tests/setup-sheets.php`.

`setup-google-auth.php` imports a separate Web OAuth client JSON into protected `storage/config.php` using an atomic replacement while preserving unrelated configuration values. It requires the exact configured callback to exist in the JSON, exposes only readiness booleans through CLI `--status`, and returns 404 over HTTP. It performs no network, database or email operation; successful import does not verify real Google login. Isolated synthetic coverage is in `tests/setup-google-auth.php`.

Production deployment is hosted on cPanel at `https://techwaretz.elimutaifa.co.tz`; production credentials belong only in the server-side `storage/config.php` or protected environment variables, never in this repository. Ongoing operational work includes database and key backups, review of privacy retention and service terms, rate-limit monitoring, and confirming portfolio asset permissions before publishing new work.

Never commit storage/*.json. Tracking codes are private bearer credentials; only their hashes name stored files. Request tracking exposes only reference, creation time and status, never contact or project details.

## Kurasa tofauti
- `index.html`: mwanzo na takwimu zilizotolewa na mmiliki: blogs 60, websites 15 na mifumo 5. ElimuTaifa ndiyo mradi pekee ulioruhusiwa kuonyeshwa; card ina logo, jina na maelezo mafupi tu. Taarifa za kazi nyingine zinabaki binafsi. Takwimu zimewekwa moja kwa moja kwenye HTML, hazitokani na idadi ya templates au oda. Logo iko `assets/projects/elimutaifa-logo.png`.
- `request.php`: fomu ya mradi inayojitegemea, yenye hatua za kueleza lengo, aina ya website, muonekano, kurasa na huduma, maudhui, muda na mawasiliano. Maswali yanafuata aina ya website iliyochaguliwa; draft inahifadhiwa kwenye kifaa na majibu yanakaguliwa kabla ya kutuma. Login na uthibitisho wa email vinahitajika kutuma oda.
- `templates.html`: templates 50, filters na preview; uchaguzi unaendelea kwenye fomu ya mradi.
- `pricing.html`: Free, Pro na Premium; uchaguzi unaendelea kwenye fomu.
- `ai.html`: AI Generation bado haijaunganishwa. Kitufe cha generation kimezimwa. Wazo linaweza kuhifadhiwa kwenye kifaa au kuhamishiwa kwenye fomu ya mradi; halitumwi kama oda mpaka mteja atume fomu akiwa ameingia.
- `privacy.html`: sera ya faragha inayojitegemea, English/Kiswahili na light/system/dark. Inaeleza akaunti, Google login, OTP, maombi, email/Sheets, browser drafts, retention ya sasa na maombi ya haki kwa `+255715874294` au  `techwaretz@elimutaifa.co.tz`. Ridhaa ya sera inaombwa kwenye usajili mpya pekee; login haiombi tena. Oda bado inahitaji kukubali masharti ya huduma ya mradi. Hii haithibitishi utekelezaji wa taratibu zote za kisheria au delivery ya email hiyo.
- `contact.html`: maombi ya mradi yanaelekea kwenye fomu inayojitegemea; maswali ya faragha yanaelekea kwenye email iliyoidhinishwa hapo juu. Header ya kurasa za wateja inabaki katika document flow, ikiwa na logo, theme na language. Navigation ya Home, Templates, Contact, My account na Privacy iko kwenye sidebar; simu hutumia menu drawer. Pricing na AI bado zinapatikana kama viungo vya ziada.

Request API accepts optional audience, goals, pages, features, integrations, domain, timeline and contentNeeds strings with bounded character lengths. They are stored with the order in its existing JSON record; the wizard also includes their readable summary in Project details for the existing email and Google Sheets delivery. Older clients may omit these fields. The total JSON request body is limited to 64,000 bytes.

Email OTP verification is required before orders, including existing accounts. Six-digit codes expire in 10 minutes, are hashed, single-use, and limited to five verification attempts. Resends: one per minute and five per hour per account/IP. SMTP must be configured; no OTP bypass or browser disclosure exists.

Added six distinct concepts (18 total): Atlas sidebar portfolio, Dispatch editorial magazine, Prism dark bento, Vista photography gallery, Table & Thyme restaurant, Nexus community portal. New card thumbnails use the same static HTML as the full sandboxed preview. Desktop/Mobile controls and in-frame scrolling expose the full layout. Nexus data is illustrative; it has no live dashboard integration.

The catalogue now has 50 styles. Recent additions include editorial blogs, creative portfolios, local businesses and community concepts such as Paper & Ink, Sanaa Studio, Maji Botanics and Mtaa Circle. All previews are illustrative; no payment, booking, clinical or other integration is provided. Search, category filters, count and newest/name/original sorting help browse the catalogue.


Incoming-order and OTP emails now use shared branded HTML cards with plain-text alternatives. All intended order fields are escaped; private bearer codes and internal credentials are excluded. Static synthetic previews are in previews/order-email.html and previews/otp-email.html. Browser layout checks cover desktop and 390px mobile; real inbox delivery/rendering remains unverified. See tests/email-templates.php for isolated rendering checks.
