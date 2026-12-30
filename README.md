# Grayjay Patched

Grayjay so far is the least crappy Android app for YouTube. Everything else sucks when dealing with and downloading playlists, which is what I primarily use it for. So I patched it a little to my liking.

<a href="Screenshot.jpg"><img src="Screenshot.jpg" width="280" alt="Grayjay Patched screenshot"></a>

## License

The original workflow and documentation in this repository are licensed under
the [MIT License](LICENSE). Grayjay builds and third-party patches are covered
by their respective upstream licenses.

## Installation and updates

Install an APK from the [latest release][latest]. For Grayjay Unstable, choose
`app-unstable-<architecture>-debug.apk`, or
`app-unstable-universal-debug.apk` if you are unsure of your device's architecture.
Use the same Grayjay flavour you already have installed to keep your data and
settings.

## Included patches

- **Playlist sorting.** Open a playlist and tap **Sort** to reorder videos
  by title, date added to the playlist, or release date. Each option works
  in both directions and saves the new order.
  [Playlist sorting patch](patches/001-sort-playlist-videos.patch)
- **Hide comments, ratings, and chat.** Turn on **Advanced settings** to
  find the switches. In **Settings → Comments**, you can hide the Polycentric
  and platform comment tabs independently. In **Settings → Other**, you can
  hide either source's likes and ratings, or hide live chat and replay chat.
  [Comments, ratings, and chat patch](patches/002-hide-comments-ratings-chat.patch)
- **Configurable feed item limit.** Go to **Settings → Other → Feed item
  limit**. The default is 10 items. Enter 0 for infinite scroll, or enter a
  positive number to set your own limit. Refresh the feed to apply the change.
  Once the limit is reached, the feed stops fetching pages and the bottom
  loading spinner stays hidden.
  [Feed item limit patch](patches/003-disable-infinite-scroll.patch)
- **Custom download folder.** On Android 11 or later, go to **Settings →
  Downloads → Download folder** and grant **All files access** to choose a
  folder on your phone or SD card. Grayjay saves new downloads in a
  `Grayjay Downloads` subfolder. You can move existing downloads, switch
  new downloads back to private app storage, or use **Find folder** to
  relink missing files. **Export folder** controls where exported copies
  are saved.
  [Download folder patch](patches/004-change-download-directory.patch)
- **Updates from GitHub.** If automatic updates are enabled, the stable and unstable
  builds check this repo's latest release and download the APK for the
  installed flavor and device architecture. The workflow uses the same
  signing key across builds so Android can install updates in place.
  [GitHub updater patch](patches/005-github-release-updates.patch)

- **Markdown playlist export.** Open a playlist and choose **Share → Export as
  Markdown** to save a `.md` file with video and channel links in playlist order.
  Playlists with multiple YouTube videos also include a combined YouTube link.
  [Markdown export patch](patches/006-export-playlists-as-markdown.patch)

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
