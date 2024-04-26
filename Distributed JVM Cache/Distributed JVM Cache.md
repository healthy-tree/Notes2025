# 分布式 JVM 缓存 （Distributed JVM Cache)

目录

- [分布式 JVM 缓存 （Distributed JVM Cache)](#分布式-jvm-缓存-distributed-jvm-cache)
  - [0、概述](#0概述)
    - [1、修订记录](#1修订记录)
    - [2、版本声明](#2版本声明)
    - [3、名词术语](#3名词术语)
  - [1、简介](#1简介)
  - [2、快速上手](#2快速上手)
    - [0. 环境](#0-环境)
    - [1. 依赖](#1-依赖)
    - [2. 配置](#2-配置)
    - [3. Hello World](#3-hello-world)
  - [3、配置与用法](#3配置与用法)
    - [Jcache用法](#jcache用法)
    - [Hazelcast 配置](#hazelcast-配置)
  - [4、参考数据](#4参考数据)


## 0、概述

### 1、修订记录

| 编号 | 版本 | 修订日期  | 修订内容 | 修订者 |
| ---- | ---- | --------- | -------- | ------ |
| 01   | 1.0  | 2023.0703 | 创建初版 | 李树   |

### 2、版本声明

本文档参考一下版本，其他版本可能略有不同，或严重不同。

| 名词            | 版本  | 描述     |
| --------------- | ----- | -------- |
| 分布式 JVM 缓存 | 1.0.0 | 新建版本 |

### 3、名词术语

缓存
: 缓存是一种辅助数据存储，其读取速度比数据的主存储（也称为事实来源）更快。
缓存的主要目的是：1、减少对主数据存储的网络调用；2、保存查询或计算的结果以避免重新提交。

Hazelcast
: Hazelcast 是由Hazelcast公司开发的一款**开源的分布式内存级别的缓存数据库**，可以为基于JVM环境运行的各种应用**提供分布式集群和分布式缓存服务**。利用Hazelcast可以满足**“分布式”、“集群服务”、“网格式内存数据”、“分布式缓存“、“弹性可伸缩服务”**等的要求。

Hazelcast 数据缓存
: Hazelcast 提供 API 和插件，用于为数据构建分布式缓存，包括 Web 会话、数据库查询和计算结果。 熟悉 Hazelcast 作为缓存并找到适合您的用例的有用资源。

Spring 缓存
: Spring Cache 严格按照JSR-107规范提供缓存服务，下文将简单介绍下JSR-107规范。
![Spring Cache Architecture](assets/SpringCacheArchitecture.png)

JSR-107
: J2EE发布了JSR-107（Java Specification Requests），主要提供了5个核心接口，分别是CachingProvider、CacheManager、Cache、Entry、Expiry。

| 接口            | 介绍                                                                                                                                                              |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CachingProvider | 缓存提供者。定义了创建、配置、获取、管理和控制多个CacheManager。一个应用可以在运行期间访问多个CachingProvider。                                                   |
| CacheManager    | 缓存管理器。定义了创建、配置、获取、管理和控制多个唯一命名的Cache，这些Cache存在于CacheManager的上下文中。一个CacheManager仅被一个CachingProvider所拥有。         |
| Cache           | 缓存组件。是一个类似Map的数据结构并临时存储以Key为索引的值。一个Cache仅被一个CacheManager所拥有。                                                                 |
| Entry           | 键值对。是一个存储在Cache中的Key-Value对。                                                                                                                        |
| Expiry          | 有效期。每个缓存在Cache中的条目有一个定义的有效期。一旦超过这个时间，条目为过期的状态。一旦过期，条目将不能访问、更新和删除。缓存有效期可以通过ExpiryPolicy设置。 |

Spring vs. JSR-107 缓存注解
: 常见注解

| Spring                       | JCache          | 备注                                     |
| ---------------------------- | --------------- | ---------------------------------------- |
| @Cacheable                   | @CacheResult    | 缓存数据，详情请参考Spring相关文档。     |
| @CachePut                    | @CachePut       | 更新缓存，详情请参考Spring相关文档。详情 |
| @CacheEvict                  | @CacheRemove    | 清除缓存，详情请参考Spring相关文档。     |
| @CacheEvict(allEntries=true) | @CacheRemoveAll | 清除全部缓存，详情请参考Spring相关文档。 |
| @CacheConfig                 | @CacheDefaults  | 配置缓存，详情请参考Spring相关文档。     |


## 1、简介

> 分布式 JVM 缓存组件, 是基于 Hazelcast 提供的API和插件，封装的分布式 JVM 缓存组件。

## 2、快速上手

### 0. 环境

> Java 1.8
> Maven 3.2
> Intellij IDEA

### 1. 依赖

```xml
<!-- 必要依赖 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
    <version>${latest.version}</version>
</dependency>
<dependency>
    <groupId>com.ccdc.components</groupId>
    <artifactId>cache-starter</artifactId>
    <version>${latest.version}</version>
</dependency>
<!-- 必要依赖-结束 -->
<!-- 验证依赖 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <version>${latest.version}</version>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <version>${latest.version}</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <version>${latest.version}</version>
</dependency>
<!-- 验证依赖-结束 -->
```

### 2. 配置

application.yml

```yaml
spring:
 cache:
  type: jcache
  jcache:
   provider: com.hazelcast.cache.iml.HazelcastServerCachingProvider
 hazelcast:
  config: classpath:hazelcast.yaml
 application:
  name: cache-example
server:
 port: ${random.int[8100, 8200]}
```

hazelcast.yaml

```yaml
hazelcast:
 cluster-name: dev1
 properties:
  hazelcast.logging.type: slf4j
 cache:
  books:
   management-enabled: true
```

### 3. Hello World

SimpleBookRepository.java

``` Java
@CacheDefault(cacheName= "books")
public class SimpleBookRepository implements BookRepository {
	@Override
    @CacheResult
    public Book getByIsbn(@CacheKey String isbn){
        
    }
    
    private void simulateSlowService(){
        try{
            long time = 3000L;
            Thread.sleep(time);
        }cache (InterruptedException e){
            throw new IllegalStateException(e);
        }
    }    
}
```


## 3、配置与用法

### Jcache用法

### Hazelcast 配置

## 4、参考数据

1. [JSR-107](https://jcp.org/en/jsr/detail?id=107)
1. [Hazelcast](https://hazelcast.com)
1. [Hazelcast Docs](https://docs.hazelcast.com)
1. [a-hitchhikers-guide-to-caching-patterns](https://hazelcast.com/blog/a-hitchhikers-guide-to-caching-patterns/)
1. [designing-an-evergreen-cache-with-change-data-capture](https://hazelcast.com/blog/designing-an-evergreen-cache-with-change-data-capture/)
1. [SourceCode-cache-patterns](https://github.com/hazelcast-demos/caching-patterns)
2. [SourceCode-evergreen-cache](https://github.com/hazelcast-demos/evergreen-cache)

