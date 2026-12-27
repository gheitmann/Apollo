# Changelog

## 1.2.20.0 - 27 December 2026

- `MyFilms.xml`: further spacing of the Film/Trailer status labels and counts; clean fullscreen screenshots without overlapping dialogs.

## 1.2.19.0 - 27 December 2026

- `MyFilms.xml`: inset list text from the poster thumbnail.


## 1.2.18.0 - 27 December 2026

- `MP-MyTorrents.xml`: the web hint labels (`On your phone, tablet`, `or laptop, open:`, `#MyTorrents.WebAddress`, `all the settings and more`) are hidden while the MyTorrents web page is switched off.
- Package 1.2.18.0 rebuilt with the replaced layout member; MyTorrents window verified in the portable x64 client with the local fixture backend.

## 1.2.17.0 - 27 December 2026

- `ShowTimesGUI.xml` and its three theme copies: the `#st_api_usage` label is hidden while the property is empty or `n/a`.
- Package 1.2.17.0 rebuilt with the replaced layout members; ShowTimes window 7111992 verified in the portable x64 client with the cached fixture schedule.

## 1.2.15.0 - 27 December 2026

- `MyFilms.xml`: added the `<settings><skininterfaceversion>` header (1.0) MyFilms reads on window load; the "skin files should be updated" dialog no longer appears on Apollo.
- Package 1.2.15.0 rebuilt with the replaced layout member.

## 1.2.14.0 - 27 December 2026

- `ClickfinderProgramGuideCategories.xml`: the `#CategorieGroup` label is only visible while the property has a value; the layout no longer prints the literal property name.
- Package 1.2.14.0 rebuilt with the replaced layout member; Highlights window verified in the portable x64 client (0 log errors, 0 missing controls).

## 1.2.13.0 - 27 December 2026

- `HTPCInfo.xml`, `HTPCInfoOverview.xml`, `HTPCInfoGauges.xml`, `HTPCInfoDetails.xml`: sensor rows whose properties are `n/a` and empty TV device, TV client and optical drive rows are hidden by `string.equals()` visibility conditions.
- Package 1.2.13.0 rebuilt with the replaced layout members; HTPCInfo window 7972 verified in the portable x64 client (real CPU/RAM/drive values, 0 log errors, 0 missing controls).

## 1.2.12.0 - 27 December 2026

- `MailTip.xml`: the five footer buttons are wider, so the localized labels (`Löschen/Papierkorb`, `Alle löschen`, `Anhänge speichern`, `Synchronisieren`) are no longer clipped.
- Package 1.2.12.0 rebuilt with the replaced layout member; MailTip window 7970 verified in the portable x64 client (0 log errors, 0 missing controls, labels complete).

## 1.2.11.0 - 26 December 2026

- `myEmulators.xml` uses the shipped `hbar1white.png`; the missing `music_logo.png` reference in `myLyrics.xml` (root and Darkness theme) is commented out.
- Added the five hidden menu textures required by `MyVideoImporter.hiddenmenu.xml`.
- Package 1.2.11.0 (2,518 payload files) rebuilt; x64 verification in the portable client: MyEmulators (7973), MyLyrics (90478), MyFilms (7986), MyVideoImporter windows open with 0 missing textures, 0 missing controls, 0 skin errors.

## 1.2.5.0 - 25 December 2026

- Add the invisible MovingPictures compatibility stub controls (ids 12 loadingImage, 19 searchButton, 20 scanNewMoviesButton) to the Darkness theme layout `skin/Themes/Darkness/movingpictures.xml`, taken from the MovingPictures plugin's own Apollo layout; MovingPictures no longer logs missing control ids.
- Package 1.2.5.0 (2,513 payload files). Sweep after standalone install into both portable 1.39 clients: MovingPictures window 96742 opens on x64 and x86, 0 missing controls, 0 skin errors.

## 1.2.4.0 - 25 December 2026

- Add the invisible MPEIPlugin compatibility stub controls (ids 10 Show Only Stable, 11 Show Only Compatible, 3 Restore Defaults) to `skin/myextensions2.xml`, `skin/myextensions2settings.xml` and the Darkness theme copies; MPEIPlugin no longer logs missing control ids.
- Package 1.2.4.0 (2,513 payload files). Sweep after standalone install into both portable 1.39 clients: MPEIPlugin window 801 opens on x64 and x86, 0 missing controls, 0 skin errors; three plugins still log missing control ids (BingImage, MovingPictures, ShowTimes).

