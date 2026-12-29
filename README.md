# 校园闲置商品交易平台

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/51807) · [GitHub](https://github.com/ouyangxiaobai/campus-xzwp-jsp) · [Gitee](https://gitee.com/asdfasdasdfe/campus-xzwp-jsp)

平台支持校园闲置商品展示、分类浏览和后台信息维护。MainCtrl 分发业务请求，CommDAO 负责数据访问，PageManager 处理列表分页。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 校园交易首页

![校园交易首页](docs/1.png)

### 商品浏览

![商品浏览](docs/2.png)

### 后台入口

![后台入口](docs/3.png)

### 商品信息编辑

![商品信息编辑](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 12 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE xzwp CHARACTER SET utf8mb4;
USE xzwp;
SOURCE schema.sql;
~~~

## 部署应用

使用 JDK 8，将 src 设为源码及资源目录，WebContent 设为 Web 根目录。按依赖清单补齐类库后部署到 Tomcat 8.5。 核对 [数据库属性](src/dbconnection.properties) 与 [CommDAO](src/dao/CommDAO.java) 中的连接地址，为 Tomcat 设置 DB_USERNAME 和 DB_PASSWORD。站点入口为 index.jsp。

建议使用隔离的 JDK 8、Tomcat 8.5 和 MySQL 5.7 环境。按文末清单补齐有权使用的依赖，将业务依赖放入 WEB-INF/lib。Servlet 和 JSP API 由容器提供。

若 Tomcat 使用 8080 端口，部署上下文设为 `/secondhand`，访问 `http://localhost:8080/secondhand/`。
请勿将本机数据库口令提交到仓库。

## 功能检查

用虚构账号发布一本闲置教材，添加自有图片与价格。按分类找到该条目，再测试修改与下架。

## 原工程依赖清单

下列文件名从原工程提取，仅用于定位依赖，不包含二进制文件。旧工程可能同时保留同一组件的多个版本，部署前请核对兼容性。

~~~text
commons-collections-2.1.1.jar
commons-dbcp.jar
commons-fileupload-1.2.1.jar
commons-io-1.3.2.jar
commons-pool.jar
jtds-1.2.5.jar
jxl.jar
mysql-connector-java-8.0.11.jar
sqljdbc4.jar
~~~

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
