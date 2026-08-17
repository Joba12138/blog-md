---
title: 十一、线上代码明明改了，为什么还是旧的
date: 2026-08-07 21:30:00 +0800
categories: [部署]
tags: [laravel, php-fpm, 部署]
description: 本地对了、线上没变，多半不是框架玄学。按「文件有没有到那台机器、哪个用户在跑 PHP、缓存是谁写的」往下对。
---

这是我问得最多、也最不该耗半天的一类问题。接口逻辑改完，测试环境行为不变；Artisan 命令「类不存在」；上传或登录还走旧分支。

## 先当传输问题，不当代码问题

按这个顺序，多数十分钟内能定：

1. **是不是那台机器、那个目录**  
   SSH 上去 `grep` 你刚改的那一行。没有，就是没发上去，或发到了旁路目录（测试 / 正式 / 备份各一份很常见）。

2. **是不是 PHP-FPM 那个用户在读**  
   用 root 丢文件，`apache` / `www` 读到旧 inode 或根本没权限。命令用 `sudo -u apache php artisan ...`，避免再写出一堆 root 文件。

3. **Laravel 缓存**  
   `optimize:clear` 后再按需 `config:cache`、`route:cache`。清缓存也要用 fpm 用户。config 缓存了旧 `.env` 时，表现就是「改了 env 不生效」。

4. **OPcache**  
   正式环境若关了时间戳校验，必须 reload php-fpm。只刷新 Nginx 不够。

5. **跑的不是你以为的那个 PHP**  
   宝塔多版本时，命令行 `php` 和站点选的 `php82` 不是同一个。定时任务尤其容易写错。

6. **队列 / 长驻进程**  
   Horizon、queue worker、Octane 不会自动加载新代码。要重启 worker。映射表如果缓存在 worker 内存里，改库不等于进程里已刷新。

## 定时任务「没注册」

命令写在某个 `Commands` 类里，线上没这个文件，crontab 或 schedule 就等于没挂。更稳的是在 `routes/console.php` 显式注册，部署清单里能看见这一个文件。

## 我后来怎么减少这类事故

- 发版脚本只做：拉代码 / 传包 → 清缓存 → reload fpm → 重启队列。
- 发完立刻在服务器 `grep` 特征字符串，不在本地「感觉已经推了」。
- 不在生产用 root 跑 artisan。

代码没问题、环境指错了，日志看起来会像随机 bug。先证明线上跑的就是你刚写的那一份。
