---
title: Termux 使用 proot 运行 Debian 教程
date: 2026-12-14 20:00:00
keywords: Termux-proot
tags: Tutorial
categories: Technology
top_img: img/default-top-bg.jpg
copyright_author: https://github.com/tooplick
copyright_author_href: https://github.com/tooplick
copyright_url: https://ygking.top/Termux-proot/
---

Termux 配合 `proot-distro`，无需解锁 Bootloader 或 Android Root，就能运行 Debian Linux 用户空间，适合命令行、开发和脚本场景。

## 准备 Termux

建议从 [Termux GitHub Releases](https://github.com/termux/termux-app/releases) 或 F-Droid 安装，并避免混用不同来源的组件。首次启动后更新：

```bash
pkg update && pkg upgrade
pkg install proot-distro
```

需要访问手机文件时执行 `termux-setup-storage` 并允许权限，共享存储通常位于 `~/storage/shared`。

## 安装 Debian

先查看当前可用名称和版本：

```bash
proot-distro list
```

安装 Debian：

```bash
proot-distro install debian
```

若列表提供版本号，也可使用类似 `proot-distro install debian:12` 的写法；实际可用版本以当前列表为准。

## 登录和初始化

```bash
proot-distro login debian
```

进入后更新系统并安装常用工具：

```bash
apt update
apt full-upgrade -y
apt install -y ca-certificates curl wget git vim nano sudo tzdata
```

验证系统：

```bash
cat /etc/os-release
uname -m
```

退出容器使用 `exit`。也可以只执行一条命令后返回 Termux：

```bash
proot-distro login debian -- apt update
```

## 访问 Android 文件

让容器使用 Termux 家目录：

```bash
proot-distro login --termux-home debian
```

或显式挂载目录：

```bash
proot-distro login --bind $HOME:/mnt/termux debian
```

然后可在容器内访问 `/mnt/termux` 或 `~/storage/shared`。挂载权限仍受 Android 沙盒限制。

## 创建普通用户（可选）

PRoot 默认以容器内 root 登录。若希望日常使用普通用户：

```bash
apt install -y passwd sudo
useradd -m -s /bin/bash user
passwd user
usermod -aG sudo user
```

退出后执行：

```bash
proot-distro login --user user debian
```

这里的 root 只存在于 PRoot 用户空间，并不等于 Android Root。

## 常用管理命令

```bash
proot-distro list
proot-distro login debian
proot-distro remove debian
proot-distro help
```

删除会移除整个容器，请先备份数据。容器内清理缓存：

```bash
apt clean
apt autoremove -y
```

## 常见问题

### `systemctl` 无法使用

这是 PRoot 的正常限制。它没有独立内核和完整 systemd 启动流程，很多服务不能像 VPS 一样管理，可尝试直接以前台方式启动程序。

### 权限或设备访问失败

PRoot 不能绕过 SELinux、应用沙盒和内核限制。需要内核模块、特权网络、真实块设备或 Docker 守护进程的程序通常无法运行。

### 下载失败或空间不足

确认网络后重试安装，并用 `df -h` 检查空间。不要手动删除 `$PREFIX/var/lib/proot-distro` 中的文件。

### 后台任务被回收

Android 可能结束后台 Termux 进程。长任务可在容器内安装 `tmux`，同时为 Termux 关闭电池优化。

PRoot 不是虚拟机，性能通常低于原生 Linux，尤其是文件操作、编译和服务启动。它适合学习 Debian、运行脚本、Git、Python 和常见命令行工具。

参考：[proot-distro 官方文档](https://github.com/termux/proot-distro)

