# 餐饮外卖无人自助小程序

一个基于 uni-app 开发的跨平台商城小程序，支持点餐、外卖、订单管理等完整电商功能，同时支持无人门店、自助棋牌、自习室等多种业务场景。

## 项目展示

项目截图和演示图片位于 `docs/images/` 目录下。


## 功能特性

- **点餐系统** - 支持自提和外卖两种模式
- **扫码点餐** - 快速扫码，便捷点餐体验
- **订单管理** - 完整的订单查看、跟踪和管理功能
- **无人门店** - 支持无人值守门店的扫码开门、自助购物、自动结算
- **自助棋牌** - 棋牌室包间预订、计时计费、自助开锁管理
- **自习室** - 自习室座位预订、时段管理、自助签到签退
- **个人中心** - 用户信息、会员中心、签到系统
- **充值中心** - 账户充值、余额管理
- **会员系统** - VIP会员权益、积分系统
- **地址管理** - 收货地址的增删改查
- **优惠券** - 优惠券领取和使用
- **多平台支持** - 一套代码，多端运行

## 技术栈

- **框架**: [uni-app](https://uniapp.dcloud.net.cn/) 3.0+
- **前端框架**: Vue 3 + TypeScript
- **构建工具**: Vite 5.2
- **国际化**: vue-i18n 9.1+
- **开发语言**: TypeScript 4.9+

## 支持平台

- 微信小程序
- H5
- 支付宝小程序
- 百度小程序
- 字节跳动小程序
- QQ小程序
- 快手小程序
- 京东小程序
- 更多平台...

## 快速开始

### 环境要求

- Node.js >= 14.0.0
- npm >= 6.0.0 或 yarn >= 1.0.0

### 安装依赖

```bash
npm install
# 或
yarn install
```

### 开发运行

#### 微信小程序

```bash
npm run dev:mp-weixin
```

使用微信开发者工具打开 `dist/dev/mp-weixin` 目录。

#### H5

```bash
npm run dev:h5
```

访问 http://localhost:5173

#### 其他平台

```bash
# 支付宝小程序
npm run dev:mp-alipay

# 百度小程序
npm run dev:mp-baidu

# 字节跳动小程序
npm run dev:mp-toutiao

# QQ小程序
npm run dev:mp-qq
```

### 生产构建

```bash
# 微信小程序
npm run build:mp-weixin

# H5
npm run build:h5

# 其他平台类似
```

## 项目结构

```
商城小程序/
├── src/                    # 源代码目录
│   ├── pages/             # 页面目录
│   │   ├── index/         # 首页
│   │   ├── order/         # 点餐页
│   │   ├── scan/          # 扫码点餐
│   │   ├── orders/        # 订单列表
│   │   ├── mine/          # 个人中心
│   │   ├── address/       # 地址管理
│   │   ├── recharge/      # 充值中心
│   │   ├── sign-in/       # 签到中心
│   │   └── vip/           # 会员中心
│   ├── components/        # 组件目录
│   │   ├── TabBar/        # 底部导航栏
│   │   └── SpecModal/     # 规格选择弹窗
│   ├── static/            # 静态资源
│   ├── App.vue            # 应用入口
│   ├── main.ts            # 主入口文件
│   ├── pages.json         # 页面配置
│   └── manifest.json      # 应用配置
├── dist/                  # 构建输出目录
├── node_modules/          # 依赖包
├── package.json           # 项目配置
├── vite.config.ts         # Vite 配置
├── tsconfig.json          # TypeScript 配置
└── README.md              # 项目说明
```

## 核心功能说明

### 首页
- 服务类型选择（自提/外卖）
- 会员中心、充值、优惠券快捷入口
- 用户登录/注册入口

### 点餐
- 商品浏览和分类
- 商品规格选择
- 购物车管理
- 订单提交

### 扫码点餐
- 二维码/条码扫描
- 扫码历史记录
- 扫码结果处理

### 订单管理
- 订单列表查看
- 订单详情
- 订单状态跟踪

### 个人中心
- 用户信息管理
- 订单管理入口
- 地址管理
- 会员中心
- 充值中心
- 签到中心

### 无人门店
- 扫码开门功能
- 商品自助选购
- 自动结算支付
- 门店状态管理

### 自助棋牌
- 包间在线预订
- 计时计费系统
- 自助开锁管理
- 订单记录查询

### 自习室
- 座位在线预订
- 时段选择管理
- 自助签到签退
- 使用记录查询

## 开发指南

### 代码规范

- 使用 TypeScript 进行类型检查
- 遵循 Vue 3 Composition API 规范
- 组件命名采用 PascalCase
- 文件命名采用 kebab-case

### 类型检查

```bash
npm run type-check
```

### 添加新页面

1. 在 `src/pages/` 目录下创建新页面
2. 在 `src/pages.json` 中注册页面路由
3. 如需添加到 TabBar，在 `src/components/TabBar/` 中配置

## 配置说明

### 修改应用信息

编辑 `src/manifest.json` 文件，配置应用名称、AppID 等信息。

### 修改页面标题

编辑 `src/pages.json` 文件，修改各页面的 `navigationBarTitleText`。

### 环境变量

可在 `vite.config.ts` 中配置开发服务器端口等选项。

## 贡献指南

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

## 致谢

- [uni-app](https://uniapp.dcloud.net.cn/) - 跨平台应用开发框架
- [Vue.js](https://vuejs.org/) - 渐进式 JavaScript 框架
- [Vite](https://vitejs.dev/) - 下一代前端构建工具

## 联系方式

如有问题或建议，欢迎通过以下方式联系：

- 提交 [Issue](https://github.com/your-username/商城小程序/issues)
- 发送邮件反馈问题或建议

### 交流群

欢迎加入我们的交流群，一起讨论技术问题和项目改进：

- **微信群**：扫描下方二维码加入（如需要，请替换为实际二维码图片）
- **QQ群**：群号 XXXXXX（如需要，请替换为实际群号）

---

如果这个项目对你有帮助，欢迎 Star 支持！
