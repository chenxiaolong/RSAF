<!--
    When adding new changelog entries, use [Issue #0] to link to issues and
    [PR #0] to link to pull requests. Then run:

        ./gradlew changelogUpdateLinks

    to update the actual links at the bottom of the file.
-->

### Unreleased

* Fix reloading alias remotes when the target has been changed ([PR #375])
  * The reload currently still needs to be manually triggered by going to "Custom VFS options" and selecting "Save and reload".
* Add Russian translations ([PR #340])

### Version 4.24

* Add Vietnamese translations ([PR #371])
* Make error details dialog content scrollable ([PR #372])
* Update dependencies ([PR #373])

### Version 4.23

* Report error messages to DocumentsUI when listing files fails ([PR #369])
  * This is unfortunately the only SAF operation where Android supports showing a user-facing error message.

### Version 4.22

* Update rclone to 1.76.1 ([PR #368])

### Version 4.21

* Update golang to 1.27.5 ([PR #367])
  * Includes post-quantum cryptography-related improvements for TLS.

### Version 4.20

* Respect Android's setting for whether to temporarily show the last character when typing in a password field ([PR #365])
* Update dependencies ([PR #366])

### Version 4.19

* Update `golang.org/x/crypto` library to support `mldsa44-ed25519` SSH keys ([PR #363])

### Version 4.18

* Move VFS cache directory out of Android's cache directory ([Issue #356], [PR #357])
  * Prevents potential data loss from losing pending uploads if the app cache is cleared, either by the user or by Android
* Update dependencies ([PR #358])

### Version 4.17

* Update rclone to 1.76.0 ([PR #353])

### Version 4.16

* Limit remote descriptions to 2 lines to prevent excessively long text (like with rclone's S3 backend) ([Issue #351], [PR #352])

### Version 4.15

* Skip computing filesystem usage info when a system app lists the remotes but doesn't ask for those fields ([PR #348])
* Update golang to 1.27.3 for [CVE-2026-111943](https://github.com/golang/go/issues/82345) ([PR #349])
  * Several of eMudhra's intermediate CA certificates are being distrusted due to [their private keys being trivially discoverable](https://bugzilla.mozilla.org/show_bug.cgi?id=2083449).

### Version 4.14

* Update rclone to 1.75.2 ([PR #346])

### Version 4.13

**NOTE**: Due to Google's new pricing policy, rclone will be revoking their OAuth client ID soon, which will break Google Drive and Google Photos access. See [Issue #320] for more details.

* Fix opening the system file manager (DocumentsUI) to a specific directory within an rclone remote ([Issue #343], [PR #344])
* Update dependencies ([PR #345])

### Version 4.12

**NOTE**: Due to Google's new pricing policy, rclone will be revoking their OAuth client ID soon, which will break Google Drive and Google Photos access. See [Issue #320] for more details.

* Update rclone to 1.75.1 ([PR #337])

### Version 4.11

**NOTE**: Due to Google's new pricing policy, rclone will be revoking their OAuth client ID soon, which will break Google Drive and Google Photos access. See [Issue #320] for more details.

* Make filesystem usage fields available by default ([Issue #333], [PR #335])
  * This fixes the system file manager not showing the filesystem usage because it does not ask for the information but expects it to be available.

### Version 4.10

**NOTE**: Due to Google's new pricing policy, rclone will be revoking their OAuth client ID soon, which will break Google Drive and Google Photos access. See [Issue #320] for more details.

* Add support for Android's per-app language setting ([PR #332])
* Update golang to 1.27.0 ([PR #329])
* Add support for building the app on Windows ([PR #330])
* Update dependencies ([PR #331])

### Version 4.9

**NOTE**: Due to Google's new pricing policy, rclone will be revoking their OAuth client ID soon, which will break Google Drive and Google Photos access. See [Issue #320] for more details.

* Disable HTTP/2 globally ([Issue #326], [PR #327])
  * Works around golang HTTP client limitations that previously resulted in low throughput ([upstream bug report](https://github.com/rclone/rclone/issues/8379)).
* Fix git submodules not being rebuilt in certain scenarios ([PR #323])
* Update golang to 1.26.6 ([PR #325])
* Update dependencies ([PR #328])

### Version 4.8

**NOTE**: Due to Google's new pricing policy, rclone will be revoking their OAuth client ID soon, which will break Google Drive and Google Photos access. See [Issue #320] for more details.

* Update rclone to 1.75.0 ([PR #319])
* Fix removal of custom VFS options not being saved ([PR #321])
  * This was a regression introduced in version 3.38.
* Close authorization dialog if the `rclone authorize` server exits unexpectedly ([PR #322])

### Version 4.7

* Add Japanese translations ([PR #318])

### Version 4.6

* Update rclone to 1.74.4 ([PR #317])

### Version 4.5

* Update dynamic background color to match AOSP Settings ([PR #315])
* Update golang to 1.26.5 ([PR #316])

### Version 4.4

* Show loading state when configuring a remote if submitting an answer to a question takes a while ([PR #312])
* Fix crash when configuring a remote if rclone returns multiple choices with identical values ([Issue #311], [PR #313])
* Keep app alive while waiting for oauth authorization ([Issue #311], [PR #314])
* Add Traditional Chinese translations ([PR #309])
* Add Italian translations ([PR #310])

### Version 4.3

* Update target API version to API 37 (Android 17) ([PR #308])
  * **Action required**: Android 17 now blocks local network connections by default. If you have any rclone remotes that connect to hosts on the local network, open the app to grant the new local network permission.
* Make back navigation icon filled to match Material 3 Expressive styling in Android's system settings ([PR #307])

### Version 4.2

* Fix Android's user CA trust store not being trusted after an app restart ([Issue #302], [PR #305])
  * This was a regression introduced in version 3.49.

### Version 4.1

* Use elapsed realtime clock for the app lock feature ([PR #295])
  * Fixes the app staying unlocked longer than expected if the device enters deep sleep.
* Work around broken OAuth authorization screen on OS's like HarmonyOS that hide non-error logs ([Issue #299], [PR #300])
* Update rclone to 1.74.3 ([PR #301])
* Update golang to 1.26.4 ([PR #296])
* Minor fixes for new Compose UI ([PR #297])

### Version 4.0

* Port UI to Jetpack Compose and adopt Material 3 Expressive styling ([PR #294])
* Fix the value of the 2nd previous question being obscured when going back from a password question ([PR #293])

### Version 3.49

* Ignore `/system/etc/security/cacerts` when out-of-band updates (Google Play System Updates) are present ([PR #289])
  * On old Android versions, this fixes formerly trusted CA certificates still being trusted even after an out-of-band update removed them.
* Fix the `override.ca_cert` option for remotes being ignored ([Issue #287], [PR #290])
  * The new approach for handling CA certs also eliminates the need for RSAF to use a fork of rclone.

### Version 3.48

* Update rclone to 1.74.2 ([PR #288])

### Version 3.47

* Fix titles of switch preferences being truncated when they don't fit ([PR #283])
* Add a workaround to allow going back to previous questions when configuring remotes, despite rclone not supporting it ([Issue #284], [PR #285])

### Version 3.46

* Update golang to 1.26.3 ([PR #280])
* Update rclone to 1.74.1 ([PR #281])

### Version 3.45

* Minor bug fix for long-clickable preferences ([PR #276])
* Use distinct version code for each APK split ([Issue #277], [PR #278])

### Version 3.44

* Update rclone to 1.74.0 ([PR #274])

### Version 3.43

* Update rclone to 1.73.5 ([PR #273])

### Version 3.42

* Fix upstream rclone bug that causes a crash for Mega remotes when there is no internet connection ([Issue #268], [PR #270])
  * Upstream go-mega bug: https://github.com/t3rm1n4l/go-mega/pull/61
  * Upstream rclone bug: https://github.com/rclone/rclone/pull/9336

### Version 3.41

* Update rclone to 1.73.4 ([PR #267])

### Version 3.40

* Fix bug where none of the remotes are visible in the file manager if querying disk usage for one fails ([Issue #205], [PR #265])
* Backport upstream golang fix to resolve crash on 32-bit devices running Android <11 ([PR #263])
* Update golang to 1.26.2 ([PR #264])
* Update dependencies ([PR #266])

### Version 3.39

* Update rclone to 1.73.3 ([PR #260])

### Version 3.38

* Fix the remaining RSAF settings for a remote getting reset when changing a single setting ([Issue #258], [PR #259])
  * This was a regression introduced in version 3.20.

### Version 3.37

* Add Chinese translations ([PR #252])
* Only pass supported error types to client applications ([PR #254])
* Remove useless extra text box in the inactivity timeout dialog ([PR #256])
  * This was a regression introduced in version 3.34.
* Update dependencies ([PR #255])

### Version 3.36

* Switch to using upstream golang MTE fix ([PR #249], [PR #250])
* Update rclone to 1.73.2 ([PR #251])

### Version 3.35

* Ignore app lock when device has no screen lock configured ([PR #246])
* Spawn a new I/O thread for every opened file ([Issue #243], [PR #248])
  * This works around an Android bug that causes `system_server` to crash, which looks like a reboot.
  * See [this comment](https://github.com/chenxiaolong/RSAF/issues/243#issuecomment-3963482549) for an explanation on why the crash happens.

### Version 3.34

* Ensure that the golang fork is always used, even if the host toolchain is newer ([PR #241])
* Ask for password confirmation when exporting the config ([PR #242])

### Version 3.33

* Update rclone to 1.73.1 ([PR #238])

### Version 3.32

* Fix log spam when querying VFS stats if no remotes are using the VFS ([PR #233])
* Set `TMPDIR` explicitly to support old versions of Android ([Issue #232], [PR #234])
  * rclone tries to write to the system temp directory when `vfs_cache_mode=off` is set and the backend does not support streaming uploads.
* Fix file conflict handling when VFS caching is disabled ([PR #235])
  * Files will now have the numeric suffix properly appended instead of being overwritten.
* Fix harmless "file already closed" error notification in some scenarios when writing files while VFS caching is disabled ([PR #236])
* Add CreateDocument and OpenDocument tests with VFS caching disabled ([PR #237])

### Version 3.31

* Fix obfuscated log tags after proguard changes in version 3.30 ([PR #231])

### Version 3.30

* Reenable default proguard optimizations ([PR #228])
  * For folks who want to decode stack traces from log files, the mapping files are now included with the official releases in `mappings.tar.zst`
* Fix corruption in exported rclone configs or logs when overwriting an existing file that is larger than the new file ([PR #229])
* Update dependencies ([PR #230])

### Version 3.29

* Enable MTE on supported devices ([PR #226])

### Version 3.28

* Update AGP to 9.0.0 ([PR #222])
* Update rclone to 1.73.0 ([PR #224])

### Version 3.27

* Update rclone to 1.72.1 ([PR #218])
* Resume interrupted uploads (caused by a crash) after an app update, not just when the device reboots ([PR #219])

### Version 3.26

* Add support for showing more detailed error messages and copying them ([Issue #209], [PR #212])
* Fix crash when translating unhashable error types to errno error codes ([Issue #211], [PR #213])

### Version 3.25

* Fix dynamic shortcuts not updating immediately after importing a config ([PR #206])
* Fix deadlock when uploading files with the mega backend ([Issue #200], [PR #207])
    * (This explanation was updated post release. [PR #208]) This was a regression introduced in RSAF 3.1. Due to a bug in how RSAF integrates with rclone for loading TLS certificates, HTTP requests could only be made serially. The mega backend opens a long-running connection to listen for events, which prevented all further HTTP requests from being sent.

### Version 3.24

* Add support for "allow local storage access" option in Android <=10 ([Issue #164], [PR #204])

### Version 3.23

* Update rclone to 1.72.0 ([PR #201])
* Use the same `User-Agent` header as upstream rclone ([PR #202])
* Fix missing rclone info and debug logs when debugging options are enabled ([PR #203])
    * This was a regression introduced with the rclone 1.70.0 upgrade in RSAF 3.9.

### Version 3.22

* Work around Android bug where `system_server` crashes when file close operations take too long ([Issue #157], [PR #197])

### Version 3.21

* Make message text selectable when configuring a remote ([Issue #193], [PR #194])

### Version 3.20

* Add support for setting arbitrary rclone VFS options ([Issue #190], [PR #192])

### Version 3.19

* Update rclone to 1.71.2 ([PR #191])

### Version 3.18

* Update rclone to 1.71.1 ([PR #186])

### Version 3.17

* Temporarily downgrade AGP to 8.11.1 for compatibility with F-Droid's build server ([Issue #50], [Issue #185])

### Version 3.16

* Fix installation of missing Android SDK components when running `./gradlew rcbridge` directly ([Issue #50], [PR #182])
* Fix missing property exception when running `./gradlew tasks` ([PR #183])
* Update dependencies ([PR #184])

### Version 3.15

* Add PNG icon for F-Droid metadata ([Issue #50], [PR #180])
* Remove dependency info block from APK ([Issue #50], [PR #181])

### Version 3.14

* Add version code to `metadata/version.txt` in the repo instead of in APK filename ([Issue #50], [PR #176])
* Make builds more reproducible ([Issue #50], [PR #175], [PR #177], [PR #178])

### Version 3.13

* Update rclone to 1.71.0 ([PR #171])

### Version 3.12

* Update rclone to 1.70.3 ([PR #166])

### Version 3.11

* Update rclone to 1.70.2 ([PR #165])

### Version 3.10

* Update rclone to 1.70.1 ([PR #163])

### Version 3.9

* Update rclone to 1.70.0, update dependencies, and target API 36 ([PR #162])

### Version 3.8

* Add support for the `findDocumentPath` SAF call ([Issue #158], [PR #160])
* Update dependencies ([PR #161])

### Version 3.7

* Add new per-remote option for disabling thumbnail support ([Issue #155], [PR #156])

### Version 3.6

* Update rclone to 1.69.3 and update other dependencies too ([PR #154])

### Version 3.5

* Update rclone to 1.69.2 and update other dependencies too ([PR #150])

### Version 3.4

* Use local pinned version of gomobile during build ([PR #135])
* Add the machine-readable version code to the APK filename ([Issue #50], [PR #136])
* Make gomobile shared library reproducible ([PR #138])
* Add support for `mlkem768x25519-sha256` key exchange algorithm for sftp backend ([PR #143])
  * This is the new post-quantum key exchange algorithm that's used by default on OpenSSH 10.0 servers.
* Update all dependencies ([PR #144])
* Remove deprecated androidx security-crypto library dependency ([PR #145])

### Version 3.3

* Add debug option to add an `alias` remote that points to rclone's internal cache directory ([PR #133])
  * This is useful for inspecting rclone's `vfsMeta` JSON files that describe the state of pending file uploads.

### Version 3.2

* Update rclone to 1.69.1 ([PR #130])

### Version 3.1

* Add support for user CA certificate trust store and Android 14+'s apex trust store ([Issue #119], [PR #120], [PR #125])
* Make file close operations synchronous after VFS initialization ([PR #121])
  * This fixes a regression caused by [PR #114] in version 3.0 that reintroduced [Issue #81].
  * This allows RSAF to report upload errors in most cases again.
* Ask for confirmation before performing destructive operations on a remote that has pending uploads ([PR #123])
  * This includes deleting a remote, renaming a remote, or importing a config file.
* Only perform copy and move operations via rclone if they can be done server-side ([PR #126])
  * Android does not allow file copy/move operations to be slow and will kill RSAF if they are.
  * For non-server-side copies/moves, RSAF will report that the operation is unsupported and the file manager will handle it itself instead.
* Fix revoking access to the original path when a directory is moved or deleted ([PR #129])

### Version 3.0

* Add support for resuming background uploads if RSAF crashes or is killed by Android ([PR #114])
  * This process is automatically triggered after the device boots or when RSAF is opened.
  * This also fixes an issue where after a crash, the first file operation on a remote will hang until all leftover pending uploads for that remote have completed.
  * **NOTE**: Due to limitations with how rclone reports errors for asynchronous uploads, RSAF is no longer able to show a notification if a file upload fails. rclone automatically retries failed uploads and the files remain in the VFS cache until the upload succeeds.
* Remove support for POSIX-like file operation semantics ([PR #115])
  * Android is generally not designed to behave this way and applications expect document providers, like RSAF, to behave like Android's builtin document provider for local files. There are no known client applications that explicitly made use of this feature.
* Fix caching of golang dependencies in Github Actions CI builds ([PR #116])
* Update rclone to 1.69.0 ([PR #117])
* Update dependencies ([PR #118])

### Version 2.5

* Add support for generating thumbnails for audio, image, and video files ([PR #113])

### Version 2.4

* Make inactivity timeout duration for the app lock configurable and add a button for locking immediately ([PR #109])
* Add support for hiding files on a remote while the app is locked ([Issue #106], [PR #110])
* Update dependencies ([PR #111])

### Version 2.3

* Fix icon scale and rebase off latest material smb share icon ([PR #105])
* Suppress errors when closing read-only files ([PR #107])
* Show notification when files are open to keep the process alive ([PR #108])
  * This reduces the chance of RSAF being suspended or killed, for example, when watching videos
  * Android's restrictions require RSAF to attempt to show the notification, but the notification channel can be disabled from Android's settings with no negative side effects

### Version 2.2

* Update rclone to 1.68.2 ([PR #103])
* Update gradle dependencies ([PR #104])

### Version 2.1

* Allow retries when biometric auth fails the first time, instead of just failing and exiting ([PR #98])
* Add support for reporting filesystem usage (total and available space) to client apps ([PR #99])
  * This is configured per-remote and is disabled by default because some remote types (eg. Google Drive) are extremely slow at computing the numbers

### Version 2.0

* Organize source code files into packages ([PR #78])
* Make a proper settings screen for editing remotes instead of just using a dialog box ([PR #80])
* Enable predictive back gestures ([PR #82])
* Make biometric authentication option more robust ([PR #83], [PR #92])
* Fix UI jank when rotating the device caused by hiding already-granted permission requests too late ([PR #84])
* Sort remote types by description when adding a new remote to match the rclone CLI ([PR #85])
* Add support for disabling VFS caching per-remote ([Issue #79], [PR #86])
* Add progress details to background upload notification ([Issue #79], [PR #87])
* Increase chance of the post-upload VFS cache directory cleanup finishing before Android stops RSAF ([PR #88])
* Avoid spawning the background upload monitor service for a split second when closing a read-only file ([PR #89])
* Work around Android limitations to make client apps that rename, copy, or move a newly written file work more reliably ([Issue #81], [PR #90])
* Prevent background upload notifications from rapidly appearing and disappearing when writing many small files ([PR #91])
* Fix biometric and device credential authentication on Android <11 ([Issue #93], [PR #94])
* Work around an Android bug in Android <11 that causes the edge-to-edge layout to not account for the navigation bar ([Issue #93], [PR #95])
* Fix potential issue with crash handler itself crashing when attempting to write a log file ([PR #96])
* Allow importing any file to work around issues where Android reports an unexpected MIME type ([Issue #93], [PR #97])

### Version 1.29

* Avoid appending `.bin` file extension for the `application/octet-stream` MIME type ([Issue #73], [PR #74])
* Show notification when files are being uploaded in the background and try to keep process alive ([PR #75])
* Update dependencies ([PR #76])
* Minor code improvements in tests ([PR #77])

### Version 1.28

* Update rclone to 1.68.1 ([PR #71])

### Version 1.27

* Target API 35 ([PR #67], [PR #68], [PR #69])
* Update rclone to 1.68.0 ([PR #70])

### Version 1.26

* Update checksum for `tensorflow-lite-metadata-0.1.0-rc2.pom` dependency ([PR #60])
* Avoid calling Java functions from Go to prevent a panic when built with go 1.22.5 ([PR #62])
* Update all dependencies ([PR #63])
* Use Material 3 switches for switch preferences ([PR #64])
* Make dynamic shortcuts configurable and fix crash when there are too many shortcuts ([Issue #65], [PR #66])

### Version 1.25

* Update rclone to 1.67.0 ([PR #58])

### Version 1.24

* Fix race condition that sometimes causes the OAuth2 authorization dialog to not autofill the token after a successful login ([Issue #55], [PR #56])

### Version 1.23

* Fix tests after last rclone update ([PR #52])
* Update all dependencies ([PR #53])
* Add support for app shortcuts ([PR #54])
  * Long press RSAF's launcher icon to quickly open remotes in DocumentsUI

### Version 1.22

* Update rclone to 1.66.0 ([PR #51])

### Version 1.21

* Update rclone to 1.65.2 ([PR #48])
* Update Android gradle plugin to 8.2.2 ([PR #49])

### Version 1.20

* Update rclone to 1.65.1 ([PR #47])
* Normalize paths before comparison in `isChildDocument()` ([Issue #44], [PR #45])
  * Fixes compatibility with apps that directly manipulate SAF URIs
* Fix debug logging of `projection` parameter value ([PR #46])

### Version 1.18

* Update rclone to 1.65.0 ([PR #41])
* Update dependencies ([PR #42])

### Version 1.17

* Update dependencies ([PR #38])
* Disable arm64 memory tagging extensions support ([PR #39])
  * Golang's cgo runtime currently does not support MTE and would cause rclone/RSAF to crash.
  * This workaround only affects people who explicitly enable MTE for user apps on the Pixel 8 series or future ARMv9 devices.

### Version 1.16

* Update rclone to 1.64.2 ([PR #37])

### Version 1.15

* Update rclone to 1.64.1 ([PR #36])

### Version 1.14

* Update dependencies and target API 34 ([PR #34])

### Version 1.13

* Update rclone to 1.64.0 ([PR #33])

### Version 1.12

* All external app access to files on hidden remotes is now blocked ([Issue #27], [PR #31])
* Add option to lock app settings behind biometric/PIN/password unlock ([Issue #27], [PR #32])

### Version 1.11

* Add option to request "all files" permission on Android 11+ to allow wrapper remotes, like `crypt`, to access `/sdcard` ([Issue #28], [PR #29])
* Update all dependencies ([PR #30])

### Version 1.10

* Update rclone to 1.63.1 ([PR #26])
* Enable checksum validation for all gradle dependencies ([PR #25])

### Version 1.9

* Fix crash when cancelling the Edit Remote dialog on Android <=12 ([Issue #16], [PR #24])

### Version 1.8

* Fix race condition in rclone initialization that could lead to crashes when accessing files while RSAF's user interface is closed ([Issue #22], [PR #23])

### Version 1.7

* Update rclone to 1.63.0 ([PR #20])
* Reduce directory cache time from 5 minutes to 5 seconds ([PR #21])
  * After a file copy or move, the files in the target directory will no longer appear as missing for 5 minutes. Due to API limitations, there's no way to manually invalidate the cache after a copy/move operation, so a short timeout is used instead.

### Version 1.6

* Fix hang when hiding remotes that use OAuth2 authentication ([Issue #16], [PR #19])

### Version 1.5

* Add support for hiding remotes from DocumentsUI ([Issue #16], [PR #17])
* Update dependencies ([PR #18])

### Version 1.4

* Improve UX for resetting to current/default values and add support for revealing passwords in the interactive configuration dialog ([Issue #8], [PR #14])
* Add option to show all dialogs at the bottom of the screen ([Issue #9], [PR #15])

### Version 1.3

* Fix cache directory being set to non-writable `/data/local/tmp/` in certain contexts ([Issue #11], [PR #12])
* Work around upstream bug where passwords are not obscured in the config file, breaking password-based authentication (eg. smb, sftp) ([Issue #7], [PR #13])

### Version 1.2

* Update all dependencies ([PR #2], [PR #5])
* Fix `isChildDocument` returning false for nested children, which caused some apps to crash ([PR #3])

### Version 1.1

* Add option to open remotes in DocumentsUI ([PR #1])

### Version 1.0

* Initial release

<!-- Do not manually edit the lines below. Use `./gradlew changelogUpdateLinks` to regenerate. -->
[Issue #7]: https://github.com/chenxiaolong/RSAF/issues/7
[Issue #8]: https://github.com/chenxiaolong/RSAF/issues/8
[Issue #9]: https://github.com/chenxiaolong/RSAF/issues/9
[Issue #11]: https://github.com/chenxiaolong/RSAF/issues/11
[Issue #16]: https://github.com/chenxiaolong/RSAF/issues/16
[Issue #22]: https://github.com/chenxiaolong/RSAF/issues/22
[Issue #27]: https://github.com/chenxiaolong/RSAF/issues/27
[Issue #28]: https://github.com/chenxiaolong/RSAF/issues/28
[Issue #44]: https://github.com/chenxiaolong/RSAF/issues/44
[Issue #50]: https://github.com/chenxiaolong/RSAF/issues/50
[Issue #55]: https://github.com/chenxiaolong/RSAF/issues/55
[Issue #65]: https://github.com/chenxiaolong/RSAF/issues/65
[Issue #73]: https://github.com/chenxiaolong/RSAF/issues/73
[Issue #79]: https://github.com/chenxiaolong/RSAF/issues/79
[Issue #81]: https://github.com/chenxiaolong/RSAF/issues/81
[Issue #93]: https://github.com/chenxiaolong/RSAF/issues/93
[Issue #106]: https://github.com/chenxiaolong/RSAF/issues/106
[Issue #119]: https://github.com/chenxiaolong/RSAF/issues/119
[Issue #155]: https://github.com/chenxiaolong/RSAF/issues/155
[Issue #157]: https://github.com/chenxiaolong/RSAF/issues/157
[Issue #158]: https://github.com/chenxiaolong/RSAF/issues/158
[Issue #164]: https://github.com/chenxiaolong/RSAF/issues/164
[Issue #185]: https://github.com/chenxiaolong/RSAF/issues/185
[Issue #190]: https://github.com/chenxiaolong/RSAF/issues/190
[Issue #193]: https://github.com/chenxiaolong/RSAF/issues/193
[Issue #200]: https://github.com/chenxiaolong/RSAF/issues/200
[Issue #205]: https://github.com/chenxiaolong/RSAF/issues/205
[Issue #209]: https://github.com/chenxiaolong/RSAF/issues/209
[Issue #211]: https://github.com/chenxiaolong/RSAF/issues/211
[Issue #232]: https://github.com/chenxiaolong/RSAF/issues/232
[Issue #243]: https://github.com/chenxiaolong/RSAF/issues/243
[Issue #258]: https://github.com/chenxiaolong/RSAF/issues/258
[Issue #268]: https://github.com/chenxiaolong/RSAF/issues/268
[Issue #277]: https://github.com/chenxiaolong/RSAF/issues/277
[Issue #284]: https://github.com/chenxiaolong/RSAF/issues/284
[Issue #287]: https://github.com/chenxiaolong/RSAF/issues/287
[Issue #299]: https://github.com/chenxiaolong/RSAF/issues/299
[Issue #302]: https://github.com/chenxiaolong/RSAF/issues/302
[Issue #311]: https://github.com/chenxiaolong/RSAF/issues/311
[Issue #320]: https://github.com/chenxiaolong/RSAF/issues/320
[Issue #326]: https://github.com/chenxiaolong/RSAF/issues/326
[Issue #333]: https://github.com/chenxiaolong/RSAF/issues/333
[Issue #343]: https://github.com/chenxiaolong/RSAF/issues/343
[Issue #351]: https://github.com/chenxiaolong/RSAF/issues/351
[Issue #356]: https://github.com/chenxiaolong/RSAF/issues/356
[PR #1]: https://github.com/chenxiaolong/RSAF/pull/1
[PR #2]: https://github.com/chenxiaolong/RSAF/pull/2
[PR #3]: https://github.com/chenxiaolong/RSAF/pull/3
[PR #5]: https://github.com/chenxiaolong/RSAF/pull/5
[PR #12]: https://github.com/chenxiaolong/RSAF/pull/12
[PR #13]: https://github.com/chenxiaolong/RSAF/pull/13
[PR #14]: https://github.com/chenxiaolong/RSAF/pull/14
[PR #15]: https://github.com/chenxiaolong/RSAF/pull/15
[PR #17]: https://github.com/chenxiaolong/RSAF/pull/17
[PR #18]: https://github.com/chenxiaolong/RSAF/pull/18
[PR #19]: https://github.com/chenxiaolong/RSAF/pull/19
[PR #20]: https://github.com/chenxiaolong/RSAF/pull/20
[PR #21]: https://github.com/chenxiaolong/RSAF/pull/21
[PR #23]: https://github.com/chenxiaolong/RSAF/pull/23
[PR #24]: https://github.com/chenxiaolong/RSAF/pull/24
[PR #25]: https://github.com/chenxiaolong/RSAF/pull/25
[PR #26]: https://github.com/chenxiaolong/RSAF/pull/26
[PR #29]: https://github.com/chenxiaolong/RSAF/pull/29
[PR #30]: https://github.com/chenxiaolong/RSAF/pull/30
[PR #31]: https://github.com/chenxiaolong/RSAF/pull/31
[PR #32]: https://github.com/chenxiaolong/RSAF/pull/32
[PR #33]: https://github.com/chenxiaolong/RSAF/pull/33
[PR #34]: https://github.com/chenxiaolong/RSAF/pull/34
[PR #36]: https://github.com/chenxiaolong/RSAF/pull/36
[PR #37]: https://github.com/chenxiaolong/RSAF/pull/37
[PR #38]: https://github.com/chenxiaolong/RSAF/pull/38
[PR #39]: https://github.com/chenxiaolong/RSAF/pull/39
[PR #41]: https://github.com/chenxiaolong/RSAF/pull/41
[PR #42]: https://github.com/chenxiaolong/RSAF/pull/42
[PR #45]: https://github.com/chenxiaolong/RSAF/pull/45
[PR #46]: https://github.com/chenxiaolong/RSAF/pull/46
[PR #47]: https://github.com/chenxiaolong/RSAF/pull/47
[PR #48]: https://github.com/chenxiaolong/RSAF/pull/48
[PR #49]: https://github.com/chenxiaolong/RSAF/pull/49
[PR #51]: https://github.com/chenxiaolong/RSAF/pull/51
[PR #52]: https://github.com/chenxiaolong/RSAF/pull/52
[PR #53]: https://github.com/chenxiaolong/RSAF/pull/53
[PR #54]: https://github.com/chenxiaolong/RSAF/pull/54
[PR #56]: https://github.com/chenxiaolong/RSAF/pull/56
[PR #58]: https://github.com/chenxiaolong/RSAF/pull/58
[PR #60]: https://github.com/chenxiaolong/RSAF/pull/60
[PR #62]: https://github.com/chenxiaolong/RSAF/pull/62
[PR #63]: https://github.com/chenxiaolong/RSAF/pull/63
[PR #64]: https://github.com/chenxiaolong/RSAF/pull/64
[PR #66]: https://github.com/chenxiaolong/RSAF/pull/66
[PR #67]: https://github.com/chenxiaolong/RSAF/pull/67
[PR #68]: https://github.com/chenxiaolong/RSAF/pull/68
[PR #69]: https://github.com/chenxiaolong/RSAF/pull/69
[PR #70]: https://github.com/chenxiaolong/RSAF/pull/70
[PR #71]: https://github.com/chenxiaolong/RSAF/pull/71
[PR #74]: https://github.com/chenxiaolong/RSAF/pull/74
[PR #75]: https://github.com/chenxiaolong/RSAF/pull/75
[PR #76]: https://github.com/chenxiaolong/RSAF/pull/76
[PR #77]: https://github.com/chenxiaolong/RSAF/pull/77
[PR #78]: https://github.com/chenxiaolong/RSAF/pull/78
[PR #80]: https://github.com/chenxiaolong/RSAF/pull/80
[PR #82]: https://github.com/chenxiaolong/RSAF/pull/82
[PR #83]: https://github.com/chenxiaolong/RSAF/pull/83
[PR #84]: https://github.com/chenxiaolong/RSAF/pull/84
[PR #85]: https://github.com/chenxiaolong/RSAF/pull/85
[PR #86]: https://github.com/chenxiaolong/RSAF/pull/86
[PR #87]: https://github.com/chenxiaolong/RSAF/pull/87
[PR #88]: https://github.com/chenxiaolong/RSAF/pull/88
[PR #89]: https://github.com/chenxiaolong/RSAF/pull/89
[PR #90]: https://github.com/chenxiaolong/RSAF/pull/90
[PR #91]: https://github.com/chenxiaolong/RSAF/pull/91
[PR #92]: https://github.com/chenxiaolong/RSAF/pull/92
[PR #94]: https://github.com/chenxiaolong/RSAF/pull/94
[PR #95]: https://github.com/chenxiaolong/RSAF/pull/95
[PR #96]: https://github.com/chenxiaolong/RSAF/pull/96
[PR #97]: https://github.com/chenxiaolong/RSAF/pull/97
[PR #98]: https://github.com/chenxiaolong/RSAF/pull/98
[PR #99]: https://github.com/chenxiaolong/RSAF/pull/99
[PR #103]: https://github.com/chenxiaolong/RSAF/pull/103
[PR #104]: https://github.com/chenxiaolong/RSAF/pull/104
[PR #105]: https://github.com/chenxiaolong/RSAF/pull/105
[PR #107]: https://github.com/chenxiaolong/RSAF/pull/107
[PR #108]: https://github.com/chenxiaolong/RSAF/pull/108
[PR #109]: https://github.com/chenxiaolong/RSAF/pull/109
[PR #110]: https://github.com/chenxiaolong/RSAF/pull/110
[PR #111]: https://github.com/chenxiaolong/RSAF/pull/111
[PR #113]: https://github.com/chenxiaolong/RSAF/pull/113
[PR #114]: https://github.com/chenxiaolong/RSAF/pull/114
[PR #115]: https://github.com/chenxiaolong/RSAF/pull/115
[PR #116]: https://github.com/chenxiaolong/RSAF/pull/116
[PR #117]: https://github.com/chenxiaolong/RSAF/pull/117
[PR #118]: https://github.com/chenxiaolong/RSAF/pull/118
[PR #120]: https://github.com/chenxiaolong/RSAF/pull/120
[PR #121]: https://github.com/chenxiaolong/RSAF/pull/121
[PR #123]: https://github.com/chenxiaolong/RSAF/pull/123
[PR #125]: https://github.com/chenxiaolong/RSAF/pull/125
[PR #126]: https://github.com/chenxiaolong/RSAF/pull/126
[PR #129]: https://github.com/chenxiaolong/RSAF/pull/129
[PR #130]: https://github.com/chenxiaolong/RSAF/pull/130
[PR #133]: https://github.com/chenxiaolong/RSAF/pull/133
[PR #135]: https://github.com/chenxiaolong/RSAF/pull/135
[PR #136]: https://github.com/chenxiaolong/RSAF/pull/136
[PR #138]: https://github.com/chenxiaolong/RSAF/pull/138
[PR #143]: https://github.com/chenxiaolong/RSAF/pull/143
[PR #144]: https://github.com/chenxiaolong/RSAF/pull/144
[PR #145]: https://github.com/chenxiaolong/RSAF/pull/145
[PR #150]: https://github.com/chenxiaolong/RSAF/pull/150
[PR #154]: https://github.com/chenxiaolong/RSAF/pull/154
[PR #156]: https://github.com/chenxiaolong/RSAF/pull/156
[PR #160]: https://github.com/chenxiaolong/RSAF/pull/160
[PR #161]: https://github.com/chenxiaolong/RSAF/pull/161
[PR #162]: https://github.com/chenxiaolong/RSAF/pull/162
[PR #163]: https://github.com/chenxiaolong/RSAF/pull/163
[PR #165]: https://github.com/chenxiaolong/RSAF/pull/165
[PR #166]: https://github.com/chenxiaolong/RSAF/pull/166
[PR #171]: https://github.com/chenxiaolong/RSAF/pull/171
[PR #175]: https://github.com/chenxiaolong/RSAF/pull/175
[PR #176]: https://github.com/chenxiaolong/RSAF/pull/176
[PR #177]: https://github.com/chenxiaolong/RSAF/pull/177
[PR #178]: https://github.com/chenxiaolong/RSAF/pull/178
[PR #180]: https://github.com/chenxiaolong/RSAF/pull/180
[PR #181]: https://github.com/chenxiaolong/RSAF/pull/181
[PR #182]: https://github.com/chenxiaolong/RSAF/pull/182
[PR #183]: https://github.com/chenxiaolong/RSAF/pull/183
[PR #184]: https://github.com/chenxiaolong/RSAF/pull/184
[PR #186]: https://github.com/chenxiaolong/RSAF/pull/186
[PR #191]: https://github.com/chenxiaolong/RSAF/pull/191
[PR #192]: https://github.com/chenxiaolong/RSAF/pull/192
[PR #194]: https://github.com/chenxiaolong/RSAF/pull/194
[PR #197]: https://github.com/chenxiaolong/RSAF/pull/197
[PR #201]: https://github.com/chenxiaolong/RSAF/pull/201
[PR #202]: https://github.com/chenxiaolong/RSAF/pull/202
[PR #203]: https://github.com/chenxiaolong/RSAF/pull/203
[PR #204]: https://github.com/chenxiaolong/RSAF/pull/204
[PR #206]: https://github.com/chenxiaolong/RSAF/pull/206
[PR #207]: https://github.com/chenxiaolong/RSAF/pull/207
[PR #208]: https://github.com/chenxiaolong/RSAF/pull/208
[PR #212]: https://github.com/chenxiaolong/RSAF/pull/212
[PR #213]: https://github.com/chenxiaolong/RSAF/pull/213
[PR #218]: https://github.com/chenxiaolong/RSAF/pull/218
[PR #219]: https://github.com/chenxiaolong/RSAF/pull/219
[PR #222]: https://github.com/chenxiaolong/RSAF/pull/222
[PR #224]: https://github.com/chenxiaolong/RSAF/pull/224
[PR #226]: https://github.com/chenxiaolong/RSAF/pull/226
[PR #228]: https://github.com/chenxiaolong/RSAF/pull/228
[PR #229]: https://github.com/chenxiaolong/RSAF/pull/229
[PR #230]: https://github.com/chenxiaolong/RSAF/pull/230
[PR #231]: https://github.com/chenxiaolong/RSAF/pull/231
[PR #233]: https://github.com/chenxiaolong/RSAF/pull/233
[PR #234]: https://github.com/chenxiaolong/RSAF/pull/234
[PR #235]: https://github.com/chenxiaolong/RSAF/pull/235
[PR #236]: https://github.com/chenxiaolong/RSAF/pull/236
[PR #237]: https://github.com/chenxiaolong/RSAF/pull/237
[PR #238]: https://github.com/chenxiaolong/RSAF/pull/238
[PR #241]: https://github.com/chenxiaolong/RSAF/pull/241
[PR #242]: https://github.com/chenxiaolong/RSAF/pull/242
[PR #246]: https://github.com/chenxiaolong/RSAF/pull/246
[PR #248]: https://github.com/chenxiaolong/RSAF/pull/248
[PR #249]: https://github.com/chenxiaolong/RSAF/pull/249
[PR #250]: https://github.com/chenxiaolong/RSAF/pull/250
[PR #251]: https://github.com/chenxiaolong/RSAF/pull/251
[PR #252]: https://github.com/chenxiaolong/RSAF/pull/252
[PR #254]: https://github.com/chenxiaolong/RSAF/pull/254
[PR #255]: https://github.com/chenxiaolong/RSAF/pull/255
[PR #256]: https://github.com/chenxiaolong/RSAF/pull/256
[PR #259]: https://github.com/chenxiaolong/RSAF/pull/259
[PR #260]: https://github.com/chenxiaolong/RSAF/pull/260
[PR #263]: https://github.com/chenxiaolong/RSAF/pull/263
[PR #264]: https://github.com/chenxiaolong/RSAF/pull/264
[PR #265]: https://github.com/chenxiaolong/RSAF/pull/265
[PR #266]: https://github.com/chenxiaolong/RSAF/pull/266
[PR #267]: https://github.com/chenxiaolong/RSAF/pull/267
[PR #270]: https://github.com/chenxiaolong/RSAF/pull/270
[PR #273]: https://github.com/chenxiaolong/RSAF/pull/273
[PR #274]: https://github.com/chenxiaolong/RSAF/pull/274
[PR #276]: https://github.com/chenxiaolong/RSAF/pull/276
[PR #278]: https://github.com/chenxiaolong/RSAF/pull/278
[PR #280]: https://github.com/chenxiaolong/RSAF/pull/280
[PR #281]: https://github.com/chenxiaolong/RSAF/pull/281
[PR #283]: https://github.com/chenxiaolong/RSAF/pull/283
[PR #285]: https://github.com/chenxiaolong/RSAF/pull/285
[PR #288]: https://github.com/chenxiaolong/RSAF/pull/288
[PR #289]: https://github.com/chenxiaolong/RSAF/pull/289
[PR #290]: https://github.com/chenxiaolong/RSAF/pull/290
[PR #293]: https://github.com/chenxiaolong/RSAF/pull/293
[PR #294]: https://github.com/chenxiaolong/RSAF/pull/294
[PR #295]: https://github.com/chenxiaolong/RSAF/pull/295
[PR #296]: https://github.com/chenxiaolong/RSAF/pull/296
[PR #297]: https://github.com/chenxiaolong/RSAF/pull/297
[PR #300]: https://github.com/chenxiaolong/RSAF/pull/300
[PR #301]: https://github.com/chenxiaolong/RSAF/pull/301
[PR #305]: https://github.com/chenxiaolong/RSAF/pull/305
[PR #307]: https://github.com/chenxiaolong/RSAF/pull/307
[PR #308]: https://github.com/chenxiaolong/RSAF/pull/308
[PR #309]: https://github.com/chenxiaolong/RSAF/pull/309
[PR #310]: https://github.com/chenxiaolong/RSAF/pull/310
[PR #312]: https://github.com/chenxiaolong/RSAF/pull/312
[PR #313]: https://github.com/chenxiaolong/RSAF/pull/313
[PR #314]: https://github.com/chenxiaolong/RSAF/pull/314
[PR #315]: https://github.com/chenxiaolong/RSAF/pull/315
[PR #316]: https://github.com/chenxiaolong/RSAF/pull/316
[PR #317]: https://github.com/chenxiaolong/RSAF/pull/317
[PR #318]: https://github.com/chenxiaolong/RSAF/pull/318
[PR #319]: https://github.com/chenxiaolong/RSAF/pull/319
[PR #321]: https://github.com/chenxiaolong/RSAF/pull/321
[PR #322]: https://github.com/chenxiaolong/RSAF/pull/322
[PR #323]: https://github.com/chenxiaolong/RSAF/pull/323
[PR #325]: https://github.com/chenxiaolong/RSAF/pull/325
[PR #327]: https://github.com/chenxiaolong/RSAF/pull/327
[PR #328]: https://github.com/chenxiaolong/RSAF/pull/328
[PR #329]: https://github.com/chenxiaolong/RSAF/pull/329
[PR #330]: https://github.com/chenxiaolong/RSAF/pull/330
[PR #331]: https://github.com/chenxiaolong/RSAF/pull/331
[PR #332]: https://github.com/chenxiaolong/RSAF/pull/332
[PR #335]: https://github.com/chenxiaolong/RSAF/pull/335
[PR #337]: https://github.com/chenxiaolong/RSAF/pull/337
[PR #340]: https://github.com/chenxiaolong/RSAF/pull/340
[PR #344]: https://github.com/chenxiaolong/RSAF/pull/344
[PR #345]: https://github.com/chenxiaolong/RSAF/pull/345
[PR #346]: https://github.com/chenxiaolong/RSAF/pull/346
[PR #348]: https://github.com/chenxiaolong/RSAF/pull/348
[PR #349]: https://github.com/chenxiaolong/RSAF/pull/349
[PR #352]: https://github.com/chenxiaolong/RSAF/pull/352
[PR #353]: https://github.com/chenxiaolong/RSAF/pull/353
[PR #357]: https://github.com/chenxiaolong/RSAF/pull/357
[PR #358]: https://github.com/chenxiaolong/RSAF/pull/358
[PR #363]: https://github.com/chenxiaolong/RSAF/pull/363
[PR #365]: https://github.com/chenxiaolong/RSAF/pull/365
[PR #366]: https://github.com/chenxiaolong/RSAF/pull/366
[PR #367]: https://github.com/chenxiaolong/RSAF/pull/367
[PR #368]: https://github.com/chenxiaolong/RSAF/pull/368
[PR #369]: https://github.com/chenxiaolong/RSAF/pull/369
[PR #371]: https://github.com/chenxiaolong/RSAF/pull/371
[PR #372]: https://github.com/chenxiaolong/RSAF/pull/372
[PR #373]: https://github.com/chenxiaolong/RSAF/pull/373
[PR #375]: https://github.com/chenxiaolong/RSAF/pull/375