## 1.2.4.0 - 25 December 2026

- Add the FritzBox Feed label control (id 4711, property `headerLabel`) to `skin/FritzManager.xml`, taken from the FritzBox plugin's own Apollo layout; FritzBox no longer logs a missing control id.
- Package 1.2.3.0 (2,513 payload files, indexed with MpeCore). Sweep after standalone install into both portable 1.39 clients: FritzBox window 464554871 opens on x64 and x86, 0 missing controls, 0 skin errors; four plugins still log missing control ids from Apollo's older layouts (BingImage, MovingPictures, MPEIPlugin, ShowTimes).

## 1.2.2.0 - 25 December 2026

- Add the MP-TVSeries compatibility stub controls (`m_Logos_Image`, `m_Episode_Image`, `loadingImage`) to the Darkness theme layout `Themes/Darkness/TVSeries.xml`; MP-TVSeries no longer logs missing control ids.
- Package 1.2.2.0 (2,513 payload files, indexed with MpeCore). Sweep on both portable 1.39 clients: x64 53/56, x86 56/56 plugin windows open (MultiShortcut, MyMenu, Xtreme are the pre-existing x64 sweep failures), 0 skin errors; five plugins still log missing control ids from Apollo's older layouts (BingImage, FritzBox, MovingPictures, MPEIPlugin, ShowTimes).

## 1.2.1.0 - 24 December 2026

- Adopt 399 missing plugin layouts and media from the plugin packages into `skin/`; existing Apollo layouts stay unchanged.
- Append the plugins' invisible compatibility stub controls to `movingpictures.xml` and `TVSeries.xml`.
- Package 1.2.1.0 (2,513 payload files, indexed with MpeCore). Sweep on both portable 1.39 clients: 56/56 plugin windows open, 0 skin errors; six plugins still log missing control ids from Apollo's older layouts (BingImage, FritzBox, MovingPictures, MP-TVSeries, MPEIPlugin, ShowTimes).

## 1.1.0.3 - ALPHA3

- Fix the private installer host reporting MediaPortal 0.0.0.0: initialize the process-local native compatibility context from the selected MediaPortal.exe assembly version. No registry or installed core binary changes.
- Generate packaged ApolloPlugin compatibility metadata from the compiled DLL instead of copying the original 2016 attributes.
- Check native MediaPortal, Skin and Apollo plugin dependencies during setup verification; record the selected client version in diagnostics.
- Add x86/x64 zero-version regression checks and build-time metadata parity validation. Preserve all skin layouts and artwork.


## 1.1.0.2 — ALPHA2

- Remove the dangling TV fullscreen overlay texture reference from an unused offscreen decoration. No replacement artwork or OSD layout changes.
- Extend the regular local smoke test to populated EPG navigation and recorded-TV icon view.
- Install MyLyrics 2.2.1.288 and mvCentral 1.0.8.453 locally after static API review; third-party binaries remain outside the skin package.
- Repair the separate synthetic music fixture lookup tables and MediaPortal multi-value tag encoding. No personal database is packaged.
- Document confirmed x86-only dependencies in the reviewed AirPlayer, BrowseTheWeb and TVWishList packages instead of loading them into the local x64 client.


## 1.1.0.1 â€” local ALPHA1 (from original 1.1.0.0)

- Target MediaPortal 1.39 x86 while preserving Apollo artwork, tiles and themes.
- Rebuild Apollo support for configured paths, robust tile initialization and
  settings backup without hard-coded ProgramData paths or shutdown exceptions.
- Repair malformed tile-editor XML and the unresolved MusicInfoHandler import.
- Expose missing native video, slideshow OSD, actor-fetch and key-timeout options
  using the existing Apollo style and current translated MediaPortal labels.
- Hide unset user-name captions instead of showing property tokens.
- Repair the font archive mapping and retain skin-local fonts.
- Stop replacing global English strings and bundled legacy third-party plugins.
- Preserve existing skin settings during native file replacement; add a
  single-file EXE launcher with backup/restore and guarded presentation fixes.

Regular local installation and the scoped movie-navigation/playback/exit smoke
test passed. Full interactive upgrade and remaining integrations are unverified.
See VALIDATION.md; this experimental release is not full runtime certification.

- Rebuilt support plugin as AnyCPU and added architecture-selected installer launchers for the regular local test installation.
- Published source and maintenance guidance; local plugin/service coverage remains tracked separately.
