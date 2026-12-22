![Minecraft Performance Guide Banner][Banner]

###### This is the detailed Minecraft Java Arguments guide and is a part of the overarching Minecraft Performance Guide

# Minecraft Java Arguments

This guide covers which Java version to use for Minecraft, which garbage collector to pick, and which Java Virtual Machine (JVM) arguments to run. It applies to both modded and vanilla Minecraft, on clients and servers.

> [!NOTE]
> These arguments mainly reduce stutters caused by garbage collection. Depending on your system, average Frames Per Second (FPS) and Ticks Per Second (TPS) may only change a little. They can also increase memory and CPU usage, which is not necessarily a bad thing.

## Contents

- [Quick Start](#quick-start)
- [Minecraft Version and Java Version](#minecraft-version-and-java-version)
- [Choosing a Java Runtime](#choosing-a-java-runtime)
- [Launchers](#launchers)
  - [Prism Launcher](#prism-launcher)
  - [CurseForge](#curseforge)
  - [Modrinth App](#modrinth-app)
- [Memory Allocation](#memory-allocation)
- [Garbage Collection](#garbage-collection)
  - [ZGC](#zgc)
  - [G1GC](#g1gc)
  - [Shenandoah](#shenandoah)
  - [Garbage Collection Threading](#garbage-collection-threading)
- [GraalVM](#graalvm)
- [Base Flags](#base-flags)
- [Finding Lag and Performance Mods](#finding-lag-and-performance-mods)
- [Other Performance Tips](#other-performance-tips)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Flag Explanations](#flag-explanations)
- [Benchmarks](#benchmarks)

## Quick Start

1. Find your Java version in the table below.
2. Copy the matching flags into your launcher or server start script.
3. Change `8G` to the amount of memory you want. If your launcher has its own memory setting, delete `-Xmx8G -Xms8G` and use that setting instead.

| Minecraft version | Java version | Flags |
| --- | --- | --- |
| 26.1 and newer | 25 | [Java 25](#java-25) |
| 1.20.5 to 1.21.11 | 21, or 25 if your mods allow it | [Java 21](#java-21) |
| 1.16.5 to 1.20.4 | 17 | [Java 17](#java-17) |
| Older than 1.16.5 | 8 | [Java 8](#java-8) |

> [!IMPORTANT]
> Flags are tied to a Java version. Java refuses to start when it is given a flag that it does not know, so do not copy flags from one Java version to another.

### Java 25

```text
-Xmx8G -Xms8G -XX:+UseZGC -XX:+UseCompactObjectHeaders -XX:+AlwaysPreTouch -XX:+UseStringDeduplication
```

### Java 21

```text
-Xmx8G -Xms8G -XX:+UseZGC -XX:+ZGenerational -XX:+AlwaysPreTouch -XX:+UseStringDeduplication
```

### Java 17

```text
-Xmx8G -Xms8G -XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:+UseNUMA -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseVectorCmov -XX:+PerfDisableSharedMem -XX:+UseFastUnorderedTimeStamps -XX:+UseCriticalJavaThreadPriority -XX:ThreadPriorityPolicy=1 -XX:AllocatePrefetchStyle=3 -XX:+UseG1GC -XX:MaxGCPauseMillis=37 -XX:G1HeapRegionSize=16M -XX:G1NewSizePercent=23 -XX:G1ReservePercent=20 -XX:SurvivorRatio=32 -XX:G1MixedGCCountTarget=3 -XX:G1HeapWastePercent=20 -XX:InitiatingHeapOccupancyPercent=10 -XX:G1RSetUpdatingPauseTimePercent=0 -XX:MaxTenuringThreshold=1 -XX:G1SATBBufferEnqueueingThresholdPercent=30 -XX:G1ConcMarkStepDurationMillis=5.0 -XX:G1ConcRSHotCardLimit=16 -XX:G1ConcRefinementServiceIntervalMillis=150 -XX:GCTimeRatio=99
```

### Java 8

```text
-Xmx8G -Xms8G -XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+ParallelRefProcEnabled -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:+PerfDisableSharedMem -XX:+AggressiveOpts -XX:+UseFastAccessorMethods -XX:MaxInlineLevel=15 -XX:MaxVectorSize=32 -XX:+UseCompressedOops -XX:ThreadPriorityPolicy=1 -XX:+UseNUMA -XX:+UseDynamicNumberOfGCThreads -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=350M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseFPUForSpilling -Dgraal.CompilerConfiguration=community -XX:+UseG1GC -XX:MaxGCPauseMillis=37 -XX:G1HeapRegionSize=16M -XX:G1NewSizePercent=23 -XX:G1ReservePercent=20 -XX:SurvivorRatio=32 -XX:G1MixedGCCountTarget=3 -XX:G1HeapWastePercent=20 -XX:InitiatingHeapOccupancyPercent=10 -XX:G1RSetUpdatingPauseTimePercent=0 -XX:MaxTenuringThreshold=1 -XX:G1SATBBufferEnqueueingThresholdPercent=30 -XX:G1ConcMarkStepDurationMillis=5.0 -XX:G1ConcRSHotCardLimit=16 -XX:G1ConcRefinementServiceIntervalMillis=150 -XX:GCTimeRatio=99
```

> [!TIP]
> Low on memory, or running a CPU with few cores? Use [G1GC](#g1gc) instead of ZGC. ZGC needs more of both.

## Minecraft Version and Java Version

| Minecraft version | Java shipped with the game | Newer Java that can work |
| --- | --- | --- |
| 26.1 and newer | 25 | |
| 1.20.5 to 1.21.11 | 21 | 25, unofficially |
| 1.18 to 1.20.4 | 17 | 21, depending on the modpack |
| 1.17 | 16 | 17 |
| 1.16.5 | 8 | 17. Most 1.16.5 mods work with it. Go back to Java 8 if yours do not. |
| 1.7.10 to 1.16.4 | 8 | Only with special loaders or packs, see below |
| Older than 1.7.10 | 8 | You may need to go down to Java 7, for example on 1.6.4 |

### Java 25 on older versions

Java 25 is only required from 26.1 onward, but it runs in more places than that.

- **1.20.5 to 1.21.11** ship with Java 21. Current NeoForge and Fabric versions can read Java 25 classes, and [players report](https://github.com/FTBTeam/FTB-App/issues/1334) that most 1.21 packs run on Java 25. Neither Mojang nor the loaders promise support for it.
- **GT New Horizons (1.7.10)** [recommends Java 25](https://wiki.gtnewhorizons.com/wiki/Installing_and_Migrating) from pack version 2.8 onward. Use Java 17 to 21 for older releases of the pack.
- **Cleanroom (1.12.2)** [requires Java 25](https://github.com/CleanroomMC/Cleanroom).

> [!WARNING]
> A single mod can still break on a newer Java version than the one the game ships with. Back up your world first, and go back to the shipped version if the game crashes on startup.

> [!NOTE]
> Your launcher may ask for a different Java version. CurseForge and Prism ask for Java 8 on Minecraft 1.16.X, although most 1.16.5 mods are compatible with Java 17.

## Choosing a Java Runtime

Many companies publish their own builds of Java, and most of them are nearly identical. If you do not know what to pick, use [Eclipse Temurin](https://adoptium.net/temurin/releases/) for your Java version, or the Java that your launcher installs for you.

| Runtime | When to use it |
| --- | --- |
| [Eclipse Temurin](https://adoptium.net/temurin/releases/) | The default choice. Works with every mod that supports its Java version, and includes ZGC, G1GC, and Shenandoah. |
| [Oracle GraalVM](#graalvm) | Replaces the Java compiler with its own. Can help servers and chunk generation. Does not support Shenandoah, and needs Java 25 for generational ZGC. |
| [Red Hat Java 8](https://developers.redhat.com/products/openjdk/download) | The way to get Shenandoah on Java 8. Requires a free account. |
| [Azul Prime](https://docs.azul.com/prime/prime-quick-start-tar) | Very fast because it uses [LLVM](https://llvm.org/), but it is Linux only and incompatible with most mods. |
| IBM OpenJ9 | Uses less memory, but was over 30% slower at server chunk generation in older community tests. It needs completely different flags. |

## Launchers

The launcher you use changes where you put your Java arguments. Most launchers also have their own memory setting. If yours does, delete `-Xmx8G -Xms8G` from the start of the flags and use that setting instead.

### Prism Launcher

This is the launcher I recommend. Follow [Prism's Java settings guide](https://prismlauncher.org/wiki/help-pages/java-settings/) to set your Java version and arguments.

### CurseForge

I do not recommend the CurseForge launcher for modded Minecraft, but you can set it up if you use it.

> [!IMPORTANT]
> Set your Java `/bin/javaw.exe` path at every startup of Minecraft, not in CurseForge. The option for changing the Java version in CurseForge is for installing the Forge modloader. It is not the Java version that Minecraft will run with, even though CurseForge makes it sound that way.

### Modrinth App

I do not currently recommend the [Modrinth App](https://modrinth.com/app) either, but it is included for anyone who uses it. It has no direct link that explains how to enter your Java arguments.

> [!NOTE]
> From 26.1 onward, the official launcher already uses ZGC, compact object headers, string deduplication, and `AlwaysPreTouch`. [Mojang notes](https://www.minecraft.net/en-us/article/minecraft-26-1-snapshot-2) that third-party launchers may not apply these changes, so check yours.

## Memory Allocation

`-Xms` sets the minimum memory and `-Xmx` sets the maximum. Sizes are in megabytes (`-Xms4096M`) or gigabytes (`-Xmx8G`). [Set both to the same value](https://dzone.com/articles/benefits-of-setting-initial-and-maximum-memory-siz), unless you are low on memory and Minecraft takes up almost all of it. In that case, set the minimum lower.

- **Most modded clients** run best with 6 to 16 GB. The right amount depends on the version and the mods, so test it.
- **ZGC needs more than G1GC.** One player [measured](https://github.com/FTBTeam/FTB-App/issues/1334) a large pack needing 10 to 12 GB on ZGC to match 8 GB on G1GC.
- **Too little memory** causes constant garbage collection and can crash the game.
- **Too much memory** makes G1GC pauses longer. ZGC pauses do not grow with memory.

Watch your system monitor and [`/sparkc gcmonitor`](https://spark.lucko.me/docs/Command-Usage#spark-gcmonitor) while you play. Long pauses mean that the allocation is too high for G1GC. Frequent collections with a low memory warning mean that it is too low.

> [!WARNING]
> With G1GC or Shenandoah, stay below 32 GB. At 32 GB, Java turns off [compressed OOPs](https://www.baeldung.com/jvm-compressed-oops), which costs performance. ZGC never uses compressed OOPs, so this limit does not apply to it.

> [!TIP]
> Hosting your world on a separate server, for both vanilla and modded, takes load off your client. Oracle has a permanent free tier, which is not the same as its free trial. This [video](https://www.youtube.com/watch?v=RyC-m725uTs) shows how to set it up.

## Garbage Collection

Garbage collection is what causes most Java stutters, so the collector matters more than any other flag in this guide. Pick one.

| Collector | Best for | Downsides |
| --- | --- | --- |
| [ZGC](#zgc) | Java 21 and newer, on clients and servers with memory and CPU cores to spare | Uses more memory and CPU threads |
| [G1GC](#g1gc) | Java 8 to 20, and any system that is short on memory or cores | Longer pauses |
| [Shenandoah](#shenandoah) | An alternative to ZGC with similarly short pauses | Not in Oracle builds or GraalVM |

### Why ZGC is recommended on Java 25

Mojang [switched the game's default](https://www.minecraft.net/en-us/article/minecraft-26-1-snapshot-2) from G1GC to ZGC in 26.1, and says to expect a more stable framerate with generational ZGC. Its pauses are also far shorter than G1GC's, and those pauses are what you notice as stutters.

> [!NOTE]
> ZGC makes frame times and tick times more even. It does not raise average FPS, and it can lower it on CPUs with few cores. I have not found a careful client benchmark for Java 25. Test both ZGC and G1GC on your own pack if you want to be sure.

### ZGC

ZGC does almost all of its work while the game keeps running, so its pauses are too short to notice. In exchange, it needs more memory and more CPU threads than G1GC.

Generational ZGC collects new objects separately from old ones, which suits Minecraft because it creates a lot of short-lived objects. How to turn it on depends on the Java version.

| Java version | Flags |
| --- | --- |
| 25 | `-XX:+UseZGC`, which is always generational |
| 21 to 23 | `-XX:+UseZGC -XX:+ZGenerational` |
| 17 to 20 | `-XX:+UseZGC`, which is never generational. Prefer G1GC. |

**Java 25**

```text
-Xmx8G -Xms8G -XX:+UseZGC -XX:+UseCompactObjectHeaders -XX:+AlwaysPreTouch -XX:+UseStringDeduplication
```

**Java 21 to 23**

```text
-Xmx8G -Xms8G -XX:+UseZGC -XX:+ZGenerational -XX:+AlwaysPreTouch -XX:+UseStringDeduplication
```

<details>
<summary>Java 25 with the extra base flags</summary>

These add the [base flags](#base-flags) from older versions of this guide. They start on Java 25, but have not been benchmarked on it yet.

```text
-Xmx8G -Xms8G -XX:+UseZGC -XX:+UseCompactObjectHeaders -XX:+UseStringDeduplication -XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:+UseNUMA -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseVectorCmov -XX:+PerfDisableSharedMem -XX:+UseFastUnorderedTimeStamps -XX:+UseCriticalJavaThreadPriority -XX:ThreadPriorityPolicy=1 -XX:-ZProactive
```

</details>

<details>
<summary>Java 17 to 20, not generational</summary>

```text
-Xmx8G -Xms8G -XX:+UseZGC -XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:+UseNUMA -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseVectorCmov -XX:+PerfDisableSharedMem -XX:+UseFastUnorderedTimeStamps -XX:+UseCriticalJavaThreadPriority -XX:ThreadPriorityPolicy=1 -XX:-ZProactive
```

</details>

> [!TIP]
> Do not add G1GC flags to ZGC. ZGC tunes itself, and flags that start with `G1` do nothing for it. ZGC also works badly with `-XX:AllocatePrefetchStyle=3`, so leave that out.

### G1GC

G1GC is the default collector in Java and the best choice for Java 8 to 20. These flags are based on [Aikar's flags](https://aikar.co/2018/07/02/tuning-the-jvm-g1gc-garbage-collector-flags-for-minecraft/), which run well on clients but have two problems there. They set `G1NewSizePercent` so high that it effectively [limits](https://docs.oracle.com/en/java/javase/25/gctuning/garbage-first-g1-garbage-collector1.html) what `MaxGCPauseMillis` can do, which causes long stutters on some clients. They also collect old objects too often, since a client creates far fewer of them than a populated server.

> [!NOTE]
> Java 25 does not start with `-XX:G1ConcRSHotCardLimit` or `-XX:G1ConcRefinementServiceIntervalMillis`. The Java 25 blocks leave them out. Java 21 to 23 ignore both and print a warning.

#### Client G1GC

Shorter and more frequent pauses than Aikar's flags, with less work on old objects.

**Java 25**

```text
-Xmx8G -Xms8G -XX:+UseCompactObjectHeaders -XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:+UseNUMA -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseVectorCmov -XX:+PerfDisableSharedMem -XX:+UseFastUnorderedTimeStamps -XX:+UseCriticalJavaThreadPriority -XX:ThreadPriorityPolicy=1 -XX:AllocatePrefetchStyle=3 -XX:+UseG1GC -XX:MaxGCPauseMillis=37 -XX:G1HeapRegionSize=16M -XX:G1NewSizePercent=23 -XX:G1ReservePercent=20 -XX:SurvivorRatio=32 -XX:G1MixedGCCountTarget=3 -XX:G1HeapWastePercent=20 -XX:InitiatingHeapOccupancyPercent=10 -XX:G1RSetUpdatingPauseTimePercent=0 -XX:MaxTenuringThreshold=1 -XX:G1SATBBufferEnqueueingThresholdPercent=30 -XX:G1ConcMarkStepDurationMillis=5.0 -XX:GCTimeRatio=99
```

<details>
<summary>Java 11 to 23</summary>

```text
-Xmx8G -Xms8G -XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:+UseNUMA -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseVectorCmov -XX:+PerfDisableSharedMem -XX:+UseFastUnorderedTimeStamps -XX:+UseCriticalJavaThreadPriority -XX:ThreadPriorityPolicy=1 -XX:AllocatePrefetchStyle=3 -XX:+UseG1GC -XX:MaxGCPauseMillis=37 -XX:G1HeapRegionSize=16M -XX:G1NewSizePercent=23 -XX:G1ReservePercent=20 -XX:SurvivorRatio=32 -XX:G1MixedGCCountTarget=3 -XX:G1HeapWastePercent=20 -XX:InitiatingHeapOccupancyPercent=10 -XX:G1RSetUpdatingPauseTimePercent=0 -XX:MaxTenuringThreshold=1 -XX:G1SATBBufferEnqueueingThresholdPercent=30 -XX:G1ConcMarkStepDurationMillis=5.0 -XX:G1ConcRSHotCardLimit=16 -XX:G1ConcRefinementServiceIntervalMillis=150 -XX:GCTimeRatio=99
```

</details>

<details>
<summary>Java 8</summary>

```text
-Xmx8G -Xms8G -XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+ParallelRefProcEnabled -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:+PerfDisableSharedMem -XX:+AggressiveOpts -XX:+UseFastAccessorMethods -XX:MaxInlineLevel=15 -XX:MaxVectorSize=32 -XX:+UseCompressedOops -XX:ThreadPriorityPolicy=1 -XX:+UseNUMA -XX:+UseDynamicNumberOfGCThreads -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=350M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseFPUForSpilling -Dgraal.CompilerConfiguration=community -XX:+UseG1GC -XX:MaxGCPauseMillis=37 -XX:G1HeapRegionSize=16M -XX:G1NewSizePercent=23 -XX:G1ReservePercent=20 -XX:SurvivorRatio=32 -XX:G1MixedGCCountTarget=3 -XX:G1HeapWastePercent=20 -XX:InitiatingHeapOccupancyPercent=10 -XX:G1RSetUpdatingPauseTimePercent=0 -XX:MaxTenuringThreshold=1 -XX:G1SATBBufferEnqueueingThresholdPercent=30 -XX:G1ConcMarkStepDurationMillis=5.0 -XX:G1ConcRSHotCardLimit=16 -XX:G1ConcRefinementServiceIntervalMillis=150 -XX:GCTimeRatio=99
```

</details>

`G1NewSizePercent` and `MaxGCPauseMillis` tune how often young collections happen and how long they take. If you see any old generation pauses, remove `G1HeapWastePercent`. To make mixed collections even less frequent, raise it and set `G1MixedGCCountTarget` to 2 or 1, which costs more memory.

#### Server G1GC

Servers can tolerate longer pauses, so these stay close to Aikar's values.

**Java 25**

```text
-Xmx8G -Xms8G -XX:+UseCompactObjectHeaders -XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:+UseNUMA -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseVectorCmov -XX:+PerfDisableSharedMem -XX:+UseFastUnorderedTimeStamps -XX:+UseCriticalJavaThreadPriority -XX:ThreadPriorityPolicy=1 -XX:AllocatePrefetchStyle=3 -XX:+UseG1GC -XX:MaxGCPauseMillis=130 -XX:G1NewSizePercent=28 -XX:G1HeapRegionSize=16M -XX:G1ReservePercent=20 -XX:G1MixedGCCountTarget=3 -XX:InitiatingHeapOccupancyPercent=10 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=0 -XX:SurvivorRatio=32 -XX:MaxTenuringThreshold=1 -XX:G1SATBBufferEnqueueingThresholdPercent=30 -XX:G1ConcMarkStepDurationMillis=5.0
```

<details>
<summary>Java 11 to 23</summary>

```text
-Xmx8G -Xms8G -XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:+UseNUMA -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseVectorCmov -XX:+PerfDisableSharedMem -XX:+UseFastUnorderedTimeStamps -XX:+UseCriticalJavaThreadPriority -XX:ThreadPriorityPolicy=1 -XX:AllocatePrefetchStyle=3 -XX:+UseG1GC -XX:MaxGCPauseMillis=130 -XX:G1NewSizePercent=28 -XX:G1HeapRegionSize=16M -XX:G1ReservePercent=20 -XX:G1MixedGCCountTarget=3 -XX:InitiatingHeapOccupancyPercent=10 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=0 -XX:SurvivorRatio=32 -XX:MaxTenuringThreshold=1 -XX:G1SATBBufferEnqueueingThresholdPercent=30 -XX:G1ConcMarkStepDurationMillis=5.0 -XX:G1ConcRSHotCardLimit=16 -XX:G1ConcRefinementServiceIntervalMillis=150
```

</details>

<details>
<summary>Java 8</summary>

```text
-Xmx8G -Xms8G -XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+ParallelRefProcEnabled -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:+PerfDisableSharedMem -XX:+AggressiveOpts -XX:+UseFastAccessorMethods -XX:MaxInlineLevel=15 -XX:MaxVectorSize=32 -XX:+UseCompressedOops -XX:ThreadPriorityPolicy=1 -XX:+UseNUMA -XX:+UseDynamicNumberOfGCThreads -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=350M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseFPUForSpilling -Dgraal.CompilerConfiguration=community -XX:+UseG1GC -XX:MaxGCPauseMillis=130 -XX:G1NewSizePercent=28 -XX:G1HeapRegionSize=16M -XX:G1ReservePercent=20 -XX:G1MixedGCCountTarget=3 -XX:InitiatingHeapOccupancyPercent=10 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=0 -XX:SurvivorRatio=32 -XX:MaxTenuringThreshold=1 -XX:G1SATBBufferEnqueueingThresholdPercent=30 -XX:G1ConcMarkStepDurationMillis=5.0 -XX:G1ConcRSHotCardLimit=16 -XX:G1ConcRefinementServiceIntervalMillis=150
```

</details>

#### G1GC with shorter pauses

The same flags work for clients and servers.

> [!WARNING]
> These need more memory and a faster CPU than the other G1GC flags.

**Java 25**

```text
-Xmx8G -Xms8G -XX:+UseCompactObjectHeaders -XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:+UseNUMA -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseVectorCmov -XX:+PerfDisableSharedMem -XX:+UseFastUnorderedTimeStamps -XX:+UseCriticalJavaThreadPriority -XX:ThreadPriorityPolicy=1 -XX:AllocatePrefetchStyle=3 -XX:+UseG1GC -XX:MaxGCPauseMillis=20 -XX:G1HeapRegionSize=16M -XX:G1NewSizePercent=23 -XX:G1ReservePercent=20 -XX:SurvivorRatio=32 -XX:G1MixedGCCountTarget=1 -XX:G1HeapWastePercent=30 -XX:InitiatingHeapOccupancyPercent=15 -XX:G1RSetUpdatingPauseTimePercent=0 -XX:MaxTenuringThreshold=1 -XX:G1SATBBufferEnqueueingThresholdPercent=30 -XX:G1ConcMarkStepDurationMillis=5.0 -XX:GCTimeRatio=99
```

<details>
<summary>Java 11 to 23</summary>

```text
-Xmx8G -Xms8G -XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:+UseNUMA -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseVectorCmov -XX:+PerfDisableSharedMem -XX:+UseFastUnorderedTimeStamps -XX:+UseCriticalJavaThreadPriority -XX:ThreadPriorityPolicy=1 -XX:AllocatePrefetchStyle=3 -XX:+UseG1GC -XX:MaxGCPauseMillis=20 -XX:G1HeapRegionSize=16M -XX:G1NewSizePercent=23 -XX:G1ReservePercent=20 -XX:SurvivorRatio=32 -XX:G1MixedGCCountTarget=1 -XX:G1HeapWastePercent=30 -XX:InitiatingHeapOccupancyPercent=15 -XX:G1RSetUpdatingPauseTimePercent=0 -XX:MaxTenuringThreshold=1 -XX:G1SATBBufferEnqueueingThresholdPercent=30 -XX:G1ConcMarkStepDurationMillis=5.0 -XX:G1ConcRSHotCardLimit=16 -XX:G1ConcRefinementServiceIntervalMillis=150 -XX:GCTimeRatio=99
```

</details>

<details>
<summary>Java 8</summary>

```text
-Xmx8G -Xms8G -XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+ParallelRefProcEnabled -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:+PerfDisableSharedMem -XX:+AggressiveOpts -XX:+UseFastAccessorMethods -XX:MaxInlineLevel=15 -XX:MaxVectorSize=32 -XX:+UseCompressedOops -XX:ThreadPriorityPolicy=1 -XX:+UseNUMA -XX:+UseDynamicNumberOfGCThreads -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=350M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseFPUForSpilling -Dgraal.CompilerConfiguration=community -XX:+UseG1GC -XX:MaxGCPauseMillis=20 -XX:G1HeapRegionSize=16M -XX:G1NewSizePercent=23 -XX:G1ReservePercent=20 -XX:SurvivorRatio=32 -XX:G1MixedGCCountTarget=1 -XX:G1HeapWastePercent=30 -XX:InitiatingHeapOccupancyPercent=15 -XX:G1RSetUpdatingPauseTimePercent=0 -XX:MaxTenuringThreshold=1 -XX:G1SATBBufferEnqueueingThresholdPercent=30 -XX:G1ConcMarkStepDurationMillis=5.0 -XX:G1ConcRSHotCardLimit=16 -XX:G1ConcRefinementServiceIntervalMillis=150 -XX:GCTimeRatio=99
```

</details>

### Shenandoah

Shenandoah has short pauses like ZGC. It performs well on clients. Older community tests showed it lowering server throughput, but those were done before the generational mode in Java 25.

> [!IMPORTANT]
> Oracle builds and GraalVM do not support Shenandoah. Use [Eclipse Temurin](https://adoptium.net/temurin/releases/). On Java 8, it is only in [Red Hat's build](https://developers.redhat.com/products/openjdk/download).

**Java 25**

```text
-Xmx8G -Xms8G -XX:+UseCompactObjectHeaders -XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:+UseNUMA -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseVectorCmov -XX:+PerfDisableSharedMem -XX:+UseFastUnorderedTimeStamps -XX:+UseCriticalJavaThreadPriority -XX:ThreadPriorityPolicy=1 -XX:+UseShenandoahGC -XX:ShenandoahGCMode=generational -XX:ShenandoahGuaranteedGCInterval=1000000 -XX:AllocatePrefetchStyle=1
```

<details>
<summary>Java 11 to 23</summary>

```text
-Xmx8G -Xms8G -XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:+UseNUMA -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseVectorCmov -XX:+PerfDisableSharedMem -XX:+UseFastUnorderedTimeStamps -XX:+UseCriticalJavaThreadPriority -XX:ThreadPriorityPolicy=1 -XX:+UseShenandoahGC -XX:ShenandoahGCMode=iu -XX:ShenandoahGuaranteedGCInterval=1000000 -XX:AllocatePrefetchStyle=1
```

</details>

> [!NOTE]
> Java 25 removed the older `iu` mode and does not start with it. It uses `generational` instead, which [stopped being experimental in Java 25](https://openjdk.org/jeps/521).

The [OpenJDK wiki](https://wiki.openjdk.org/display/shenandoah/Main) lists more options. Changing the heuristics makes little difference, except for `compact`, which you should not use.

### Garbage Collection Threading

`-XX:ConcGCThreads=[number]` sets the maximum number of background threads for the garbage collector. The default is about a quarter of your CPU's threads.

- **ZGC on Java 21 and newer** adjusts its own thread count, so leave this flag out.
- **G1GC and Shenandoah** can benefit from more threads. Start with 2 on CPUs with 4 threads, and with your number of real cores minus 2 on most others.

If the number is too low, garbage collection cannot keep up and the game stutters or runs out of memory. If it is too high, it takes CPU time away from the game. You do not need any other threading flags, such as `ParallelGCThreads`.

## GraalVM

GraalVM is a version of Java from Oracle with a different compiler. In older community tests, client FPS gains were modest, while server work like chunk generation could be over 20% faster.

> [!NOTE]
> Those tests used older Java versions, and I have not found a Minecraft benchmark of Oracle GraalVM on Java 25. Start with Temurin, then try GraalVM and compare.

### GraalVM Downloads

These links do not need an account. Some versions are also on the AUR and in Oracle Linux's repositories.

| System | Java 25 | Java 21 | Java 17 |
| --- | --- | --- | --- |
| Windows x64 | [zip](https://download.oracle.com/graalvm/25/latest/graalvm-jdk-25_windows-x64_bin.zip) | [zip](https://download.oracle.com/graalvm/21/latest/graalvm-jdk-21_windows-x64_bin.zip) | [zip](https://download.oracle.com/graalvm/17/archive/graalvm-jdk-17.0.12_windows-x64_bin.zip) |
| Linux x64 | [tar.gz](https://download.oracle.com/graalvm/25/latest/graalvm-jdk-25_linux-x64_bin.tar.gz) | [tar.gz](https://download.oracle.com/graalvm/21/latest/graalvm-jdk-21_linux-x64_bin.tar.gz) | [tar.gz](https://download.oracle.com/graalvm/17/archive/graalvm-jdk-17.0.12_linux-x64_bin.tar.gz) |
| Linux ARM64 | [tar.gz](https://download.oracle.com/graalvm/25/latest/graalvm-jdk-25_linux-aarch64_bin.tar.gz) | [tar.gz](https://download.oracle.com/graalvm/21/latest/graalvm-jdk-21_linux-aarch64_bin.tar.gz) | [tar.gz](https://download.oracle.com/graalvm/17/archive/graalvm-jdk-17.0.12_linux-aarch64_bin.tar.gz) |
| macOS Apple Silicon | [tar.gz](https://download.oracle.com/graalvm/25/latest/graalvm-jdk-25_macos-aarch64_bin.tar.gz) | [tar.gz](https://download.oracle.com/graalvm/21/latest/graalvm-jdk-21_macos-aarch64_bin.tar.gz) | [tar.gz](https://download.oracle.com/graalvm/17/archive/graalvm-jdk-17.0.12_macos-aarch64_bin.tar.gz) |
| macOS Intel | [tar.gz](https://download.oracle.com/graalvm/25/latest/graalvm-jdk-25_macos-x64_bin.tar.gz) (25.0.1) | [tar.gz](https://download.oracle.com/graalvm/21/latest/graalvm-jdk-21_macos-x64_bin.tar.gz) | [tar.gz](https://download.oracle.com/graalvm/17/archive/graalvm-jdk-17.0.12_macos-x64_bin.tar.gz) |

> [!NOTE]
> The Java 25 build for Intel Macs is stuck on 25.0.1, because [GraalVM dropped support for them](https://www.graalvm.org/release-notes/JDK_25/). The Java 17 links point to 17.0.12, since newer Java 17 builds are not available at these public links.

<details>
<summary>Java 11 and Java 8, Oracle account needed</summary>

These are Enterprise Edition builds from before Oracle merged the editions. Other versions are on [Oracle's GraalVM page](https://www.oracle.com/downloads/graalvm-downloads.html).

| System | Java 11 | Java 8 |
| --- | --- | --- |
| Windows x64 | [zip](https://download.oracle.com/otn/utilities_drivers/oracle-labs/graalvm-ee-java11-windows-amd64-22.3.3.zip) | [zip](https://download.oracle.com/otn/utilities_drivers/oracle-labs/graalvm-ee-java8-windows-amd64-21.3.7.zip) |
| Linux x64 | [tar.gz](https://download.oracle.com/otn/utilities_drivers/oracle-labs/graalvm-ee-java11-linux-amd64-22.3.3.tar.gz) | [tar.gz](https://download.oracle.com/otn/utilities_drivers/oracle-labs/graalvm-ee-java8-linux-amd64-21.3.7.tar.gz) |
| Linux ARM64 | [tar.gz](https://download.oracle.com/otn/utilities_drivers/oracle-labs/graalvm-ee-java11-linux-aarch64-22.3.3.tar.gz) | |
| macOS Intel | [tar.gz](https://download.oracle.com/otn/utilities_drivers/oracle-labs/graalvm-ee-java11-darwin-amd64-22.3.3.tar.gz) | [tar.gz](https://download.oracle.com/otn/utilities_drivers/oracle-labs/graalvm-ee-java8-darwin-amd64-21.3.7.tar.gz) |

</details>

### Installing GraalVM

These downloads are archives, not installers.

1. Extract the archive.
2. In your launcher, set the Java path to `javaw.exe` in the extracted `bin` folder. `java.exe` also works, but opens an extra console window.
3. For a server, replace `java` in your start script with the full path to GraalVM's `java`, in quotes.

You can also install it system-wide with [Oracle's guide](https://www.graalvm.org/latest/docs/getting-started/).

### GraalVM Java Arguments

Take a block above for your Java version and add these to the end.

> [!IMPORTANT]
> Do not combine GraalVM 21 with generational ZGC. Java then turns GraalVM's compiler off and falls back to the standard one, so you lose the reason to use GraalVM. It prints `Setting EnableJVMCI to false` when this happens. On GraalVM 21, use G1GC. On GraalVM 25, generational ZGC works.

| Java version | Flags to add |
| --- | --- |
| 25 | `-XX:+EagerJVMCI -Djdk.graal.TuneInlinerExploration=1 -Djdk.graal.CompilerConfiguration=enterprise` |
| 11 to 23 | `-XX:+EagerJVMCI -Dgraal.TuneInlinerExploration=1 -Dgraal.CompilerConfiguration=enterprise` |

**Java 25 with ZGC**

```text
-Xmx8G -Xms8G -XX:+UseZGC -XX:+UseCompactObjectHeaders -XX:+AlwaysPreTouch -XX:+UseStringDeduplication -XX:+EagerJVMCI -Djdk.graal.TuneInlinerExploration=1 -Djdk.graal.CompilerConfiguration=enterprise
```

> [!NOTE]
> Java 25 still accepts the old `-Dgraal.` prefix, but prints a deprecation warning. Use `-Djdk.graal.` instead.

<details>
<summary>Java 8 (Enterprise Edition)</summary>

If you use shaders, change `-Dgraal.VectorizeSIMD=true` to `false`. This version has a [bug that makes entities invisible](https://github.com/oracle/graal/issues/4849) with Optifine, Iris, and Oculus.

```text
-Xmx8G -Xms8G -XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+ParallelRefProcEnabled -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:+AggressiveOpts -XX:+UseFastAccessorMethods -XX:AllocatePrefetchStyle=1 -XX:ThreadPriorityPolicy=1 -XX:+UseNUMA -XX:+UseDynamicNumberOfGCThreads -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=350M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseFPUForSpilling -XX:+EnableJVMCI -XX:+UseJVMCICompiler -XX:+EagerJVMCI -Dgraal.TuneInlinerExploration=1 -Dgraal.CompilerConfiguration=enterprise -Dgraal.UsePriorityInlining=true -Dgraal.Vectorization=true -Dgraal.OptDuplication=true -Dgraal.DetectInvertedLoopsAsCounted=true -Dgraal.LoopInversion=true -Dgraal.VectorizeHashes=true -Dgraal.EnterprisePartialUnroll=true -Dgraal.VectorizeSIMD=true -Dgraal.StripMineNonCountedLoops=true -Dgraal.SpeculativeGuardMovement=true -Dgraal.InfeasiblePathCorrelation=true
```

</details>

### GraalVM Mod Compatibility

GraalVM 22.3.0 fixed all known Minecraft compatibility bugs, so the Java 11 and newer downloads above are not affected by them. Java 8 versions have two known problems.

- `VectorizeSIMD` makes entities invisible with some shader mods, as described above.
- Constellations do not render correctly in Astral Sorcery on 1.16.5. See [the issue](https://github.com/HellFirePvP/AstralSorcery/issues/1963).

If you can trace another mod problem to GraalVM, please open a GitHub issue. You can usually work around it by turning off major `graal` options. You can also find the broken function with `-Dgraal.PrintCompilation=true` and exclude it with `-Dgraal.GraalCompileOnly=~...`. On Java 25, use the `-Djdk.graal.` prefix for both.

## Base Flags

These are general flags that do not depend on the garbage collector. The G1GC and Shenandoah blocks above already include them, so you only need this section if you are building your own set.

> [!NOTE]
> Always add garbage collector flags to these. Several of them tune Java's standard compiler, so they do nothing on GraalVM.

<details>
<summary>Java 11 and newer</summary>

```text
-XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:+UseNUMA -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseVectorCmov -XX:+PerfDisableSharedMem -XX:+UseFastUnorderedTimeStamps -XX:+UseCriticalJavaThreadPriority -XX:ThreadPriorityPolicy=1
```

</details>

<details>
<summary>Java 8</summary>

```text
-XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+ParallelRefProcEnabled -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:+PerfDisableSharedMem -XX:+AggressiveOpts -XX:+UseFastAccessorMethods -XX:MaxInlineLevel=15 -XX:MaxVectorSize=32 -XX:+UseCompressedOops -XX:ThreadPriorityPolicy=1 -XX:+UseNUMA -XX:+UseDynamicNumberOfGCThreads -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=350M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseFPUForSpilling -Dgraal.CompilerConfiguration=community
```

On x86 CPUs, which is almost everyone on Java 8, you can also add `-XX:+UseXMMForArrayCopy`.

</details>

## Finding Lag and Performance Mods

Java arguments cannot fix lag that is caused by mods. These tools show you where it comes from.

| Mod | Minecraft versions | Links |
| --- | --- | --- |
| Spark | 1.12.2 and newer | [CurseForge](https://www.curseforge.com/minecraft/mc-mods/spark), [Modrinth](https://modrinth.com/mod/spark) |
| Observable, a newer take on LagGoggles | 1.16.5 to 1.21.4 | [CurseForge](https://www.curseforge.com/minecraft/mc-mods/observable), [Modrinth](https://modrinth.com/mod/observable) |
| LagGoggles | 1.10.2 and 1.12.2 | [CurseForge](https://www.curseforge.com/minecraft/mc-mods/laggoggles) |

### Pregenerating your world

Generating chunks is some of the heaviest work that Minecraft does. Generating the world ahead of time greatly helps with memory usage and stutters while exploring.

- [Chunky on CurseForge](https://www.curseforge.com/minecraft/mc-mods/chunky-pregenerator-forge) or [Modrinth](https://modrinth.com/plugin/chunky), for 1.16.5 and newer
- [Chunk-Pregenerator on CurseForge](https://www.curseforge.com/minecraft/mc-mods/chunkpregenerator), for 1.4.6 and newer

### Performance mods

[UsefulMods](https://github.com/TheUsefulLists/UsefulMods) is a **fantastic** list of performance mods. There is no longer any reason to use Optifine, even on 1.7.10.

| Loader | Rendering | Shaders |
| --- | --- | --- |
| Fabric | [Sodium](https://modrinth.com/mod/sodium) | [Iris](https://modrinth.com/mod/iris) |
| NeoForge 1.21.1 and newer | [Sodium](https://modrinth.com/mod/sodium) | [Iris](https://modrinth.com/mod/iris) |
| Forge 1.16.5 to 1.20.1 | [Embeddium](https://modrinth.com/mod/embeddium) | [Oculus](https://modrinth.com/mod/oculus) |

> [!NOTE]
> NeoForge was started by most of the original Forge team and is meant to replace Forge. For newer Minecraft versions, prefer NeoForge.

## Other Performance Tips

### Windows and general

- Make sure that Minecraft uses your dedicated GPU if you have one. Check the F3 screen, and set it in **Windows Graphics Settings**, not in the AMD or Nvidia control panel.
- On an older system or with little memory, close everything in the background, including Discord, game launchers, and your browser.
- [Large pages](../Large%20Page%20files/README.md) can improve performance on both clients and servers.

### Linux

- Arch-based distributions like CachyOS and EndeavourOS are excellent for clients because of their wide hardware support.
- [Oracle Linux](https://www.oracle.com/linux/) is a good choice for servers and has GraalVM in its package manager.
- Wayland users can look at [Minecraft Wayland](https://github.com/Admicos/minecraft-wayland).
- Custom kernels built with [linux-tkg](https://github.com/Frogging-Family/linux-tkg) let you pick performance patches. I have not tested whether they make a real difference.

> [!NOTE]
> Older versions of this guide recommended Clear Linux and its Java build. [Intel ended support for it in July 2025](https://www.theregister.com/2025/07/21/intel_clear_linux_dead/), so it no longer gets security updates. Move to another distribution if you still use it.

## Frequently Asked Questions

<details>
<summary>Will these flags raise my FPS?</summary>

Not by much. They reduce stutters from garbage collection and help servers. For FPS, up-to-date graphics drivers and [performance mods](#performance-mods) matter far more.

</details>

<details>
<summary>I do not have much memory. What should I change?</summary>

Use the [server G1GC flags](#server-g1gc) instead of ZGC. Then remove `-XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M`. On Java 25, keep `-XX:+UseCompactObjectHeaders`, since it lowers memory usage.

</details>

<details>
<summary>Java does not start and says "Unrecognized VM option". Why?</summary>

One of your flags does not exist in your Java version. Use the block for your exact version, and check which Java your launcher really uses.

</details>

<details>
<summary>Should I use IBM's OpenJ9 to save memory?</summary>

It does use less memory, but it was over 30% slower at server chunk generation in older community tests. If you know flags that make it competitive, please open a discussion on GitHub or tell me on [Discord](https://discord.gg/nptv2TwaD5).

</details>

<details>
<summary>How do I fix EXCEPTION_ACCESS_VIOLATION?</summary>

It has several possible causes. Try these in order.

1. Make sure that Minecraft uses your dedicated graphics card if you have one.
2. Update your graphics drivers and other drivers.
3. Restart your computer and run only Minecraft.
4. Reinstall Java.
5. Reinstall Minecraft.
6. On vanilla, try installing Forge or NeoForge, with or without mods. This is a rare case.

</details>

## Flag Explanations

To list every flag that your Java version supports, along with its default, run `java -XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+PrintFlagsFinal -version`.

### General flags

- `-XX:+UseCompactObjectHeaders` makes every Java object smaller, which lowers memory usage. It needs Java 25 and is off by default there. See [JEP 519](https://openjdk.org/jeps/519).
- `-XX:+AlwaysPreTouch` claims all of the memory at startup instead of during play. Startup takes slightly longer.
- `-XX:+UseStringDeduplication` stores identical text only once. It was slower in older community tests, so the G1GC blocks leave it out. Mojang uses it together with ZGC from 26.1 onward, so the ZGC blocks include it.
- `-XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions` only make other flags available.
- `-XX:+DisableExplicitGC` ignores mods that ask Java to run garbage collection.
- `-XX:+PerfDisableSharedMem` stops Java from writing statistics to a shared file, which can cause pauses when the disk is busy.
- `-XX:+UseNUMA` helps on systems with several CPU sockets. Java turns it off by itself where it does not apply, so it makes little difference on a desktop. You can safely remove it on AMD Ryzen and Threadripper CPUs.
- `-XX:+UseFastUnorderedTimeStamps` avoids system calls for reading the time. The effect depends on your system.
- `-XX:+UseCriticalJavaThreadPriority` keeps garbage collector and compiler threads from interrupting Minecraft's threads.
- `-XX:ThreadPriorityPolicy=1` allows a wider range of thread priorities. It needs root on Linux. GraalVM turns it on by default.

### Compiler flags

- `-XX:-DontCompileHugeMethods` allows very large methods to be compiled. Modded Minecraft has some of these.
- `-XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000` let the compiler optimize larger methods. See [the bug report](https://bugs.java.com/bugdatabase/view_bug.do?bug_id=8058148).
- `-XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M` reserve more space for compiled code. The last three must add up to the first. Modded Minecraft can hit the default limit of 240 MB.
- `-XX:NmethodSweepActivity=1` keeps rarely used compiled code for longer.
- `-XX:AllocatePrefetchStyle=3` generates one prefetch instruction per cache line, which can help newer CPUs with large caches. It [works badly with ZGC](https://github.com/openjdk/jdk/blob/bd90c4cfa63ba2de26f7482ed5d1704f9be9629f/src/hotspot/share/opto/macro.cpp#L1806).
- `-Djdk.graal.TuneInlinerExploration=1`, or `-Dgraal.` before Java 25, makes GraalVM spend more time on inlining decisions.
- Most other `graal` options are already on by default. They are listed as a safeguard in case something else turns them off.
- Many Java 8 flags, such as `-XX:MaxInlineLevel=15 -XX:MaxVectorSize=32`, copy the defaults of Java 17.

### ZGC flags

- `-XX:+ZGenerational` turns on generational mode. Java 21 to 23 only. Java 25 is always generational and prints a warning if you add it.
- `-XX:-ZProactive` turns off collections that ZGC would start when it is not yet necessary. Java 17 and newer.
- `-XX:-ZUncommit` keeps ZGC from giving memory back to the system. It is not needed when `-Xms` and `-Xmx` are equal.

### G1GC flags

Aikar [explains](https://aikar.co/2018/07/02/tuning-the-jvm-g1gc-garbage-collector-flags-for-minecraft/) most of these in detail.

- `-XX:G1MixedGCCountTarget=3` sets how many collections the cleanup of old objects is spread over. The Minecraft client creates few old objects, so 3, 2, or even 1 is enough.
- `-XX:G1HeapWastePercent=20` leaves old objects alone until they waste more than this share of memory, which avoids slower mixed collections. The idea is from [this post](https://www.reddit.com/r/Minecraft/comments/k9zb7m/tuning_jvm_gc_for_singleplayer/).
- `-XX:G1RSetUpdatingPauseTimePercent=0` moves this work out of the pauses and into background threads.
- `-XX:GCTimeRatio=99` aims to spend 1% of CPU time on garbage collection. The default is 12, which allows far more.
- `-XX:G1SATBBufferEnqueueingThresholdPercent=30 -XX:G1ConcMarkStepDurationMillis=5.0` tune G1GC's background threads. These are still being [tested](https://research.spec.org/icpe_proceedings/2014/p111.pdf).
- `-XX:G1ConcRSHotCardLimit=16 -XX:G1ConcRefinementServiceIntervalMillis=150` do the same on Java 8 to 20. Newer versions ignore them or do not start with them.

### Flags under consideration

- More inlining on GraalVM through `BaseTargetSpending=160`. CPUs with larger caches might benefit.
- OpenJDK flags that are off by default: `-XX:+AlignVector -XX:+OptoBundling -XX:+OptimizeFill -XX:+AlwaysCompileLoopMethods -XX:+EnableVectorAggressiveReboxing -XX:+EnableVectorSupport -XX:+OptoScheduling -XX:+UseCharacterCompareIntrinsics -XX:+UseCopySignIntrinsic -XX:+UseVectorStubs`
- Extreme `G1HeapWastePercent` values.
- ~~`LSRAOptimization=true`~~ on GraalVM seems to hurt performance.
- ~~`OptWriteMotion=true`~~ on GraalVM did not seem stable, and GraalVM for Java 25 does not start with it.

## Benchmarks

New benchmarks for this guide are in progress. Until then, results are credited to the source they came from.

---

[Sources and credits](./Sources_Credits.md)

[Banner]: ../assets/Minecraft%20Performance%20Guide%20-%20Banner.png
