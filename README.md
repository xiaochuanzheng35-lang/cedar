# cedar

TMach 系统的前端模块 **Cedar**（原仓库名 `cedar2019vue`）。Vue 2 + View Design 实现的设备、作业、看板、用户与系统管理界面，构建产物是由 Nginx 托管的静态站点。

## 模块地图

| 仓库 | 角色 |
|---|---|
| **cedar（本仓库）** | 前端 · Cedar 管理端（Vue 2） |
| [cypress](https://github.com/xiaochuanzheng35-lang/cypress) | 前端 · Cypress 作业编辑端（Vue） |
| [reef](https://github.com/xiaochuanzheng35-lang/reef) | 后端 · 逻辑控制中心（Django + PostgreSQL） |
| [coral](https://github.com/xiaochuanzheng35-lang/coral) | 机器人端 · 控制模块（Flask） |
| [coral-ocr](https://github.com/xiaochuanzheng35-lang/coral-ocr) | OCR 识别服务（PyTorch） |
| [ocr-db](https://github.com/xiaochuanzheng35-lang/ocr-db) | OCR 模型与推理库（ONNX / ncnn） |
| [wavecut](https://github.com/xiaochuanzheng35-lang/wavecut) | 部署编排（docker-compose） |

## 技术栈

- Vue 2.6 · vue-router 3 · Vue CLI 3（babel / less），未使用 vuex
- View Design（iView 4）、Bootstrap 4、jQuery、ECharts 4、lodash、axios（含 axios-middleware）
- vue-i18n 中英文：`src/locale/lang/zh.js`、`en.js`

## 目录结构

```
public/              静态资源；public/ip.js 由部署脚本生成（已 gitignore）
src/
  main.js            入口（sessionStorage / localStorage token 处理）
  router.js          路由与登录守卫
  views/             页面：Login、Home、DeviceManagement、JobManagement、RdsManagement、
                     TboardManagement、UserManagement、Setting、SystemUpgrade、CleanCenter 等
  components/        业务组件（CompUserDetail、CompPaneDeviceConfig、CompAppTable 等）
  middleware/        AuthenticationMiddleware（注入 Bearer token）
  locale/lang/       中英文文案
  lib/ static/ theme/
vue.config.js        less javascriptEnabled 等构建配置
```

## 快速开始

```bash
npm install
npm run serve      # 开发服务器，默认 http://localhost:8080
npm run build      # 生产构建，输出 dist/
```

Node 建议 12–14（Vue CLI 3 时代的依赖）。接口地址来自运行时注入的 `public/ip.js`（`REEF_HOST`、`CORAL_HOST`、`INDOOR_HOST`），由部署脚本在目标机写入；本地开发需要自行放置该文件，否则页面拿不到后端地址。

## 部署

- 镜像与 Nginx 配置在 [wavecut](https://github.com/xiaochuanzheng35-lang/wavecut) 的 `cedar/` 目录（`Dockerfile`、`cedar.nginx.conf`），容器 80 端口对外。
- 历史 `.gitlab-ci.yml` 只在 GitLab schedule 中调用 `cedar_deploy.sh`（ssh 到目标机重新 clone/checkout 并写 `public/ip.js`），已迁到 GitHub，CI 待重建。

## 说明

- 本仓库为公开仓库，无硬编码凭据。
- 原 README 只有 Vue CLI 模板说明，已由本文件替换。
