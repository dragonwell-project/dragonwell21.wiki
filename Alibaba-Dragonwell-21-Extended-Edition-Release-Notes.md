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


