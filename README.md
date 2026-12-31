# What an AI Can Do

基于 Vite 和 Vue 3 的项目初始化。当前首页仅显示占位标题，不包含具体玩法、游戏引擎或其他业务依赖。

## 环境要求

- Node.js 版本需满足 `^20.19.0 || >=22.12.0`
- 使用 npm 安装依赖

当前验证环境：Node.js `v24.16.0`、npm `11.13.0`。

## 安装依赖

在项目根目录执行：

```bash
npm install
```

安装完成后会生成或更新 `package-lock.json`。

## 启动开发服务器

```bash
npm run dev
```

按终端显示的地址打开页面，默认地址为 <http://localhost:5173/What-an-ai-can-do/>。首页应显示标题“What an AI Can Do”。

## 构建生产版本

```bash
npm run build
```

构建产物输出到 `dist/`。如需本地预览构建结果，可执行：

```bash
npm run preview
```

## 项目结构

```text
.
├── docs/               项目文档
├── .github/workflows/  GitHub Actions 工作流
├── public/
│   └── assets/         静态素材
├── src/                Vue 源码
├── index.html          页面入口
├── package.json        项目配置与脚本
├── package-lock.json   依赖锁文件
├── vite.config.js      Vite 配置
└── README.md           项目说明
```

## 验证记录

项目初始化阶段实际执行过的安装、开发服务器和构建检查，见 [docs/verification.md](docs/verification.md)。
