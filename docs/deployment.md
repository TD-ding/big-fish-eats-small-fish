# 部署与运行

## 环境要求

- 现代浏览器（Chrome 80+、Firefox 80+、Safari 14+、Edge 80+）
- 支持 HTML5 Canvas 和 ES6+

无需安装任何依赖、无需构建步骤。

## 运行方式

### 方式一：直接打开

双击 `index.html` 文件，浏览器即可打开游戏。

### 方式二：本地 HTTP 服务

部分浏览器在 `file://` 协议下可能限制某些功能，推荐使用本地服务器：

```bash
# Python 3
python3 -m http.server 8080

# Node.js (npx)
npx serve .

# PHP
php -S localhost:8080
```

然后访问 `http://localhost:8080/index.html`。

### 方式三：部署到静态托管

将 `index.html` 上传至任意静态文件托管服务即可，例如：

- GitHub Pages
- Vercel
- Netlify
- Cloudflare Pages

无需配置构建命令或环境变量。

## 项目结构

```
big-fish-eats-small-fish/
├── index.html   # 游戏全部代码（HTML + CSS + JS 单文件）
├── docs/        # 项目文档
│   └── deployment.md  # 本文件
└── README.md    # 项目说明
```

## 配置

所有游戏参数集中在 `index.html` 内的 `CFG` 对象中，可直接修改：

| 分类 | 关键参数 | 说明 |
|------|----------|------|
| 碰撞 | `EAT_RATIO` / `DEATH_RATIO` | 吃鱼/被吃的体型比例阈值 |
| 玩家 | `PLAYER_SPEED_BASE` / `PLAYER_SPEED_PER_SIZE` | 移动速度基础值和体型加成 |
| 冲刺 | `DASH_SPEED_MULT` / `DASH_DURATION` / `DASH_COOLDOWN` | 冲刺倍率、持续时间、冷却时间 |
| 连击 | `COMBO_WINDOW` / `COMBO_MAX_MULT` | 连击窗口期、最大连击倍率 |
| 无敌 | `INVINCIBLE_DURATION` | 升级后无敌时间(ms) |
| 难度 | `DIFFICULTY_INTERVAL` / `DIFFICULTY_SPAWN_RATE` | 难度递增间隔和生成速率衰减 |

修改后刷新浏览器即可生效，无需构建。
