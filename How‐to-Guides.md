# Usage Examples

This page contains practical, copy-paste-ready examples for common tasks using **Ytdlp.NET v2.0**.

All examples assume you have already installed the library and yt-dlp (via companion packages or PATH).

## 1. Basic Video Download (Best Quality)

```csharp
var ytdlp = new Ytdlp();

await ytdlp
    .SetFormat("bestvideo+bestaudio/best")              // Best video + best audio
    .SetOutputFolder("./downloads")
    .SetOutputTemplate("%(title)s [%(resolution)s - %(id)s].%(ext)s")
    .EmbedMetadata()
    .EmbedThumbnail()
    .ExecuteAsync("https://www.youtube.com/watch?v=Xt50Sodg7sA");
```

## 2. Auto-Select Best Video (≤1080p) + Best Audio

```csharp
string url = "https://www.youtube.com/watch?v=Xt50Sodg7sA";

string bestVideo = await ytdlp.GetBestVideoFormatIdAsync(url, maxHeight: 1080);
string bestAudio = await ytdlp.GetBestAudioFormatIdAsync(url);

await ytdlp
    .SetFormat($"{bestVideo}+{bestAudio}/best")
    .SetOutputFolder("./best-auto")
    .ExecuteAsync(url);
```

## 3. Download Audio-Only as MP3

```csharp
string bestAudio = await ytdlp.GetBestAudioFormatIdAsync(url);

await ytdlp
    .SetFormat(bestAudio)
    .ExtractAudio("mp3")
    .SetOutputFolder("./audio")
    .SetOutputTemplate("%(title)s - %(uploader)s.%(ext)s")
    .ExecuteAsync(url);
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
ytdlp.OnProgressDownload += (s, e) => 
    ConsoleProgress.Update(e.Percent, $"{e.Speed}  ETA {e.ETA}");

ytdlp.OnCompleteDownload += (s, msg) => ConsoleProgress.Complete();

await ytdlp.SetFormat("best").ExecuteAsync(url);
```

## 5. Remove SponsorBlock Segments (Sponsor + Intro + Outro)

```csharp
await ytdlp
    .RemoveSponsorBlock("sponsor", "intro", "outro")
    .SetFormat("best")
    .SetOutputFolder("./sponsor-free")
    .ExecuteAsync(url);
```

## 6. Faster Download with Concurrent Fragments

```csharp
await ytdlp
    .WithConcurrentFragments(8)   // 8 parallel chunks
    .SetFormat("best")
    .ExecuteAsync(url);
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
    .SetFormat("best[height<=720]")
    .SetOutputFolder("./batch")
    .ExecuteBatchAsync(urls, maxConcurrency: 4);
```

## 8. Cancel a Download After 20 Seconds

```csharp
var cts = new CancellationTokenSource(TimeSpan.FromSeconds(20));

try
{
    await ytdlp
        .SetFormat("best")
        .ExecuteAsync(url, cts.Token);
}
catch (OperationCanceledException)
{
    Console.WriteLine("Download cancelled successfully.");
}
```

## 9. Preview Command Before Executing

```csharp
ytdlp
    .SetFormat("137+251")
    .EmbedMetadata()
    .SetOutputTemplate("%(title)s.%(ext)s")
    .AddCustomCommand("--sleep-interval 2 --no-mtime");

Console.WriteLine("Final command:");
Console.WriteLine(ytdlp.PreviewCommand());

// Example output:
// --embed-metadata -f "137+251" -o "%(title)s.%(ext)s" --sleep-interval 2 --no-mtime
```

## 10. Advanced: Cookies + Proxy + Custom Header

```csharp
await ytdlp
    .CookiesFromBrowser("chrome")                           // Load Chrome cookies
    .UseProxy("http://proxy.example.com:8080")              // Proxy
    .SetCustomHeader("Referer", "https://referrer.com")     // Custom header
    .SetFormat("best")
    .ExecuteAsync("https://members-only-video-url");
```

## 11. Fetch & Display Full Metadata

```csharp
var meta = await ytdlp.GetVideoMetadataJsonAsync(url);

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
- [Usage Examples](How‐to-Guides)  
- [Metadata Model](Metadata-Model)  
- [Companion Packages](Companion-Packages)

*Last updated: February 15, 2026*