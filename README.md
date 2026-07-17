# 医院在线预约挂号系统

一个基于 Vue.js 的医院在线预约挂号前端系统，提供医院、医生、疾病的搜索浏览，以及在线预约挂号、电话咨询等功能。

## 功能特性

### 首页模块
- 轮播图展示
- 推荐医院列表
- 在线问诊医生推荐
- 常见疾病展示
- 健康科普文章

### 医院模块
- 医院列表浏览（支持按地区、等级筛选）
- 医院详情展示
- 医院科室信息

### 医生模块
- 医生列表浏览（支持按科室、医院筛选）
- 医生详情展示（擅长领域、评价等）

### 疾病模块
- 疾病列表浏览
- 疾病详情（症状、治疗方案、相关科室等）

### 文章模块
- 健康科普文章列表
- 文章详情阅读

### 预约挂号
- 在线预约挂号
- 挂号支付

### 电话咨询
- 在线电话咨询预约
- 咨询支付

### 个人中心
- 个人信息管理
- 我的预约记录
- 我的咨询记录
- 我的评价管理
- 我的消息中心
- 我的反馈
- 家庭成员管理

### 关注功能
- 关注医院
- 关注医生
- 关注疾病

### 搜索功能
- 搜索医院
- 搜索医生
- 搜索疾病
- 搜索文章

## 项目结构

```
exp_project/
├── hospital/                    # 前端页面目录
│   ├── index.html              # 首页
│   ├── login.html              # 登录页
│   ├── register.html           # 注册页
│   ├── hospital.html           # 医院列表页
│   ├── hospital-detail.html    # 医院详情页
│   ├── doctor.html             # 医生列表页
│   ├── doctor-detail.html      # 医生详情页
│   ├── disease.html            # 疾病列表页
│   ├── disease-detail.html     # 疾病详情页
│   ├── article.html            # 文章列表页
│   ├── article-detail.html     # 文章详情页
│   ├── reservation.html        # 预约挂号页
│   ├── reservation-pay.html    # 挂号支付页
│   ├── reservation-success.html# 挂号成功页
│   ├── phone-consult.html      # 电话咨询页
│   ├── consult-pay.html        # 咨询支付页
│   ├── consult-success.html    # 咨询成功页
│   ├── personal-info.html      # 个人信息页
│   ├── change-password.html    # 修改密码页
│   ├── my-appointment.html     # 我的预约页
│   ├── my-consult.html         # 我的咨询页
│   ├── my-reviews.html         # 我的评价页
│   ├── my-messages.html        # 我的消息页
│   ├── my-feedback.html        # 我的反馈页
│   ├── family-members.html     # 家庭成员页
│   ├── follow-hospital.html    # 关注医院页
│   ├── follow-doctor.html      # 关注医生页
│   ├── follow-disease.html     # 关注疾病页
│   ├── search.html             # 搜索页
│   ├── search-hospital.html    # 医院搜索结果页
│   ├── search-doctor.html      # 医生搜索结果页
│   ├── search-disease.html     # 疾病搜索结果页
│   ├── search-article.html     # 文章搜索结果页
│   ├── css/
│   │   └── common.css         # 公共样式
│   ├── js/
│   │   ├── vue.js             # Vue.js 框架
│   │   ├── axios-0.18.0.js    # Axios 请求库
│   │   └── auth-interceptor.js# 登录拦截器
│   ├── component/
│   │   ├── Header.vue.js      # 顶部导航组件
│   │   ├── Footer.vue.js      # 页脚组件
│   │   └── Sidebar.vue.js     # 侧边栏组件
│   └── img/                    # 图片资源目录
├── src/
│   └── main/
│       └── java/
│           └── com/
│               └── whut/
│                   └── Main.java  # 后端主程序入口
├── hospital_create_table.sql   # 数据库建表语句
├── hospital_insert_data.sql    # 测试数据插入语句
└── pom.xml                    # Maven 配置文件
```

## 技术栈

