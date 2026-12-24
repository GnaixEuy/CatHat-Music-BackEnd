<div align="center">

# 猫猫头音乐 · 后端

猫猫头音乐的接口服务，提供用户、歌曲、歌手、歌单、专辑管理和腾讯云 COS 文件上传。

![Java](https://img.shields.io/badge/Java-11-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.6.3-6DB33F?logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?logo=springsecurity&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)


</div>

> [!NOTE]
> 这是 2022 年的个人学习项目，已停止开发，部分功能没有做完，不要直接用于生产环境。

## 相关仓库

| 仓库 | 说明 |
| --- | --- |
| **CatHat-Music-BackEnd**（本仓库） | 后端：Spring Boot 接口服务 |
| [CatHat-Music-FrontEnd-admin](https://github.com/GnaixEuy/CatHat-Music-FrontEnd-admin) | 管理端：Vue 3 + Quasar 后台 |
| [CatHat-Music-FrontEnd-mp](https://github.com/GnaixEuy/CatHat-Music-FrontEnd-mp) | 小程序：微信小程序客户端 |
| [CatHat-Music-FrontEnd-APP](https://github.com/GnaixEuy/CatHat-Music-FrontEnd-APP) | APP：Flutter 客户端 |

## 功能

| 模块 | 路径 | 内容 |
| --- | --- | --- |
| 登录 | `/tokens` | 用户名密码换取 JWT，有效期 24 小时 |
| 用户 | `/users` | 分页查询、新增、修改、删除、当前用户 |
| 歌曲 | `/musics` | 新增、修改、按名称搜索、上架、下架 |
| 歌手 | `/artists` | 新增、修改、分页查询、推荐和取消推荐 |
| 歌单 | `/playlists` | 新增、详情、分页查询、推荐、设为特色歌单 |
| 专辑 | `/albums` | 修改、删除、分页查询、推荐（新增有问题，见[已知问题](#已知问题)） |
| 文件 | `/files` | 获取 COS 临时密钥、确认上传完成 |
| 站点设置 | `/settings/site` | 返回 COS 存储桶和地域 |
| 微信 | `/weixin/auth_url` | 生成公众号网页授权地址 |

登录、站点设置和歌单查询不需要令牌，其余接口需要在请求头带上 `Authorization: Bearer <token>`，大部分管理操作还要求 `ROLE_ADMIN` 角色。

## 技术栈

- Spring Boot 2.6.3、Spring Security、Spring Data JPA
- MySQL、Flyway（启动时自动建表）
- MapStruct、Lombok、KSUID 主键
- java-jwt、腾讯云 COS SDK、WxJava
- Springfox 3（Swagger UI）

## 运行项目

**环境要求**：JDK 11 或 17、MySQL。JDK 21 及以上无法编译，因为项目使用的 Lombok 版本较旧。

1. 克隆项目

   ```bash
   git clone https://github.com/GnaixEuy/CatHat-Music-BackEnd.git && cd CatHat-Music-BackEnd
   ```

2. 创建空数据库

   ```sql
   CREATE DATABASE `cathat-music` DEFAULT CHARACTER SET utf8mb4;
   ```

3. 复制配置模板，按[配置说明](#配置说明)填写 `.env.dev`。这个文件已被 Git 忽略

   ```bash
   cp .env .env.dev
   ```

4. 启动

   ```bash
   SPRING_JPA_OPEN_IN_VIEW=true sh mvnw spring-boot:run
   ```

   `SPRING_JPA_OPEN_IN_VIEW=true` 不能省略，否则有数据后歌曲和歌单接口会报 500，原因见[已知问题](#已知问题)。

启动后可以打开 `http://localhost:8080/swagger-ui/index.html` 查看接口文档。初始管理员有 `admin` 和 `admin22`，密码都是 `dddddd`，仅供本地开发使用。

## 配置说明

| 变量 | 说明 |
| --- | --- |
| `MYSQL_HOST`、`MYSQL_PORT` | MySQL 地址和端口 |
| `MYSQL_USER_NAME`、`MYSQL_PASSWORD` | MySQL 账号和密码 |
| `DATABASE_NAME` | 数据库名，默认 `cathat-music` |
| `APPLICATION_PORT` | 后端端口。模板默认 `80`，建议改成 `8080`，小程序和 APP 固定访问这个端口 |
| `COS_SECRET_ID`、`COS_SECRET_KEY`、`COS_BUCKET`、`COS_REGION` | 腾讯云 COS 配置。新增歌曲、歌手、歌单都要先上传文件，不填就无法新增 |
| `MP_APP_ID`、`MP_APP_SECRET` | 微信公众号配置，只用于生成授权地址，可以留空 |

## 项目结构

```text
src/main
├── java/cn/limitless/cathatmusic
│   ├── config        # 安全、跨域、Swagger、微信配置
│   ├── controller    # 接口
│   ├── dto / vo      # 请求、传输和返回对象
│   ├── entity        # JPA 实体
│   ├── enums         # 状态和类型枚举
│   ├── exception     # 业务异常
│   ├── filter        # JWT 校验
│   ├── handler       # 全局异常处理
│   ├── mapper        # MapStruct 转换
│   ├── repository    # 数据访问和动态查询条件
│   ├── service       # 业务逻辑
│   └── utils         # 文件类型判断、KSUID 生成
└── resources
    └── db/migration  # Flyway 脚本
```

## 已知问题

- 实体改为懒加载后，默认配置下只要有数据，歌曲列表、歌单列表和歌单详情就会报 500。启动时开启 `open-in-view` 可以绕过
- 新增专辑会报错：没有设置默认状态，数据库不允许 `status` 为空
- 没有修改歌单的接口，也不能通过接口往歌单里添加歌曲
- 用户列表页码从 0 开始，其他列表从 1 开始，管理端因此看不到第一页用户
- 业务报错时会把完整的调用栈返回给前端
- JWT 签名密钥写死在代码里，部署前必须更换
- 单元测试 12 个中有 8 个失败，原因是每个用例都重复创建同名用户
