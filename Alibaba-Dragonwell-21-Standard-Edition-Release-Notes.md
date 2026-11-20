# 21.1.13.1.14+2
```
openjdk version "21.0.13.1.14" 2026-11-17
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-21.0.13.1.14+2-GA (build 21.0.13.1.14)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-21.0.13.1.14+2-GA (build 21.0.13.1.14, mixed mode, sharing)

```
## Feature
### Fix CVE-2026-114938
- Alibaba Dragonwell has released a security update for the high-severity OpenJDK vulnerability CVE-2026-114938 ("Java4Shell") in Dragonwell 17.0.21.1.22+2, 21.0.13.1.14+2, and 25.0.5.1.6+2. The flaw is an integer underflow in the HotSpot AVX-512 VBMI Base64 decode intrinsic that can cause an out-of-bounds heap write, potentially enabling denial of service or unauthenticated remote code execution on x86-64 systems with AVX-512 VBMI; Dragonwell 8 and 11 are unaffected. Users should upgrade immediately; those unable to do so can temporarily add `-XX:-UseBASE64Intrinsics` to disable the affected path and remove it after upgrading.
## Commit logs
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|


# 21.0.13.1.14+2
```
openjdk version "21.0.13.1.14" 2026-11-17
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-21.0.13.1.14+2-GA (build 21.0.13.1.14)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-21.0.13.1.14+2-GA (build 21.0.13.1.14, mixed mode, sharing)

```
## Feature
### Fix CVE-2026-114938
- Alibaba Dragonwell has released a security update for the high-severity OpenJDK vulnerability CVE-2026-114938 ("Java4Shell") in Dragonwell 17.0.21.1.22+2, 21.0.13.1.14+2, and 25.0.5.1.6+2. The flaw is an integer underflow in the HotSpot AVX-512 VBMI Base64 decode intrinsic that can cause an out-of-bounds heap write, potentially enabling denial of service or unauthenticated remote code execution on x86-64 systems with AVX-512 VBMI; Dragonwell 8 and 11 are unaffected. Users should upgrade immediately; those unable to do so can temporarily add `-XX:-UseBASE64Intrinsics` to disable the affected path and remove it after upgrading.
## Commit logs
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|



# 21.0.13.0.13+9
```
openjdk version "21.0.13.0.13" 2026-10-24
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-21.0.13.0.13+9-GA (build 21.0.13.0.13)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-21.0.13.0.13+9-GA (build 21.0.13.0.13, mixed mode, sharing)

```
## Commit logs
|       summary       |                                                                       cr                                                                        |
|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
|[Misc] Update version|[CR#0ac25c69cfb719063b15012b517af58141020ec9](https://github.com/dragonwell-project/dragonwell21/commit/0ac25c69cfb719063b15012b517af58141020ec9)|


# 21.0.10.0.10+7
```
openjdk version "21.0.10.0.10" 2026-01-20
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-21.0.10.0.10+7-GA (build 21.0.10.0.10)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-21.0.10.0.10+7-GA (build 21.0.10.0.10, mixed mode, sharing)

```
## Commit logs
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|


# 21.0.9.0.9+10
```
openjdk version "21.0.9.0.9" 2025-10-21
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-21.0.9.0.9+10-GA (build 21.0.9.0.9)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-21.0.9.0.9+10-GA (build 21.0.9.0.9, mixed mode, sharing)

```
## Commit logs
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|


# 21.0.8.0.8+9
```
openjdk version "21.0.8.0.8" 2025-07-15
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-21.0.8.0.8+9-GA (build 21.0.8.0.8)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-21.0.8.0.8+9-GA (build 21.0.8.0.8, mixed mode, sharing)

```
## Commit logs
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|


# 21.0.7.0.7+6
```
openjdk version "21.0.7.0.7" 2025-04-15
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-21.0.7.0.7+6-GA (build 21.0.7.0.7)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-21.0.7.0.7+6-GA (build 21.0.7.0.7, mixed mode, sharing)

```
## Commit logs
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
## Commit logs
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|


# 21.0.5.0.5+9
```
openjdk version "21.0.5.0.5" 2024-10-15
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-21.0.5.0.5+9-GA (build 21.0.5.0.5)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-21.0.5.0.5+9-GA (build 21.0.5.0.5, mixed mode, sharing)

```
## Commit logs
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#1]( https://github.com/dragonwell-project/dragonwell21/issues/1)|


# 21.0.4.0.4+7
```
openjdk version "21.0.4.0.4" 2024-07-16
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-21.0.4.0.4+7-GA (build 21.0.4.0.4)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-21.0.4.0.4+7-GA (build 21.0.4.0.4, mixed mode, sharing)

```
## Commit logs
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
# Commit logs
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


