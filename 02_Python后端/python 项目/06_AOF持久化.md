# 06 AOF 持久化

> **当前状态：未做。** 项目里的 Redis 只挂了数据卷，没有开启 AOF；目前只有 RDB 快照。等真要拿 Redis 存 refresh token 会话时再补，不要现在为了「规范」提前折腾。

## 1. AOF 是什么，解决什么问题

AOF = Append Only File。Redis 的数据默认在内存里，断电或重启就没了。AOF 的做法是：**每执行一条写命令，就把命令本身追加到日志文件末尾**。Redis 重启时按从头到尾的顺序重放这些命令，数据就恢复了。

它的作用是**减少重启后的数据丢失**。如果只靠 RDB，两次快照之间的数据会丢；AOF 可以把丢失窗口压到 1 秒左右。

## 2. 一条写命令的四步

```text
写命令 → aof_buf（内存缓冲）→ write（进系统缓存）→ fsync（真正落盘）
```

1. **命令执行**：`SET name 张三` 在内存里生效。
2. **进 aof_buf**：Redis 按 RESP 协议格式把命令追加到内存缓冲区，不是直接写盘。
3. **write**：把缓冲区交给操作系统 page cache，此时还在内存。
4. **fsync**：把内核缓存刷到磁盘。只有走到这一步，断电才不会丢。

第 4 步什么时候发生，由 `appendfsync` 决定。

## 3. 三种刷盘策略

| 策略 | 行为 | 最多丢 | 性能 |
| --- | --- | --- | --- |
| `always` | 每条命令都 fsync | 基本 0 条 | 最慢，IO 压力大 |
| `everysec` | 每秒 fsync 一次 | 约 1 秒 | 折中，生产常用 |
| `no` | Redis 不主动 fsync，交给 OS | 可能几十秒 | 最快，最不安全 |

Redis 默认是 `everysec`，一般不用改。除非是「一条都不能丢」的场景才考虑 `always`，但代价是写性能明显下降。

## 4. AOF 重写（重点）

AOF 只增不减会有问题：对同一个 key SET 1000 次，日志里就有 1000 条，但恢复时只需要最后一条。

Redis 用 **BGREWRITEAOF** 解决：

- 后台 fork 一个子进程，扫描当前内存数据，生成「重建这些数据所需的最小命令集」；
- 重写期间的新命令照常写旧 AOF，同时也写进重写缓冲区；
- 新文件生成后把缓冲区增量追加进去，再原子替换旧文件。

所以重写不丢数据，也不会长时间阻塞主进程（fork 瞬间有短暂阻塞，内存越大越明显）。

触发方式：

```bash
# 手动
BGREWRITEAOF
```

自动触发由两个配置控制：

```conf
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb
```

意思是：AOF 文件比上次重写后大了 100%，且至少 64MB，才触发重写。

## 5. AOF vs RDB

| | AOF | RDB |
| --- | --- | --- |
| 形式 | 写命令日志 | 某一时刻的二进制快照 |
| 数据安全 | 丢得少（秒级） | 可能丢几分钟 |
| 文件体积 | 大，需重写压缩 | 小 |
| 恢复速度 | 慢，要重放命令 | 快，直接载入 |
| 适合 | 保数据安全 | 备份、灾难恢复 |

生产通常**两个都开**：AOF 保证数据少丢，RDB 做备份和快速恢复。Redis 启动时**优先加载 AOF**，没有 AOF 才加载 RDB。

## 6. 常用命令

```bash
# 看 AOF 是否开启、刷盘策略
redis-cli CONFIG GET appendonly
redis-cli CONFIG GET appendfsync

# 看持久化状态（aof_enabled、aof_last_write_status 等）
redis-cli INFO persistence

# 手动触发重写
redis-cli BGREWRITEAOF

# AOF 文件损坏时修复（截掉最后不完整的命令）
redis-check-aof --fix appendonly.aof
```

带密码时在 redis-cli 后加 `-a "$REDIS_PASSWORD"`，注意别把密码写进 shell 历史。

## 7. 对本项目的意义

计划里 refresh token 的 jti 会存进 Redis，key 形如 `refresh:{user_id}:{jti}`，带 TTL。如果 Redis 重启且只有 RDB：

- 快照之后的 token 全丢 → 用户被强制重新登录
- 已经轮换过的 refresh token 又「复活」→ 安全风险

开了 AOF + `everysec`，最坏丢 1 秒会话数据，基本无感。

**但当前状态是未做**。等项目真的把登录态搬进 Redis 时再开，别提前增加复杂度。

## 8. 做的时候的验证清单

- `CONFIG GET appendonly` 返回 `yes`
- `CONFIG GET appendfsync` 返回 `everysec`
- 写入几个 key 后能在数据目录看到 AOF 文件
- `INFO persistence` 里 `aof_last_write_status:ok`
- 重启 Redis 后 key 还在
- 手动 `BGREWRITEAOF`，确认重写后数据不变
