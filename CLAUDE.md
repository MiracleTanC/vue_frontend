# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

这是一个基于 Vue 3 + Vite 的**商城后台管理系统**（shop-admin），用于管理电商平台的商品、订单、用户、权限等核心业务。

## 技术栈

| 类别 | 技术 |
|------|------|
| 前端框架 | Vue 3 (Composition API, `<script setup>`) |
| 构建工具 | Vite 3 |
| UI 组件库 | Element Plus |
| 状态管理 | Vuex 4 |
| 路由 | Vue Router 4 (hash 模式) |
| CSS 方案 | WindiCSS (原子化 CSS) |
| HTTP 客户端 | Axios |
| 图表 | ECharts |
| 富文本编辑器 | TinyMCE |
| 工具库 | @vueuse/core |

## 常用命令

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 构建生产版本
npm run build

# 预览生产构建
npm run preview
```

## 项目结构

```
src/
├── api/              # API 接口定义（按业务模块划分）
├── assets/           # 静态资源
├── components/       # 通用组件（图库选择、商品选择、SKU选择、富文本编辑器等）
├── composables/      # 组合式函数（auth、util、useCommon、useSku、useManager、useTabList）
├── directives/       # 自定义指令（权限指令 v-permission）
├── layouts/          # 布局组件
│   └── components/   # FHeader、FMenu、FTagList
├── pages/            # 页面组件（按业务模块划分）
├── router/           # 路由配置（静态路由 + 动态路由）
├── store/            # Vuex 状态管理
├── axios.js          # Axios 实例配置（拦截器）
├── permission.js     # 路由守卫（登录验证、动态路由注入）
└── main.js           # 应用入口
```

## 核心架构

### 动态路由与权限控制

1. **静态路由**：登录页、404页、管理员布局
2. **动态路由**：根据用户权限从后端获取菜单后动态注入
3. **权限指令**：`v-permission="['getStatistics3,GET']"` 控制元素显示
4. **路由守卫**：`permission.js` 处理登录验证、获取用户信息、动态添加路由

### 认证机制

- Token 存储在 Cookie 中（`admin-token`）
- Axios 请求拦截器自动在 header 中添加 token
- 响应拦截器处理 token 失效自动登出

### API 代理配置

开发环境通过 Vite proxy 代理到后端：
```
/api → http://ceshi13.dishait.cn
```

## 业务模块

| 模块 | 路径 | 功能 |
|------|------|------|
| 首页仪表盘 | `/` | 统计数据、图表、快捷入口 |
| 商品管理 | `/goods/list` | 商品CRUD、上下架、SKU配置、轮播图 |
| 分类管理 | `/category/list` | 商品分类管理 |
| 用户管理 | `/user/list` | 用户列表、状态管理 |
| 订单管理 | `/order/list` | 订单列表、发货、退款、导出Excel |
| 评价管理 | `/comment/list` | 商品评价管理 |
| 图库管理 | `/image/list` | 图片上传分类管理 |
| 公告管理 | `/notice/list` | 系统公告 |
| 优惠券管理 | `/coupon/list` | 优惠券配置 |
| 管理员管理 | `/manager/list` | 后台管理员账号 |
| 菜单权限 | `/access/list` | 菜单权限配置 |
| 角色管理 | `/role/list` | 角色定义、权限分配 |
| 规格管理 | `/skus/list` | 商品规格模板 |
| 会员等级 | `/level/list` | 会员体系配置 |
| 基硎配置 | `/setting/base` | 系统基础设置 |
| 支付设置 | `/setting/buy` | 支付方式配置 |
| 物流设置 | `/setting/ship` | 物流配送配置 |
| 分销员管理 | `/distribution/index` | 分销员列表 |
| 分销设置 | `/distribution/setting` | 分销规则配置 |

## 关键文件说明

- **`src/router/index.js`**: 定义静态路由和动态路由映射，`addRoutes()` 函数根据菜单动态注入路由
- **`src/store/index.js`**: 用户状态、侧边栏状态、菜单、权限列表
- **`src/axios.js`**: Axios 实例，请求/响应拦截器
- **`src/permission.js`**: 全局路由守卫，处理登录验证和权限
- **`src/composables/util.js`**: 工具函数（toast、modal、queryParams、SKU排列算法等）
- **`src/composables/auth.js`**: Token 的 Cookie 操作

## 开发注意事项

1. 路径别名 `~` 指向 `src/` 目录
2. 页面使用 keep-alive 缓存（最大10个）
3. 权限控制通过 `v-permission` 指令和动态路由双重保障
4. API 接口统一在 `src/api/` 目录下按模块定义
5. 通用组件在 `src/components/` 目录
