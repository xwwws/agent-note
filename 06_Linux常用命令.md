# 06 Linux 常用命令

## 学习目标

- 能在 Linux VM 上完成文件查看、查找、复制、权限管理等日常操作
- 能排查进程、端口、服务、磁盘和日志问题
- 能使用 SSH、SCP 在 Mac 和 Linux VM 之间传文件
- 理解 `sudo`、`systemctl`、`journalctl` 的常见用法

> 以下命令以 Ubuntu / Debian 系为例。CentOS / RHEL 系的包管理命令是 `yum` 或 `dnf`，其余大部分命令通用。

## 1. 查看帮助

```bash
man <命令>          # 查看完整手册，例如 man tar
<命令> --help       # 查看命令的简洁帮助
type <命令>         # 查看命令类型，例如 cd 是 shell 内建命令
which <命令>        # 查看可执行文件路径
```

Tab 键可以自动补全命令和路径，`Ctrl + C` 可以终止当前命令。

## 2. 目录与文件

### 切换目录

| 命令         | 作用                    |
| ---------- | --------------------- |
| `pwd`      | 显示当前所在目录              |
| `cd /path` | 切换到指定目录               |
| `cd ..`    | 返回上一级目录               |
| `cd ~`     | 返回当前用户的家目录            |
| `cd -`     | 返回上一次所在的目录            |
| `ls`       | 查看当前目录内容              |
| `ls -l`    | 查看详细信息，包括权限、所有者、大小、时间 |
| `ls -la`   | 查看全部文件，包括隐藏文件         |
| `ls -lh`   | 以易读格式显示文件大小，例如 `2.5G` |

### 创建与删除

```bash
mkdir test                  # 创建目录
mkdir -p a/b/c              # 递归创建多级目录
touch note.txt              # 创建空文件，或更新已有文件的时间
cp a.txt b.txt              # 复制文件
cp a.txt dir/               # 把文件复制到目录
cp -r dir1 dir2             # 递归复制目录
mv a.txt b.txt              # 移动或重命名
mv dir1 dir2                # 移动目录
rm a.txt                    # 删除文件
rm -r dir1                  # 递归删除目录
rm -f a.txt                 # 强制删除，不提示
```

> `rm` 不会把文件放进废纸篓，删除后通常无法恢复。执行前先确认路径，尤其是 `rm -rf`。

### 查看文件内容

```bash
cat a.txt           # 输出整个文件
less a.txt          # 分页查看，按 q 退出
head -n 20 a.txt    # 查看前 20 行
tail -n 50 a.txt    # 查看最后 50 行
tail -f app.log     # 实时跟踪日志，按 Ctrl + C 退出
wc -l a.txt         # 统计行数
```

### 查找与搜索

```bash
find . -name "*.log"             # 在当前目录递归查找 .log 文件
find /tmp -type f -mtime -1       # 查找 24 小时内修改过的文件
grep "error" app.log             # 在文件中搜索字符串
grep -R "TODO" .                # 在当前目录递归搜索
grep -i "error" app.log         # 忽略大小写
grep -n "error" app.log         # 显示匹配行的行号
```

### 管道与重定向

```bash
ps aux | grep python                 # 把 ps 的结果交给 grep 过滤
cat access.log | grep " 404 " | wc -l # 统计 404 请求数量
echo "hello" > a.txt                 # 覆盖写入文件
echo "world" >> a.txt                # 追加到文件末尾
command > output.log 2>&1            # 标准输出和错误都写入日志
```

`|` 把前一个命令的输出作为后一个命令的输入；`>` 覆盖写入，`>>` 追加写入。

## 3. 权限与用户

### 看懂权限

```bash
ls -l script.sh
```

输出示例：

```text
-rwxr-xr-- 1 wz users 1024 Dec  8 10:00 script.sh
```

| 部分 | 含义 |
| --- | --- |
| `-` | 普通文件；`d` 表示目录，`l` 表示符号链接 |
| `rwxr-xr--` | 所有者、所属组、其他用户的权限 |
| `wz` | 文件所有者 |
| `users` | 文件所属组 |

权限含义：`r` 读取，`w` 写入，`x` 执行；`-` 表示没有对应权限。

### 修改权限

```bash
chmod u+x script.sh       # 给所有者增加执行权限
chmod 755 script.sh       # 所有者可读写执行，其他用户可读可执行
chmod 644 config.txt      # 所有者可读写，其他用户只读
chmod -R 755 dir          # 递归修改目录及其中文件的权限
chown wz:users a.txt      # 修改所有者和所属组，通常需要 sudo
sudo chown -R wz:wz dir   # 递归修改目录所有者
```

