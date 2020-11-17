# Spring Security + JWT 构建安全验证

## 功能点概述
1. 实现登录和注册接口
2. 用户信息验证成功后，生成 jwt（Json web token）,并返回给客户端。
3. 控制 jwt 生命周期，配置 Spring security 以实现在无有效 JWT token 验证情况下访问特定资源时抛出401未授权错误
4. 通过配置 Spring security 来限制特定资源的访问权限，例如：登录，注册及所有静态资源是完全开放的，其他特定资源只对特定登录用户开放。
5. 配置基于角色的授权机制来保护服务器资源。

## 配置 Spring Security

## 创建过滤器

## 登陆注册接口

