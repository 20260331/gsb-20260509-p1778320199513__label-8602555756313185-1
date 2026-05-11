# 用户管理系统

一个基于 Spring Boot 和 Vue 3 的现代化用户管理系统，支持用户的增删改查及 ID 搜索功能。

## 🛠 技术栈

- **前端**: Vue 3 + Element Plus + Axios + Vite
- **后端**: Spring Boot 3.2.2 + Spring Data JPA + Lombok
- **数据库**: MySQL 8.0
- **容器化**: Docker + Docker Compose

## ✨ 功能特性

- ✅ 用户 ID 搜索（查无此人提示）
- ✅ 用户列表展示
- ✅ 新增用户（表单验证）
- ✅ 编辑用户信息
- ✅ 删除用户（确认提示）
- ✅ 响应式设计（PC + 移动端适配）
- ✅ 全中文界面
- ✅ 数据持久化

## 🚀 启动指南

### 前置要求

- 已安装 Docker Desktop 并启动

### 一键启动

在项目根目录执行以下命令：

```bash
docker compose up --build
```

等待容器构建和启动完成（首次启动约 1-2 分钟）。

## 🔗 服务地址

启动成功后，可通过以下地址访问：

- **前端页面**: http://localhost:3000
- **后端 API**: http://localhost:8080
- **数据库**: localhost:3307 (用户名: root / 密码: root)


## 🧪 初始数据

系统启动时会自动导入以下测试数据：

| ID | 用户名 | 邮箱 |
|----|--------|------|
| 1 | Antigravity | antigravity@example.com |
| 2 | Skywalker | luke@example.com |
| 3 | Vader | darth@example.com |

## 📂 项目结构

```
.
├── backend/              # Spring Boot 后端
│   ├── src/
│   ├── Dockerfile
│   ├── pom.xml
│   └── settings.xml     # Maven 镜像加速
├── frontend/            # Vue 3 前端
│   ├── src/
│   ├── Dockerfile
│   ├── nginx.conf       # Nginx 配置
│   └── package.json
├── docker-compose.yml   # Docker 编排配置
└── README.md
```

## 🎨 界面预览

- **现代化 UI**: 采用 Element Plus 组件库
- **渐变设计**: 按钮、标题采用渐变色设计
- **悬浮效果**: 卡片阴影与毛玻璃效果
- **响应式布局**: 自适应 PC 和移动端

## 🛑 停止服务

在终端按 `Ctrl + C` 停止所有容器。

如需完全清理容器和卷：

```bash
docker compose down -v
```

## ⚙️ 优化说明

- **镜像加速**: 使用阿里云 Maven 镜像和 npmmirror 加速构建
- **多阶段构建**: Docker 分离构建和运行环境，减小镜像体积
- **健康检查**: MySQL 容器配置健康检查，确保后端正确启动
- **数据持久化**: 使用 Docker Volume 保证数据不丢失

## 📄 许可证

MIT License