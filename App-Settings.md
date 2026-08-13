This page shows more information about the in-app settings.

Note: this is updated as of `v1.0.5`!

Most new users may want to check out these settings:
- [Remember selected tabs](#remember-selected-tabs)
- [Pause with one click](#pause-with-one-click)
- [Subtitle style](#subtitle-style-1)

# Settings

## Interface

### Sign in automatically

Controls whether the previous user is automatically logged in or not

If not enabled, the switch user page is shown when the app opens

### Remember selected tabs

Whether to default to the last used tab on any page in the app with tabs (except Series Overview)

For example, if you want to default to the `Library` tab, enable this and when you select a library on the nav drawer, the library tab will be the default

### Play theme music

Whether to play theme music for movies, series, collections, etc

This also controls the volume, which is often higher than expected!

### Subtitle style

See [Subtitle style](#subtitle-style-1)

### Application Theme

Choose the overall color theme for the app

### Screensaver settings

These settings apply to both the in-app and OS screensaver

#### Use in-app screensaver

Whether the in-app screensaver should show after inactivity. This in-app screensaver only shows if Wholphin is open, not in other apps.

You can also enable the OS-level screensaver in system settings which will show even on other apps

#### Start after

How long before starting the screensaver

#### Duration

How quickly to change images

#### Show clock

Whether to show the clock or not. The clock does not move, so if you are concerned with burn-in, disable this!

#### Animate

Whether the images should slowly zoom in and out

This just adds a little bit of interest instead of fully static images

#### Max age rating

Controls which images to show based on the movie or show's parental rating

This can be used to ensure only suitable content is shown for children for example

Note: if the media has no parental rating, it will never be shown unless this setting is "No max"

#### Include types

What types of content to use for images
- Movies: any movies' backdrops
- TV Shows: any TV show backdrops
- Photos: photos from photo libraries (such as family photos!)

#### Start screensaver

Start the in-app screensaver to preview what it looks like

## Playback

### Skip forward

How many seconds to skip forward during playback using any method

### Skip back

How many seconds to skip back during playback using any method

### Skip back when resuming playback

How many seconds to skip back after resuming playback from paused

## Next up

### Show next up

When to show the next up media:
- At end of playback: Show when playback of the current media ends
- During end credits/outro: Show when the current media's outro is begins
- Never: Never show the next up item

### Auto play next up

Whether to automatically start the next media item when the next up is shown

### Delay before playing next up

If "Auto play next up" is enabled, how long to wait before playing next up

This delay can be stopped by pressing "Back"

### Passout protection

If "Auto play next up" is enabled, this controls how long to continue automatically playing the next up media while there no user interaction with the app

This is useful for limiting playback of episodes when you're try to fall asleep!

## User profile settings

These settings are specific to the current user

### Profile protection

Optionally add protection on this device when switching to the current profile

- None: no protection, anyone can switch to this profile on this device
- Require PIN: you must enter a PIN (D-Pad or numbers) to switch to this profile
- Require login: you must login to the server (using quick connect or your password) to switch to this profile

### Customize home page

Choose what is displayed on the home page on this device

### Customize navigation drawer items

Choose which libraries to display on the left navigation drawer. They can also be reordered.

Disabled libraries will show under "More"

### User interface language

Which language to use for the user interface for this user on this device

### More user profile settings

Settings to use or override user profile settings such as preferred audio or subtitle languages

## About

### Installed version

The current version of the app

You can long-press this to show the debug page

### Update

Shows whether there is an update available or not

This item is not shown if the app is installed via an app store

## More

### Seerr integration

Configure a Seerr server to use for discovering and requesting media

# Advanced Settings

## Interface

### Show clock

Whether to show the clock on most pages

### Backdrops style

How backdrop images should be displayed in the upper right

- Image with dynamic color: Show the backdrop image and derive colors from it to spread across the rest of the screen
- Image only: Show the backdrop image without dynamic colors
- None: Do not show the backdrop image

### Prefer showing logos for titles

Show the logo image on page headers. If there is no logo, plain text is used instead.

If disabled, the title of the media is shown as text instead of the logo

### Show media management options

Whether to show the "Delete" option for media, if the user has permission

This is shown on various pages and within the context menu

### Ratings display

Which ratings to show such a parent rating or critic rating

### Slideshow duration

If playing a slideshow, how long to show each photo

### Play videos during slideshow

If playing a slideshow, whether to play or skip video files

If enabled, videos always play their full length regardless of the slideshow duration setting

## Playback

### Pause with one click

During playback, whether D-Pad center should pause/resume playback

### Hide playback controls

How long to wait after no user interaction to hide playback controls

### Cinema mode

Whether or not to play intros/trailers before playback

The server must supply the intros/trailers typically via a plugin

### Default content scale

How to scale playback content by default. Most users do not need to change this

### Skip behavior

How different media segment types should be handled, eg automatically skip, show button (Ask to skip), or ignore it and do nothing

Note: if "Ask to skip" is chosen, the button is shown on screen for ~10 seconds. It is also shown in the playback controls while the segment is active.

### D-Pad seek bar mode

What to show on screen when seeking using D-Pad left or right
- Minimal: Shows a small seek bar along the bottom of the screen
- Trickplay: SHows a larger seek bar with trickplay (preview) images
- None: Shows nothing
  
### Max bitrate

THe maximum bitrate for playback. If media would otherwise be direct played and its bitrate exceeds this value, it will be transcoded instead.

### Refresh rate switching

Whether to switch the display refresh rate to match the media content or not

### Resolution switching

Whether to switch the resolution that is output by the device to match the media content or not

Enabling this also enables "Refresh rate switching"

### Show playback debug info

Whether the playback debug info should be shown by default or not

This can be toggled for the current playback session during playback as well

## Playback backend

Depending on the playback backend, some settings are behind another menu

### Playback backend

Which backend (engine) to use for playback by default. You can also override this in the context menu using "Play with"

See the [comparison between ExoPlayer and MPV](https://github.com/damontecres/Wholphin/wiki#exoplayer-vs-mpv)

- ExoPlayer: Use ExoPlayer by default
- MPV: Use libMPV by default
- Prefer MPV: Use libMPV by default except if the content is HDR
- External player: User another app for playback by default

### ExoPlayer settings

#### User FFmpeg decoder module

Wholphin has ffmpeg software based decoders for audio codecs such as DTS, etc. If these are used, the audio is output as PCM which many be limited to stereo on ARC (not eARC!) systems.

This settings controls when these decoders should be used
- Only use FFmpeg if no built-in decoder: Only use software based decoders if the device or OS doesn't have a decoder
- Prefer to use FFmpeg: Use ffmpeg always
- Never: do not use the software decoders, audio may be transcoded server-side instead

#### Always downmix to stereo

Whether surround sound audio should be down-mixed server-side to stereo. This is useful if your audio system does not support any surround sound.

#### Device supports AC3/Dolby Digital

Whether your Android TV device and audio system supports playing the AC3/Dolby Digital codec. If not, audio will be transcoded to AAC in most cases.

#### SSA/ASS subtitle playback

How should ASS subtitles be handled in ExoPLayer
- Direct play with libass: Use `libass-android` to decode ASS subtitles and display them
- DIrect play with ExoPlayer built-in: Use media3/ExiPlayer to decode ASS subtitles, this is more stable but much less accurate
- Burn in/transcode: Have the server transcode the video to burn in the ASS subtitles

#### Direct play PGS subtitles

Whether to direct play PGS (Blu-ray image-based) subtitles

Most user do not need to disable this!

#### Direct play dolby vision profile 7

If enable, override the detection of whether the device can play DV7

This is useful for NVIDIA Shield devices which mistakenly report they don't support DV7 playback

If you enable this but the device does not actually support DV7, then playback will fail.

#### AV1 software decoding

Whether to enable software based decoding the av1 codec using Dav1d. If enabled, only sufficiently powerful devices can do this, less powerful devices will shutter or crash.

If a device supports hardware AV1 decoding, this settings doesn't do anything

### MPV

#### MPV: Use hardware decoding

Whether libMPV should use hardware based decoding

Most user should not disabled this. Developers likely need to disable this for emulator testing

#### Mpv: Use gpu-next

Whether to use the [gpu-next video driver](https://mpv.io/manual/stable/#video-output-drivers-gpu-next). If disabled, `gpu` is used.

While it is preferred, enabling this can cause playback issues on some device, notably NVIDIA Shield.

#### Edit mpv.conf

Manually specific [MPV options](https://mpv.io/manual/stable/#options)

## Updates

This section is not available if the app is installed via app stores

### Automatically check for updates

Whether the app should query for updates automatically or not

### Update URL

The GitHub release API compatible URL to use to check for updates

By default, the stable URL is used: https://api.github.com/repos/damontecres/Wholphin/releases/latest

This can changed to install/update unstable, development builds. See [development branch testing](https://github.com/damontecres/Wholphin/wiki/Development-branch-testing)

## More

### Quick connect

Authorize another device to log in using the current user via Quick Connect

### Send app logs to current server

See [Gathering the app logs](https://github.com/damontecres/Wholphin/wiki/Gathering-app-logs)

### Send crash reports

If the app crashes, whether to prompt to send a crash log to last connected server or not

See also [crash report](https://github.com/damontecres/Wholphin/wiki/Gathering-app-logs#app-crash-report)

### Verbose logging

If enable, the app logs significantly more information. This can slightly reduce app performance.

This is VERY useful if you need to report a bug!

### Image disk cache size

How large the image cache should be. Reduce if you don'y have much free space. Increase to improve performance.

### Clear image cache

Shows how much cache is being used, both in memory and on disk (above).

Click this will clear both cache and all images will be re-fetched from the server.

## Experimental settings

See https://github.com/damontecres/Wholphin/wiki/Experimental-settings

## Subtitle style

### Font size

How large the subtitle font should be

### Font color

Color of the subtitles

### Bond font

Whether to bold the font (make "thicker")

This doesn't work for MPV as of `v1.0.5`

### Italicize font

Whether to italicize the font

This doesn't work for MPV as of `v1.0.5`

### Font opacity

How transparent text subtitles should be. Lower values mean more transparent, so 100% means no transparency at all

This does not affect image-based subtitles

### Edge style

Choose the edge of the subtitle text

- None: no edge
- Shadow: a shadow-like backing to the text
- Outline: outline the text

### Edge color

If edge style is not None, this the color the edge shadow or outline will be

### Edge size

If edge style is not None, this is how large the edge should be

### Background style

Choose a background for the subtitles

- None: no background
- Wrapped: show as small as possible background around multi-line text
- Boxed: show a background that fills the entire width and height of multi-line text

### Background color

If background style is not None, this the color of the background

### Background opacity

If background style is not None, this is how transparent the background should be

### Margin

The relative percentage of the screen _below_ the text subtitles


### Image subtitle opacity

How transparent should image-based (eg PGS or VOBSUB) subtitles be

This does not affect text-based subtitles