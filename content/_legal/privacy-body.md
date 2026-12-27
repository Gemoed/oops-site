<p class="oops-legal-meta"><strong>Effective Date:</strong> December 21, 2026 · <strong>Last Updated:</strong> December 27, 2026<br><strong>Contact:</strong> <a href="mailto:oopsbrowser@proton.me">oopsbrowser@proton.me</a></p>

Most privacy policies are written to make you stop reading by paragraph two. This one isn't. Below is a straight answer on what Oops keeps on your phone, what leaves it, and where you can shut things off. It covers both the Oops Android browser and the website at `https://oops-browser.github.io/oops-site/`.

## 1. The Short Version {#privacy-summary}

- **No accounts.** No sign-up, login, profile, or subscription.
- **No ads, no profiling, no selling your data.** Oops does not run ad networks, third-party analytics SDKs, or behavioral trackers, and does not sell or share personal information.
- **Your browsing stays on your phone.** Open tabs, history, bookmarks, settings, and downloads live in app-private storage on your device — not on our servers.
- **Cloud backup is off.** Android cloud backup and device-to-device transfer are disabled by default for Oops.
- **You talk directly to the web.** Oops is not a VPN or proxy. Websites and search engines see requests directly from your device.
- **Minimal anonymous app stats (release builds only).** Official release builds send six narrow types of anonymous technical and usage counts by default so we know if the app is crashing or breaking. You can turn that off in Settings (Section 5).

## 2. What We Don't Collect {#privacy-no-collection}

Because there are no accounts and no central browsing vault, we don't have your browsing life sitting in a database somewhere. Specifically:

- No browsing history, visited URLs, page titles, or search queries.
- No cross-site behavioral profiles or tracking across other apps.
- No targeted ads and no data-broker sharing or sales.
- No third-party analytics, advertising, or crash-reporting SDKs inside the app.
- No cookies, analytics scripts, tracking pixels, or third-party trackers on this website.
- No email, phone number, or account required to download or use Oops.

## 3. What Stays on Your Phone {#privacy-local-storage}

Everything Oops needs to behave like a browser is stored locally in the app's private storage on your Android device:

- Open tabs and tab previews
- Browsing history and recent searches
- Bookmarks and archived tabs
- Downloads and download records
- Preferences and settings
- Per-site permissions you grant (like camera, microphone, or location)
- State for the built-in extensions (uBlock Origin and Dark Reader)

**Android cloud backup and device transfer are turned off by default**, so Oops does not copy this data into Google cloud backups or transfer it to another phone through Android backup services.

## 4. Connections Your Phone Makes Directly {#privacy-network}

A browser still has to talk to the internet to load pages. Those requests go straight from your device to the destination — not through our servers.

| Where it goes | What gets sent | Why |
| --- | --- | --- |
| Websites you visit | Standard web request details like your IP address, requested URL, and browser headers | To load the pages, images, scripts, and media you asked for |
| Your chosen search engine | Your search query and standard request details | To fetch search results and live suggestions from Google, DuckDuckGo, Kagi, Brave, or whichever custom URL you set |
| Shortcut (`!bang`) catalog (`https://services.helium.imput.net/bangs.json`) | A plain, anonymous request with no account identifier | To keep `!bang` shortcuts up to date (not hosted or run by us) |
| Favicons and page resources | Requests to the sites you visit and their hosts | To show site icons, styles, and media |
| Built-in extension updates and filter lists | Standard update requests configured by uBlock Origin and Dark Reader | To keep ad-blocking lists and dark-mode rules current |
| GitHub Releases (signed stable builds only) | Standard HTTPS request checking for a newer official release | To check for app updates. Alpha builds do not auto-update from prereleases |

Each outside service handles those requests under its own privacy policy. We don't run those services, can't control what they do, and don't receive a copy of your browsing from them.

## 5. Anonymous Usage & Technical Data (Release Builds) {#privacy-telemetry}

Like Firefox, official **release** builds of Oops (including GitHub Releases alpha builds) send a small set of anonymous technical and usage counts by default so we can spot crashes and tell whether features actually work. Debug and benchmark builds never send them.

- **What is sent:** only six fixed event types:
  - `app_launched` (whether the last session ended cleanly or not)
  - `perf_launch` (how long the app took to draw its first screen)
  - `app_crashed` (how long a session ran before ending unexpectedly)
  - `app_background_evicted` (how long a backgrounded session lasted before Android closed it)
  - `telemetry_preference_toggled` (only when you switch this setting *on*, and whether from Settings or onboarding)
  - `usage_counts` (daily totals for a fixed list of basic actions such as tabs opened, searches submitted — counts only, never the text — downloads saved/failed/cancelled, archive or find-in-page opened, clearing browsing data, pull-to-refresh timeouts, finishing onboarding, skipped favicons, which settings pane was opened, and which protection toggle was changed — never the value you picked)
