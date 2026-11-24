# 21.0.13.1.14+2
```
openjdk version "21.0.13.1.14" 2026-11-17
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-21.0.13.1.14+2-GA (build 21.0.13.1.14)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-21.0.13.1.14+2-GA (build 21.0.13.1.14, mixed mode, sharing)

```
## 提交记录
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|


# 21.0.13.0.13+9
```
openjdk version "21.0.13.0.13" 2026-10-24
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-21.0.13.0.13+9-GA (build 21.0.13.0.13)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-21.0.13.0.13+9-GA (build 21.0.13.0.13, mixed mode, sharing)

```
## 提交记录
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|


# 21.0.12.0.12+8
```
openjdk version "21.0.12.0.12" 2026-07-21
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-21.0.12.0.12+8-GA (build 21.0.12.0.12)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-21.0.12.0.12+8-GA (build 21.0.12.0.12, mixed mode, sharing)

```
## 提交记录
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|


# 21.0.11.0.11+10
```
openjdk version "21.0.11.0.11" 2026-04-21
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-21.0.11.0.11+10-GA (build 21.0.11.0.11)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-21.0.11.0.11+10-GA (build 21.0.11.0.11, mixed mode, sharing)

```
## 提交记录
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|


# 21.0.10.0.10+7
```
openjdk version "21.0.10.0.10" 2026-01-20
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-21.0.10.0.10+7-GA (build 21.0.10.0.10)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-21.0.10.0.10+7-GA (build 21.0.10.0.10, mixed mode, sharing)

```
## 特性
### JIT
#### AI-Ext
- 升级AI-Extension特性，支持AI-Ext插件读取对象字段、获得JVM内存布局等。新版AI-Extension支持更多Spark大数据优化，可将Spark 4.0 TPC-DS性能提升5%+。
## 提交记录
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
## 提交记录
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|


# 21.0.8.0.8+9
```
openjdk version "21.0.8.0.8" 2025-07-15
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-21.0.8.0.8+9-GA (build 21.0.8.0.8)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-21.0.8.0.8+9-GA (build 21.0.8.0.8, mixed mode, sharing)

```
## 特性
### AI Extension
- 支持 AI Extension（AI 增强版）特性，专为 AI 负载、AIOps 等场景设计，为传统 JVM 增加 AI 能力，实现更高的性能和更好的可维护性。
特性说明：https://github.com/dragonwell-project/dragonwell21/wiki/Dragonwell-21-AI%E2%80%90Extension-user-guide
### Runtime
#### cgroup
- 修复在Linux 3.10上cgroup v1无法识别容器中分分配cpu核数
### JIT
- 在code cache中引入"NonProfiledHotCodeHeap"区域。将热点方法集中分配到这块独立代码区，可以有效降低branch misprediction以及icache miss导致的pipeline stall。通过-XX:NonProfiledHotCodeHeapSize= 指定区域大小，-XX:CompilerDirectivesFile=指定热点方法
- 修复寄存器分配计算live-in set的问题，提升性能（JDK-8345287）
## 提交记录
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
## 特性
### JIT
#### AArch64
- 优化ZGC使用的nmethod entry barrier中的内存屏障指令, 使用-XX:+ReplaceLLMemBarWithLoadAcquire开启优化 (默认关)
### Backport
#### Runtime
- 8333893, 8336831, 8336856, 8338930: 优化字符串拼接运算符'+', String.concat(), StringBuilder的appendNull() 和append(boolean) 的性能
## 提交记录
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
## 特性
### Backport
#### Compiler
- 8329332,8329433,8331087: 减少NMethod在CodeCache中的大小
- 8339063: 对于仅支持128 bit的SVE架构，无需验证native call是否修改了当前进程的Vector Length
- 8333334: 使支配计算结果更为精确，以优化逃逸分析中的标量替换流程
#### Lilliput
- 8318015, 8319778, 8319773, 8324881: 修复对象头压缩所使用的LM_LIGHTWEIGHT模式monitor的inflation相关的问题
- 8319796, 8329091, 8329757: 使LM_LIGHTWEIGHT模式monitor的reentrant locking可以不再inflate以提升性能 (比如减少GC暂停时deflate开销)
- 8340906: 生产对象头压缩的CDS archive
#### Runtime
- 8322149: 简化 ConcurrentHashMap 的拷贝构造流程以优化性能
## 提交记录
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
## 特性
### Backport
#### Runtime
- 移植Dragonwell11中的快速序列化特性，可以提升Java原生序列化的性能。默认关闭，添加-Dcom.alibaba.enableFastSerialization=true以开启
- 8333396: 优化java.text.Format.*中format方法性能
- 8333462:优化new DecimalFormat的性能
#### Lilliput
- 8316126: 移植对象头压缩特性 (Lilliput), 使用选项-XX:+UseCompactObjectHeaders开启, 使得每个对象可以使用一个紧凑的64-bit word作为对象头 (原本则需要一个以上word), 从而减少内存开销和GC频率
- 8315046: Lilliput移植的前置特性, 修改了Full GC时forwarding pointer的存储和解析方式, 仅在Lilliput开启时开启
- 8139457: Lilliput移植的前置特性, 修改了数组元素起始地址的对齐方式, 非必要时不进行8字节对齐, 不管Lilliput生效与否此特性都生效
#### Compiler
- 8300148: 在"init方法"对final field进行写操作的时候，使用StoreStore barrier 替代 Store Release barrier，从而提升性能
- 8307352: 提升aarch64平台itable_stub的性能
### GC
- 加入选项-XX:+G1BarrierSimple (默认关), 精简G1 barrier逻辑, 减少barrier里的分支跳转, 增加编译优化机会, 提高吞吐率, 略微影响暂停时间
## 提交记录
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
|Merge pull request #54 from sendaoYan/issue53                                                             |[CR#]()                                                                  |
|[Backport] 8300148: Consider using a StoreStore barrier instead of Release barrier on ctor exit           |[Issue#97](https://github.com/dragonwell-project/dragonwell21/issues/97) |
|[Backport] 8307352: AARCH64: Improve itable_stub                                                          |[Issue#96](https://github.com/dragonwell-project/dragonwell21/issues/96) |
|[Misc] Add version.txt                                                                                    |[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)  |


