# 概述

Alibaba Dragonwell 21 AI 增强版（AI-Extension）是基于 Dragonwell 21 Extended Edition 开发的 OpenJDK 生产级下游发行版。AI 增强版专为 AI 应用深度优化，通过 Native 加速、热代码重排和 JTune 智能调优三大核心技术，帮助企业客户最大化 Java 应用在 AI 场景下的性能表现。

# 快速开始

## Java 场景加速背景

在支持阿里云 PaaS 平台和阿里集团内部众多的 Java 应用中，JDK 团队沉淀了多个优化方法。Dragonwell AI-Extension 是将 JDK 内部的优化能以插件的形式对外输出，能让更多的用户可以使用到阿里优化的技术方案，并减少使用的心智负担。

场景加速主要有两类形式：

一、针对一些特定的应用例如 ElasticSearch 和 Spark，对于一些已知的耗时方法使用预先生成好的优化方法来替代 JIT 编译，可以直接获得最佳的生成代码。

二、另一类是启用 Dragonwell 特定的优化，例如冷热代码分离等特性。减少非常规的 JVM 参数的使用，并简化使用方式。

## 适用场景

Alibaba Dragonwell 21 AI 增强版适用于以下场景：

1. **AI 向量检索与 RAG 场景**：对于构建企业级智能知识库、文档助手、智能问答等 RAG 应用的客户，AI 增强版可组合多种技术，全面提升底层 Elasticsearch 等组件的运行效率。

2. **大数据分析与特征工程**：对于需要处理海量数据、进行复杂特征工程和数据分析的客户，AI 增强版可系统性优化 Spark 等大数据框架的性能瓶颈。

3. **智驾等大型复杂系统**：对于代码库庞大、运行时热点分散的智能驾驶、高清地图等核心系统，AI 增强版能有效优化 Code Cache 效率。

4. **追求极致运维效率的场景**：对于希望降低 JVM 调优成本、提升运维自动化水平的企业，AI 增强版能与 AIOps 体系结合，将 JVM 从一个需要被动调优的黑盒，转变为一个能够主动自省并与外部系统智能交互的运行时。

## 安装与集成

Dragonwell AI-Extension 是 Alibaba Dragonwell JDK 的扩展，本身基于 Dragonwell 21.0.8.0.8 或更新的版本。安装最新的 AI Extension 包，可以使用下面的命令：

```shell
yum install java-21-alibaba-dragonwell-ai-extension
```

## 使用方式

AI-Extension 优化主要基于我们开源的 Dragonwell 21 产品（21.0.8.0.8 及之后的版本），在这个版本中我们会引入两个参数：

- `-XX:+UseAIExtension`：这个参数用来启用 AI-Extension 能力，目前还是预览功能，需要配合 `-XX:+UnlockExperimentalVMOptions` 选项使用。随着系统的成熟，该选项将在后续版本中转为正式功能。
- `-XX:AIExtensionUnit=xxx`：这个参数可以用来加载多不同场景的特定的加速库。

例如，要加速 ElasticSearch 8.17，用户可以添加以下参数：

```shell
-XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=es_8.17
```

有些组件需要额外的参数来控制，例如热代码可以用参数指定 hot code cache 的大小。此时，额外参数可以通过在加速库名称后面加 `?param1=val1:param2=val2` 的方式设置：

```shell
-XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=hotcode_1.0?hotcode_size=2m
```

根据需要，用户也可以同时使用多个 `-XX:AIExtensionUnit` 来启用多个加速库。例如，用下面的选项同时开启 Spark 优化和热代码优化：

```shell
-XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=spark_4.0 -XX:AIExtensionUnit=hotcode_1.0?mode=run
```

# 加速场景使用指南

## ElasticSearch

|  |  |
| --- | --- |
| 适用版本 | ElasticSearch 8.17 |
| 架构 | x86_64（需要 AVX-512 指令集支持） |
| 优化特性 | 算法向量化 |

在 Java 启动命令中添加以下参数：

```shell
java -XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=es_8.17 ..
```

## Spark

|  |  |
| --- | --- |
| 适用版本 | Spark 4.0 |
| 架构 | x86_64 |
| 优化特性 | 算法优化 |

在 Java 启动命令中添加以下参数：

```shell
java -XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=spark_4.0 ..
```

## 冷热代码重排

|  |  |
| --- | --- |
| 架构 | x86_64/aarch64 |
| 优化特性 | 收集热点代码，集中分布热点方法 |

热代码优化需要两个步骤：

1. 采集热点

   在插件使用时可以添加的参数：

   - `mode`：启用插件的运行模式，有 `trace`（热点采集）和 `run`（实际运行）两种。
   - `hotcode_size`：预计的热点代码大小。该参数的默认值和架构相关，例如在 aarch64 上是 2m。
   - `start_time`：Java 进程启动多久后开始采集，默认值 5 分钟（5m）。
   - `duration`：采集的时间，默认值 10 分钟（10m）。
   - `output_file`：生成的热点代码配置文件路径，默认值 `hotcode.json`。

   采集热点的启动命令示例：

   ```shell
   java -XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=hotcode_1.0?mode=trace:hotcode_size=2m:start_time=1m:duration=10m:output_file=app.json ..
   ```

   简洁版（采用默认配置）命令：

   ```shell
   java -XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=hotcode_1.0?mode=trace ..
   ```

