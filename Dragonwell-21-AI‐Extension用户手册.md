# 概述

Alibaba Dragonwell 21 AI 增强版（AI-Extension）是基于 Dragonwell 21 Extended Edition 开发的 OpenJDK 生产级下游发行版。AI 增强版专为 AI 应用深度优化，通过 Native 加速、热代码重排和 JTune 智能调优三大核心技术，帮助企业客户最大化 Java 应用在 AI 场景下的性能表现。

# 快速开始

## Java场景加速背景

在支持阿里云PaaS平台和阿里集团内部众多的Java应用中，JDK团队沉淀了多个优化方法。Dragonwell AI-Extension 是将JDK内部的优化能以插件的形式对外输出，能让更多的用户可以使用到阿里优化的技术方案，并减少使用的心智负担。

场景加速主要有两类形式：

一：针对一些特定的应用例如ElasticSearch和Spark，对于一些已知的耗时方法使用预先生成好的优化方法来替代JIT编译，可以直接获得最佳的生成代码。

二：另一类是启用Dragonwell特定的优化，例如冷热代码分离等特性。减少非常规的JVM参数的使用，并简化使用方式。

## 适用场景

Alibaba Dragonwell 21 AI 增强版适用于以下场景：

1. **AI 向量检索与 RAG 场景**：对于构建企业级智能知识库、文档助手、智能问答等 RAG 应用的客户，AI 增强版可组合多种技术，全面提升底层 Elasticsearch 等组件的运行效率。

2. **大数据分析与特征工程**：对于需要处理海量数据、进行复杂特征工程和数据分析的客户，AI 增强版可系统性优化 Spark 等大数据框架的性能瓶颈。

3. **智驾等大型复杂系统**：对于代码库庞大、运行时热点分散的智能驾驶、高清地图等核心系统，AI 增强版能有效优化 Code Cache 效率。

4. **追求极致运维效率的场景**：对于希望降低 JVM 调优成本、提升运维自动化水平的企业，AI 增强版能与 AIOps 体系结合，将 JVM 从一个需要被动调优的黑盒，转变为一个能够主动自省并与外部系统智能交互的运行时。

## 安装与集成

Dragonwell-AI-Extension 是 Alibaba Dragonwell JDK 的扩展，本身基于Dragonwell 21.0.8.0.8之后的版本。安装21.0.0.8对应的AI增强包，可以使用下面的命令：

```shell
yum install java-21-alibaba-dragonwell-ai-extension-21.0.8.0.8-1.1.al8.aarch64.rpm
```

dragonwell-ai-extension 的RPM中会指定java-21-alibaba-dragonwell作为依赖项，在安装环境中会确保先安装dragonwell-jdk，并在它的安装路径下增加ai-extension组件。

## 使用方式

AI延展优化主要基于我们开源的Dragonwell21产品(21.0.8.0.8及之后的版本)，在这个版本中我们会引入两个参数。

-XX:+UseAIExtension ：这个参数用来启用AI Extension能力，目前还是预览功能，需要配合使用 -XX:+UnlockExperimentalVMOptions 的选项来使用，随着系统的成熟，后续版本会转为正式功能。

-XX:AIExtensionUnit=xxx : 这个参数可以用来加载多不同场景的特定的加速库。

例如要加速ElasticSearch 8.17，用户可以加上参数来启用

```shell
-XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=es_8.17
```

有些组件需要额外的参数来控制，例如hotcode会指定hot code cache的大小，在加速库名称后面加?param=val:param2=val的方式设置。类似

```shell
-XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=hotcode_1.0?hotcode_size=2m
```

根据需要，用户也可以同时使用多个-XX:AIExtensionUnit来启用多个加速库。例如用下面的选项同时开启spark优化和热代码优化

```shell
-XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=spark_4.0 -XX:AIExtensionUnit=hotcode_1.0?mode=run
```

### 加载过程：

