# 打地鼠游戏 - 微信小程序

这是一个完整的打地鼠游戏微信小程序项目，包含游戏本身和素材管理后台。

## 项目结构

```
├── miniprogram/          # 微信小程序代码
│   ├── app.js           # 小程序入口
│   ├── app.json         # 小程序配置
│   ├── app.wxss         # 全局样式
│   └── pages/           # 页面目录
│       ├── index/       # 首页
│       └── game/        # 游戏页面
├── backend/             # 后端服务（NestJS）
│   └── src/modules/assets/  # 素材管理模块
└── admin/               # 管理后台前端
    └── index.html       # 管理界面
```

## 功能特性

### 游戏功能
- ✅ 经典打地鼠玩法
- ✅ 计分系统
- ✅ 等级系统（随时间提升难度）
- ✅ 倒计时功能
- ✅ 游戏结束统计

### 后台管理
- ✅ 素材上传（图片、音频）
- ✅ 实时配置更新
- ✅ 拖拽上传支持
- ✅ 配置查看

## 快速开始

### 1. 启动后端服务

```bash
cd backend
npm install
npm run start:dev
```

后端服务将在 `http://localhost:3000` 启动。

### 2. 打开管理后台

在浏览器中打开 `admin/index.html`，或者通过后端服务访问：

```
http://localhost:3000/admin/index.html
```

### 3. 配置微信小程序

1. 使用微信开发者工具打开 `miniprogram` 目录
2. 在 `app.js` 中修改 `apiBaseUrl` 为你的后端地址
3. 在 `project.config.json` 中配置你的 AppID

### 4. 上传素材

在管理后台中：
1. 选择素材类型（地洞、地鼠、锤子、背景、音效等）
2. 点击上传区域或拖拽文件上传
3. 上传后配置会自动更新

### 5. 运行小程序

在微信开发者工具中：
1. 点击"编译"
2. 在模拟器中测试游戏
3. 小程序会自动从后端加载最新的素材配置

## API 接口

### 获取素材配置
```
GET /api/assets/config
```

### 上传素材
```
POST /api/assets/upload
Content-Type: multipart/form-data

参数:
- file: 文件
- type: 素材类型 (hole/mole/hammer/bg/hit/miss)
```

### 更新配置
```
POST /api/assets/config
Content-Type: application/json

{
  "holeImage": "/uploads/game-assets/xxx.png",
  ...
}
```

## 素材说明

### 图片素材
- **地洞图片** (hole): 建议尺寸 200x200px，PNG格式，透明背景
- **地鼠图片** (mole): 建议尺寸 160x160px，PNG格式，透明背景
- **锤子图片** (hammer): 建议尺寸 100x100px，PNG格式
- **背景图片** (bg): 建议尺寸 750x1334px（小程序标准尺寸）

### 音频素材
- **击中音效** (hit): MP3格式，建议时长1-2秒
- **未击中音效** (miss): MP3格式，建议时长1-2秒

## 注意事项

1. **跨域问题**: 小程序需要配置服务器域名白名单
2. **HTTPS要求**: 生产环境需要使用HTTPS
3. **文件大小**: 单个文件最大10MB
4. **默认素材**: 首次运行需要上传素材，否则使用默认路径

## 开发建议

1. 使用微信开发者工具的"不校验合法域名"选项进行开发测试
2. 素材上传后，小程序需要重新加载配置（可以添加下拉刷新功能）
3. 建议使用CDN存储素材文件以提高加载速度

## 扩展功能

可以进一步添加：
- 用户排行榜
- 游戏成就系统
- 更多游戏模式
- 音效开关
- 难度选择

