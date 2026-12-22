![Minecraft Performance Guide Banner][Banner]

###### This is the Sources and Credits for the detailed Minecraft Java Arguments guide and is a part of the overarching Minecraft Performance Guide

<br>

Credits
======

Some flags and early test results come from [brucethemoose's Minecraft-Performance-Flags-Benchmarks](https://github.com/brucethemoose/Minecraft-Performance-Flags-Benchmarks) (MIT).

I have overhauled the entire look of the guide and brought it to a much more up-to-date standpoint and plan on maintaining it for quite a while moving forward.

I have also performed my own independent, extensive testing to ensure that accurate results and benchmarking have taken place.

<br>

Sources
======

- Oracle's Java 25 Documentation: <https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html>
- Generational Shenandoah in Java 25: <https://openjdk.org/jeps/521>
- Compact object headers in Java 25: <https://openjdk.org/jeps/519>
- Mojang's switch to ZGC in Minecraft 26.1: <https://www.minecraft.net/en-us/article/minecraft-26-1-snapshot-2>
- Player reports on Java 25 and ZGC memory usage in 1.21 modpacks: <https://github.com/FTBTeam/FTB-App/issues/1334>
- Garbage collection guide from Obydux: <https://github.com/Obydux/Minecraft-startup-flags>
- JVM argument notes from Exa: <https://exa.y2k.diy/garden/jvm-args/>

<br>

Original Sources
======

These sources are the sources from the original repository which I felt like should be maintained here.

- Updated Aikar flags from this repo: <https://github.com/etil2jz/etil-minecraft-flags>
- Reddit post from a Forge dev: <https://www.reddit.com/r/feedthebeast/comments/5jhuk9/modded_mc_and_memory_usage_a_history_with_a/>
- Red Hat's optimization guide: <https://www.redhat.com/en/blog/optimizing-rhel-8-run-java-implementation-minecraft-server>
- GraalVM release notes: <https://www.graalvm.org/release-notes/>
- Oracle's Java 17 Documentation: <https://docs.oracle.com/en/java/javase/17/docs/specs/man/java.html>
- VM Options explorer: <https://chriswhocodes.com/>
- Java itself, via the `-XX:+PrintFlagsFinal` and the `-XX:+JVMCIPrintProperties` flags to dump flag descriptions/defaults.
- OpenJDK source: <https://github.com/openjdk/jdk/>
- Testing from @keyboard.tn in Discord.
- <https://research.spec.org/icpe_proceedings/2014/p111.pdf>
- <https://www.diva-portal.org/smash/get/diva2:1466940/FULLTEXT01.pdf>
- <https://malloc.se/blog/zgc-jdk17>
- <https://docs.oracle.com/javase/8/embedded/develop-apps-platforms/codecache.htm>

[Banner]: ../assets/Minecraft%20Performance%20Guide%20-%20Banner.png
