# Grayjay Patched

Grayjay so far is the least crappy Android app for YouTube. Everything else sucks when dealing with and downloading playlists, which is what I primarily use it for. So I patched it a little to my liking.

## License

The original workflow and documentation in this repository are licensed under
the [MIT License](LICENSE). Grayjay builds and third-party patches are covered
by their respective upstream licenses.

## Installation and updates

Install an APK from the [latest release][latest]. For Grayjay Unstable, choose
`app-unstable-<architecture>-debug.apk`, or
`app-unstable-universal-debug.apk` if you are unsure of your device's architecture.
Use the same Grayjay flavor you already have installed to keep your data and
settings.

Install the first release with the GitHub updater manually. After that, with
Grayjay's automatic updates enabled, the stable and unstable builds check this
repository's latest release and download the APK for their own flavor and your
device's preferred supported architecture. The workflow keeps using the same
signing key, and Android handles installation.

## Feed item limit

Open **Settings → Other → Feed item limit**. The default is 10 items. Enter 0
for infinite scroll, or enter a positive number to set your own limit. Refresh
the feed after changing the setting.

## Build workflow

[Build and Release Grayjay APK][workflow] checks upstream `master` every 30
minutes. You can also run it manually. It builds when the upstream commit or
the local build inputs change, applies the patches in numeric order, and
publishes the APKs and update manifest together.

The patches were refreshed against upstream commit
[`134d2c57913d`][upstream-commit]. Original patch sources are listed in
[`patches/README.md`](patches/README.md).

[latest]: https://github.com/JakeHPark/grayjay-patched/releases/latest
[workflow]: https://github.com/JakeHPark/grayjay-patched/actions/workflows/build-grayjay.yml
[upstream-commit]: https://github.com/futo-org/grayjay-android/commit/134d2c57913d08327e36a5b82199352bdc847bc1
