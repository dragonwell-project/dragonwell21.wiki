# 21.0.13.1.14+2
```
openjdk version "21.0.13.1.14" 2026-11-17
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-21.0.13.1.14+2-GA (build 21.0.13.1.14)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-21.0.13.1.14+2-GA (build 21.0.13.1.14, mixed mode, sharing)

```
## Commit logs
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|


# 21.0.12.0.12+8
```
openjdk version "21.0.12.0.12" 2026-07-21
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-21.0.12.0.12+8-GA (build 21.0.12.0.12)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-21.0.12.0.12+8-GA (build 21.0.12.0.12, mixed mode, sharing)

```
## Commit logs
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|


# 21.0.11.0.11+10
```
openjdk version "21.0.11.0.11" 2026-04-21
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-21.0.11.0.11+10-GA (build 21.0.11.0.11)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-21.0.11.0.11+10-GA (build 21.0.11.0.11, mixed mode, sharing)

```
## Commit logs
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|


# 21.0.10.0.10+7
```
openjdk version "21.0.10.0.10" 2026-01-20
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-21.0.10.0.10+7-GA (build 21.0.10.0.10)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-21.0.10.0.10+7-GA (build 21.0.10.0.10, mixed mode, sharing)

```
## Feature
### JIT
#### AI-Ext
- Update AI-Extension feature, support reading object fields and obtaining JVM memory layout in AI-Ext units. The new AI-Extension supports more Spark optimizations, improving Spark 4.0 TPC-DS performance by 5%+.
## Commit logs
|                                summary                                 |                                    cr                                     |
|------------------------------------------------------------------------|---------------------------------------------------------------------------|
|[Misc] Update version                                                   |[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)    |
|[JIT] Fix test issues about jtune                                       |[Issue#302]( https://github.com/dragonwell-project/dragonwell21/issues/302)|
|[JIT] Fix issues about JVM flags in AI-Extension unit test              |[Issue#300]( https://github.com/dragonwell-project/dragonwell21/issues/300)|
|[Misc] rename docker.support to container.support for TestJFREvents.java|[Issue#295]( https://github.com/dragonwell-project/dragonwell21/issues/295)|
|[JIT] Introduce AI-Extension API version 2                              |[Issue#291]( https://github.com/dragonwell-project/dragonwell21/issues/291)|
|[Misc] fix build fail on aarch64                                        |[Issue#293]( https://github.com/dragonwell-project/dragonwell21/issues/293)|


# 21.0.9.0.9+10
```
openjdk version "21.0.9.0.9" 2025-10-21
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-21.0.9.0.9+10-GA (build 21.0.9.0.9)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-21.0.9.0.9+10-GA (build 21.0.9.0.9, mixed mode, sharing)

```
## Commit logs
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|


# 21.0.8.0.8+9
```
openjdk version "21.0.8.0.8" 2025-07-15
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-21.0.8.0.8+9-GA (build 21.0.8.0.8)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-21.0.8.0.8+9-GA (build 21.0.8.0.8, mixed mode, sharing)

```
## Feature
### AI Extension
- Introduce AI-Extension feature, which is designed for Java AI workloads and AIOps, enhances traditional JVM with AI capabilities, enabling higher performance and better maintainability.
Feature description: https://github.com/dragonwell-project/dragonwell21/wiki/Dragonwell-21-AI%E2%80%90Extension-user-guide-(English)
### Runtime
#### cgroup
- Cannot recognize container's cpu count  with cgroup v1 and linux kernel 3.10
### JIT
- Introduce a new "NonProfiledHotCodeHeap" region within the code cache. Placing hot methods together in this dedicated code area  effectively helps reduce pipeline stalls caused by branch mispredictions and i-cache misses. The region size can be specified with -XX:NonProfiledHotCodeHeapSize=, and the hot methods are designated via -XX:CompilerDirectivesFile=.
- Fix a bug in the register allocation's live-in set computation to improve performance. (JDK-8345287)
## Commit logs
|                                                         summary                                                          |                                    cr                                     |
|--------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
|[JIT] Update AI-Extension interface to simplify the implementation of extension units                                     |[Issue#266]( https://github.com/dragonwell-project/dragonwell21/issues/266)|
|[JIT] Fix AI-Extension unit test initialization issue                                                                     |[Issue#261]( https://github.com/dragonwell-project/dragonwell21/issues/261)|
|[Misc] Make UseAIExtension and AIExtensionUnit experimental options.                                                      |[Issue#260]( https://github.com/dragonwell-project/dragonwell21/issues/260)|
|[Misc] Missing SegmentedCodeCache in some testcases                                                                       |[Issue#257]( https://github.com/dragonwell-project/dragonwell21/issues/257)|
|[Misc] Update version                                                                                                     |[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)    |
|Merge pull request #256 from dragonwell-project/dragonwell_extended-21.0.8.0.8+9                                          |[CR#256](https://github.com/dragonwell-project/dragonwell21/pull/256)      |
|[JIT] Introduce AI-Extension                                                                                              |[Issue#254]( https://github.com/dragonwell-project/dragonwell21/issues/254)|
|[Backport] 8360533: ContainerRuntimeVersionTestUtils fromVersionString fails with some docker versions                    |[Issue#247]( https://github.com/dragonwell-project/dragonwell21/issues/247)|
|[Backport] 8354475: TestDockerMemoryMetricsSubgroup.java fails with exitValue = 1                                         |[Issue#247]( https://github.com/dragonwell-project/dragonwell21/issues/247)|
|[Backport] 8352926: New test TestDockerMemoryMetricsSubgroup.java fails                                                   |[Issue#247]( https://github.com/dragonwell-project/dragonwell21/issues/247)|
|[Backport] 8351382: New test containers/docker/TestMemoryWithSubgroups.java is failing                                    |[Issue#247]( https://github.com/dragonwell-project/dragonwell21/issues/247)|
|[Backport] 8343191: Cgroup v1 subsystem fails to set subsystem path                                                       |[Issue#247]( https://github.com/dragonwell-project/dragonwell21/issues/247)|
|[Backport] 8322420: [Linux] cgroup v2: Limits in parent nested control groups are not detected                            |[Issue#247]( https://github.com/dragonwell-project/dragonwell21/issues/247)|
|Backport] 8339148: Make os::Linux::active_processor_count() public                                                        |[Issue#247]( https://github.com/dragonwell-project/dragonwell21/issues/247)|
|[Backport] 8331560: Refactor Hotspot container detection code so that subsystem delegates to controllers                  |[Issue#247]( https://github.com/dragonwell-project/dragonwell21/issues/247)|
|[Backport] 8261242: [Linux] OSContainer::is_containerized() returns true when run outside a container                     |[Issue#247]( https://github.com/dragonwell-project/dragonwell21/issues/247)|
|[Backport] 8333326: Linux Alpine build fails after 8302744                                                                |[Issue#247]( https://github.com/dragonwell-project/dragonwell21/issues/247)|
|[Backport] 8333200: Test containers/docker/TestPids.java fails Limit value -1 is not accepted as unlimited                |[Issue#247]( https://github.com/dragonwell-project/dragonwell21/issues/247)|
|[Backport] 8302744: Refactor Hotspot container detection code                                                             |[Issue#247]( https://github.com/dragonwell-project/dragonwell21/issues/247)|
|[Backport] 8327946: containers/docker/TestJFREvents.java fails when host kernel config vm.swappiness=0 after JDK-8325139  |[Issue#247]( https://github.com/dragonwell-project/dragonwell21/issues/247)|
|[Backport] 8325139: JFR SwapSpace event - add free swap space information on Linux when running in a container environment|[Issue#247]( https://github.com/dragonwell-project/dragonwell21/issues/247)|
|[Backport] 8324287: Record total and free swap space in JFR                                                               |[Issue#247]( https://github.com/dragonwell-project/dragonwell21/issues/247)|
|[Backport] 8313083: Print 'rss' and 'cache' as part of the container information                                          |[Issue#247]( https://github.com/dragonwell-project/dragonwell21/issues/247)|
|[JIT] Fix compilation issues about native acceleration                                                                    |[Issue#252]( https://github.com/dragonwell-project/dragonwell21/issues/252)|
|[JIT] Static code reorder: allocate hottest methods into new code heap "NonProfiledHotCodeHeap"                           |[Issue#248]( https://github.com/dragonwell-project/dragonwell21/issues/248)|
|[JIT] Introduce native acceleration                                                                                       |[Issue#245]( https://github.com/dragonwell-project/dragonwell21/issues/245)|
|[Backport] 8345287: C2: live in computation is broken                                                                     |[Issue#240]( https://github.com/dragonwell-project/dragonwell21/issues/240)|


# 21.0.6.0.6+7
```
openjdk version "21.0.6.0.6" 2025-01-21
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-21.0.6.0.6+7-GA (build 21.0.6.0.6)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-21.0.6.0.6+7-GA (build 21.0.6.0.6, mixed mode, sharing)

```
## Feature
### JIT
#### AArch64
- Optimize the memory barrier instructions used in ZGC's nmethod entry barrier, enabled via -XX:+ReplaceLLMemBarWithLoadAcquire (off by default)
### Backport
#### Runtime
- 8333893, 8336831, 8336856, 8338930: Optimize performance of String concat operator '+', String.concat(), StringBuilder's appendNull() and append(boolean)
## Commit logs
|                                summary                                |                                    cr                                     |
|-----------------------------------------------------------------------|---------------------------------------------------------------------------|
|[Misc] Update version                                                  |[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)    |
|[JIT] Replace LoadLoad membar with load-acquire                        |[Issue#174]( https://github.com/dragonwell-project/dragonwell21/issues/174)|
|[Lilliput] Test fix for EATests after backport                         |[Issue#132]( https://github.com/dragonwell-project/dragonwell21/issues/132)|
|[Backport]String concatenation & StringBuilder appendNull/appendBoolean|[CR#160](https://github.com/dragonwell-project/dragonwell21/pull/160)      |


# 21.0.5.0.5+9
```
openjdk version "21.0.5.0.5" 2024-10-15
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-21.0.5.0.5+9-GA (build 21.0.5.0.5)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-21.0.5.0.5+9-GA (build 21.0.5.0.5, mixed mode, sharing)

```
## Feature
### Backport
#### Compiler
- 8329332,8329433,8331087: Reduce nmethod size in CodeCache
- 8339063: For SVE architecture that only supports 128 bit, there is no need to verify whether the native call modifies the Vector Length of the current process.
- 8333334: Make result of `Node::dominates` more precise to enhance scalar replacement.
#### Lilliput
- 8318015, 8319778, 8319773, 8324881: Fix inflation-related bugs in LM_LIGHTWEIGHT locking mode, which is used by UseCompactObjectHeaders
- 8319796, 8329091, 8329757: Don't always inflate LM_LIGHTWEIGHT monitors upon reentrant locking, reducing GC pauses for deflation
- 8340906: Generate CDS archive for UseCompactObjectHeaders
#### Runtime
- 8322149: ConcurrentHashMap smarter presizing for copy constructor and putAll
## Commit logs
|                                                    summary                                                    |                                    cr                                     |
|---------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
|[Misc] Update version                                                                                          |[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)    |
|[Lilliput] Test fix for EATests after backport                                                                 |[Issue#132]( https://github.com/dragonwell-project/dragonwell21/issues/132)|
|[Lilliput] Fix CDSPluginTest.java jlink not using COH                                                          |[Issue#128]( https://github.com/dragonwell-project/dragonwell21/issues/128)|
|[JIT] Backport changes to reduce nmethod size in code cache                                                    |[Issue#88]( https://github.com/dragonwell-project/dragonwell21/issues/88)  |
|[Backport] 8339063: [aarch64] Skip verify_sve_vector_length after native calls if SVE supports 128 bits VL only|[Issue#106]( https://github.com/dragonwell-project/dragonwell21/issues/106)|
|[Backport] 8333334: C2: Make result of `Node::dominates` more precise to enhance scalar replacement            |[Issue#104]( https://github.com/dragonwell-project/dragonwell21/issues/104)|
|[Backport] 8322149: ConcurrentHashMap smarter presizing for copy constructor and putAll                        |[Issue#101]( https://github.com/dragonwell-project/dragonwell21/issues/101)|
|[Misc] Add make.sh                                                                                             |[Issue#99]( https://github.com/dragonwell-project/dragonwell21/issues/99)  |
|[Misc] Add globals_ext.hpp for Dragonwell specific flags                                                       |[Issue#93]( https://github.com/dragonwell-project/dragonwell21/issues/93)  |


# 21.0.4.0.4+7
```
openjdk version "21.0.4.0.4" 2024-07-16
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-21.0.4.0.4+7-GA (build 21.0.4.0.4)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-21.0.4.0.4+7-GA (build 21.0.4.0.4, mixed mode, sharing)

```
## Feature
### Backport
#### Runtime
- Port fast serialization from Dragonwell11 to improve java serialization performance. Default disabled, use -Dcom.alibaba.enableFastSerialization=true to open
- 8333462: Performance regression of new DecimalFormat() when compare to jdk11
#### Lilliput
- 8316126: Backport the -XX:+CompactObjectHeaders (Lilliput) feature, which let each object use a compact 64-bit word as its header (otherwise there will be more than 1), in order to reduce memory footprint and GC frequency.
- 8315046: Prerequisite of Lilliput: Full GC now uses a different scheme to store and retrieve forwarding pointers. This is automatically enabled only when Lilliput is enabled.
- 8139457: Prerequisite of Lilliput: Relax the alignment requirement of the first element of an array, which used to be 8-byte. This is enabled regardless of Lilliput.
#### Compiler
- 8300148: Using store store barrier instead of store release barrier at the end of "init methods" that write final fields.
- 8307352: Improve performance of itable_stub on AArch64
### GC
- Add option -XX:+G1BarrierSimple (off by default), which reduces the number of conditional branches in G1 barriers, increases the opportunity for compiler optimization, and increases throughput, at the cost of moderately extra pause time
## Commit logs
|                                                 summary                                                  |                                   cr                                    |
|----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
|[Misc] Update version                                                                                     |[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)  |
|[Misc] Fast serialization (#87)                                                                           |[Issue#76]( https://github.com/dragonwell-project/dragonwell21/issues/76)|
|[Backport] Lilliput test fixes and conditional option enabling                                            |[Issue#91]( https://github.com/dragonwell-project/dragonwell21/issues/91)|
|[Backport] 8333396: Use StringBuilder internally for java.text.Format.* formatting                        |[Issue#83]( https://github.com/dragonwell-project/dragonwell21/issues/83)|
|[Backport] 8333462: Performance regression of new DecimalFormat() when compare to jdk11                   |[Issue#79]( https://github.com/dragonwell-project/dragonwell21/issues/79)|
|[Backport] 8316126: [Lilliput/JDK21] Cherry-pick: 8305895: Implementation: JEP 450: Compact Object Headers|[Issue#75]( https://github.com/dragonwell-project/dragonwell21/issues/75)|
|[Backport] 8315046: [Lilliput/JDK21] Cherry-pick: 8305896: Alternative                                    |[Issue#69]( https://github.com/dragonwell-project/dragonwell21/issues/69)|
|[Backport] 8139457: Relax alignment of array elements                                                     |[Issue#68]( https://github.com/dragonwell-project/dragonwell21/issues/68)|
|[GC] Add option G1BarrierSimple to use simple g1 post barrier                                             |[Issue#56]( https://github.com/dragonwell-project/dragonwell21/issues/56)|
|[Misc] Fix the workflow for building riscv                                                                |[Issue#65]( https://github.com/dragonwell-project/dragonwell21/issues/65)|
|[Misc] Support GHA re-run failed jobs                                                                     |[Issue#61]( https://github.com/dragonwell-project/dragonwell21/issues/61)|
|[Misc] Add commit message check                                                                           |[Issue#57]( https://github.com/dragonwell-project/dragonwell21/issues/57)|
|[Backport] 8300148: Consider using a StoreStore barrier instead of Release barrier on ctor exit           |[Issue#97](https://github.com/dragonwell-project/dragonwell21/issues/97) |
|[Backport] 8307352: AARCH64: Improve itable_stub                                                          |[Issue#96](https://github.com/dragonwell-project/dragonwell21/issues/96) |
|[Misc] Add version.txt                                                                                    |[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)  |


