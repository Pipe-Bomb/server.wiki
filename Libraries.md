# Libraries

A library is a music source registered by a plugin. Each library exposes a set of tracks to the Pipe Bomb server — the server indexes them, stores their metadata, and streams audio from them.

## What a library is

Libraries are provided by plugins via `registerLibraryHandler(handler)`. A single plugin can register multiple library handlers (e.g., one per configured source directory). The server identifies each library by a `(pluginId, libraryId)` pair.

The server does not know or care where the audio comes from — it could be a local directory, a network share, a remote API, or anything else a plugin implements.

## Scanning

Scanning is the process of discovering tracks in a library and registering them with the server. It is triggered manually from Settings → Libraries, or automatically via a [[Workflows|workflow]] (e.g., on a cron schedule).

During a scan:

1. The library handler's `scan()` method is called
2. The handler calls `addTrack()` for each track it discovers
3. After scanning, the server checks for tracks that were not reported in this run and queries `doTracksExist()` — tracks that no longer exist are removed from the database
4. Attribute sources run against newly-indexed tracks

Scans can be resumed: each run has a unique run ID stored on each track record, so an interrupted scan can continue from where it left off.

## Audio production

When a user plays a track, the server calls `getAudioProducer(trackId, type)` on the library handler. The handler returns an `AudioProducer` that describes how to deliver audio:

- **`stream`** — the handler provides a readable Node.js stream; the server forwards it directly
- **`hls`** — the handler produces HLS segments; the client uses hls.js for playback

The type parameter lets the client request a preferred delivery mode; handlers may ignore it and return their only supported mode.

## Managing libraries in the UI

Libraries are listed under Settings → System → Libraries. From there you can:

- See all registered libraries and which plugin owns each one
- Trigger a scan
- View scan status and last scan time

Library names come from the handler's `getName()` method — typically the plugin configures this from user-supplied settings (e.g., the name of a configured directory).

## Related pages

- [[Plugin System]] — how plugins register library handlers
- [[Plugin Development]] — implementing `LibraryHandler`
- [[Attributes]] — metadata enrichment that runs after scanning
- [[Identifiers]] — identity linking that runs during/after scanning
- [[Workflows]] — automating library scans
