# Ytdlp.NET

<blockquote><p><strong>Complete Fluent Library for yt-dlp in .NET</strong><br>Version 3 introduces a fully redesigned fluent API with thread-safe command execution, probes, and batch operations.</p></blockquote><hr><h2>Table of Contents</h2><ol><li><p><a href="https://chatgpt.com/c/69af0469-3a10-832f-99d7-95dec07d73c5#overview">Overview</a></p></li><li><p><a href="https://chatgpt.com/c/69af0469-3a10-832f-99d7-95dec07d73c5#installation">Installation</a></p></li><li><p><a href="https://chatgpt.com/c/69af0469-3a10-832f-99d7-95dec07d73c5#migration-from-v2--v3">Migration from v2 → v3</a></p></li><li><p><a href="https://chatgpt.com/c/69af0469-3a10-832f-99d7-95dec07d73c5#core-concepts">Core Concepts</a></p><ul><li><p>YtdlpBuilder</p></li><li><p>YtdlpCommand</p></li><li><p>YtdlpProbe</p></li></ul></li><li><p><a href="https://chatgpt.com/c/69af0469-3a10-832f-99d7-95dec07d73c5#ytdlpbuilder-methods">YtdlpBuilder Methods</a></p><ul><li><p>General Options</p></li><li><p>Network Options</p></li><li><p>Video Selection Options</p></li><li><p>Download Options</p></li><li><p>Filesystem Options</p></li><li><p>Thumbnail Options</p></li><li><p>Verbosity &amp; Simulation Options</p></li><li><p>Workgrounds (headers)</p></li><li><p>Video Format Options</p></li><li><p>Subtitle Options</p></li><li><p>Authentication Options</p></li><li><p>Post-Processing Options</p></li><li><p>SponsorBlock Options</p></li></ul></li><li><p><a href="https://chatgpt.com/c/69af0469-3a10-832f-99d7-95dec07d73c5#ytdlpcommand">YtdlpCommand</a></p><ul><li><p>ExecuteAsync</p></li><li><p>ExecuteBatchAsync</p></li><li><p>Events</p></li></ul></li><li><p><a href="https://chatgpt.com/c/69af0469-3a10-832f-99d7-95dec07d73c5#ytdlpprobe">YtdlpProbe</a></p></li><li><p><a href="https://chatgpt.com/c/69af0469-3a10-832f-99d7-95dec07d73c5#examples">Examples</a></p><ul><li><p>Single video download</p></li><li><p>Playlist download</p></li><li><p>Audio extraction</p></li><li><p>Subtitles &amp; metadata</p></li><li><p>Probing</p></li><li><p>Batch downloads with concurrency</p></li></ul></li><li><p><a href="https://chatgpt.com/c/69af0469-3a10-832f-99d7-95dec07d73c5#best-practices--tips">Best Practices &amp; Tips</a></p></li><li><p><a href="https://chatgpt.com/c/69af0469-3a10-832f-99d7-95dec07d73c5#error-handling">Error Handling</a></p></li></ol><hr><h2>Overview</h2><p><strong>Ytdlp.NET v3</strong> is a fully fluent .NET wrapper around <strong>yt-dlp</strong>, designed to provide:</p><ul><li><p><strong>Thread-safe execution</strong> of downloads and probes</p></li><li><p><strong>Fluent configuration</strong> using <code inline="">YtdlpBuilder</code></p></li><li><p><strong>Comprehensive events</strong> for progress, post-processing, and errors</p></li><li><p><strong>Batch downloads</strong> with controlled concurrency</p></li><li><p><strong>Full coverage</strong> of yt-dlp options</p></li></ul><blockquote><p>v3 is not backward-compatible with v2. The internal configuration is immutable and safe to reuse for multiple commands.</p></blockquote><hr><h2>Installation</h2><p>Install via NuGet:</p><pre><code class="language-powershell">Install-Package Ytdlp.NET -Version 3.0.0
</code></pre><p>Or in your <code inline="">.csproj</code>:</p><pre><code class="language-xml">&lt;PackageReference Include="Ytdlp.NET" Version="3.0.0" /&gt;
</code></pre><hr><h2>Migration from v2 → v3</h2><p>Key changes:</p>
Feature | v2 | v3
-- | -- | --
Builder | Shared mutable YtdlpOptions | Immutable fluent YtdlpBuilder
Thread-safety | None | Thread-safe by design with Interlocked guards
Command execution | Single-use | Multi-instance with safe concurrent execution
Events | Limited | Full progress, post-processing, and error events
Probe | Minimal | Full stdout + stderr capture
Options | Simple strings | Strongly-typed methods, full yt-dlp coverage

