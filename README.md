# spring-demo 测试项目说明

这是一个基于 **Spring Boot** 的轻量测试项目，当前用于演示最基础的 Web 接口与实体类结构。

## 项目结构观察

```text
src
├── main
│   ├── java/com/ygx/springdemo
│   │   ├── SpringDemoApplication.java   # 应用启动类
│   │   ├── controller
│   │   │   └── HelloController.java     # 示例接口控制器
│   │   └── entity
│   │       └── User.java                # 新增实体类
│   └── resources
│       └── application.properties       # 应用配置
└── test
    └── java/com/ygx/springdemo
        └── SpringDemoApplicationTests.java
```

## 已有能力

- `GET /hello`：返回字符串 `hello`，用于基础连通性验证。

## 新增实体类说明

新增 `User` 实体类（`com.ygx.springdemo.entity.User`），用于表示系统中的用户对象。

字段如下：

- `id`：用户 ID（`Long`）
- `username`：用户名（`String`）
- `email`：邮箱（`String`）

当前实体类以 Java Bean 形式实现，包含：

- 无参构造方法
- 全参构造方法
- Getter / Setter
- `toString()`

后续可在此基础上继续扩展：

- 接入 JPA 注解并映射数据库表
- 增加参数校验注解
- 结合 Controller/Service/Repository 完成完整业务链路
