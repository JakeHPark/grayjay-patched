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

<details>
<summary>Example Markdown playlist</summary>

# awesome longing

[Playlist on YouTube](https://www.youtube.com/watch_videos?video_ids=NWrs5sGun-Y,W8a4sUabCUo,7YDkrJaiCrw,Scq65uGROKk,QxNegMVT4xU,xLEQzfqO_l0,J4tGr9WhSzU,kLxCjIHhV-g,oUFJJNQGwhk,5YXVMCHG-Nk,5kp0dw4MuWs,Ne0KYyGEBFc,Xp8Ep1W-azw,q0dP7iZv9K0,Nqw0ThjtxyY,C4OBdfXMI6s,lAwYodrBr2Q,P-FxNhLsPuo,AUARjexCTlQ,oBKpJiVEcnU,OxgiiyLp5pk,d9UrmbF2o9w,dzNvk80XY9s,7hvsUHNyUhk)

- [Elgar - Salut D'Amour (Love Greeting)](https://m.youtube.com/watch?v=NWrs5sGun-Y)—from [Classical Music Only](https://www.youtube.com/channel/UCosLBx23zc-5OaEbAkl3QIg) on YouTube
- [Ruth B. - Dandelions (Audio)](https://www.youtube.com/watch?v=W8a4sUabCUo)—from [Ruth B.](https://www.youtube.com/channel/UCXc-hFBjZWFtwrIK91vHB8A) on YouTube
- [AURORA - Exist For Love](https://m.youtube.com/watch?v=7YDkrJaiCrw)—from [AURORA](https://www.youtube.com/channel/UCNjHgaLpdy1IMNK57pYiKiQ) on YouTube
- [The Greatest Showman Lyric Video - Rewrite the Stars (2018) | FandangoNOW Extras](https://www.youtube.com/watch?v=Scq65uGROKk)—from [Fandango (Stream)](https://www.youtube.com/channel/UC4l6ZhkOzxIxvCSzDr4HKqg) on YouTube
- [林志炫《Writing's On The Wall》-《歌手2017》第6期 单曲纯享版The Singer【我是歌手官方频道】](https://www.youtube.com/watch?v=QxNegMVT4xU)—from [MangoTV Music Channel](https://www.youtube.com/channel/UCwnDGKPgpRsJUjuSGhATAmg) on YouTube
- [Dimash Qudaibergen - Love Is Like A Dream (Live in Moscow, A Gift for Alla)](https://www.youtube.com/watch?v=xLEQzfqO_l0)—from [Dimash Qudaibergen](https://www.youtube.com/channel/UCGBxbj_RMKB22rhJnK9qReg) on YouTube
- [Dimash - Unforgettable Day (English subtitles) Famous D8 🤯](https://www.youtube.com/watch?v=J4tGr9WhSzU)—from [David Sin Mas](https://www.youtube.com/channel/UCaovJ9Dro3Q6pMTSTdu_LTg) on YouTube
- [\[ENG SUB\] Димаш Кудайбергенов - Грешная Страсть / Dimash - Sinful Passion (No Glitch, FHD, 50fps)](https://www.youtube.com/watch?v=kLxCjIHhV-g)—from [Zominion](https://www.youtube.com/channel/UCsPcdS-6JoS0jlAeem-B75w) on YouTube
- [The Cinematic Orchestra - 'To Build A Home' (Official Video)](https://www.youtube.com/watch?v=oUFJJNQGwhk)—from [Ninja Tune and The Cinematic Orchestra](https://www.youtube.com/channel/UCEXRv_qihRwjsV91ftx23-A) on YouTube
- [Damien Rice - The Blower's Daughter - Official Video](https://www.youtube.com/watch?v=5YXVMCHG-Nk)—from [Damien Rice](https://www.youtube.com/channel/UCT6qPO7KIAdo5jgkXRJ1bag) on YouTube
- [Lara Fabian - Je Suis Malade](https://www.youtube.com/watch?v=5kp0dw4MuWs)—from [RadioUtopia Video Creations](https://www.youtube.com/channel/UC8bX_BM3oc-IcIy0zPRH2QA) on YouTube
- [Tamino - Habibi (official audio)](https://m.youtube.com/watch?v=Ne0KYyGEBFc)—from [undayrecords](https://www.youtube.com/channel/UCMwIA7bZpocSZZIibMhfhtw) on YouTube
- [\[MV\] Park Hyo Shin(박효신) \_ Goodbye(굿바이)](https://www.youtube.com/watch?v=Xp8Ep1W-azw)—from [1theK (원더케이)](https://www.youtube.com/channel/UCweOkPb1wVVH0Q0Tlj4a5Pw) on YouTube
- [Iron \& Wine - Passing Afternoon](https://www.youtube.com/watch?v=q0dP7iZv9K0)—from [PsyPars](https://www.youtube.com/channel/UCEj5HIldqOZbGc87y-sGVtg) on YouTube
- [Dmitri Shostakovich - Romance (from The Gadfly, Op. 97a)](https://www.youtube.com/watch?v=Nqw0ThjtxyY)—from [Diana-Maria Turcu](https://www.youtube.com/channel/UCDlpFb6Mje4dKP9UNaTAcTg) on YouTube
- [\[풀버전\] 정재일(Jung jae il)x박효신(Park hyo shin), 하얀 겨울이 떠오르는 '겨울소리'♪ 너의 노래는(Your Song) 4회](https://www.youtube.com/watch?v=C4OBdfXMI6s)—from [JTBC Entertainment](https://www.youtube.com/channel/UCFL1sCAksD6_7JIZwwHcwjQ) on YouTube
- [M83 - "Wait" (Official Video)](https://m.youtube.com/watch?v=lAwYodrBr2Q)—from [Creators](https://www.youtube.com/channel/UC_NaA2HkWDT6dliWVcvnkuQ) on YouTube
- [Grégory Lemarchal - SOS d'un terrien détresse - Lyrics](https://www.youtube.com/watch?v=P-FxNhLsPuo)—from [Demi Lune](https://www.youtube.com/channel/UCbeCzlucMTD5v0Nwud7MUPg) on YouTube
- [Dimash Qudaibergen - SOS d'un terrien en détresse (Live) | DIMASH DIGITAL SHOW](https://www.youtube.com/watch?v=AUARjexCTlQ)—from [Dimash Qudaibergen](https://www.youtube.com/channel/UCGBxbj_RMKB22rhJnK9qReg) on YouTube
- [Park Hyo Shin 박효신\_숨 (Breath)\_Official Music Video](https://m.youtube.com/watch?v=oBKpJiVEcnU)—from [Glove Entertainment](https://www.youtube.com/channel/UCtZZlupjZO7sLH2j3urhijg) on YouTube
- [박효신(Park Hyo Shin) - 야생화(Wild Flower) Special Video](https://www.youtube.com/watch?v=OxgiiyLp5pk)—from [Jellyfishenter](https://www.youtube.com/channel/UCqEAlQNINdzjSpvCgplQrvA) on YouTube
- [D I M A S H--"UNFORGETTABLE DAY" with Terry Lin --Jackie Chan Action Film Festival-\[ENG/ESP Subs\]](https://www.youtube.com/watch?v=d9UrmbF2o9w)—from [Dimashzone](https://www.youtube.com/channel/UClQeSaWgHEGgTfS8o0RbOdw) on YouTube
- [Sleeping At Last - "Saturn" (Official Music Video)](https://m.youtube.com/watch?v=dzNvk80XY9s)—from [Sleeping At Last](https://www.youtube.com/channel/UCvUYLLON82Gx6MW62xTLVLQ) on YouTube
- [Panic! At The Disco - The End of All Things (Subtitulada en español)](https://www.youtube.com/watch?v=7hvsUHNyUhk)—from [Miss Jackson](https://www.youtube.com/channel/UCkPvaVepN_AXprFBIoVQZCQ) on YouTube

</details>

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
