# Overview

Alibaba Dragonwell 21 AI Extension is a production-ready downstream distribution of OpenJDK developed based on Dragonwell 21 Extended Edition. The AI Extension is deeply optimized for AI applications, maximizing the performance of Java applications in AI scenarios through three core technologies: Native acceleration, hot code reordering, and JTune intelligent tuning.

# Quick Start

## Background on Java Scenario Acceleration

In supporting numerous Java applications on Alibaba Cloud PaaS platform and within Alibaba Group, the JDK team has accumulated multiple optimization methods. Dragonwell AI-Extension outputs these internal JDK optimizations as plugins, allowing more users to apply Alibaba's optimized technical solutions with reduced mental overhead.

Scenario acceleration mainly takes two forms:

1. For specific applications like ElasticSearch and Spark, pre-generated optimized methods are used to replace JIT compilation for known time-consuming methods, directly achieving optimal generated code.

2. The other form enables Dragonwell-specific optimizations, such as hot/cold code separation. This reduces the use of unconventional JVM parameters and simplifies usage.

## Applicable Scenarios

Alibaba Dragonwell 21 AI Extension is suitable for the following scenarios:

1. **AI Vector Retrieval and RAG Scenarios**: For customers building enterprise-level intelligent knowledge bases, document assistants, intelligent Q&A and other RAG applications, the AI Extension can comprehensively improve the operational efficiency of underlying components like Elasticsearch.

2. **Big Data Analysis and Feature Engineering**: For customers needing to process massive data, perform complex feature engineering and data analysis, the AI Extension can systematically optimize performance bottlenecks in big data frameworks like Spark.

3. **Large Complex Systems like Autonomous Driving**: For core systems with large codebases and dispersed runtime hotspots, such as intelligent driving and HD maps, the AI Extension can effectively optimize Code Cache efficiency.

4. **Scenarios Pursuing Ultimate O&M Efficiency**: For enterprises wanting to reduce JVM tuning costs and improve O&M automation levels, the AI Extension can integrate with the AIOps system, transforming the JVM from a black box requiring passive tuning into a runtime that can proactively introspect and intelligently interact with external systems.

## Installation and Integration

Dragonwell-AI-Extension is an extension of Alibaba Dragonwell JDK, based on Dragonwell 21.0.8.0.8 and later versions. To install the AI Extension package for 21.0.8, you can use the following command:

```shell
yum install java-21-alibaba-dragonwell-ai-extension-21.0.8.0.8-1.1.al8.x86_64.rpm
```

The dragonwell-ai-extension RPM specifies java-21-alibaba-dragonwell as a dependency, ensuring that dragonwell-jdk is installed first in the environment, and adds the ai-extension components under its installation path.

## Usage

AI extension optimizations are primarily based on our open-source Dragonwell21 product (version 21.0.8.0.8 and later), where we introduce two parameters.

-XX:+UseAIExtension: This parameter enables AI Extension capabilities. It is currently a preview feature and needs to be used with the -XX:+UnlockExperimentalVMOptions option. As the system matures, it will become a formal feature in future versions.

-XX:AIExtensionUnit=xxx: This parameter can be used to load specific acceleration libraries for different scenarios.

For example, to accelerate ElasticSearch 8.17, users can add parameters to enable it:

```shell
-XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=es_8.17
```

Some components require additional parameters for control. For example, hotcode specifies the size of the hot code cache. Parameters are set by adding ?param=val:param2=val after the acceleration library name, like:

```shell
-XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=hotcode_1.0?hotcode_size=2m
```

As needed, users can also use multiple -XX:AIExtensionUnit to enable multiple acceleration libraries. For example, the following options enable both Spark optimization and hot code optimization:

```shell
-XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=spark_4.0 -XX:AIExtensionUnit=hotcode_1.0?mode=run
```

### Loading Process:

1. After JVM startup, it will search for acceleration libraries based on parameters.
2. Dynamic library loading also completes necessary authentication.
3. After the dynamic library is loaded, the predetermined plugin initialization method is called, completing the following tasks:
   1. Check if the environment meets acceleration conditions, CPU architecture, software environment, etc.
   2. Enable necessary JVM parameters.
   3. Register methods that can be accelerated natively.
   4. Start necessary components.

After successful loading, the acceleration library plugin will work in the designed manner to accelerate specific scenarios.

# Acceleration Scenario Usage Guide

## ElasticSearch

|  |  |
| --- | --- |
| Version | ElasticSearch 8.17 |
| Architecture | x86_64 (requires AVX512 instruction support) |
| Optimization Features | Algorithm vectorization |

Add the following parameters to the Java startup command:

```shell
java -XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=es_8.17 ..
```

## Spark

|  |  |
| --- | --- |
| Version | Spark 4.0 |
| Architecture | x86_64 |
| Optimization Features | Algorithm optimization |

Add the following parameters to the Java startup command:

```shell
java -XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=spark_4.0 ..
```

## Hot Code Reordering

|  |  |
| --- | --- |
| Architecture | x86_64/aarch64 |
| Optimization Features | Collecting hot code, concentrating distribution of hot methods |

Hot code optimization requires two steps: collecting hot spots and actual execution, described separately below:

