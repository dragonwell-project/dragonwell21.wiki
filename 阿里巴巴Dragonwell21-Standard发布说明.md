# 21.1.13.1.14+2
```
openjdk version "21.0.13.1.14" 2026-11-17
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-21.0.13.1.14+2-GA (build 21.0.13.1.14)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-21.0.13.1.14+2-GA (build 21.0.13.1.14, mixed mode, sharing)

```
## 特性
### 修复 CVE-2026-114938
- 阿里巴巴 Dragonwell 针对 OpenJDK 高危漏洞 CVE-2026-114938（Java4Shell）发布安全更新：Dragonwell 17.0.21.1.22+2、21.0.13.1.14+2、25.0.5.1.6+2 已修复该问题。该漏洞位于 HotSpot 的 AVX-512 VBMI Base64 解码 intrinsic 中，整数下溢可导致堆越界写；在支持 AVX-512 VBMI 的 x86-64 服务器上，攻击者可能利用该漏洞造成拒绝服务，甚至实现未经身份验证的远程代码执行；Dragonwell 8 和 11 不受影响。建议用户立即升级；如果无法立即升级，可以临时添加 `-XX:-UseBASE64Intrinsics` 关闭受影响路径，并在升级后移除该参数。
## 提交记录
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|


# 21.0.13.1.14+2
```
openjdk version "21.0.13.1.14" 2026-11-17
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-21.0.13.1.14+2-GA (build 21.0.13.1.14)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-21.0.13.1.14+2-GA (build 21.0.13.1.14, mixed mode, sharing)

```
## 特性
### 修复 CVE-2026-114938
- 阿里巴巴 Dragonwell 针对 OpenJDK 高危漏洞 CVE-2026-114938（Java4Shell）发布安全更新：Dragonwell 17.0.21.1.22+2、21.0.13.1.14+2、25.0.5.1.6+2 已修复该问题。该漏洞位于 HotSpot 的 AVX-512 VBMI Base64 解码 intrinsic 中，整数下溢可导致堆越界写；在支持 AVX-512 VBMI 的 x86-64 服务器上，攻击者可能利用该漏洞造成拒绝服务，甚至实现未经身份验证的远程代码执行；Dragonwell 8 和 11 不受影响。建议用户立即升级；如果无法立即升级，可以临时添加 `-XX:-UseBASE64Intrinsics` 关闭受影响路径，并在升级后移除该参数。
## 提交记录
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|



# 21.0.13.0.13+9
```
openjdk version "21.0.13.0.13" 2026-10-24
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-21.0.13.0.13+9-GA (build 21.0.13.0.13)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-21.0.13.0.13+9-GA (build 21.0.13.0.13, mixed mode, sharing)

```
## 提交记录
|       summary       |                                                                       cr                                                                        |
|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
|[Misc] Update version|[CR#0ac25c69cfb719063b15012b517af58141020ec9](https://github.com/dragonwell-project/dragonwell21/commit/0ac25c69cfb719063b15012b517af58141020ec9)|


# 21.0.12.0.12+8
```
openjdk version "21.0.12.0.12" 2026-07-21
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-21.0.12.0.12+8-GA (build 21.0.12.0.12)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-21.0.12.0.12+8-GA (build 21.0.12.0.12, mixed mode, sharing)

```
## 提交记录
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|


# 21.0.11.0.11+10
```
openjdk version "21.0.11.0.11" 2026-04-21
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-21.0.11.0.11+10-GA (build 21.0.11.0.11)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-21.0.11.0.11+10-GA (build 21.0.11.0.11, mixed mode, sharing)

```
## 提交记录
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|


# 21.0.10.0.10+7
```
openjdk version "21.0.10.0.10" 2026-01-20
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-21.0.10.0.10+7-GA (build 21.0.10.0.10)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-21.0.10.0.10+7-GA (build 21.0.10.0.10, mixed mode, sharing)

```
## 提交记录
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|


# 21.0.9.0.9+10
```
openjdk version "21.0.9.0.9" 2025-10-21
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-21.0.9.0.9+10-GA (build 21.0.9.0.9)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-21.0.9.0.9+10-GA (build 21.0.9.0.9, mixed mode, sharing)

```
## 提交记录
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|


# 21.0.8.0.8+9
```
openjdk version "21.0.8.0.8" 2025-07-15
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-21.0.8.0.8+9-GA (build 21.0.8.0.8)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-21.0.8.0.8+9-GA (build 21.0.8.0.8, mixed mode, sharing)

```
## 提交记录
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|


# 21.0.7.0.7+6
```
openjdk version "21.0.7.0.7" 2025-04-15
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-21.0.7.0.7+6-GA (build 21.0.7.0.7)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-21.0.7.0.7+6-GA (build 21.0.7.0.7, mixed mode, sharing)

```
## 提交记录
|             summary              |                                    cr                                     |
|----------------------------------|---------------------------------------------------------------------------|
|[Misc] Update version             |[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)    |
|[Misc] Fix the divergent test code|[Issue#236]( https://github.com/dragonwell-project/dragonwell21/issues/236)|


# 21.0.6.0.6+7
```
openjdk version "21.0.6.0.6" 2025-01-21
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-21.0.6.0.6+7-GA (build 21.0.6.0.6)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-21.0.6.0.6+7-GA (build 21.0.6.0.6, mixed mode, sharing)

```
## 提交记录
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|


# 21.0.5.0.5+9
```
openjdk version "21.0.5.0.5" 2024-10-15
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-21.0.5.0.5+9-GA (build 21.0.5.0.5)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-21.0.5.0.5+9-GA (build 21.0.5.0.5, mixed mode, sharing)

```
## 提交记录
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|


# 21.0.4.0.4+7
```
openjdk version "21.0.4.0.4" 2024-07-16
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-21.0.4.0.4+7-GA (build 21.0.4.0.4)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-21.0.4.0.4+7-GA (build 21.0.4.0.4, mixed mode, sharing)

```
## 提交记录
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|


# 21.0.3.0.3+9
```
openjdk version "21.0.3.0.3" 2024-04-16
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-21.0.3.0.3+9-GA (build 21.0.3.0.3)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-21.0.3.0.3+9-GA (build 21.0.3.0.3, mixed mode, sharing)

```

# 21.0.2.0.2+13
```
openjdk version "21.0.2.0.2" 2024-01-16
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-21.0.2.0.2+13-GA (build 21.0.2.0.2)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-21.0.2.0.2+13-GA (build 21.0.2.0.2, mixed mode, sharing)

```
## 提交记录
|                                    summary                                     |                                  cr                                   |
|--------------------------------------------------------------------------------|-----------------------------------------------------------------------|
|[Misc] Update version                                                           |[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|
|Merge pull request #14 from dragonwell-project/dragonwell_standard-21.0.2.0.2+13|[CR#14](https://github.com/dragonwell-project/dragonwell21/pull/14)    |


# 21.0.1.0.1+12
```
openjdk version "21.0.1.0.1" 2023-10-17
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-21.0.1.0.1+12-GA (build 21.0.1.0.1)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-21.0.1.0.1+12-GA (build 21.0.1.0.1, mixed mode, sharing)
```