### 前端
- **Vue.js** - 前端 MVVM 框架
- **Axios** - HTTP 请求库
- **HTML5/CSS3** - 页面结构与样式
- **JavaScript** - 交互逻辑

### 后端
- **Java** - 后端语言
- **Maven** - 项目构建工具

### 数据库
- **MySQL 5.6+** - 关系型数据库

## 数据库设计

### 主要数据表

| 表名 | 说明 |
|------|------|
| `t_user` | 用户表 |
| `t_hospital` | 医院表 |
| `t_doctor` | 医生表 |
| `t_department` | 科室表 |
| `t_disease` | 疾病表 |
| `t_article` | 健康科普文章表 |
| `t_appointment` | 挂号订单表 |
| `t_consult` | 电话咨询订单表 |
| `t_schedule` | 医生排班表 |
| `t_review` | 评价表 |
| `t_family_member` | 就诊成员表 |
| `t_follow` | 关注表 |
| `t_message` | 消息表 |
| `t_feedback` | 反馈表 |
| `t_payment_flow` | 支付流水表 |
| `t_config` | 系统配置表 |

## 快速开始

### 环境要求

- Node.js (用于本地服务器)
- MySQL 5.6+
- Java 8+
- Maven 3.0+

### 数据库初始化

1. 创建数据库并执行建表语句：
```bash
mysql -u root -p < hospital_create_table.sql
```

2. 插入测试数据：
```bash
mysql -u root -p < hospital_insert_data.sql
```

### 前端运行

使用任意静态文件服务器打开 `hospital` 目录：

```bash
# 方式一：使用 Python
cd hospital
python -m http.server 8080

# 方式二：使用 Node.js
npx serve hospital
```

访问 http://localhost:8080

### 后端运行

```bash
mvn compile exec:java -Dexec.mainClass="com.whut.Main"
```

## 页面说明

| 页面 | 文件 | 说明 |
|------|------|------|
| 首页 | index.html | 系统入口，展示推荐内容 |
| 登录 | login.html | 用户登录 |
| 注册 | register.html | 用户注册 |
| 医院列表 | hospital.html | 浏览所有医院 |
| 医院详情 | hospital-detail.html | 查看医院详细信息 |
| 医生列表 | doctor.html | 浏览所有医生 |
| 医生详情 | doctor-detail.html | 查看医生详细信息 |
| 疾病列表 | disease.html | 浏览常见疾病 |
| 疾病详情 | disease-detail.html | 查看疾病详细信息 |
| 文章列表 | article.html | 浏览健康科普文章 |
| 文章详情 | article-detail.html | 查看文章内容 |
| 预约挂号 | reservation.html | 在线预约挂号 |
| 挂号支付 | reservation-pay.html | 支付挂号费用 |
| 电话咨询 | phone-consult.html | 在线电话咨询 |
| 咨询支付 | consult-pay.html | 支付咨询费用 |
| 个人中心 | personal-info.html | 管理个人信息 |
| 我的预约 | my-appointment.html | 查看预约记录 |
| 我的咨询 | my-consult.html | 查看咨询记录 |
| 我的评价 | my-reviews.html | 管理评价 |
| 我的消息 | my-messages.html | 查看系统消息 |
| 我的反馈 | my-feedback.html | 提交反馈 |

## 注意事项

1. 本项目为前端演示项目，后端 API 需要自行实现
2. 数据库连接配置需要根据实际情况修改
3. 图片资源位于 `hospital/img/` 目录
4. 使用 Vue.js 组件化开发，组件位于 `hospital/component/` 目录

## 开发说明

### Vue 组件

- **Header.vue.js** - 顶部导航栏组件，包含 Logo 和导航菜单
- **Footer.vue.js** - 页脚组件，包含网站信息和链接
- **Sidebar.vue.js** - 侧边栏组件，用于搜索结果页的筛选

### 样式说明

- 主色调：蓝色 (#1e88e5)
- 响应式布局：使用 CSS Grid 实现
- 公共样式：`css/common.css`

## License

本项目仅供学习使用。