- **What travels with each event:** a random per-install ID (not tied to you or your phone hardware), a random per-launch session ID, a unique event ID, app version and build number, Android version, and an environment label (`dev`, `test`, or `production`).
- **What is never sent:** URLs, domains, page titles, search or autocomplete text, browsing history, bookmarks, clipboard contents, forms, passwords, downloaded file names or paths, site permissions, account info, advertising IDs, hardware serials, location, or **anything** from private tabs.
- **Where it goes and how long it stays:** events go over HTTPS directly to an insert-only Supabase table. The key shipped with the app can only insert schema-checked rows — it cannot read, edit, or delete data. IP addresses are not stored in the event rows, though like any request sent over the internet, network metadata (such as your IP address) passes through hosting infrastructure during delivery. Raw event rows are automatically purged after **180 days**.
- **How to turn it off:** open **Settings → Privacy & security → Data collection → Usage and technical data** and toggle it off. That clears any queued events immediately, stops future collection and uploads, and sends nothing when you flip it off. Clearing app data or reinstalling resets the setting back to its default and creates a new random install ID.

## 6. Optional Phone Permissions {#privacy-permissions}

Oops only asks for Android permissions when a feature or website needs them. You can deny or revoke them anytime in Android settings, and site prompts stay per site.

- **Camera, Microphone, Location:** only asked when a website requests access (or when you tap voice search for the microphone), and only granted if you approve it.
- **Notifications:** used when downloads or similar features need to show progress.
- **Clipboard:** read or written only when you actually copy or paste.
- **Voice search:** handed off to your phone's built-in speech recognizer, under that provider's own privacy policy.
- **Private-mode screenshot alert:** Oops uses Android's screenshot-detection hook strictly to show a local warning inside private tabs. No screenshot image is captured, saved, or sent anywhere.

## 7. This Website {#privacy-website}

This site is plain static HTML hosted on GitHub Pages. It sets no cookies, loads no external font CDNs, embeds no third-party widgets, runs no analytics, and does not write to `localStorage` or `sessionStorage`.

When the home page loads, your browser makes one public request to `api.github.com` so the **Download app** button points straight at the newest APK. That request goes directly to GitHub with standard request metadata (like your IP address and browser headers). We add no identifier to it and don't see it. If it fails, the button falls back to the GitHub Releases page.

GitHub Pages may log standard server access details (such as IP addresses, timestamps, and user agents) to keep the site running and secure. Those logs fall under the [GitHub General Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## 8. Emails & Public Bug Reports {#privacy-communications}

If you email [oopsbrowser@proton.me](mailto:oopsbrowser@proton.me), we use your address and message only to reply and help sort out whatever you wrote about. Proton hosts that inbox.

If you open an issue on GitHub, your username and everything you post are public. **Please don't put passwords, tokens, sensitive personal details, or private URLs in public issues.**

## 9. Retention, Deletion & Your Rights {#privacy-rights}

We don't run accounts or hold your browsing history, so there is no profile sitting on a server waiting to be exported or wiped.

- **On your phone:** use **Clear browsing data** in Oops or simply uninstall the app. That removes its local data permanently, and because cloud backup is off by default, we don't have a copy.
- **Anonymous app stats:** raw event rows are automatically deleted after 180 days. Because install IDs are random and unlinked to your name or email, we can't pick out a specific person's rows to export or delete individually — turning off the toggle stops sending new ones immediately.
- **Emails:** write to [oopsbrowser@proton.me](mailto:oopsbrowser@proton.me) if you'd like past email correspondence deleted. We'll remove anything we no longer need to handle your request or meet a legal obligation.
- **Your privacy rights:** depending on where you live, laws may give you rights to access, correct, delete, restrict, or object to how personal information is handled, or to contact your local data-protection authority. You can always email us with questions or requests and we'll respond honestly about what we do (and mostly don't) hold.

## 10. Do Not Track & Global Privacy Signals {#privacy-dnt}

We don't track you across the web and don't sell or share your personal information — whether or not your device sends a Do Not Track or Global Privacy Control signal.

## 11. Children's Privacy {#privacy-children}

Oops isn't aimed at children under 13, or under 18 where local law sets a higher threshold (including India). There are no accounts, and we don't knowingly collect personal information from children. If a child has emailed personal information to [oopsbrowser@proton.me](mailto:oopsbrowser@proton.me), let us know and we'll delete it.

## 12. Security & Honest Limits {#privacy-security}

Oops ships with practical protections turned on by default — upgraded HTTPS connections where supported, tracking protection, isolated private tabs, optional private screenshot blocking, Android's app sandbox, disabled cloud backups, and no third-party tracking SDKs.

That said, no browser or internet connection is 100% immune to risk. Websites you visit, your network, and your phone's operating system all carry their own risks. Keep your phone updated, use a screen lock, and be careful what you type into sites you don't trust.

## 13. International Transfers {#privacy-international}

We don't run a central browsing server that moves your history around the world. Outside services you choose to use (websites, search engines, the `!bang` catalog, extension update hosts, and GitHub) operate wherever their servers live under their own policies. Email sent to [oopsbrowser@proton.me](mailto:oopsbrowser@proton.me) is handled by Proton where Proton operates, and anonymous technical event rows described in Section 5 may be stored on Supabase infrastructure outside your country.

## 14. Updates & Contact {#privacy-updates}

If Oops changes in a way that affects privacy, or the law changes, we'll update this page and bump the **Last Updated** date at the top. Continuing to use Oops or this website after an update means the revised policy applies going forward.

Questions or requests? Email [oopsbrowser@proton.me](mailto:oopsbrowser@proton.me). The source code is open on [GitHub](https://github.com/oops-browser/oops).
