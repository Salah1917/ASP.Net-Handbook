# 12. Important Topics in .NET — Working with Files

Every real application reads and writes files — configuration, logs, uploads, exports, or plain data. .NET gives you a rich `System.IO` toolbox for working with the filesystem. This topic covers the file, directory, and stream APIs, plus which to reach for in which situation.

---

## The Mental Model

`System.IO` splits into two families:

| Family | Think of as | Examples |
|--------|-------------|----------|
| **Static helpers** | Simple, one-shot operations | `File`, `Directory`, `Path` |
| **Streams** | Read/write in chunks, for big or buffered data | `FileStream`, `StreamReader`, `StreamWriter` |

For small files, the static helpers are all you need. For large files, or when you need control over buffering, use streams.

---

## Reading and Writing Text

The one-liner approaches for small files:

```csharp
// Read all text at once
string content = File.ReadAllText(@"C:\data\notes.txt");

// Read all lines into an array
string[] lines = File.ReadAllLines(@"C:\data\lines.txt");

// Write all text (overwrites the file)
File.WriteAllText(@"C:\data\notes.txt", "Hello, file system!");

// Write an array of lines
File.WriteAllLines(@"C:\data\lines.txt", new[] { "line 1", "line 2" });
```

### Appending

```csharp
File.AppendAllText(@"C:\data\logs.txt", $"{DateTime.UtcNow}: request received\n");
```

---

## Existence, Copy, Move, Delete

```csharp
bool exists = File.Exists(@"C:\data\notes.txt");

File.Copy(@"C:\data\notes.txt", @"C:\data\notes_backup.txt", overwrite: true);
File.Move(@"C:\data\notes.txt", @"C:\data\renamed.txt");
File.Delete(@"C:\data\old.txt");
```

### Guard against exceptions

The static helpers throw if the file/directory doesn't exist. Always check first, or wrap in a try/catch:

```csharp
if (File.Exists(path))
{
    var text = File.ReadAllText(path);
}
else
{
    Console.WriteLine("File not found");
}
```

---

## Working with Directories

```csharp
// Create a directory (recursively if needed)
Directory.CreateDirectory(@"C:\data\reports\2025");

// Check existence
bool exists = Directory.Exists(@"C:\data\reports");

// List files (optionally with a pattern)
string[] files = Directory.GetFiles(@"C:\data", "*.txt");

// List directories
string[] dirs = Directory.GetDirectories(@"C:\data");

// Delete a directory (recursive removes contents)
Directory.Delete(@"C:\data\reports", recursive: true);
```

---

## Paths — Always Use `Path`

Hard-coding `"C:\data\notes.txt"` broke correctness the moment your app runs on a different OS. **`Path` handles separators and combination for you:**

```csharp
string baseDir = Environment.GetFolderPath(Environment.SpecialFolder.MyDocuments);
string fullPath = Path.Combine(baseDir, "reports", "2025", "notes.txt");
// On Windows -> ...\Documents\reports\2025\notes.txt

string extension = Path.GetExtension(fullPath);   // ".txt"
string fileName  = Path.GetFileName(fullPath);    // "notes.txt"
string dir       = Path.GetDirectoryName(fullPath); // "...\reports\2025"
```

`Path.Combine` never concatenates strings with `+` — that's a leading cause of path bugs.

---

## Streams — Reading Large Files

`ReadAllText` loads the whole file into memory. For a 2 GB log file that's wasteful (or fatal). **Streams read piece by piece:**

```csharp
using var reader = new StreamReader(@"C:\data\big.log");

string? line;
while ((line = reader.ReadLine()) is not null)
{
    ProcessLine(line);   // one line in memory at a time
}
```

Writing in a stream:

```csharp
using var writer = new StreamWriter(@"C:\data\out.txt", append: false);
await writer.WriteLineAsync("first line");
await writer.WriteLineAsync("second line");
// writer disposed -> flushed and closed
```

> **Note on `using`:** `StreamReader`/`StreamWriter`/`FileStream` are `IDisposable`. The `using` declaration guarantees they're flushed and closed even if an exception is thrown. Without it, files can stay locked while the process runs.

---

## Working with Binary Files

Use `FileStream` with raw bytes for images, PDFs, or any non-text data:

```csharp
// Copy a file byte-by-byte (efficient, buffered)
using var source = File.OpenRead(@"C:\data\image.png");
using var target = File.Create(@"C:\data\image_copy.png");
await source.CopyToAsync(target);

// Read raw bytes into memory (for small files)
byte[] bytes = File.ReadAllBytes(@"C:\data\small.bin");
```

---

## Practice Checkpoint

1. Write a program that writes an array of names to a file with `File.WriteAllLines`.
2. Read it back with `File.ReadAllLines` and print each line.
3. Append a timestamp line to a log file every time the program runs.
4. Use `Path.Combine` to build a path inside `Environment.SpecialFolder.MyDocuments`.
5. Stream-read a large file line by line, counting the lines without loading it all into memory.
6. Copy an image file into a new location using streams and verify the copy is identical.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Working with Files | Handles every kind of file in .NET — a must-watch | Free | [YouTube](https://www.youtube.com/playlist?list=PLOeFnOV9YBa7hs4IXcDh8I20ySpic8-EE) |