1. Hot Spot Collection

   The following parameters can be added when using the plugin:

   Plugin Parameter Description

   mode: The running mode of the plugin, with trace and run options. trace is the hot spot collection mode. This parameter must be specified in collection mode.

   hotcode_size: The estimated size of hot code, with default values related to architecture, e.g., 2m on aarch64.

   start_time: How long after Java process startup to begin collection, with a default value of 5 minutes (5m).

   duration: The collection time, with a default value of 10 minutes (10m).

   output_file: The generated hot code configuration file, with a default value of hotcode.json.

   The complete startup command is in the following format:

   ```shell
   java -XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=hotcode_1.0?mode=trace:hotcode_size=2m:start_time=1m:duration=10m:output_file=app.json ..
   ```

   Simplified version (using default configuration):

   ```shell
   java -XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=hotcode_1.0?mode=trace ..
   ```

2. Actual Execution

After collecting hot spots and generating the hot code configuration file, the Java process can be restarted to optimize Java code layout.

Plugin Parameter Description

mode: The running mode of the plugin, with trace and run options. The run mode parameter is run.

hotcode_size: The estimated size of hot code, with default values related to architecture, e.g., 2m on aarch64.

input_file: The hot code configuration file generated from collection, with a default value of hotcode.json.

Full version:

```shell
java -XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=hotcode_1.0?mode=run:hotcode_size=2m:input_file=app.json ..
```

Simplified version (using default configuration):

```shell
java -XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=hotcode_1.0?mode=run ..
```

## JTune Intelligent Tuning

JTune is a powerful tool included in the AI Extension. Unlike traditional fixed-rule tuning, JTune has built-in machine learning models that can automatically explore JVM's vast parameter combination space, finding optimal parameter configurations for your specific application and hardware environment through a "sample-adjust-verify" closed-loop feedback.

JTune currently supports intelligent adjustment of G1 GC's G1NewSizePercent and G1MaxNewSizePercent parameters, controlling the young generation ratio to improve throughput while maintaining RT as much as possible. In addition, JTune supports intelligently recommending Java heap size, i.e., the value of the -Xmx parameter, based on GC behavior.

Steps to use JTune:
1. Environment configuration. Because JTune depends on Python's machine learning libraries, the following Python environment is required:
* Python 3.12.x: Because Cython is used to compile Python code to C code, there are strict version requirements. It must conform to Python 3.12 major version.
* scikit-learn==1.7.1 
* pandas==2.3.2
* matplotlib==3.10.5
* mkl==2023.1.0 
* mkl-service==2.4.0
* mkl_fft==1.3.11
* mkl_random==1.2.8
* optuna==4.2.1

JTune will first detect whether the current environment meets the requirements when executing. If not, it will prompt the user to configure the environment. To simplify user operations, we provide a one-click environment installation script: `[Dragonwell21_HOME]/lib/ai-ext/jtune/setup_conda.sh`. Here, `[Dragonwell21_HOME]` refers to the root directory of the Dragonwell 21 AI-Extension version JDK. After preparing conda, users only need to execute this script to complete the virtual environment creation and dependency library installation.

2. Obtain GC sampling data of the application. JTune supports JFR and GC log as two data sources. Enable JFR or GC log output by setting Java application startup parameters.
3. After obtaining the sampling file, execute the `jtune --profile=[sampling file] --feature=G1GC[:machine learning parameters]` command, wait patiently for a few minutes, and you'll get recommended GC parameters.
* Sampling file: Can be a JFR file, such as xxx.jfr; or a GC log file, such as xxx-gc.log. Please note that the file type must match the suffix.
* Machine learning parameters: Parameters that adjust JTune's machine learning behavior, multiple parameters are separated by commas. For example, `--feature=G1GC:a=xxx,b=xxx,c=xxx`. Available parameters include:
  * window-coefficient: The size of windowed data when preprocessing data. Represents how many times the average GC interval time as the window size, default is 5. When there is less sampled GC data, this parameter can be reduced to obtain more training data.
  * window-slide-ratio: The proportion of window sliding distance to window size when preprocessing data, a decimal between (0,1], default is 0.5. When there is less sampled GC data, this parameter can be reduced to obtain more training data.
  * begin and end: Time points can be set through begin and end to extract part of the data. They are both relative time to the first GC in the sampled data, in milliseconds.
  * png: Visualize the sampled GC data and tuning results as a png image output, saved to the path specified by this parameter.
  * log-path: Tuning log path. The tuning log is saved in the $HOME/jtune_logs/ directory by default, and can be changed through this parameter.

# Compatibility and Support

Alibaba Dragonwell 21 AI Extension is developed based on Dragonwell 21 Extended Edition. Dragonwell 21 Extended Edition is a downstream of OpenJDK 21, so you can directly run existing JDK 21 applications with the AI Extension without any code adaptation or migration.

Alibaba Dragonwell 21 AI Extension provides long-term support (LTS), with maintenance cycles synchronized with OpenJDK: we will release updated versions quarterly. During this period, Alibaba Cloud will continuously provide performance optimization and security maintenance services for Dragonwell 22, so you can use it with confidence.