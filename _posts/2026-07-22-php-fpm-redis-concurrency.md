---
title: 十、要并发，先调 PHP-FPM 和 Redis，不是先换面板
date: 2026-07-22 21:00:00 +0800
categories: [部署]
tags: [php-fpm, redis, laravel, 宝塔]
description: PHP 8.2 + Laravel 在宝塔上要扛一些并发，瓶颈通常在 FPM、OPcache 和把重活移出请求，而不是 Swoole 或换运行环境。
---

有人一说并发就想到 Octane、Swoole、Kubernetes。我这边官网后台和 API，先把现有机器用满更常见。

## 问题

PHP 8.2 项目，希望「有一定并发」。同时一台机器多个站点。换面板、上容器，解决不了「每个请求又连库又写文件又同步发邮件」。

## 思路（按性价比）

1. **PHP-FPM 进程数**  
   `pm = dynamic`，`pm.max_children` 按内存算：每个 php-fpm 大概 40–80MB，别把机器挤进 swap。先看 `slowlog` 和 `max_children` 是否经常打满。

2. **OPcache**  
   正式环境打开，`memory_consumption` 给够。`validate_timestamps=0` 更快，但发版后要 reload php-fpm，否则你会以为代码没更新。

3. **Redis**  
   缓存、Session、限流、队列都往 Redis 上靠。能异步的（邮件、推送、统计、对账）进 Queue。请求只做「读缓存 + 写必要的库」。

4. **Nginx 出静态**  
   站点根 `public`，静态资源不要进 PHP。gzip 打开即可，不必先猛加 worker。

5. **什么时候才上 Octane / Swoole**  
   压测证明瓶颈在「框架启动 / 进程启停」，再考虑。长驻进程要处理配置缓存、上传回调、代码热更，运维成本更高。

多站点同机时，Redis 用不同 `CACHE_PREFIX` 或库号，避免后台 token 和 C 端会员撞 key。

务实目标：内部管理端几十并发，用 FPM + OPcache + Redis 通常够。先量慢请求，再决定要不要换架构。
