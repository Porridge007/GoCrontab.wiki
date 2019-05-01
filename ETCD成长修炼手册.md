## ETCD核心特性
* 将数据存储在集群中的高可用K-V存储
* 允许应用实时监听存储中的K-V变化
* 能够容忍单点故障，能够应对网络分区
传统存储模型
* 单点存储
* 主从库存储
## etcd和raft的关系
* raft是强一致的集群日志同步算法
* etcd是一个分布式KV存储
* etcd利用raft算法在急群众同步key-value
## quorum模型
leader将日志交给follower复制
调用者和leader交互
写入性能差：1000次/秒
集群需要2N+1个节点
## raft异常安全
* 选举leader需要半数以上节点参与
* 节点commit日志最多的允许选举为leader
* commit日志同样多，则term、index越大的允许选举为leader
## 交互协议
* 通用的HTTP+Json协议，性能低效
* SDK内置GRPC协议，性能高效
## 重要特性
* 底层是按key有序排列的，可以顺序遍历
* 因为key有序，所以etcd天然支持按目录结构高效遍历
* 支持复杂事物，已提供类似if…then…else…的事务能力
* 基于租约制实现key的TTL过期
