# Current functionality

## sMAN / webMAN vanilla features
- FTP server with remote control functions (shutdown/restart)
- WWW server with remote control functions (shutdown/restart/mount/cpursx/insert/eject/setup)
- Support for the loading and browsing of [local] PS3 games in ISO and folder format, DVD videos in ISO format, Blu-ray movies in ISO format, PS1/PS2/PSP games in ISO format with cover display
- NETISO support for network loading and browsing of PS3 games in ISO and folder format, DVD videos in ISO format, Blu-ray movies in ISO format, and PS1 games in ISO format.
- NTFS support for PS3 and PS1 games in ISO format, Blu-ray movies in ISO format and DVD Video in ISO format
- Manual and Dynamic Fan Control and in-game temperature monitoring
- PAD shortcuts (*open include/combos.h for a complete list of shortcuts)
- Keep external USB device alive & Reset USB Bus
- Mount last game or AUTOBOOT.ISO to system startup
- Support direct access to NTFS devices through web & ftp (1.45 / 1.45.11)
- XMB integration XMB proxy (1.46 / 1.46.00)
- Integrated prepNTFS (1.47)

## webMAN MOD extended features

### Installer & GUIs
- Easy installer/updater with 4 editions: full, lite, standard (rebug) & nonCobra.
- Built-in online updater from XMB menu
- New icons created by Berion & Brunolee
- VSH Menu integration (hold `SELECT` to show the menu)
- sLaunch GUI integration (hold `START` or `R2` + `L2` on XMB to show the game menu GUI)
- FPS Counter integration (hold `L3`+`R3` to toggle the plugin)
- Coverflow web-GUI (`/games.ps3`) provides a mobile/desktop friendly GUI for fast selection of games.
- Grid web-GUI (`/index.ps3`) display games with resizable icons and content can be filtered by type/device/name
- web-GUI for Temperature monitoring: `/cpursx.ps3`, `/cpursx.html` & `/tempc.html` or `/tempf.html` (gauges)
- 2 GUI Themes: sMAN-like graphical interface & webMAN original theme
- LaunchPad integration (DeViL303's mod to use What's New section to mount games)
- PhotoGUI integration (DeViL303's mod to use Photo albums to mount games)
- XMBM+ integration when grouping of XMB content is disabled (v1.33.03)
- Support for a custom XML menu (wm_custom.xml) integrated into webMAN Games menu
- Install packages from any folder using web command: `/install.ps3<path>`

### Localization & Regional settings
- Translated into 23 languages
- Support for changing BD/DVD region
- Game listing using localized titles in PARAM.SFO

### Content organization & information display
- Title ID can be displayed on XMB menu (next to the title or as "info" text) or press `R2`+O to show the info of the mounted game
- Covers are shown using the Title ID found in the file name of the ISO or folder name (JB game).
- Option to display original file name or title name from PARAM.SFO
- Option to display covers as discs, ICON0.PNG or covers from multiMAN, IRISMAN, ManaGunZ repository or in the same folder of the ISO
- Option to display covers from a cover server (free service provided by DeViL303)
- Optional Video subfolder to "Bluray™ and DVD" folder (Display RetroXMB videos, videos on USB devices and Data Disc icon)
- Extended system information via /cpursx.ps3 (Title ID, game icon, APP Version, IDPS/PSID, CFW version, last played game, console's run time & number of boots)
- Display Play time & startup time ẃith `SELECT`+`START` and `/cpursx.ps3` (Use `SELECT`+`START`+`R2` to display Game ID, Title, play time and more in-Game info)
- Use the "home" path to define the default path for `/app_home/PS3_GAME` on startup and for `R2`+`START` (e.g. make `★ app_home/PS3_GAME` start multiMAN, IRISMAN, Rebug Toolbox, etc.)
- Set a "home" application to `app_home/PS3_GAME` when a game is unmounted or through a combo using the web command `/app_home.ps3<path>`
- Support for listing & launching NPDRM games stored in /dev_hdd0/game or the GAMEI folder on a FAT32 USB media or NET host, in addition to ISOs and JB folders
- Support for excluding games by file name & Title ID using wm_ignore.txt
- Display notifications with custom icons & sound
- Monitor system information with an FPS Counter overlay or popups using the /popup.ps3@info tags

### Extended game mounting support
- Automatically launch a game when mounted from XMB by pressing and holding the X button
- Automatic focusing on a category column or disc icon based on content type
- Support for multiCD PSXISO games stored as ISO in HDD0 or on a FAT32 USB. Eject/Insert a USB0 device to mount the next CD
- Ability to mount PSP games stored on exFAT/NTFS/ext2/3/4/NET devices without copying the file to the internal HDD (1.47.27) - Requires prepISO 1.27 or later
- Ability to mount PS2 Classics games with PS2 Classic Launcher (`.BIN.ENC`)
- Ability to mount PSX games with CD sector sizes: 2352, 2048, 2336, 2448, 2328, 2340, 2368
- Automatic CONFIG creation for PS2ISOs and PS2 Classics using config database from ManaGunZ or the database in CONFIG created by the installer
- Automatic patching of blacklisted PS2 demos (SCED***** & SLED*****, PS2 SOCOM games)
- Scanning & launching of package files extracted to the GAMEI folder on a FAT32 USB or NET host. The naming schema for the folders can be title_id or content_id
- Support for launching SELF applications via PKG/ROM Launcher or through the XMB icon: `★ app_home/PS3_GAME`
- Integrated external gameDATA allows for the installation of packages & game data on external USB drives
- Integrated prepNTFS allows for the scanning of the PS3ISO, PSXISO, BDISO & DVDISO folders on NTFS devices without the need to run prepISO/prepNTFS
- Support for *.ntfs[BDFILE]* (fake ISOs created by IRISMAN or prepISO/prepNTFS) - Used to play AVI/MP4 movies or to install large packages stored on NTFS drives
- Support for mounting games on exFAT/NTFS drives using raw_iso.sprx (rawseciso by Estwald) - Supports fake ISO
- Option to mount ISOs in a `app_home/PS3_GAME` icon
- Support for last_game.txt / autoboot on nonCobra edition
- Auto install PKG mounted from exFAT/ext/NTFS (reduce steps needed to install a PKG)
- Experimental support for mounting ISOs compressed in zip & 7-zip archives.
- Gameboot per system emulator. Requires Multi Gameboot MOD by DeViL303. Supports 20 Gameboots animations.
- [Artemis game](https://github.com/bucanero/ArtemisPS3) patching engine is included since build 1.47.41. The codelist .ncl is auto-copied when a game is started.

### Emulation features
- ROMS support via PKG/ROM Launcher and RetroArch (supports internal HDD/USB/NET storage with custom icons & background images)
- Ability to select an emulator for PS1 and PS2 on backwards compatible consoles (`L2` = ps*_emu, `R2` = ps*_netemu, R1 = toggle emulator during mount process)
- PS2 Launcher / PSP Launchers can be integrated into webMAN Games menu for easy access
- Auto install / auto select PSP emulator for PSP games using decrypted MINIS.EDAT / MINIS2.EDAT

### File management & navigation
- Improvements to the File Manager (file & folder icons, links to navigate faster, mount ISO, mount `net0/` or `net1/`, preview images, file truncation, copy/paste/delete files & folders)
- Copy operations use shadow copy on hdd0 for faster copy operations
- Support for ripping a game from disc to hdd0 or copying from hdd0 to usb000 or from usb00x to hdd0.
- Shorter URL to access paths & files. Use "home" path in /setup.ps3 to search in a user defined folder.
- Support for MD5 hash verification of files stored on PS3 (internal HDD & USB FAT32 only)
- Support editing small text files (up to 1,300 bytes) through the web interface
- Folder size statistics
- Ability to change file permissions
- Hex File Viewer (internal HDD/FAT32/NTFS/exFAT/ext2/3/4)
- Experimental support for zip archives (rar, 7z, bz2, tgz, tar are fully supported). Requires `PKGLAUNCH` & `app_home/PS3_GAME` icon.
- Unlock up to 8% more space on the internal HDD using /unlockhdd.ps3 Thanks to 3141card (picard)

### Network features
- Update to the latest release from XMB
- PS3 Manager API Support (PS3MAPI) compatible with RTM tools
- FTP server includes new SITE commands for copying/pasting files locally, unmounting a game, toggling external gamedata, toggling dev_blind and changing file attributes
- Extended support for up to 5 simultaneus remote servers
- Auto configure remote IP address when /setup.ps3 is accessed from a remote client
- Support for navigating a remote network servers even if they have content scanning disabled
- Share games with other PS3 systems on LAN with NETISO (ISO Only)
- Download files & install PKGs remotely or with gamepad shortcuts
- /dev_blind and /dev_hdd1 are auto-mounted when accessed via FTP or http or from XMB
- Support for local web chat (source code only)

### Automation
- Support for user defined combos (pad shortcuts)
- Virtual pad allows sending of button events remotely using [http://pad.aldostools.org](http://pad.aldostools.org) on a web browser or with webPAD software (Windows only)
- Several shortcuts to toggle Cobra, swap Rebug files, mount net0/ or net1/, show IDPS/PSID, etc.
- Automatically remap to /dev_hdd0/packages on unmount (`SELECT`+O) allows for Installing All PKG format Packages stored on HDD0
- Support for auto-launching any supported ISO, game folder or URL link on startup. webMAN vanilla only can mount AUTOBOOT.ISO
- Support for auto-fixing games that require higher FW version (4.20 and later)
- Support batch script automation launching on startup (dev_hdd0/boot_init.txt or dev_hdd0/autoexec.bat), on XMB load (/dev_hdd0/onxmb.bat) or on remote command (/play.ps3/<script-file>.bat)
- Launch mounted games with /play.ps3 command. Once a game is mounted via the web interface, click on the displayed icon to launch the game on the PS3.
- Execute XMB functions with /play.ps3 command. (e.g: `/play.ps3?col=network&seg=seg_premo`) <- this will start Remote Play server from XMB.
- Multiple Web Command interfaces via HTTP, FTP, PS3MAPI or file polling (dev_hdd0/tmp/wm_request)
- Option for auto-playing music or video when the system starts, through a combo that calls /browser.ps3$music or using the /browser.ps3$video command
- Combo `L3`+`R3`+`L2` allows to set the XMB multimedia player as a background/dynamic theme.
- Combo `L3`+`R3`+`L2`+`R2` allows to browse the XMB during package installation.
- Support for automatic mapping of libsound.sprx from `/dev_hdd0/tmp`
- Support for enabling/disabling noBD patch needed to remarry BD drive
- Support for relinking identical files in `/dev_hdd0/GAMES` and `/dev_hdd0/game` using `/stat.ps3<path>&id=<title_id>?fast`
- Support for auto-changing of random or specific wallpapers and VSH resources like backgrounds, themes, impose, coldboot_*.ac3, lines.qrc, canyon.qrc, earth.qrc when system starts.
- A comprehensive set of web commands and features for customization. Link in [Web Commands Documentation](https://www.psx-place.com/threads/webman-mod-web-commands.1508/)

### Stealth features
- Support for dumping and spoofing of IDPS/PSID/act.dat
- Support for automatic or manual removal of CFW syscalls and spoofing console id (IDPS/PSID)
- "Offline" mode (blocks some PSN/tracking servers) and automatic restoring when CFW syscalls are removed. Game updates still work in this mode. (v1.33.03)
- Scan for games on the stealth folder "/video"

### Safety & security features
- Improved temperature monitoring (max & min fan speed, auto#2 mode, improved algorithm for dynamic fan control)
- Increased security: ADMIN mode blocks access to critical functions like /setup.ps3, /delete.ps3; Password for FTP server access; limit remote access to specific IP
- dev_bdvd/PS3_UPDATE is redirected to prevent an accidental update if a game disc is inserted in the drive
- Extended Content Profile Grouping (v1.33.07) - common files + individual content (4 profiles)
- Safe upload mode prevents a brick/semi-brick in case of a power-loss during ftp uploads to /dev_blind.
- System update redirected to /dev_hdd0/ps3-updatelist.txt using an internal proxy (allows bypassing of the FW version check on PSN login)

### Memory & debugging
- Use `L1`+`R1`+`△` to switch between Full/Standard and Lite editions to balance between memory usage & features
- All LV2 peek/pokes are done through syscalls 8/9 (CFW only) - syscalls 6/7 used only by PS3HEN
- Web Debugger (remote peek/poke/find bytes, dump lv1 & lv2 memory)
- PS3MAPI web GUI debugger (process view, memory browse/change, attach/unload plugins to the process, syscall managament)
- MIN+ memory profile (same as MIN but uses 512K and 2.5X more buffer for PS3 games)
- MAX+ memory profile (same as MAX 1280K for PS3 games, others buffer is reduced, eg: 2X less buffer for ftp and 4X for DVD etc...)
- Support for up to 3MB from 4 available VSH memory containers [MC] (bg, fg, debug, app)
- Search for text or binary strings and wildcard patterns in LV1, LV2, process memory range or binary files
- Patch LV1, LV2, process memory or binary files. Can be chained with searching for text or binary strings and patterns.
- Dump full RAM, LV1, LV2, VSH, RSX or a process memory range.
- Support for remote viewing & updating XRegistry settings
- Remote syscalls

### Screen & video capture
- Capture XMB screen in BMP format
- XMB screen control using /xmb.html (experimental feature)
- Enable in-game screen capture on CFW that does't already support the feature.
- Integrated Mysis video_rec plugin and get klicensee used by NPDRM content