### 用户相关

```bash
whoami        # 查看当前用户名
id            # 查看当前用户的 UID、GID 和所属组
sudo <命令>   # 以管理员权限执行命令
su -          # 切换到 root 用户
```

## 4. 进程与服务

### 查看进程

```bash
ps aux                 # 查看所有进程
ps aux | grep uvicorn  # 查找 uvicorn 进程
top                    # 实时查看进程和资源占用，按 q 退出
htop                   # 更直观的进程监控工具，需要先安装
kill <PID>             # 正常终止进程
kill -9 <PID>          # 强制终止进程，谨慎使用
```

### 系统服务

```bash
systemctl status <服务名>     # 查看服务状态
sudo systemctl start <服务名> # 启动服务
sudo systemctl stop <服务名>  # 停止服务
sudo systemctl restart <服务名> # 重启服务
sudo systemctl enable <服务名>  # 设置开机自启
sudo systemctl disable <服务名> # 取消开机自启
systemctl list-units --type=service --state=running # 查看正在运行的服务
```

## 5. 网络与端口

```bash
ip addr                 # 查看网卡和 IP 地址
ip route                # 查看路由表
ss -tulpn               # 查看监听中的 TCP/UDP 端口及进程
curl http://localhost:8000/  # 测试 HTTP 接口
curl -I https://example.com  # 只查看响应头
ping example.com        # 测试网络连通性
```

部署 API 后，如果本机能访问但外部访问不了，优先检查：

1. 服务是否监听 `0.0.0.0`，而不是只监听 `127.0.0.1`
2. 云服务器安全组是否放行端口
3. 防火墙是否放行端口

## 6. 磁盘与内存

```bash
df -h                  # 查看磁盘分区和使用情况
df -ih                 # 查看 inode 使用情况
du -sh *               # 查看当前目录下每个文件或目录的大小
free -h                # 查看内存和 swap 使用情况
lsblk                 # 查看块设备，例如磁盘和分区
```

日志或镜像越来越多导致磁盘占满时，可以先用 `du -sh *` 找到大目录，再针对性地清理。

## 7. 包管理

Ubuntu / Debian：

```bash
sudo apt update                    # 更新软件包索引
sudo apt upgrade                   # 升级已安装的软件包
sudo apt install <软件包>          # 安装软件包
sudo apt remove <软件包>           # 卸载软件包，保留配置
sudo apt purge <软件包>            # 卸载软件包，并删除配置
```

## 8. SSH 与 SCP

### 从 Mac 连接 Linux VM

```bash
ssh wz@192.168.1.100
ssh -p 2222 wz@192.168.1.100    # SSH 端口不是默认 22 时
```

### 从 Mac 上传文件到 VM

```bash
scp ./agent-server.tar wz@192.168.1.100:/tmp/
scp -r ./project wz@192.168.1.100:/home/wz/
```

### 从 VM 下载文件到 Mac

```bash
scp wz@192.168.1.100:/tmp/app.log ./
```

`scp` 的路径规则：本地路径按本机理解，`远端用户@远端地址:/路径` 按远端机器理解。

## 9. 查看日志

```bash
journalctl -u <服务名> -f          # 实时跟踪服务日志
journalctl -u <服务名> -n 100       # 查看最近 100 行日志
journalctl -u <服务名> --since today # 查看今天的日志
journalctl -xe                     # 查看最近的系统错误
```

应用自己的日志文件则使用：

```bash
tail -n 100 app.log
tail -f app.log
```

## 10. 文本编辑

```bash
vim a.txt
```

常用按键：

| 按键 | 作用 |
| --- | --- |
| `i` | 进入插入模式 |
| `Esc` | 返回普通模式 |
| `:w` | 保存 |
| `:q` | 退出 |
| `:wq` | 保存并退出 |
| `:q!` | 不保存强制退出 |
| `/关键词` | 搜索 |
| `n` | 跳到下一个搜索结果 |

## 11. 常用速查

| 场景 | 命令 |
| --- | --- |
| 看当前目录 | `pwd` |
| 看文件详情 | `ls -lah` |
| 找文件 | `find . -name "*.log"` |
| 看日志 | `tail -f app.log` |
| 搜日志 | `grep -n "error" app.log` |
| 看端口 | `ss -tulpn` |
| 看进程 | `ps aux \| grep python` |
| 看磁盘 | `df -h`、`du -sh *` |
| 看服务 | `systemctl status <服务名>` |
| 传文件到 VM | `scp file user@host:/path/` |
