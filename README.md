# Gallery + Text Grab

An unofficial copy of [Fossify Gallery](https://github.com/FossifyOrg/Gallery) with a **Copy text** button in the image editor. Take a screenshot, tap edit, and copy the text out of it, offline.

**[Download the APK](https://github.com/hookseye/Gallery-TextGrab/releases/latest)**

> Modified from Fossify Gallery 1.14.3 on 30 December 2026. The Fossify team does not make or support this version, so please report problems [here](https://github.com/hookseye/Gallery-TextGrab/issues), not to them.

## Setup

1. Install [Text Grab](https://github.com/hookseye/TextGrab/releases/latest) (Android 11 or newer, ARM phones). The button opens the image there, and nothing else in the gallery needs it.
2. Install the APK from this page. It has its own app ID, so it sits beside the original gallery.
3. Open an image for editing from any app, then choose **Gallery + Text Grab** and **Always**. Android may ask once for PNG and once for JPG. If the original gallery opens instead, clear its defaults in App info.

The button is at the bottom right of the editor. If you have cropped or rotated the image, Text Grab gets that version. Otherwise it gets the original.

## What is different

- The Copy text button
- Its own name and app ID (`org.fossify.gallery.textgrab`)
- The editor no longer reuses an outdated copy when you edit an image again after overwriting it
- About no longer links to the Fossify bug tracker, and its FAQ says this is a modified version

There are no automatic updates. Tested on an Android 16 emulator only.

## Build

Needs JDK 17 or newer and the Android SDK (platform 36). For a signed APK, first copy `keystore.properties_sample` to `keystore.properties` and fill it in.

```
./gradlew :app:assembleFossRelease
```

The changes are on the `text-grab` branch, on top of the `1.14.3` tag.

## License

[GPL-3.0](LICENSE), like the original. All credit for the gallery goes to [Fossify](https://www.fossify.org) and its contributors.
