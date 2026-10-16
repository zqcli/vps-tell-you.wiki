[中文](Providers) · **English**

# Providers

**Purpose**: a "provider" is the company that sells you servers. The app uses a **public Provider Directory** (names, logos, descriptions, websites; currently 88 cloud and VPS providers). It isn't bundled with the app: it is downloaded from GitHub and cached on your device. You can pick from the directory, create your own provider, or leave it unspecified. This page covers choosing, viewing, renaming and deleting providers, updating the directory, and proposing a new provider.

<img src="https://raw.githubusercontent.com/zqcli/vps-tell-you/dev/docs/images/en/providers.png" alt="Providers" width="250"> <img src="https://raw.githubusercontent.com/zqcli/vps-tell-you/dev/docs/images/en/provider-picker.png" alt="Choose a Provider" width="250">

## Concepts

- **Directory provider**: read-only display data from the downloaded directory.
- **My provider**: a provider stored in your ledger. A local provider linked to the directory is created only when you pick a directory provider and save a server. A custom provider has no directory link and shows an initial-letter avatar.
- **Your ledger is the source of truth**: the directory's name, logo, description and website are never written into the ledger. If the directory disappears (offline, cleared), your servers and costs are unaffected; logos just become initial-letter avatars.

## 1. Where to find it

- **Settings › Providers**, or the **Providers** button at the top right of the **Servers** tab, opens the Providers page:
  - **Providers in use**: only providers that have servers (archived ones included), with the server count as the subtitle;
  - **All Providers (total)**: the complete list;
  - if some servers have no provider you'll see "Unspecified provider" with "N servers have no provider assigned.";
  - the **Provider Directory** section is at the bottom (see section 4);
  - `+` at the top right is **Add Provider**.

## 2. Choosing a provider for a server

When adding or editing a server, tap the **Provider** row (see [Servers](Servers-EN) for the full form):

1. In **Choose a Provider**, use the **Search providers** field. Search ignores case, accents and full-width characters, matches Chinese by substring, and checks both Chinese and English names and aliases (for example searching "Bandwagon" or "搬瓦工" finds BandwagonHost).
2. The sections are **In use**, **My providers** and **Directory**. Tap an entry to select it and go back.
3. For a company that isn't in the directory, choose **New Provider…**, or search first and tap **New Provider “name”** at the top.
4. To link nothing, choose **None**.
5. Back in the form, tap **Save**; only then does your choice take effect.

<img src="https://raw.githubusercontent.com/zqcli/vps-tell-you/dev/docs/images/en/add-server.gif" alt="Choosing a provider by search" width="260">

## 3. All Providers and provider details

**All Providers**: a pinned search field; **My providers** (including those linked to the directory) and **Directory** (not added yet); pull down to refresh the directory; `+` at the top right adds one.

Tap any provider to open **Provider Details**:

- **Logo**, name, server count, and a **Directory** or **Custom** badge;
- For directory providers: the **description** (in the app language; falls back to English, then Chinese) and the **Website**. **Tapping the website copies the address** ("Website address copied"); the app has no button that opens a browser;
- **Provider servers**: all of this provider's servers (archived ones are marked); tap one to open its details;
- **Add Server** (with this provider preselected);
- A directory provider you haven't added yet shows "Not added yet. Add it to link your servers to it." Tap **Add Provider** to link it to your ledger.

### Rename and delete (local providers only)

Use **More Actions** at the top right of the provider details:

- **Rename Provider**: 1–80 characters; names can't repeat, ignoring case ("This provider already exists. Select it from the list."). Renaming only changes the name shown on your device; the logo and description still come from the directory, and a later directory rename won't change your local name.
- **Delete Provider** (asks to confirm): **all servers under it are kept** (archived ones too) and simply show as "Unspecified provider"; the old provider text on the server is untouched. A directory provider goes back to the **Directory** list and can be added again.

## 4. Updating the provider directory

Where: the **Provider Directory** section at the bottom of **Settings › Providers**.

- The status row reads `Version N · M providers`; the subtitle shows `Up to date` / `Updated` / `Couldn’t reach GitHub` plus `Checked …`.
- **Check for Updates**: checks right away; a spinner shows while it runs.
- **Update on Launch** (on by default): at launch, if the last **successful** check was more than **12 hours** ago (or there never was one), the app checks silently in the background. With it off, the app goes online only when you check manually.
- **Pull to refresh**: pulling down on **All Providers** runs the same check; a failure shows "Couldn’t reach GitHub".
- **Offline**: the cached copy keeps being used. With no cache the directory is empty and the app shows "The provider directory hasn’t been downloaded yet. When you’re online, choose Check for Updates in Settings > Providers." You can still choose **None** or create providers, and the display of already linked providers is unaffected.
- **Network scope**: only HTTPS GET requests for the public `index.json` and logos, trying GitHub raw first and then the jsDelivr mirror (raw.githubusercontent.com is often unreachable from mainland China). No account, device or ledger information is sent, and your ledger never leaves the device. Logos are verified by SHA-256; files that don't match are discarded.
- The cache is **not part of JSON backups**; the app downloads it again after a restore.

## 5. Proposing a new provider

Directory data lives in the repository's `catalog/` folder. Pull requests that add or correct providers are welcome:

1. Fork the repository and create `catalog/providers/<id>/provider.json` (`<id>` is 2–40 lowercase letters, digits or hyphens, equal to the folder name, and **never changes once published**). Optionally add `logo.png`.
2. Fill in the Chinese and English names, aliases, `kind` (`cloud` or `vps`), `region` (`cn` or `global`), an `https://` website and a one-sentence description (Chinese ≤ 40 characters, English ≤ 120 characters; no prices, plans or reviews).
3. Logo rules: square PNG, **256×256**, **≤ 64 KiB**, transparent or white background, artwork centered with about 12 % margin. If you can't find a clear official logo, **leave it out** (never use a guessed or generated image).
4. Run `python3 tool/build_catalog.py` to validate and regenerate `catalog/index.json`, and commit both. CI runs the `--check` variant.
5. Open a PR against the `dev` branch and state where the assets came from.

The full field table and rules are in [catalog/README.md](https://github.com/zqcli/vps-tell-you/blob/dev/catalog/README.md); the workflow is in [Contributing](Contributing-EN). Names and logos belong to their owners and are used for identification only; submit only assets you have the right to use.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| The logo is missing and only a letter shows | The directory isn't downloaded yet, or the entry has no logo (for example `rfchost`, `cloudsilk`). Go online and choose **Check for Updates**; missing logos are retried on the next check |
| I can't find my provider | Search by alias; if it's still missing, choose **New Provider…** and consider sending a PR |
| It keeps saying "Couldn’t reach GitHub" | Check your network; from mainland China try again later (the jsDelivr mirror is tried automatically) |
| What happens to servers when I delete a provider | All servers are kept and show as "Unspecified provider" |
