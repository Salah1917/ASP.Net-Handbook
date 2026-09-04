# 12. Important Topics in .NET — Benchmarking with BenchmarkDotNet

Guessing which code is faster is almost always wrong. **BenchmarkDotNet** is the standard .NET library for measuring performance with statistical rigor — it runs your code many times, controls for warm-up and noise, and produces a reliable comparison table. If you ever tune a hot path, optimize a query, or choose between two approaches, BenchmarkDotNet is how you *know* instead of *guess*.

---

## Why Not a Stopwatch?

A quick `Stopwatch` around a method seems tempting, but micro-benchmarks are full of traps:

- **JIT warm-up** — the first runs are slow while the JIT compiles. A Stopwatch measures that noise.
- **Garbage collection noise** — allocations skew timing.
- **Inlining / dead-code elimination** — the compiler may optimize away code that "did nothing."

BenchmarkDotNet handles all of this automatically: it warms up, runs many iterations, does statistical analysis, and reports mean/median/standard deviation.

---

## A First Benchmark

Create a **Console** app (benchmarks must be a standalone executable, not a library):

```bash
dotnet new console -n Benchmarks
cd Benchmarks
dotnet add package BenchmarkDotNet
```

Write a benchmark class. Mark methods with `[Benchmark]` and add `[MemoryDiagnoser]` to also measure allocations:

```csharp
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Running;

[MemoryDiagnoser]
public class StringBenchmarks
{
    private readonly string _a = "hello";
    private readonly string _b = "world";

    [Benchmark]
    public string Concatenation()
    {
        // Naive string concatenation — allocates a new string each time
        string result = "";
        for (int i = 0; i < 100; i++)
            result += _a + _b;
        return result;
    }

    [Benchmark]
    public string StringBuilder()
    {
        // Buffer-based — far fewer allocations
        var sb = new System.Text.StringBuilder();
        for (int i = 0; i < 100; i++)
            sb.Append(_a).Append(_b);
        return sb.ToString();
    }
}
```

Run it:

```csharp
// Program.cs
BenchmarkRunner.Run<StringBenchmarks>();
```

```bash
dotnet run -c Release
```

---

## Running Correctly

**The golden rule: always build and run in Release mode, and don't attach a debugger.**

```bash
dotnet run -c Release    # NOT -c Debug
```

Release mode enables the JIT optimizations you actually care about. Debug mode (or a running debugger) adds overhead and produces meaningless numbers. BenchmarkDotNet even refuses to run in Debug mode.

---

## Reading the Results

After the run, BenchmarkDotNet prints a table like:

```
| Method         |     Mean |    Error |    StdDev |   Gen0 | Allocated |
|--------------- |---------:|---------:|----------:|-------:|----------:|
| Concatenation  | 4.012 us | 0.033 us |  0.030 us | 3.9063 |  16.25 KB |
| StringBuilder  | 1.012 us | 0.008 us |  0.007 us | 0.0019 |   0.05 KB |
```

- **Mean** — average time (here, `us` = microseconds). Lower is faster.
- **Allocated** — memory allocated per run. Lower is better for GC pressure.
- **Gen0** — how many Gen-0 garbage collections occurred (allocations that were collected).

Here `StringBuilder` is ~4× faster *and* allocates ~300× less — a clear, evidence-based win for the hot loop.

---

## Avoiding Benchmark-Crushing Mistakes

- **Measure the method, not the setup** — keep heavy setup out of the measured method (or use `[GlobalSetup]` for one-time setup).
- **Avoid side effects the JIT can't see** — return your result so dead-code elimination can't strip your method.
- **Compare apples to apples** — same inputs, same conditions.
- **Don't micro-optimize blindly** — benchmark *hot paths you've actually profiled*, not every method.

For one-time setup before the timed runs:

```csharp
[GlobalSetup]
public void Setup()
{
    _data = LoadLargeDataSet();
}
```

---

## Practice Checkpoint

1. Create a Console project and add `BenchmarkDotNet`.
2. Write a benchmark comparing naive string concatenation vs `StringBuilder`.
3. Run it with `dotnet run -c Release` and read the Mean + Allocated columns.
4. Add `[MemoryDiagnoser]` and note the allocation difference.
5. Compare `List.Contains` vs `HashSet.Contains` for a large collection.
6. Add a `[GlobalSetup]` method to load test data once before the timed runs.
7. Write down the rule about Release mode and explain why a Debug run is meaningless.

---

## Roadmap Resources

From the [ASP.NET Roadmap](../../ASP.NET%20Roadmap.md):

| Resource | Notes | Cost | Link |
|----------|-------|------|------|
| Benchmark .NET | How to measure the performance of your .NET apps | Free | [YouTube](https://www.youtube.com/playlist?list=PLMwkkoLA3KE8fkxP1-nKtCJeUV3g5yF9K) |
