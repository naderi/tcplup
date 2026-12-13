# TCplup

**English** | [Deutsch](README.de.md)

An updater for [Total Commander](https://www.ghisler.com) plugins. It reads the list of your plugins, looks for newer versions on [totalcmd.net](https://totalcmd.net), [ghisler.com](https://www.ghisler.com/plugins.htm) or GitHub, and downloads and installs them – one click for all of them.

![TCplup listing the plugins of a Total Commander installation, with the options panel rolled out](docs/screenshot.png)

## Download

**[Latest release](https://github.com/naderi/tcplup/releases/latest)** – download `TCplup.exe` and run it. No installation needed. `TCplup.zip` holds the same exe plus the `Languages` folder (with the template `Template.lng`) for your own or corrected translations.

- Or with [Scoop](https://scoop.sh):

  ```powershell
  scoop bucket add naderi https://github.com/naderi/scoop-bucket
  scoop install naderi/tcplup
  ```

**Requirements:** Windows 10 or 11 with .NET Framework 4.5 or later (preinstalled on Windows 10/11), Total Commander 32 or 64 bit (installed or portable).

## How it works

1. **Plugin list.** TCplup finds Total Commander's `wincmd.ini` (environment of a portable installation, running Total Commander, registry, common folders – or choose it with *Change…*). *Plugin list* decides what is checked:
   - **Installed plugins (wincmd.ini)** – the plugins Total Commander has registered (also when the section is moved to another file with `RedirectSection`, as `wincmd_plugins.ini` does).
   - **All plugins in the plugin folder** – every plugin found in the plugin folder, registered or not.
2. **Installed version.** Read from the plugin's file version; if it has none, from `pluginst.inf`, then from the readme of the plugin. After TCplup installs an update it remembers the version, as long as the plugin files stay untouched.
3. **Latest version.** From a source. The *Update mode* decides where plugins without a source of their own are looked up:
   - **Automatic** – [totalcmd.net](https://totalcmd.net) first (`https://totalcmd.net/plugins/<name>`), then the plugin tables of [ghisler.com](https://www.ghisler.com/plugins.htm).
   - **totalcmd.net** or **ghisler.com** – only that one.

   The name is found from the plugin's folder and file names (on totalcmd.net with the site's search as a fallback); a page that clearly belongs to another plugin is ignored. A source can also be set **per plugin** (right-click → *Set source…*): a **GitHub repository** (`owner/repo` or its address – the latest release is used), a totalcmd.net page or ghisler.com. A GitHub repository without any release is accepted too (the page can be opened, but no updates come from it). A source set that way always comes first, in every mode. Empty input goes back to automatic.
4. **Update.** The archive is downloaded, its SHA-256 checksum is verified when the source gives one (totalcmd.net, GitHub), and the files are copied into the plugin's folder.

## Using it

| Element | What it does |
|---|---|
| **Plugins** list | Each row shows the date of the plugin's newest file in the column **Last update**. A note of your own stands in italics next to the name. The switch above the list shows the plugins **Grouped** by type – **Lister**, **Content**, **Packer** and **File system** plugins – or as one list sorted **A–Z**. Plugins with an update come first in both views. In the grouped view, click a group header (or press Left/Right or Space on it) to collapse or expand it; the header shows the number of plugins and of updates. **Orange** = update available (ticked by default), **green** = up to date, **grey** = unknown or no source found. Click the box (or press Space) to tick or untick a plugin. Select several plugins with Ctrl and Shift. |
| Checkbox above the list | Ticks and unticks many plugins at once. Each click moves on: **select the updates**, then **select all**, then **clear the selection**; the box shows what is ticked right now (empty, a dash for some, a check mark for all) and the text next to it says what the next click does. It acts on the plugins that are shown, so with a search or a switched-off filter only on those. |
| **Search** (above the list) | Filters the list while you type, by name, file name, type, source or note; several words must all match. Collapsed groups are shown open while you search. `Ctrl+F` jumps to the field, `Esc` empties it. |
| **Filters** (next to the switch) | Check boxes *Updates*, *Up to date* and *Unknown* and the menu **User defined**: *Check/Uncheck all* switches every entry of the menu on or off at once, *Ignored*, *Skipped* and *Marked as updated* are your own actions (see below), and *GitHub repository* and *totalcmd.net page* show or hide plugins by the source they get their updates from – handy to review which plugins depend on GitHub. All are on by default; untick one to hide those plugins. Your choice is remembered across restarts. In the list, plugins with an action of yours carry a colored note: *ignored*, *skipped*, *marked as updated*. |
| **Check** | Reads the plugins from disk again (so plugins updated outside of TCplup are noticed) and looks for updates for all of them. While something runs, the button reads **Cancel**. |
| **Update (n)** | Installs the ticked plugins. Only those that the search and the filters show count; hidden ones keep their tick and are left alone. |
| **Download (n)** | Saves the archives of the ticked (and shown) plugins in the download folder and leaves the installed plugins untouched. |
| **Options** (bottom left) | Rolls out the settings panel to the right of the list, or hides it; the window grows or shrinks by its width, and TCplup remembers the state. The settings are grouped into **Total Commander** (`wincmd.ini`, *Plugin list*), **Updates** (*Update mode*, *Check for updates on start*, *Not more often than*, *Force update*, *GitHub token*), **Files** (*Download folder*, *Keep downloaded archives*, *Copy only the files matching this Total Commander*, *Update only files that already exist*, *Delete unused 32/64-bit files*) and **General** (*Appearance*, *Interface language*, *Highlight “Download” instead of “Update”*). |
| **Plugin list** | Installed plugins or all plugins in the plugin folder. |
| **Update mode** | Automatic (totalcmd.net, then ghisler.com), only totalcmd.net or only ghisler.com. |
| **Check for updates on start** | Looks for updates when TCplup starts (it never installs on its own). |
| **Not more often than** | *At every start* (default) or 1, 3, 6, 12, 24, 72 or 168 hours: the check at start is skipped when the last check is more recent. The **Check** button always asks. |
| **Keep downloaded archives** | Keeps the downloaded archives in the download folder, under the name the server gives them; when the version is not in that name it is appended (`eReader.zip` becomes `eReader_1.2.3.zip`, `ereader123.7z` becomes `ereader_1.2.3.7z`). |
| **Force update (reinstall even if up to date)** | Offers every plugin that has a download as an update (ticked), so the current version is installed again. |
| **Copy only the files matching this Total Commander (32 / 64 bit)** | Of a 32/64-bit pair (`x.wfx` and `x.wfx64`) an installation or update copies only the file your Total Commander loads. |
| **Update only files that already exist** | An update replaces only the files that are in the plugin folder; files you deleted (other languages, help, license, `pluginst.inf` …) are not copied again. |
| **Delete unused 32/64-bit files** | *Clean up* moves the file of a 32/64-bit pair that your Total Commander never loads to the recycle bin, in all plugin folders (after asking). |
| **Appearance** | Four icons: **Follow Windows**, **Light**, **Dark** and **Follow TC** (the dark mode setting of Total Commander; when that follows Windows, Windows decides). |
| **Download folder** | Where kept and downloaded archives go. Default: the folder `downloads` next to TCplup; choose another one with *Change…*. In `TCplup.json` the path may hold variables, for example `%$Downloads%` or `%COMMANDER_PATH%`. |
| **GitHub token** | Optional personal access token for the GitHub API (no permissions needed). With it GitHub allows 5,000 instead of 60 requests per hour – useful with many GitHub sources. TCplup also uses it when it looks for its own updates. The line shows the state: *No token*, *Active* with the requests left this hour, or *Rejected by GitHub* (enter a new token). A token that GitHub rejects is not used any more, and TCplup goes on without it as before. The token is stored encrypted for your Windows account (it cannot be read on another PC or by another user). A token in the environment variable `GITHUB_TOKEN` or `GH_TOKEN` takes precedence – handy when Total Commander is carried between PCs. Leave the field empty to remove the saved token. |
| **Highlight “Download” instead of “Update”** | Makes **Download** the highlighted button at the right edge – for those who rather save the archives than install them. Off by default. |
| **ⓘ** (bottom left) | About window with version, developer, website and program updates. |

Right-click a plugin (or the selected plugins) for **Update** – installs it right away –, **Force update** (reinstalls it also when it is up to date), **Mark as updated** (for a plugin you updated by hand: the offered version counts as installed; for a plugin whose files carry no version it reads **Take current version from the source**), *Open source page*, *Open plugin folder* (in the running Total Commander, otherwise in Explorer), *Set source…*, **Note…** (a short remark shown next to the name), *Skip this version* (only this version is hidden) and **Ignore this plugin (never update)**. An ignored plugin stays in the list, dimmed and marked *ignored*; it is not checked, not ticked and not updated until you choose *Stop ignoring this plugin*. Each of these actions can be undone in the same menu (*Stop skipping this version*, *Remove "updated" mark*), and the **User defined** filter shows which plugins you applied them to. **Extras** has *Read plugins again* (F5), *Choose Total Commander configuration…*, *Open plugin folder*, **Export plugin list (.md)…** (Ctrl+E: the plugins the search and the filters show, as Markdown tables with installed and available version, status, source link and your notes; a window first lets you choose the columns and the sort order), *Select all updates* / *Clear selection* and *Expand all groups* / *Collapse all groups*.

TCplup remembers the position and size of its window. The program appears in German when Windows is set to German, otherwise in English. It follows the light or dark Windows theme (or the Total Commander setting, see *Appearance*) and the accent color.

## Silent update from the command line

`TCplup.exe --autoupdate` runs without a window: it reads the plugin list, looks for new versions and installs every outdated plugin, using the options saved in `TCplup.json` (plugin list, update mode, …; `"downloadOnly": true` in that file makes it download without installing), then quits. Ignored and skipped plugins are left alone, and *Force update* is not applied. Meant for scheduled tasks or scripts (Task Scheduler, Chocolatey/Scoop update scripts). The exit code is `0` when all went well, `1` when a plugin failed and `2` when no Total Commander configuration was found.

## Good to know

- **Total Commander can keep running.** A plugin that is in use cannot be overwritten, so TCplup renames the old file (`*.tcplup-old`) and puts the new one in its place; the old files are deleted at the next start. Restart Total Commander to load the new versions.
- **One folder, one entry.** A plugin that `wincmd.ini` lists under two spellings of the same folder (junction, substituted drive …) is shown once. Real copies in different folders stay separate and show their folder.
- **Your settings stay.** Existing `.ini` files in the plugin folder are never overwritten.
- **Safe install.** Archives with paths outside the plugin folder are rejected, a failed install is rolled back, and a download whose checksum does not match is not installed.
- **Version numbers are compared, not guessed.** `2.2.3` and `2.23`, or `2.0.0.4` and `2.04`, count as the same version. A page that is older than the installed files is not offered as an update.
- ZIP archives are installed directly (a ZIP that Windows cannot unpack, e.g. with Deflate64, is unpacked with 7-Zip if it is installed). For **7z** and **RAR** archives (some plugins are published that way) TCplup needs [7-Zip](https://www.7-zip.org) (found in `PATH`, in Program Files or in Scoop); without it the plugin shows *7-Zip is needed for this archive*.
- Not every entry on ghisler.com links straight to an archive. TCplup follows links to a GitHub releases page (it then uses the latest release) and to a download page (it takes the first ZIP, 7z or RAR linked there). Names are matched without a trailing "plugin" or "plug", so `sftpplug` finds *SFTP* and `cloudplugin` finds *Cloud*.
- Plugins without a source show *no source found*. A plugin that was not found is searched again after 7 days, or at once when its name shows up in the newest-plugins list of totalcmd.net. Plugins that live on GitHub (or another site) can be given their source by hand. GitHub allows 60 requests per hour without a login, which is plenty for a few plugins; with many GitHub sources enter a *GitHub token* in the options (5,000 requests per hour).

## Program updates

TCplup updates itself from its GitHub releases: once a day (switch it off in the about window) and on demand; an orange dot on the ⓘ button shows that an update exists. The download is installed only if its signature verifies. With Scoop, TCplup only points to `scoop update tcplup`.

## Languages

TCplup speaks English, German, Spanish, French, Russian, Ukrainian, Chinese (Simplified), Hindi, Portuguese, Danish, Persian and Italian. It follows the Windows display language; to pick another one, use *Options* → *Interface language* or set `"language"` in `TCplup.json` (for example `Persian` or `fa`; `auto` follows Windows, `tc` follows Total Commander's own language – also the entry *Like Total Commander*).

The texts are built into `TCplup.exe`; a plain `.lng` file in a `Languages` folder next to it overrides them or adds a language. The template `Template.lng` for a new language is attached to every release.

Corrections and new translations from native speakers are very welcome – please send them as an [issue](https://github.com/naderi/tcplup/issues) on this repository.

## License

Freeware – free to use, but **not for sale**. See [LICENSE](LICENSE).

## Support

If TCplup saves you time, you can support its development on Ko‑fi. ☕

<a href='https://ko-fi.com/N7N123QIX0' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://storage.ko-fi.com/cdn/kofi2.png?v=6' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>

---

© 2026 [Ali Naderi](https://github.com/naderi) · [digitalent.dev](https://digitalent.dev/en/)
