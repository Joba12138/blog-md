---
title: 九、一台服务器、多个二级域名
date: 2026-07-08 21:00:00 +0800
categories: [部署]
tags: [nginx, laravel, 宝塔, 运维]
description: 同一台机器上同时跑 Laravel API、Vue 管理端、有时还有 Node。用不同域名拆开，比挤在一个 server 块里省事。
---

我这边很常见的情况：一台云主机，上面同时有官网、管理后台、API，偶尔再加一个 Node / Nuxt。PHP 版本还不一样。最先翻车的原因几乎都是 **一个 Nginx `server` 里塞了好几个项目**，`location` 互相抢。

## 原则

三个站点就三个域名，三个站点配置。不要共用一个根目录再靠路径区分，除非你非常清楚每个 `location` 的优先级。

例如：

| 角色 | 域名 | 怎么出流量 |
|---|---|---|
| 官网 / SSR | `www.example.com` | 反代到本机 Node 端口，或纯静态目录 |
| 管理端 | `admin.example.com` | Vue 构建产物，Nginx 直接出 |
| API | `api.example.com` | 站点根目录指到 Laravel 的 `public`，PHP-FPM |

二级域名解析到同一台机器即可。宝塔里就是三个站点，PHP 版本按站点选。

## Laravel 站点

- 根目录必须是 `public`，不是项目根。
- 伪静态用 Laravel 那套，否则除了首页全 404。
- 多站点共用一台 Redis 时，`CACHE_PREFIX` 和库号要分开，否则会员、后台 token 会串。
- 队列如果 `QUEUE_CONNECTION=sync`，`delay()` 不会真正延后，生产应用 Redis / Horizon。

## 静态前端和 API 不要抢端口

Vue / 管理端构建完是静态文件。Nginx 出静态，API 走另一个域名。同一域名下用 `/api/` 反代也可以，但多个项目同机时，**分域名比分路径更不容易改坏**。

Node 服务（Nuxt、PM2）绑 `127.0.0.1:端口`，外网只打到 Nginx，再 `proxy_pass`。不要把 Node 端口直接暴露公网。

## 部署后还是旧代码

出现过很多次：本地改对了，线上没变。逐项核对：

1. 文件是不是传到了 **正在跑的那台、那个目录**。
2. PHP-FPM 用户能不能读到新文件（有时用 root 写进去，apache / www 读不了）。
3. `php artisan optimize:clear` 要用 **跑 PHP-FPM 的那个用户** 执行，避免再写出 root 文件。
4. OPcache 没刷新时，偶发仍是旧类。

管理后台不要长期裸奔在公网。测试域名加 IP 白名单或 VPN。日志里对 `/manage`、`/.env`、扫描器路径的 200/403，值得看一眼是不是真页面。
