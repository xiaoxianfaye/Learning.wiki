- [Overview](#overview)
- [1 内存、单节点](#1-%E5%86%85%E5%AD%98%E5%8D%95%E8%8A%82%E7%82%B9)
- [2 持久化、单节点](#2-%E6%8C%81%E4%B9%85%E5%8C%96%E5%8D%95%E8%8A%82%E7%82%B9)
- [3 一主一备(手工指定主或备)](#3-%E4%B8%80%E4%B8%BB%E4%B8%80%E5%A4%87%E6%89%8B%E5%B7%A5%E6%8C%87%E5%AE%9A%E4%B8%BB%E6%88%96%E5%A4%87)
  - [3.1 异步replicate](#31-%E5%BC%82%E6%AD%A5replicate)
  - [3.2 同步replicate](#32-%E5%90%8C%E6%AD%A5replicate)
  - [3.3 简单流控(限制replicating列表的长度)](#33-%E7%AE%80%E5%8D%95%E6%B5%81%E6%8E%A7%E9%99%90%E5%88%B6replicating%E5%88%97%E8%A1%A8%E7%9A%84%E9%95%BF%E5%BA%A6)
  - [3.4 定时重发replicate(At Least Once)](#34-%E5%AE%9A%E6%97%B6%E9%87%8D%E5%8F%91replicateat-least-once)
  - [3.5 Seq持久化](#35-seq%E6%8C%81%E4%B9%85%E5%8C%96)
- [4 一主多备](#4-%E4%B8%80%E4%B8%BB%E5%A4%9A%E5%A4%87)
  - [4.1 复制因子](#41-%E5%A4%8D%E5%88%B6%E5%9B%A0%E5%AD%90)
  - [4.2 Exactly Once](#42-exactly-once)
- [5 落后备节点同步数据(OpLog)](#5-%E8%90%BD%E5%90%8E%E5%A4%87%E8%8A%82%E7%82%B9%E5%90%8C%E6%AD%A5%E6%95%B0%E6%8D%AEoplog)
  - [5.1 OpLog](#51-oplog)
  - [5.2 同步单条OpLog(one_update)](#52-%E5%90%8C%E6%AD%A5%E5%8D%95%E6%9D%A1oplogoneupdate)
  - [5.3 同步多条OpLog(batch_update)](#53-%E5%90%8C%E6%AD%A5%E5%A4%9A%E6%9D%A1oplogbatchupdate)
  - [5.4 同步所有OpLog(full_update)](#54-%E5%90%8C%E6%AD%A5%E6%89%80%E6%9C%89oplogfullupdate)
- [6 主备切换](#6-%E4%B8%BB%E5%A4%87%E5%88%87%E6%8D%A2)
  - [6.1 手动切换active](#61-%E6%89%8B%E5%8A%A8%E5%88%87%E6%8D%A2active)
  - [6.2 自动选出active](#62-%E8%87%AA%E5%8A%A8%E9%80%89%E5%87%BAactive)
- [7 解耦Leader选举切换与业务代码](#7-%E8%A7%A3%E8%80%A6leader%E9%80%89%E4%B8%BE%E5%88%87%E6%8D%A2%E4%B8%8E%E4%B8%9A%E5%8A%A1%E4%BB%A3%E7%A0%81)
- [8 集群管理模块(db_cluster)](#8-%E9%9B%86%E7%BE%A4%E7%AE%A1%E7%90%86%E6%A8%A1%E5%9D%97dbcluster)
- [9 API(db_api)](#9-apidbapi)
  - [9.1 一次性API](#91-%E4%B8%80%E6%AC%A1%E6%80%A7api)
  - [9.2 带重试策略的API(At Least Once)](#92-%E5%B8%A6%E9%87%8D%E8%AF%95%E7%AD%96%E7%95%A5%E7%9A%84apiat-least-once)
- [10 Stop](#10-stop)
  - [10.1 Leader选举模块(cluster_leader)增加stop](#101-leader%E9%80%89%E4%B8%BE%E6%A8%A1%E5%9D%97clusterleader%E5%A2%9E%E5%8A%A0stop)
  - [10.2 集群管理模块(db_cluster)增加stop](#102-%E9%9B%86%E7%BE%A4%E7%AE%A1%E7%90%86%E6%A8%A1%E5%9D%97dbcluster%E5%A2%9E%E5%8A%A0stop)
- [11 其他语言可访问API](#11-%E5%85%B6%E4%BB%96%E8%AF%AD%E8%A8%80%E5%8F%AF%E8%AE%BF%E9%97%AEapi)
  - [11.1 tcp_server](#111-tcpserver)
  - [11.2 db_acceptor](#112-dbacceptor)
  - [11.3 db_cluster增加API](#113-dbcluster%E5%A2%9E%E5%8A%A0api)
  - [11.4 db_client](#114-dbclient)
- [12 保证主收到的Seq的连续顺序(pending)](#12-%E4%BF%9D%E8%AF%81%E4%B8%BB%E6%94%B6%E5%88%B0%E7%9A%84seq%E7%9A%84%E8%BF%9E%E7%BB%AD%E9%A1%BA%E5%BA%8Fpending)
- [13 Supervisor](#13-supervisor)
- [Homework](#homework)

# Overview
# 1 内存、单节点
# 2 持久化、单节点
# 3 一主一备(手工指定主或备)
## 3.1 异步replicate
## 3.2 同步replicate
## 3.3 简单流控(限制replicating列表的长度)
## 3.4 定时重发replicate(At Least Once)
## 3.5 Seq持久化
# 4 一主多备
## 4.1 复制因子
## 4.2 Exactly Once
# 5 落后备节点同步数据(OpLog)
## 5.1 OpLog
## 5.2 同步单条OpLog(one_update)
## 5.3 同步多条OpLog(batch_update)
## 5.4 同步所有OpLog(full_update)
# 6 主备切换
## 6.1 手动切换active
## 6.2 自动选出active
# 7 解耦Leader选举切换与业务代码
# 8 集群管理模块(db_cluster)
# 9 API(db_api)
## 9.1 一次性API
## 9.2 带重试策略的API(At Least Once)
# 10 Stop
## 10.1 Leader选举模块(cluster_leader)增加stop
## 10.2 集群管理模块(db_cluster)增加stop
# 11 其他语言可访问API
## 11.1 tcp_server
## 11.2 db_acceptor
## 11.3 db_cluster增加API
## 11.4 db_client
# 12 保证主收到的Seq的连续顺序(pending)
# 13 Supervisor
# Homework