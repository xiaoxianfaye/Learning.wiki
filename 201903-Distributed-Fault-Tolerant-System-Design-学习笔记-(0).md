- [Distributed Fault Tolerant System Design](#distributed-fault-tolerant-system-design)
- [0 Overview](#0-overview)
  - [0.1 Elements of Distributed System Design](#01-elements-of-distributed-system-design)
  - [0.2 A Tour of Erlang](#02-a-tour-of-erlang)
  - [0.3 Bully Algorithm](#03-bully-algorithm)
  - [0.4 Paxos](#04-paxos)
  - [0.5 分布式容错KV存储服务的设计与实现](#05-%E5%88%86%E5%B8%83%E5%BC%8F%E5%AE%B9%E9%94%99kv%E5%AD%98%E5%82%A8%E6%9C%8D%E5%8A%A1%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0)
  - [0.6 小结](#06-%E5%B0%8F%E7%BB%93)
- [1 Elements of Distributed System Design](#1-elements-of-distributed-system-design)
- [2 A Tour of Erlang](#2-a-tour-of-erlang)
- [3 Bully Algorithm](#3-bully-algorithm)
- [4 Paxos](#4-paxos)
- [5 分布式容错KV存储服务的设计与实现](#5-%E5%88%86%E5%B8%83%E5%BC%8F%E5%AE%B9%E9%94%99kv%E5%AD%98%E5%82%A8%E6%9C%8D%E5%8A%A1%E7%9A%84%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E7%8E%B0)
- [6 Summary](#6-summary)

# Distributed Fault Tolerant System Design

# 0 Overview
本次课程的授课时间从2019年3月27日到2019年3月30日，共三天半。这次培训的主题是“分布式容错系统设计”，主要包括以下几部分内容：

## 0.1 Elements of Distributed System Design
讲述了分布式系统设计中的思维方式、基本概念、基本问题/解决问题的基本技术，以及设计要素等。

通过学习这部分内容：

* 看分布式系统相关的论文和专著时能更容易看明白，学习开源软件时能理解它的设计思想、为何要这样设计、它的假设是什么、它的适用性如何等。一方面可提升学习效率，另一方面，应用到工作中时可以做出比较好的选择，知道哪一个更合适。

* 在自己做一个分布式系统设计的时候，有章可循，知道从哪些方面考虑入手，有哪些指导原则。

## 0.2 A Tour of Erlang
快速学习一下Erlang，包括关键语法要素、编程技术等。

## 0.3 Bully Algorithm
编写分布式系统中的一个经典的Leader选举算法——Bully Algorithm。

## 0.4 Paxos
讲述分布式系统中最重要的算法——Paxos。它解决的问题、为何这样考虑、为何这样设计等。

整个云计算系统很庞大，为何成千上万的服务器能够系统工作呢？最核心的思想就是Paxos。

除了彻底理解Paxos算法，还编写了实现——basic paxos。

## 0.5 分布式容错KV存储服务的设计与实现
一个大的编程实战。

从一个简单的内存KV存储编程一个分布式、可持久化、容错的KV存储系统。设计到很多分布式系统设计中的思考方法、设计技术。

## 0.6 小结
整个课程的学习过程是一个思考、编程密集型的。

根据授课内容，整理出本次课程的学习笔记。

# 1 Elements of Distributed System Design

详见[201903 Distributed Fault Tolerant System Design 学习笔记 (1) Elements of Distributed System Design](https://github.com/xiaoxianfaye/Learning/wiki/201903-Distributed-Fault-Tolerant-System-Design-%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0-(1)-Elements-of-Distributed-System-Design)。

# 2 A Tour of Erlang
详见[201903 Distributed Fault Tolerant System Design 学习笔记 (2) A Tour of Erlang](https://github.com/xiaoxianfaye/Learning/wiki/201903-Distributed-Fault-Tolerant-System-Design-%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0-(2)-A-Tour-of-Erlang)。

# 3 Bully Algorithm
详见[201903 Distributed Fault Tolerant System Design 学习笔记 (3) Bully Algorithm](https://github.com/xiaoxianfaye/Learning/wiki/201903-Distributed-Fault-Tolerant-System-Design-%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0-(3)-Bully-Algorithm)。

# 4 Paxos
详见[201903 Distributed Fault Tolerant System Design 学习笔记 (4) Paxos](https://github.com/xiaoxianfaye/Learning/wiki/201903-Distributed-Fault-Tolerant-System-Design-%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0-(4)-Paxos)。

# 5 分布式容错KV存储服务的设计与实现
详见[201903 Distributed Fault Tolerant System Design 学习笔记 (5) 分布式容错KV存储服务的设计与实现](https://github.com/xiaoxianfaye/Learning/wiki/201903-Distributed-Fault-Tolerant-System-Design-%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0-(5)-???)。

# 6 Summary