2. 实际运行

   在采集热点并生成热点代码配置文件后，即可以再次启动java进程来优化java的代码布局。

   插件参数说明

   - `mode`：启用插件的运行模式，有 `trace`（热点采集）和 `run`（实际运行）两种。
   - `hotcode_size`：预计的热点代码大小。该参数的默认值和架构相关，例如在 aarch64 上是 2m。
   - `input_file`：热点采集模式生成的热点代码配置文件路径，默认值 `hotcode.json`。

   实际运行时的启动命令示例：

   ```shell
   java -XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=hotcode_1.0?mode=run:hotcode_size=2m:input_file=app.json ..
   ```

   简洁版（采用默认配置）命令：

   ```shell
   java -XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=hotcode_1.0?mode=run ..
   ```

## JTune 智能调优

JTune 是 AI 增强版包含的一个重磅工具。区别于传统的固定规则调优，JTune 内置机器学习模型，可以自动探索 JVM 庞大的参数组合空间，通过“采样-调整-验证”的闭环反馈，为您的特定应用和硬件环境寻找最优的参数配置。

JTune 目前支持智能调整 G1 GC 的 `G1NewSizePercent` 和 `G1MaxNewSizePercent` 两项参数，通过控制年轻代比例，在尽可能保持 RT 的情况下，提升吞吐量。除此之外，JTune 还支持根据 GC 行为智能推荐 Java 堆大小，即 `-Xmx` 参数的值。

### JTune 使用方法

1. 配置运行环境。JTune 依赖 Python 的机器学习库，因此需要如下的运行环境：
   - Python 3.12.x: JTune 基于 Cython 将 Python 代码编译为 C 代码，因此 Python 版本必须严格符合 3.12.x。
   - scikit-learn==1.7.1 
   - pandas==2.3.2
   - matplotlib==3.10.5
   - mkl==2023.1.0 
   - mkl-service==2.4.0
   - mkl_fft==1.3.11
   - mkl_random==1.2.8
   - optuna==4.2.1

   JTune 在执行时会自动检测当前环境是否符合需求。如果不符合，则会提示用户需要配置环境。

   为了简化用户操作，我们提供了一键式的环境安装脚本：`[Dragonwell21_HOME]/lib/ai-ext/jtune/setup_conda.sh`。这里的 `[Dragonwell21_HOME]` 是指 Dragonwell 21 AI-Extension 版本 JDK 的根目录。用户准备好 conda 后，只需执行该脚本即可完成虚拟环境创建和依赖库安装的全部工作。

2. 获取应用的 GC 采样数据。JTune 支持 JFR 和 GC 日志两种数据源。通过设置 Java 应用启动参数开启 JFR，或者 GC 日志输出即可。

3. 获得采样文件后，执行 `jtune --profile=[采样文件] --feature=G1GC[:机器学习参数]` 命令，耐心等待几分钟，即可得到推荐的GC参数。
   - 采样文件：可以是 JFR 文件，如 `xxx.jfr`；也可以是 GC 日志文件，如 `xxx-gc.log`。请注意，文件类型必须与后缀名相匹配。
   - 机器学习参数：JTune 调整机器学习行为的参数，多个参数之间用逗号分隔。如 `--feature=G1GC:a=xxx,b=xxx,c=xxx`。可用的参数有：
     - `window-coefficient`：预处理数据时窗口化数据的大小。表示以多少倍的 GC 平均间隔时间为窗口大小，默认为 5。采样的 GC 数据较少时，可以降低此参数，以获得较多的训练数据。
     - `window-slide-ratio`：预处理数据时窗口滑动距离占窗口的比例，是 `(0,1]` 范围内的小数，默认为 0.5。采样的 GC 数据较少时，可以降低该参数，以获得较多的训练数据。
     - `begin` 和 `end`：可以通过设置 `begin` 和 `end` 的时间点以截取部分数据。这两个参数都是相对于采样数据中第一次 GC 的时间，以毫秒为单位。
     - `png`：将采样的 GC 数据和调优结果可视化为 png 图像输出，保存在此参数指定的路径。
     - `log-path`：调优日志路径。调优的日志默认保存在 `$HOME/jtune_logs` 目录，可以通过此参数更改日志位置。

# 兼容性与支持

Alibaba Dragonwell 21 AI 增强版基于 Dragonwell 21 Extended Edition 开发。Dragonwell 21 Extended Edition 为 OpenJDK 21 下游，您可直接使用 AI 增强版运行现有的 JDK 21 应用，无需进行任何代码适配或迁移。

Alibaba Dragonwell 21 AI 增强版提供长期支持（LTS），维护周期和 OpenJDK 保持同步：我们将在每个季度发布更新版本。在此期间阿里云将持续为 Dragonwell 21 提供性能优化和安全性维护服务，您可放心使用。