# springboot-basic-maven-web-demo
Spring Boot 基础 Maven 测试项目，主要学习 pom.xml 配置、Git/GitHub 关联等基础操作。
README.md线上创建

与springboot-basic-maven-demo相同都是线上创建，只是web demo添加了spring web依赖。但因为项目packaging都选用了war方式，而不是默认的jar方式，所以会让Spring Initializr自动把spring-boot-starter-web拆解成webmvc+tomcat等独立依赖，所以无论是否勾选Spring Web，最终pom里都看不到spring-boot-starter-web，但会有webmvc。

这是在线生成器的一个小逻辑：只要选择 WAR 打包，无论是否勾选 Spring Web，生成器都会默认引入 Web 核心的 webmvc 依赖（因为 WAR 项目几乎都是 Web 项目，生成器会兜底），所以你看到两个项目的 pom 里都有 webmvc，且都没有 web 组合包。

## 项目环境
- JDK：21
- Spring Boot：4.0.3
- Maven：3.9.12

## 运行方式
```bash
# 本地运行
mvn spring-boot:run
