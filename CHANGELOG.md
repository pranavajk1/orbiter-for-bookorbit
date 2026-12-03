# Changelog

## [0.3.1](https://github.com/pranavajk1/orbiter-for-bookorbit/compare/v0.3.0...v0.3.1) (2026-12-03)


### Bug Fixes

* **deps:** raise Guava past GHSA-xxph-c9ww-hj94, and update AndroidX, Hilt, kotlinx.serialization and the build tools ([0f4a554](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/0f4a554c45962632911af18928b4fae19e405d14))

## [0.3.0](https://github.com/pranavajk1/orbiter-for-bookorbit/compare/v0.2.1...v0.3.0) (2026-11-20)


### Bug Fixes

* **auto:** resume unfinished audiobooks at their saved playback speed ([7ba561a](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/7ba561a3f0a011b35bd123f8ed9a7fc1ae230dde))
* **player:** open the app when the media notification is tapped ([7ba561a](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/7ba561a3f0a011b35bd123f8ed9a7fc1ae230dde))
* **reader:** keep a landscape spread together as one card while the menu is open ([7ba561a](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/7ba561a3f0a011b35bd123f8ed9a7fc1ae230dde))
* **reader:** open books on older WebViews, and report the most visible PDF page in continuous mode ([7ba561a](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/7ba561a3f0a011b35bd123f8ed9a7fc1ae230dde))
* **sync:** keep queued highlights and reading sessions across sign-out, and keep highlight edits made while a change is being sent ([7ba561a](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/7ba561a3f0a011b35bd123f8ed9a7fc1ae230dde))


### Build System

* **fdroid:** build 0.3.0, and its changelog ([7af9b35](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/7af9b3566fc6df1bcf5b6a7b63b1c1257010a796))

## [0.2.1](https://github.com/pranavajk1/orbiter-for-bookorbit/compare/v0.2.0...v0.2.1) (2026-11-13)


### Bug Fixes

* smart scopes, the reading streak and the yearly goal work on BookOrbit server 3.7 and later ([195fa21](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/195fa21c90bb46f45bc891c973994947c6f41838))

## [0.2.0](https://github.com/pranavajk1/orbiter-for-bookorbit/compare/v0.1.1...v0.2.0) (2026-11-13)


### Features

* **reader:** a way back after a jump along the scrubber, like Kindle's ([ceade73](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/ceade7385a7f7fbf3f553eefd22a321d8c3d83c8))
* **reader:** leaf through pages as a strip of cards while the menu is open, in portrait and landscape ([ceade73](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/ceade7385a7f7fbf3f553eefd22a321d8c3d83c8))


### Bug Fixes

* **book:** keep Read in reach on a phone held sideways ([ceade73](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/ceade7385a7f7fbf3f553eefd22a321d8c3d83c8))
* **home:** the greeting follows the time of day ([ceade73](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/ceade7385a7f7fbf3f553eefd22a321d8c3d83c8))
* **reader:** keep the reading place when the device rotates ([ceade73](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/ceade7385a7f7fbf3f553eefd22a321d8c3d83c8))
* **reader:** page-turn taps only near the edges of the page ([ceade73](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/ceade7385a7f7fbf3f553eefd22a321d8c3d83c8))

## [0.1.1](https://github.com/pranavajk1/orbiter-for-bookorbit/compare/v0.1.0...v0.1.1) (2026-11-03)


### Bug Fixes

* **player:** media notification and background playback controls ([#15](https://github.com/pranavajk1/orbiter-for-bookorbit/issues/15)) ([0aeeefb](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/0aeeefbc359d7da602c22dfba321f4eb7af7ddc7))

## 0.1.0 (2026-11-03)


### Features

* adopt the web client's design tokens, fonts and a component kit ([c2cd275](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/c2cd2752fc5bfdbd2ac7ec684916055dad153676))
* adopt the web client's design tokens, fonts and a component kit ([67cf845](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/67cf845b6b4372a3dc2d7e1d6b642b6e935dcaa5))
* offline first: opening a book keeps it, and the app works without the server ([afd6162](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/afd6162c836f8b5fe5f70a705328123b5abaf89c))
* reader bars in the page's colours, web reader settings synced through the server ([a9e2151](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/a9e2151de19f1325245044ae3315a352abd49076))
* reader bars in the page's colours, web reader settings synced through the server ([1ee13aa](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/1ee13aad07f4bb51415cc2eb5ea4eb015b343501))
* **reader:** an offline dictionary per language, with real definitions ([f007099](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/f007099e36642cf789a1b7178c7852000979e2fd))
* **reader:** compositor page turns, seamless chapter breaks, page-turn setting ([af0565f](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/af0565f9a95ba41c8cb900aa433eda36b737e38e))
* **reader:** copy, define, translate, search and read aloud from a selection ([19f927f](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/19f927f82cd3c67021750a6d63873b23451071aa))
* rebuild the shell and library screens on the design kit ([c4e2f0c](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/c4e2f0c1652d06ce711f2ed90e1ac2c36203557a))
* rebuild the shell and library screens on the design kit ([6ec31a4](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/6ec31a47bb70559db99843fb1e07e639f1eb8c07))
* sign in the way the server allows, with a splash screen and first-run tour ([b147e67](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/b147e67a0e06df6b325d4d14e56c11114320faa4))
* sign in the way the server allows, with a splash screen and first-run tour ([38eab2d](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/38eab2de144e297201b6e0e7db8e9d6fcf889d3b))


### Bug Fixes

* **lint:** allow the tab bar's read of the navigation back stack ([6c7ef1c](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/6c7ef1c090fd9adbd588da87876ca6c676384815))
* Orbiter rename and icon, download confirm, tablet toolbar, highlights count, own docs ([#12](https://github.com/pranavajk1/orbiter-for-bookorbit/issues/12)) ([05d8ea4](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/05d8ea434530a132a2df89ceebd73bbcbe1f63f3))
* pull to refresh that shows it refreshed, and progress that's current after reading ([3653071](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/3653071842a1daa878398a85f557f1d430c88252))
* **reader:** keep figures inside their page on narrow screens ([84fe828](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/84fe828daf5924d1e8d63cc2ad29648de3600efe))
* **reader:** never drop the last page turned before leaving a book ([ef97e08](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/ef97e086b2e8d9c4324cc76adaa151abddf291b6))
* **reader:** one page colour in dark mode, opaque bars, a slim scrubber ([9fd9ca3](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/9fd9ca3fc5c68cb7ca70e557d1cd9f2633db7902))
* tapping the tab you're in goes back to its first screen ([66f9349](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/66f9349f530ca82cb12ab19502d6a167f58d2f15))
* tapping the tab you're in goes back to its first screen ([360a547](https://github.com/pranavajk1/orbiter-for-bookorbit/commit/360a547b1b2edec2b756ef2efd8e50f642bb1543))

## Changelog