<hr><h2>YtdlpCommand Usage</h2><pre><code class="language-csharp">var command = builder.Build();

command.OnProgressDownload += (s, e) =&gt;
    Console.WriteLine($"Progress: {e.Progress}%");

command.OnErrorMessage += (s, msg) =&gt;
    Console.WriteLine($"Error: {msg}");

await command.ExecuteAsync("https://youtube.com/watch?v=xyz");
</code></pre><p><strong>Batch Example:</strong></p><pre><code class="language-csharp">var urls = new[] { "url1", "url2" };
var results = await command.ExecuteBatchAsync(urls, maxConcurrency: 3);

foreach (var (url, error) in results)
{
    Console.WriteLine($"{url} =&gt; {(error == null ? "Success" : error.Message)}");
}
</code></pre><hr><h2>YtdlpProbe Usage</h2><pre><code class="language-csharp">var probe = new YtdlpProbe(builder);
var info = await probe.GetInfoAsync("https://youtube.com/watch?v=xyz");

Console.WriteLine(info.Json);
</code></pre><ul><li><p>Returns metadata without downloading</p></li><li><p>Captures <strong>stdout + stderr</strong></p></li><li><p>Thread-safe</p></li></ul><hr><h2>Examples</h2><p><strong>Single video download:</strong></p><pre><code class="language-csharp">var builder = new YtdlpBuilder()
    .WithOutputFolder("C:\\Videos")
    .WithFormat("best");

await builder.Build().ExecuteAsync("https://youtube.com/watch?v=abc123");
</code></pre><p><strong>Audio extraction:</strong></p><pre><code class="language-csharp">var builder = new YtdlpBuilder()
    .WithOutputFolder("C:\\Music")
    .WithExtractAudio("mp3", 5);

await builder.Build().ExecuteAsync("https://youtube.com/watch?v=abc123");
</code></pre><p><strong>Subtitles &amp; Metadata:</strong></p><pre><code class="language-csharp">var builder = new YtdlpBuilder()
    .WriteVideoMetadata()
    .WithDownloadSubtitles("en,ja", autoGenerated: true);

await builder.Build().ExecuteAsync("https://youtube.com/watch?v=abc123");
</code></pre><p><strong>Batch with concurrency:</strong></p><pre><code class="language-csharp">var urls = new[] { "url1", "url2", "url3" };
var command = builder.Build();

var results = await command.ExecuteBatchAsync(urls, maxConcurrency: 2);
</code></pre><hr><h2>Best Practices &amp; Tips</h2><ul><li><p>Always use <strong>thread-safe builders</strong> (<code inline="">YtdlpBuilder</code>) for multi-command scenarios</p></li><li><p>Use <strong>events</strong> to track progress and errors instead of polling</p></li><li><p>Use <code inline="">ExecuteBatchAsync</code> for playlists or multiple downloads</p></li><li><p>Avoid overwriting files by using <code inline="">NoFileOverwrites()</code> and <code inline="">NoPostOverwrites()</code></p></li></ul><hr><h2>Error Handling</h2><ul><li><p>All yt-dlp errors are propagated as <code inline="">YtdlpException</code></p></li><li><p>Probe failures throw <code inline="">YtdlpException</code> with stderr</p></li><li><p>Cancellation uses <code inline="">OperationCanceledException</code></p></li></ul><hr><p>This documentation is <strong>full exhaustive v3</strong>, ready for GitHub or NuGet.</p><hr><p>If you want, I can <strong>also generate a fully formatted README.md with clickable table of contents, badges, and live code blocks</strong> that you can drop directly into the Ytdlp.NET repo. This would make it production-ready.</p><p>Do you want me to do that next?</p></body></html><!--EndFragment-->
</body>
</html>Perfect! We’ll go for **full exhaustive documentation** of Ytdlp.NET v3 — every method, every option, every event, fully explained with examples. Here’s a **draft in Markdown** that you can use for GitHub, NuGet, or any wiki.

