# Spring Security Demo

这是一个使用 Spring Boot 3.2.0 和 Spring Security 的演示项目。

## 功能特性

- GET /api/hello - 需要身份验证的 Hello World API
- POST /api/login - 用户名密码登录 API

## 默认用户凭据

- 用户名: `测试`
- 密码: `123456`

## 运行项目

1. 克隆项目
2. 使用 Maven 构建: `mvn clean install`
3. 运行: `mvn spring-boot:run`

## API 使用示例

### 1. 登录
```bash
curl -X POST "http://localhost:8080/api/login" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=测试&password=123456"