# Apollo for MediaPortal 1.39

## Original project

- Original repository: https://www.team-mediaportal.com/extensions/skins/widescreen/apollo
- Original author(s): Wizard123 and YSMP
- Licence: GNU General Public License (per the original extension listing).
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

An original-design compatibility update of Apollo 1.1.0.0 by Wizard123 and YSMP.

The 1080p tile interface, artwork and existing themes are preserved. No new images

or redesign are included. The source package was released on 15 March 2016.



## 1.2.5.0



[Download the skin package and checksum](https://github.com/gheitmann/Apollo/releases/tag/v1.2.5.0).



Install `dist/Apollo-1.2.5.0-MP139.mpe1` with MediaPortal Extension Installer.

Close MediaPortal first. The package installs the Apollo skin plus the

`ApolloPlugin.dll` process plugin. The earlier single-file setup remains

available at [v1.1.0-alpha.3](https://github.com/gheitmann/Apollo/releases/tag/v1.1.0-alpha.3).

Source is maintained at https://github.com/gheitmann/Apollo.



### 1.2.5.0 changes



- The Darkness theme layout `skin/Themes/Darkness/movingpictures.xml` carries

  the invisible MovingPictures compatibility stub controls (ids 12 loadingImage,

  19 searchButton, 20 scanNewMoviesButton) that the plugin layout defines; the

  root `movingpictures.xml` already had them. MovingPictures no longer logs

  missing control ids for Apollo.

- Package 1.2.5.0 ships the same 2,513 payload files as 1.2.4.0. Sweep after

  standalone install into both portable 1.39 clients: MovingPictures window

  96742 opens on x64 and x86, 0 missing controls, 0 skin errors.



## 1.2.4.0



[Download the skin package and checksum](https://github.com/gheitmann/Apollo/releases/tag/v1.2.4.0).



Install `dist/Apollo-1.2.4.0-MP139.mpe1` with MediaPortal Extension Installer.

Close MediaPortal first. The package installs the Apollo skin plus the

`ApolloPlugin.dll` process plugin. The earlier single-file setup remains

available at [v1.1.0-alpha.3](https://github.com/gheitmann/Apollo/releases/tag/v1.1.0-alpha.3).

Source is maintained at https://github.com/gheitmann/Apollo.



### 1.2.4.0 changes



- `skin/myextensions2.xml`, `skin/myextensions2settings.xml` and the Darkness

  theme copies carry the invisible MPEIPlugin compatibility stub controls

  (ids 10 Show Only Stable, 11 Show Only Compatible, 3 Restore Defaults).

  MPEIPlugin no longer logs missing control ids for Apollo. Package 1.2.4.0

  ships the same 2,513 payload files as 1.2.3.0. Sweep after standalone install

  into both portable 1.39 clients: MPEIPlugin window 801 opens on x64 and x86,

  0 missing controls, 0 skin errors. Three plugins still look up controls that

  Apollo's older layouts do not define (BingImage, MovingPictures, ShowTimes).



## 1.2.3.0



[Download the skin package and checksum](https://github.com/gheitmann/Apollo/releases/tag/v1.2.3.0).



Install `dist/Apollo-1.2.3.0-MP139.mpe1` with MediaPortal Extension Installer.

Close MediaPortal first. The package installs the Apollo skin plus the

`ApolloPlugin.dll` process plugin. The earlier single-file setup remains

available at [v1.1.0-alpha.3](https://github.com/gheitmann/Apollo/releases/tag/v1.1.0-alpha.3).

Source is maintained at https://github.com/gheitmann/Apollo.



## 1.2.3.0 changes



- `skin/FritzManager.xml` now carries the FritzBox Feed label control (id 4711,

  property `headerLabel`) that the FritzBox plugin layout defines; the rest of

  the layout is unchanged. FritzBox no longer logs a missing control id for

  Apollo.

- Package 1.2.3.0 ships the same 2,513 payload files as 1.2.2.0. Sweep after

  standalone install into both portable 1.39 clients: FritzBox window 464554871

  opens on x64 and x86, 0 missing controls, 0 skin errors. Four plugins still

  look up controls that Apollo's older layouts do not define (BingImage,

  MovingPictures, MPEIPlugin, ShowTimes); their packages keep their own layouts

  until the Apollo layouts are updated.



## 1.2.2.0



[Download the skin package and checksum](https://github.com/gheitmann/Apollo/releases/tag/v1.2.2.0).



Install `dist/Apollo-1.2.2.0-MP139.mpe1` with MediaPortal Extension Installer.

Close MediaPortal first. The package installs the Apollo skin plus the

`ApolloPlugin.dll` process plugin. The earlier single-file setup remains

available at [v1.1.0-alpha.3](https://github.com/gheitmann/Apollo/releases/tag/v1.1.0-alpha.3).

Source is maintained at https://github.com/gheitmann/Apollo.



### 1.2.2.0 changes



- The Darkness theme layout `skin/Themes/Darkness/TVSeries.xml` now carries the

  MP-TVSeries compatibility stub controls (`m_Logos_Image`, `m_Episode_Image`,

  `loadingImage`) that the plugin layout defines; the rest of the theme layout is

  unchanged. MP-TVSeries no longer logs missing control ids for Apollo.

- Package 1.2.2.0 ships the same 2,513 payload files as 1.2.1.0. Sweep on both

  portable 1.39 clients: x64 53/56 and x86 56/56 plugin windows open (the three

  pre-existing sweep failures MultiShortcut, MyMenu, Xtreme), 0 skin errors. Five

  plugins still look up controls that Apollo's older layouts do not define

  (BingImage, FritzBox, MovingPictures, MPEIPlugin, ShowTimes); their packages keep

  their own layouts until the Apollo layouts are updated.



### 1.2.1.0 changes



- Adopted 399 missing plugin layouts and media from the plugin packages into

  `skin/` (VeraControl, MyPipes, Frustration, ClickfinderProgramGuide, MyFilms,

  MySports, MyHexxagon, MyVideoImporter, MP-TVSeries, Trakt, MovingPictures and

  further plugins). Existing Apollo layouts are kept unchanged.

- Appended the plugins' invisible compatibility stub controls to

  `movingpictures.xml` and `TVSeries.xml`; the rest of both layouts is unchanged.

- Package 1.2.1.0 ships 2,513 payload files. Sweep on both portable 1.39 clients:

  56/56 plugin windows open, 0 skin errors. Six plugins still look up controls

  that Apollo's older layouts do not define (BingImage, FritzBox, MovingPictures,

  MP-TVSeries, MPEIPlugin, ShowTimes); their packages keep their own layouts

  until the Apollo layouts are updated.



## Installer (ALPHA3, unchanged)



The setup embeds all skin files and its launcher in one EXE. Its presentation

adapter works on a private copy of the installed MPE assembly; no MediaPortal

core binary is distributed or replaced. Other client versions receive a

compatibility warning rather than being rejected by their version number alone.

The support plugin is AnyCPU; thin installer launchers select the installed client

architecture. x86 remains the compatibility target; local UI testing uses the

existing x64 installation. This is not full x64 certification.



## Changes from the original 1.1.0.0



- Rebuilt the small Apollo support plugin for current MediaPortal interfaces.

  It uses the configured directories, initializes tile lists and backs up settings

  only when Apollo is selected. Filesystem failures are logged without preventing

  application shutdown.

- Corrected two malformed, currently commented-out tile-editor XML variants and

  removed a missing optional MusicInfoHandler include.

- Added native renderer/audio, slideshow OSD, actor-fetch and key-timeout settings

  using Apollo controls. Existing layouts and control bindings are retained.

- Suppressed raw user-caption placeholders when the support plugin is disabled.

- Reconciled the incorrect font archive reference. Fonts remain inside the skin.

- Removed replacement of MediaPortal's global English language file and removed

  the old third-party plugin/restore executable payloads. Existing plugin versions

  are not downgraded by this skin package.

- Preserved existing `SkinSettings.xml` on file replacement; the EXE launcher

  also backs it up and restores it across the native upgrade operation.

- Reused the reviewed installer filename-repaint and progress presentation fixes.



## Optional plugins



Use current x86-compatible versions of the plugins you need. The original skin

supports Moving Pictures, MP-TVSeries, Latest Media Handler, Fanart Handler and

other integrations; these third-party plugins are not bundled or repaired by

this package. Some tile content requires those plugins and populated databases.

Keep third-party or MediaPortal core troubleshooting separate from skin changes.



## Build and validation



See [validation](docs/VALIDATION.md) for actual checks and remaining limits.

`tools/build.ps1` compiles against a supplied MediaPortal x86 client.

`tools/migrate.py` applies the recorded XML/package transformations to the extracted

original, `tools/audit.py` checks native control bindings, and `tools/package.py`

builds and byte-checks the MPE1 and private setup bundle. Installer sources reuse

the Backdrop implementation with Apollo names and architecture selection.



The local runtime and synthetic fixtures are outside this source folder. No

personal MediaPortal configuration, databases, logs or test media are packaged.



## Attribution



Original skin and plugin: **Wizard123 and YSMP**. Apollo is listed under the

GNU General Public License in the official MediaPortal catalogue:

https://www.team-mediaportal.com/extensions/widescreen/apollo



Retained artwork and third-party names belong to their respective authors.

The independent Mono.Cecil installer dependency includes its MIT license in

the private setup bundle. Compatibility changes and generated assembly source

are supplied here for review.



## ShowTimes layout (1.2.6.0)



The skin now owns the ShowTimes layout: `skin/ShowTimesGUI.xml` and the Darkness, Fanart and default theme copies carries the per-skin layout ShowTimes 1.5.19 shipped, moved into the skin package (Apollo and Backdrop also carry the five invisible legacy placeholder controls 23, 40-43 from the plugin's Generic layout). The older skin layout lacked the controls the plugin binds (listcontrol 50, headerLabel 51, detailsText 52, statusLabel 53, posterImage 55, fanartImage 56). ShowTimes 1.5.20 no longer ships skin files.



Package 1.2.6.0 rebuilt with the new layout (same payload file set). P4 sweep after standalone install into both portable clients: ShowTimes window 7111992 opens on x64 and x86, 0 missing controls, 0 log errors, 0 skin errors (logs/sweep-showtimes-fix-x64.log, logs/sweep-showtimes-fix-x86.log).



## MyFilms layout (1.2.7.0)



The skin carries the controls the MyFilms plugin binds (MyFilmsGUI.MyFilms [SkinControl] ids): `skin/MyFilms.xml` now has compat stub 2080 typed animation (GUIAnimation) instead of image, which MediaPortal logged as a type conversion error on window load. The stubs are 1x1 at -10,-10, visible no; no design changes. MyFilms 6.1.5.1 no longer ships skin files.



Package 1.2.7.0 rebuilt with the replaced layout member(s) (skin/MyFilms.xml); bytes otherwise identical to the previous package. P4 sweep after standalone install into both portable clients: MyFilms window 7986 opens on x64 and x86, 0 missing controls, 0 skin errors; no MyFilms layout or control type errors in MediaPortal.log (logs/sweep-myfilms-final-x64.log, logs/sweep-myfilms-final-x86.log).



## WorldPlaces layout (1.2.8.0)



WorldPlaces 2.1.22 no longer installs skin files; the skin owns its WorldPlaces layouts. `skin/WorldPlaces.xml`, `skin/WorldPlacesOverlay.xml` now carry WorldPlaces 2.1.22 layouts from the plugin repository Skins/Apollo: status label id 8, list facade view, map image id 51 (#WorldPlaces.LocationItemMapImage), zoom button id 5 (#WorldPlaces.TranslationZoomMap), overlay #WorldPlaces.OverlayImage/#WorldPlaces.OverlayFooter.



Package 1.2.8.0 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep in both portable clients: WorldPlaces window 7981 opens on all 21 selectable skins x64 and x86, 0 missing controls, 0 skin errors (logs/sweep-wp-fix-x64.log, logs/sweep-wp-fix-x86.log).



## MediaPortal 1.39 UI plugin layouts (1.2.9.0)



BingImage.xml now carries the BingImage 1.0.8 layout; they are the plugin projects' existing 1.39 per-skin layouts, the legacy layouts belonged to the discontinued upstream VolumeControl/PowerControl/ScreenControl/BingImage plugins (old window ids 7971/7983/7975/7974); the 1.39 plugin projects generated per-skin layouts for all maintained skins, the same layouts the other skins already carry. 



Package 1.2.9.0 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep after standalone install in both portable clients: VolumeControl (3362), PowerControl (3361), ScreenControl (3359), BingImage (3356) and MailTip (7970) windows open on the 8 rebuilt skins x64 and x86, 0 missing controls, 0 log errors, 0 skin errors (logs/sweep-ui133-x64.log, logs/sweep-ui133-x86.log, logs/sweep-ui133-amped-mailtip-x64.log).



## MyFilms detail layout compatibility (1.2.10.0)



MyFilms 6.1.5.1 no longer installs skin files; the skin owns its MyFilms layouts. `MyFilmsDetail.xml`, `MyFilmsDialogRating.xml` now carry the invisible MyFilms compatibility stubs the plugin binds ([SkinControl] fields of MyFilmsDetail / MyFilmsDialogSetRating: facadePersons 50, facadeMovieThumbs 51, ImgMovieThumbsDir 1002, dummyFacadeMovieThumbsAvailable 45, BtnMaj/BtnFirst/BtnLast 107/106/105, BtnTraktMenu 110, ImgDetFilm/ImgDetFilm2 2024/2023, ImgID2001/2002/2003/2012, ImgDD 2072, m_SearchAnimation 2080, ImgFanart/ImgFanartDir 1000/1001; rating dialog LblRating 5) and the rating heading (id 2) is a fadelabel like the plugin's own layout. Stubs are 1x1 at -10,-10 with `visible no`; no design changes. 



Package 1.2.10.0 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep in both portable clients: MyFilmsDetail window 7987 and MyFilmsDialogRating window 7988 open on all 21 selectable skins x64 and x86, 0 missing controls, 0 type errors, 0 skin errors (logs/sweep-myfilms-detail-x64.log, logs/sweep-myfilms-detail-x86.log).





## Missing artwork references (1.2.11.0)



The verification run logged missing textures for Apollo layouts that came from the stock 1.39 plug-in layouts:



* `myEmulators.xml` referenced `media/hbar1.png`, which Apollo never shipped; it now uses the existing `hbar1white.png`.

* `myLyrics.xml` (root and `Themes/Darkness`) referenced `media/music_logo.png` inside the disabled "NOT USED" block; the control is commented out like in the other 1.39 skins.

* `MyVideoImporter.hiddenmenu.xml` needed the hidden menu textures (`hiddenmenu_tab.png`, `hiddenmenu_tab_up.png`, `semi_trans_back_hidden_menu.png`, `menu_bg.png`, `hiddenmenu_separator.png`); the five standard 1.39 textures are now part of the package.



Package 1.2.11.0 rebuilt with the replaced layout members and the five added textures; all other bytes are identical to 1.2.10.0. Verification in the portable x64 client: MyEmulators, MyLyrics, MyFilms and MyVideoImporter windows open on Apollo with 0 missing textures, 0 missing controls and 0 skin errors.



## MailTip footer buttons (1.2.12.0)



The MailTip layout buttons were 180 px wide, so the localized labels (`Löschen/Papierkorb`, `Alle löschen`, `Anhänge speichern`, `Synchronisieren`) were clipped to about ten characters. The five footer buttons now use widths that fit their labels and keep their positions in the lower left row above the footer.



Package 1.2.12.0 rebuilt with the replaced layout member; bytes otherwise identical to the previous package. Portable x64 verification: MailTip window 7970 opens on Apollo with 0 missing textures, 0 missing controls, 0 skin errors, and all five button labels render in full.



## HTPCInfo: hide rows without data (1.2.13.0)



HTPCInfo reports every sensor property as `n/a` when the machine has no sensor source, and its Details section printed its three TV device, three TV client and two optical drive rows even when those properties were empty. `HTPCInfo.xml`, `HTPCInfoOverview.xml`, `HTPCInfoGauges.xml` and `HTPCInfoDetails.xml` now bind those rows to their properties with `string.equals()` visibility conditions, so unavailable sensor and device rows are not drawn.



Package 1.2.13.0 rebuilt with the replaced layout members; bytes otherwise identical to the previous package. Portable x64 verification: HTPCInfo window 7972 opens on Apollo with real CPU, memory, drive and uptime values, 0 missing textures, 0 missing controls, 0 skin errors; no `n/a` sensor lines.



## ClickfinderProgramGuide: empty category label (1.2.14.0)



The categories layout printed the literal `#CategorieGroup` when the plugin had not set the property yet (Highlights and preview states). `ClickfinderProgramGuideCategories.xml` now shows the `#CategorieGroup` label only when the property has a value (`string.equals(#CategorieGroup)`).



Package 1.2.14.0 rebuilt with the replaced layout member; bytes otherwise identical to the previous package. Portable x64 verification: ClickfinderProgramGuide Highlights window opens on Apollo with seeded highlights (HERMES_CPG_TIPP, HERMES_CPG_HIGHLIGHT), no unresolved property tokens, 0 missing textures, 0 missing controls, 0 skin errors.



## MyFilms skin interface version header (1.2.15.0)



MyFilms reads `<controls><settings><skininterfaceversion>` from the skin's `MyFilms.xml` and shows a version dialog when the block is missing. `skin/MyFilms.xml` now carries the same header as the other 1.39 skins (major 1, minor 0), so the plugin starts without the dialog.



Package 1.2.15.0 rebuilt with the replaced layout member; bytes otherwise identical to the previous package. Portable x64 verification: MyFilms window 7986 opens on Apollo with 0 missing textures, 0 missing controls, 0 skin errors and no version dialog.



## ShowTimes: unavailable API usage label (1.2.17.0)



ShowTimes writes the provider usage summary (`#st_api_usage`) when it can reach the usage endpoint; with an offline or rejected key the value is `n/a`. `ShowTimesGUI.xml` (root and the `Themes/Darkness`, `Themes/default`, `Themes/Fanart` copies) now shows the usage label only while the property is set and not `n/a`.



Package 1.2.17.0 rebuilt with the replaced layout members; bytes otherwise identical to the previous package. Portable x64 verification: ShowTimes window 7111992 opens on Apollo with a cached fixture schedule (today and tomorrow, two movies), no `n/a` label, 0 missing textures, 0 missing controls, 0 skin errors.



## MyTorrents: web hint while the web page is off (1.2.18.0)



With the MyTorrents web page disabled the plugin sets `#MyTorrents.WebAddress` to `(turn it on: Configuration > Background)`. `MP-MyTorrents.xml` now hides the four web hint labels while the property contains `turn it on`, so the window no longer invites the user to open a page that is not running.



Package 1.2.18.0 rebuilt with the replaced layout member; bytes otherwise identical to the previous package. Portable x64 verification: MyTorrents window opens on Apollo connected to the local Transmission fixture (1 torrent, download folder shown), 0 missing textures, 0 missing controls, 0 skin errors.

## MyFilms list and status spacing (1.2.20.0)

`MyFilms.xml` keeps list text clear of the poster thumbnail and spaces the Film/Trailer status lines so labels and counts do not overlap. Published MyFilms screenshots now use clean fullscreen views only.

## MediaPortal 1.39 REVIEW baseline fixes (1.2.20.1)

MediaPortal 1.39 skin layout fix.

* Add `SkinInfo.xml` (window 7982, MediaPortal.Plugins.mySkinInfo.GUISkinInfo) with the contract controls 0, 1, 2 and 3 (skin info page with Back control). The skin previously had no layout for window 7982, so the plugin window fell back to the missing-skin-file screen.
* Package 1.2.20.1 rebuilt with the added payload member; all other bytes unchanged.
* Retested in both portable MediaPortal 1.39 clients (x64/x86); the SkinInfo window opens with the skin info page and Escape returns to Basic Home.