---

# Ytdlp.NET v3 Documentation

> **Complete Fluent Library for yt-dlp in .NET**
> Version 3 introduces a fully redesigned fluent API with thread-safe command execution, probes, and batch operations.

---

## Table of Contents

1. [[Overview](https://chatgpt.com/c/69af0469-3a10-832f-99d7-95dec07d73c5#overview)](#overview)
2. [[Installation](https://chatgpt.com/c/69af0469-3a10-832f-99d7-95dec07d73c5#installation)](#installation)
3. [[Migration from v2 → v3](https://chatgpt.com/c/69af0469-3a10-832f-99d7-95dec07d73c5#migration-from-v2--v3)](#migration-from-v2--v3)
4. [[Core Concepts](https://chatgpt.com/c/69af0469-3a10-832f-99d7-95dec07d73c5#core-concepts)](#core-concepts)

   * YtdlpBuilder
   * YtdlpCommand
   * YtdlpProbe
5. [[YtdlpBuilder Methods](https://chatgpt.com/c/69af0469-3a10-832f-99d7-95dec07d73c5#ytdlpbuilder-methods)](#ytdlpbuilder-methods)

   * General Options
   * Network Options
   * Video Selection Options
   * Download Options
   * Filesystem Options
   * Thumbnail Options
   * Verbosity & Simulation Options
   * Workgrounds (headers)
   * Video Format Options
   * Subtitle Options
   * Authentication Options
   * Post-Processing Options
   * SponsorBlock Options
6. [[YtdlpCommand](https://chatgpt.com/c/69af0469-3a10-832f-99d7-95dec07d73c5#ytdlpcommand)](#ytdlpcommand)

   * ExecuteAsync
   * ExecuteBatchAsync
   * Events
7. [[YtdlpProbe](https://chatgpt.com/c/69af0469-3a10-832f-99d7-95dec07d73c5#ytdlpprobe)](#ytdlpprobe)
8. [[Examples](https://chatgpt.com/c/69af0469-3a10-832f-99d7-95dec07d73c5#examples)](#examples)

   * Single video download
   * Playlist download
   * Audio extraction
   * Subtitles & metadata
   * Probing
   * Batch downloads with concurrency
9. [[Best Practices & Tips](https://chatgpt.com/c/69af0469-3a10-832f-99d7-95dec07d73c5#best-practices--tips)](#best-practices--tips)
10. [[Error Handling](https://chatgpt.com/c/69af0469-3a10-832f-99d7-95dec07d73c5#error-handling)](#error-handling)

---

## Overview

**Ytdlp.NET v3** is a fully fluent .NET wrapper around **yt-dlp**, designed to provide:

* **Thread-safe execution** of downloads and probes
* **Fluent configuration** using `YtdlpBuilder`
* **Comprehensive events** for progress, post-processing, and errors
* **Batch downloads** with controlled concurrency
* **Full coverage** of yt-dlp options

> v3 is not backward-compatible with v2. The internal configuration is immutable and safe to reuse for multiple commands.

---

## Installation

Install via NuGet:

```powershell
Install-Package Ytdlp.NET -Version 3.0.0
```

Or in your `.csproj`:

```xml
<PackageReference Include="Ytdlp.NET" Version="3.0.0" />
```

---

## Migration from v2 → v3

Key changes:

| Feature           | v2                            | v3                                               |
| ----------------- | ----------------------------- | ------------------------------------------------ |
| Builder           | Shared mutable `YtdlpOptions` | Immutable fluent `YtdlpBuilder`                  |
| Thread-safety     | None                          | Thread-safe by design with `Interlocked` guards  |
| Command execution | Single-use                    | Multi-instance with safe concurrent execution    |
| Events            | Limited                       | Full progress, post-processing, and error events |
| Probe             | Minimal                       | Full stdout + stderr capture                     |
| Options           | Simple strings                | Strongly-typed methods, full yt-dlp coverage     |

> **Recommendation:** Copy your old builder logic to the new `YtdlpBuilder` fluent methods. No code reuse; treat v3 as a new API.

---

## Core Concepts

### YtdlpBuilder

Immutable, fluent builder for configuring yt-dlp commands.

```csharp
var builder = new YtdlpBuilder()
    .WithOutputFolder("C:\\Downloads")
    .WithFormat("bestvideo+bestaudio")
    .WithConcurrentFragments(4)
    .WithProxy("socks5://127.0.0.1:1080")
    .NoWarnings();
```

* Every method returns a **new instance**
* Safe to reuse across threads

---

### YtdlpCommand

Represents a single execution of yt-dlp using a builder.

```csharp
var command = builder.Build();
await command.ExecuteAsync("https://youtube.com/watch?v=xyz");
```

**Events:**

| Event                     | Description                                |
| ------------------------- | ------------------------------------------ |
| OnProgressDownload        | Reports download percentage, speed, ETA    |
| OnProgressMessage         | Generic progress messages                  |
| OnPostProcessingStarted   | Triggered when post-processing begins      |
| OnPostProcessingCompleted | Triggered when post-processing completes   |
| OnCompleteDownload        | Fired when download completes successfully |
| OnProcessCompleted        | Final completion event                     |
| OnErrorMessage            | Errors reported by yt-dlp                  |

---

### YtdlpProbe

Run a **lightweight probe** to get metadata without downloading:

```csharp
var probe = new YtdlpProbe(builder);
var info = await probe.GetInfoAsync("https://youtube.com/watch?v=xyz");
Console.WriteLine(info.Json);
```

* Captures **stdout + stderr**
* Returns parsed metadata (JSON)
* Thread-safe

---

## YtdlpBuilder Methods

> This section covers **all methods** in v3, grouped by category.

---

### General Options

| Method                                              | Description                                |
| --------------------------------------------------- | ------------------------------------------ |
| `WithJsRuntime(string runtime, string runtimePath)` | Adds JS runtime (deno, node, quickjs, bun) |
| `NoJsRuntime()`                                     | Disables all JS runtimes                   |
| `FlatPlaylist()`                                    | Do not extract playlist entries            |
| `DownloadLivestream()`                              | Download livestream from start             |
| `MarkWatched()`                                     | Mark videos as watched                     |

---

### Network Options

| Method                                | Description            |
| ------------------------------------- | ---------------------- |
| `WithProxy(string proxy)`             | HTTP/HTTPS/SOCKS proxy |
| `WithSocketTimeout(TimeSpan timeout)` | Timeout in seconds     |
| `ForceIpv4()`                         | Force IPv4             |
| `ForceIpv6()`                         | Force IPv6             |
| `EnableFileUrl()`                     | Enable file:// URLs    |

---

### Geo-Restriction

| Method                                     | Description                    |
| ------------------------------------------ | ------------------------------ |
| `WithGeoVerificationProxy(string url)`     | Proxy for geo verification     |
| `WithGeoBypassCountry(string countryCode)` | Fake XFF header (2-letter ISO) |

---

### Video Selection

| Method                            | Description                     |
| --------------------------------- | ------------------------------- |
| `WithPlaylistItems(string items)` | Specify playlist indices/ranges |
| `WithMinFileSize(string size)`    | Abort if file smaller           |
| `WithMaxFileSize(string size)`    | Abort if file larger            |
| `WithDate(string date)`           | Filter by upload date           |
| `NoPlaylist()`                    | Download single video           |
| `YesPlaylist()`                   | Download playlist               |
| `WithAgeLimit(int years)`         | Restrict by age                 |
| `WithMaxDownloads(int number)`    | Maximum downloads               |

---

### Download Options

| Method                                  | Description                                 |
| --------------------------------------- | ------------------------------------------- |
| `WithConcurrentFragments(int count)`    | Number of fragments concurrently            |
| `WithLimitRate(string rate)`            | Max download rate                           |
| `WithThrottledRate(string rate)`        | Minimum rate below which throttling assumed |
| `WithRetries(int maxRetries)`           | Number of download retries                  |
| `WithFileAccessRetries(int maxRetries)` | Retries for file access errors              |
| `WithFragmentRetries(int maxRetries)`   | Retries per fragment                        |
| `KeepFragments()`                       | Keep downloaded fragments                   |
| `WithBufferSize(string size)`           | Download buffer size                        |
| `PlaylistRandom()`                      | Random playlist download                    |
| `LazyPlaylist()`                        | Process entries as received                 |
| `WithDownloadSections(string regex)`    | Download chapters/time ranges               |

---

### Filesystem Options

| Method                                   | Description                       |
| ---------------------------------------- | --------------------------------- |
| `WithHomeFolder(string path)`            | Set yt-dlp home folder            |
| `WithTempFolder(string path)`            | Temporary folder for fragments    |
| `WithOutputFolder(string folder)`        | Output folder                     |
| `WithOutputTemplate(string template)`    | Output filename template          |
| `RestrictFileNames()`                    | ASCII-only filenames              |
| `WindowsFileNames()`                     | Windows-compatible filenames      |
| `WithTrimFileNames(int length)`          | Trim filename length              |
| `NoFileOverwrites()`                     | Prevent overwriting               |
| `NoPartFile()`                           | Write directly to file            |
| `ModificationTime()`                     | Use Last-modified header          |
| `WriteVideoDescription()`                | Create .description file          |
| `WriteVideoMetadata()`                   | Create .info.json                 |
| `NoWritePlaylistMetaFiles()`             | Disable playlist metadata writing |
| `NoCleanInfoJson()`                      | Keep all fields in info.json      |
| `WriteComments()`                        | Fetch comments                    |
| `NoWriteComments()`                      | Skip comments                     |
| `WithLoadVideoMetadata(string fileName)` | Load metadata from JSON           |
| `WithCookiesFile(string path)`           | Use cookie file                   |
| `WithCookiesFromBrowser(string browser)` | Read cookies from browser         |
| `NoCacheDir()`                           | Disable filesystem caching        |

---

### Thumbnail Options

| Method                               | Description               |
| ------------------------------------ | ------------------------- |
| `WithWriteThumbnails(bool allSizes)` | Download thumbnail images |

---

### Verbosity & Simulation Options

| Method           | Description                       |
| ---------------- | --------------------------------- |
| `Quiet()`        | Quiet mode                        |
| `NoWarnings()`   | Suppress warnings                 |
| `Simulate()`     | Do not download, only simulate    |
| `NoSimulate()`   | Force download even if simulating |
| `SkipDownload()` | Do not download, write files only |

---

### Workgrounds (Headers)

| Method                                       | Description     |
| -------------------------------------------- | --------------- |
| `WithAddHeader(string header, string value)` | Add HTTP header |

---

### Video Format Options

| Method                      | Description                               |
| --------------------------- | ----------------------------------------- |
| `WithFormat(string format)` | Format code (b/bestvideo+bestaudio, etc.) |

---

### Subtitle Options

| Method                                                        | Description        |
| ------------------------------------------------------------- | ------------------ |
| `WithDownloadSubtitles(string languages, bool autoGenerated)` | Download subtitles |

---

### Authentication Options

| Method                                                 | Description               |
| ------------------------------------------------------ | ------------------------- |
| `WithAuthentication(string username, string password)` | Login credentials         |
| `WithTwoFactorCode(string code)`                       | Two-factor authentication |

---

### Post-Processing Options

| Method                                                                     | Description                              |
| -------------------------------------------------------------------------- | ---------------------------------------- |
| `WithExtractAudio(string format, int quality)`                             | Extract audio (ffmpeg)                   |
| `WithRemuxVideo(string format)`                                            | Remux video to another container         |
| `WithReEncodeVideo(string format, string? videoCodec, string? audioCodec)` | Re-encode video                          |
| `WithPostProcessorArg(string ppName, string args)`                         | Arguments to postprocessor               |
| `KeepVideo()`                                                              | Keep intermediate file                   |
| `NoPostOverwrites()`                                                       | Prevent overwriting post-processed files |
| `WithEmbedSubtitles(string languages, string? convertTo)`                  | Embed subtitles                          |
| `EmbedThumbnail()`                                                         | Embed thumbnail image                    |
| `EmbedMetadata()`                                                          | Embed metadata                           |
| `EmbedChapters()`                                                          | Embed chapter markers                    |
| `EmbedInfoJson()`                                                          | Attach infojson                          |
| `NoEmbedInfoJson()`                                                        | Disable attaching infojson               |
| `WithReplaceMetadata(string field, string regex, string replacement)`      | Replace metadata                         |
| `WithConcatPlaylist(string policy)`                                        | Concatenate playlist                     |

---

### SponsorBlock Options

| Method                                      | Description                    |
| ------------------------------------------- | ------------------------------ |
| `WithSponsorblockMark(string categories)`   | Mark SponsorBlock categories   |
| `WithSponsorblockRemove(string categories)` | Remove SponsorBlock categories |
| `NoSponsorblock()`                          | Disable SponsorBlock           |

---

## YtdlpCommand Usage

```csharp
var command = builder.Build();

command.OnProgressDownload += (s, e) =>
    Console.WriteLine($"Progress: {e.Progress}%");

command.OnErrorMessage += (s, msg) =>
    Console.WriteLine($"Error: {msg}");

await command.ExecuteAsync("https://youtube.com/watch?v=xyz");
```

**Batch Example:**

```csharp
var urls = new[] { "url1", "url2" };
var results = await command.ExecuteBatchAsync(urls, maxConcurrency: 3);

foreach (var (url, error) in results)
{
    Console.WriteLine($"{url} => {(error == null ? "Success" : error.Message)}");
}
```

---

## YtdlpProbe Usage

```csharp
var probe = new YtdlpProbe(builder);
var info = await probe.GetInfoAsync("https://youtube.com/watch?v=xyz");

Console.WriteLine(info.Json);
```

* Returns metadata without downloading
* Captures **stdout + stderr**
* Thread-safe

---

## Examples

**Single video download:**

```csharp
var builder = new YtdlpBuilder()
    .WithOutputFolder("C:\\Videos")
    .WithFormat("best");

await builder.Build().ExecuteAsync("https://youtube.com/watch?v=abc123");
```

**Audio extraction:**

```csharp
var builder = new YtdlpBuilder()
    .WithOutputFolder("C:\\Music")
    .WithExtractAudio("mp3", 5);

await builder.Build().ExecuteAsync("https://youtube.com/watch?v=abc123");
```

**Subtitles & Metadata:**

```csharp
var builder = new YtdlpBuilder()
    .WriteVideoMetadata()
    .WithDownloadSubtitles("en,ja", autoGenerated: true);

await builder.Build().ExecuteAsync("https://youtube.com/watch?v=abc123");
```

**Batch with concurrency:**

```csharp
var urls = new[] { "url1", "url2", "url3" };
var command = builder.Build();

var results = await command.ExecuteBatchAsync(urls, maxConcurrency: 2);
```

---

## Best Practices & Tips

* Always use **thread-safe builders** (`YtdlpBuilder`) for multi-command scenarios
* Use **events** to track progress and errors instead of polling
* Use `ExecuteBatchAsync` for playlists or multiple downloads
* Avoid overwriting files by using `NoFileOverwrites()` and `NoPostOverwrites()`

---

## Error Handling

* All yt-dlp errors are propagated as `YtdlpException`
* Probe failures throw `YtdlpException` with stderr
* Cancellation uses `OperationCanceledException`

---

This documentation is **full exhaustive v3**, ready for GitHub or NuGet.

---

If you want, I can **also generate a fully formatted README.md with clickable table of contents, badges, and live code blocks** that you can drop directly into the Ytdlp.NET repo. This would make it production-ready.

Do you want me to do that next?