<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/selfhst/icons/png/aiostreams-light.png">
    <img alt="AIOStreams" src="https://cdn.jsdelivr.net/gh/selfhst/icons/png/aiostreams.png" width="128" height="128">
  </picture>
</p>

<h1 align="center">AIOStreams</h1>

<p align="center">
  AIOStreams brings your Stremio addons, debrid services and Usenet together into one list, filtered, sorted
  and formatted your way, and plays it in Stremio or in its own apps for every screen.
</p>

<p align="center">
  <a href="https://github.com/Viren070/AIOStreams"><strong>Main repository</strong></a> ·
  <a href="https://docs.aiostreams.viren070.me">Docs</a> ·
  <a href="https://github.com/Viren070/AIOStreams/releases/latest">Releases</a> ·
  <a href="https://discord.viren070.me">Discord</a>
</p>

The project itself lives at [Viren070/AIOStreams](https://github.com/Viren070/AIOStreams). This
organisation holds the pieces other projects can use on their own:

| Repository | What it is |
| --- | --- |
| [addon-sdk](https://github.com/AIOStreams/addon-sdk) | Build addons for AIOStreams and Stremio with every field of the AIOStreams addon protocol ([npm](https://www.npmjs.com/package/@aiostreams/addon-sdk)) |
| [release-parser](https://github.com/AIOStreams/release-parser) | Parse torrent and Usenet release names: title, year, episodes, resolution, quality, codecs, audio and languages ([npm](https://www.npmjs.com/package/@aiostreams/release-parser)) |
| [engine](https://github.com/AIOStreams/engine) | Streams torrents and Usenet releases to a player as it reads them, beside the server or inside the apps ([releases](https://github.com/AIOStreams/engine/releases)) |
| [impersonate](https://github.com/AIOStreams/impersonate) | Send HTTP requests the way another client does: its TLS ClientHello, HTTP/2 setup and header encoding ([Go](https://pkg.go.dev/github.com/AIOStreams/impersonate)) |
| [renderer](https://github.com/AIOStreams/renderer) | Runs the web app on Android, Samsung and LG TVs without a browser ([releases](https://github.com/AIOStreams/renderer/releases)) |
| [libs](https://github.com/AIOStreams/libs) | libmpv, FFmpeg and libass, built for the apps on Android, Windows and macOS |
| [media](https://github.com/AIOStreams/media) | Rust crates for seek-bar thumbnails and subtitle timelines of videos streamed over HTTP |
| [WebGPU-Player](https://github.com/AIOStreams/WebGPU-Player) | Our fork of WebGPU Player, a WebGPU and WebCodecs video player for the browser ([npm](https://www.npmjs.com/package/@aiostreams/webgpu-player)) |
| [jassub](https://github.com/AIOStreams/jassub) | Our fork of JASSUB, which draws ASS subtitles in the browser with libass ([npm](https://www.npmjs.com/package/@aiostreams/jassub)) |
| [fsmux](https://github.com/AIOStreams/fsmux) | Serve any filesystem over NFSv4, WebDAV and FUSE ([npm](https://www.npmjs.com/package/@aiostreams/fsmux)) |
| [seanime-extensions](https://github.com/AIOStreams/seanime-extensions) | A Seanime plugin, torrent provider and custom source for AIOStreams ([npm](https://www.npmjs.com/package/@aiostreams/seanime-extensions)) |
| [mpv](https://github.com/AIOStreams/mpv), [FFmpeg](https://github.com/AIOStreams/FFmpeg), [libass](https://github.com/AIOStreams/libass) | Our forks: upstream plus our patches, on each repository's `aiostreams` branch |
