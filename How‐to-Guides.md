# Usage Examples

This page contains practical, copy-paste-ready examples for common tasks using **Ytdlp.NET v3.0**.

All examples assume you have already installed the library and yt-dlp (via companion packages or PATH).

## 1. Basic Video Download (Best Quality)

```csharp
var ytdlp = new Ytdlp();

await ytdlp
    .WithFormat("bestvideo+bestaudio/best")              // Best video + best audio
    .WithOutputFolder("./downloads")
    .WithOutputTemplate("%(title)s [%(resolution)s - %(id)s].%(ext)s")
    .WithEmbedMetadata()
    .WithEmbedThumbnail()
    .DownloadAsync("https://www.youtube.com/watch?v=Xt50Sodg7sA");
```

## 2. Auto-Select Best Video (≤1080p) + Best Audio

```csharp
string url = "https://www.youtube.com/watch?v=Xt50Sodg7sA";

string bestVideo = await ytdlp.GetBestVideoFormatIdAsync(url, maxHeight: 1080);
string bestAudio = await ytdlp.GetBestAudioFormatIdAsync(url);

await ytdlp
    .WithFormat($"{bestVideo}+{bestAudio}/best")
    .WithOutputFolder("./best-auto")
    .DownloadAsync(url);
```

## 3. Download Audio-Only as MP3

```csharp
string bestAudio = await ytdlp.GetBestAudioFormatIdAsync(url);

await ytdlp
    .WithFormat(bestAudio)
    .WithExtractAudio("mp3")
    .WithOutputFolder("./audio")
    .WithOutputTemplate("%(title)s - %(uploader)s.%(ext)s")
    .DownloadAsync(url);
```

## 4. Show Real-Time Progress with Console Bar

```csharp
// Add this helper class somewhere in your project
internal static class ConsoleProgress
{
    private static int _last = -1;
    public static void Update(double percent, string info = "")
    {
        int cur = (int)Math.Round(percent);
        if (cur == _last) return;
        _last = cur;

        int width = 30;
        int filled = (int)(width * percent / 100);
        string bar = new('█', filled) + new('░', width - filled);

        Console.ForegroundColor = percent < 30 ? ConsoleColor.Red :
                                 percent < 70 ? ConsoleColor.Yellow :
                                 ConsoleColor.Green;

        Console.Write($"\r[{bar}] {cur,3}%  {info}");
        Console.ResetColor();
    }

    public static void Complete(string msg = "Done!") 
    {
        Console.WriteLine($"\r{msg.PadRight(80)}");
        _last = -1;
    }
}

// Usage
ytdlp.ProgressDownload += (s, e) => 
    ConsoleProgress.Update(e.Percent, $"{e.Speed}  ETA {e.ETA}");

ytdlp.DownloadCompleted += (s, msg) => ConsoleProgress.Complete();

await ytdlp.WithFormat("best").DownloadAsync(url);
```

## 5. Remove SponsorBlock Segments (Sponsor + Intro + Outro)

```csharp
await ytdlp
    .WithRemoveSponsorBlock("sponsor", "intro", "outro")
    .WithFormat("best")
    .WithOutputFolder("./sponsor-free")
    .DownloadAsync(url);
```

## 6. Faster Download with Concurrent Fragments

```csharp
await ytdlp
    .WithConcurrentFragments(8)   // 8 parallel chunks
    .WithFormat("best")
    .DownloadAsync(url);
```

## 7. Batch Download (4 concurrent)

```csharp
var urls = new[]
{
    "https://www.youtube.com/watch?v=VIDEO1",
    "https://www.youtube.com/watch?v=VIDEO2",
    "https://www.youtube.com/watch?v=VIDEO3",
    "https://www.youtube.com/watch?v=VIDEO4"
};

await ytdlp
    .WithFormat("best[height<=720]")
    .WithOutputFolder("./batch")
    .DownloadBatchAsync(urls, maxConcurrency: 4);
```

## 8. Cancel a Download After 20 Seconds

```csharp
var cts = new CancellationTokenSource(TimeSpan.FromSeconds(20));

try
{
    await ytdlp
        .WithFormat("best")
        .DownloadAsync(url, cts.Token);
}
catch (OperationCanceledException)
{
    Console.WriteLine("Download cancelled successfully.");
}
```

## 9. Preview Command Before Executing

```csharp
ytdlp
    .WithFormat("137+251")
    .WithEmbedMetadata()
    .WithOutputTemplate("%(title)s.%(ext)s")
    .AddFlag(--no-mtime")
    .AddOption("--sleep-interval, "2");

Console.WriteLine("Final command:");
Console.WriteLine(ytdlp.Preview("https://youtube.com/watch?v=xxxx"));

// Example output:
// --embed-metadata -f "137+251" -o "%(title)s.%(ext)s" --no-mtime --sleep-interval "2" "https://youtube.com/watch?v=xxxx"
```

## 10. Advanced: Cookies + Proxy + Custom Header

```csharp
await ytdlp
    .WithCookiesFromBrowser("chrome")                           // Load Chrome cookies
    .WithUseProxy("http://proxy.example.com:8080")              // Proxy
    .WithCustomHeader("Referer", "https://referrer.com")     // Custom header
    .WithFormat("best")
    .DownloadAsync("https://members-only-video-url");
```

## 11. Fetch & Display Full Metadata

```csharp
var meta = await ytdlp.GetMetadataAsync(url);

if (meta != null)
{
    Console.WriteLine($"Title:       {meta.Title}");
    Console.WriteLine($"Uploader:    {meta.Uploader} (@{meta.UploaderId})");
    Console.WriteLine($"Duration:    {meta.DurationTimeSpan?.ToString(@"hh\\:mm\\:ss") ?? "N/A"}");
    Console.WriteLine($"Views:       {meta.ViewCount:N0}");
    Console.WriteLine($"Likes:       {meta.LikeCount:N0}");
    Console.WriteLine($"Channel:     {meta.Channel} ({meta.ChannelFollowerCount:N0} followers)");
    Console.WriteLine($"Categories:  {string.Join(", ", meta.Categories ?? Array.Empty<string>())}");
    Console.WriteLine($"Best thumb:  {meta.BestThumbnailUrl}");
}
```

See also:  
- [Metadata Model](Metadata-Model)  
- [Companion Packages](Companion-Packages)
- [Changelog](Changelog)  

*Last updated: February 15, 2026*