1. JVM启动后，会依据参数来查找加速库。
2. 动态库的加载同时完成必要的鉴权认证
3. 动态库加载后，并调用预定的插件初始化方法，这里会完成以下任务
   1. 检查环境是否满足加速条件，cpu架构，软件环境等等
   2. 启用必要的JVM参数
   3. 注册可以native加速的方法
   4. 启动必要的组件

加载成功后，加速库插件会以设计的方式工作，来加速特定场景。

# 加速场景使用指南

## ElasticSearch

|  |  |
| --- | --- |
| 版本 | ElasticSearch 8.17 |
| 架构 | x86_64(需要AVX512指令支持) |
| 优化特性 | 算法向量化 |

在java启动命令中加入以下参数

```shell
java -XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=es_8.17 ..
```

## Spark

|  |  |
| --- | --- |
| 版本 | Spark 4.0 |
| 架构 | x86_64 |
| 优化特性 | 算法优化 |

在java启动命令中加入以下参数

```shell
java -XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=spark_4.0 ..
```

## 冷热代码重排

|  |  |
| --- | --- |
| 架构 | x86_64/aarch64 |
| 优化特性 | 收集热点代码，集中分布热点方法 |

热代码优化需要两个步骤，采集热点和实际运行，下面分别描述这两个流程

1. 采集热点

   在插件使用时可以加入下面的参数

   插件参数说明

   mode: 启用插件的运行模式，有trace和run两种，trace是采集热点模式。采集模式下必须指定该参数。

   hotcode_size: 预计的热点代码大小，默认值和架构相关，例如aarch64上是2m。

   start_time: java进程启动多久后开始采集，默认值是 5分钟(5m)。

   duration: 采集的时间，默认值是10分钟(10m)。

   output_file: 生成的热点代码配置文件，默认值是hotcode.json。

   完整的启动命令是下面的格式

   ```shell
   java -XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=hotcode_1.0?mode=trace:hotcode_size=2m:start_time=1m:duration=10m:output_file=app.json ..
   ```

   简洁版(采用默认配置)的命令

   ```shell
   java -XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=hotcode_1.0?mode=trace ..
   ```

2. 实际运行

在采集热点并生成热点代码配置文件后，即可以再次启动java进程来优化java的代码布局。

插件参数说明

mode: 启用插件的运行模式，有trace和run两种，运行模式参数是run。

hotcode_size: 预计的热点代码大小，默认值和架构相关，例如aarch64上是2m。

input_file: 采集生成的热点代码配置文件，默认值是hotcode.json。

完整版

```shell
java -XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=hotcode_1.0?mode=run:hotcode_size=2m:input_file=app.json ..
```

简洁版(采用默认配置)的命令

```shell
java -XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=hotcode_1.0?mode=run ..
```

## JTune 智能调优

JTune是AI增强版包含的一个重磅工具，区别于传统的固定规则调优，JTune内置机器学习模型，可以自动探索JVM庞大的参数组合空间，通过"采样-调整-验证"的闭环反馈，为您的特定应用和硬件环境寻找最优的参数配置。

JTune目前支持智能调整G1 GC的G1NewSizePercent和G1MaxNewSizePercent两项参数，通过控制年轻代比例，在尽可能保持RT的情况下，提升吞吐量。除此之外，JTune还支持根据GC行为智能推荐Java堆大小，即-Xmx参数的值。

使用JTune的步骤：

1. 通过设置Java应用启动参数开启JFR，或在应用执行过程中使用jcmd命令采样。
2. 获得JFR文件后，执行`jtune output.jfr --feature=G1GC`命令，耐心等待几分钟，即可得到推荐的GC参数。

# 兼容性与支持

Alibaba Dragonwell 21 AI 增强版基于 Dragonwell 21 Extended Edition 开发。Dragonwell 21 Extended Edition 为 OpenJDK 21 下游，您可直接使用 AI 增强版运行现有的 JDK 21 应用，无需进行任何代码适配或迁移。

Alibaba Dragonwell 21 AI 增强版提供长期支持（LTS），维护周期和 OpenJDK 保持同步：我们将在每个季度发布更新版本。在此期间阿里云将持续为 Dragonwell 21 提供性能优化和安全性维护服务，您可放心使用。