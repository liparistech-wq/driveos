# DriveOS PWA 安装说明（iPad 9）

## 包里有什么
- `index.html` — Dashboard 本体（大时钟/日期、手动天气、Organic Maps 入口、Apple Music 入口、GPS 车速、在线/离线状态）
- `manifest.webmanifest` — 告诉 iPadOS 这是独立 App（standalone、无地址栏、横屏）
- `sw.js` — 离线缓存，装好后断网也能打开
- `icons/` — 主屏幕图标（180 / 192 / 512）

## 为什么不能只用本地文件
iPadOS 只对通过 **HTTPS 网站**打开的页面提供「添加到主屏幕 → 独立全屏 App」。
本地 HTML 文件在「文件」App 里打开只能进浏览器预览，分享菜单里没有 Safari，
也变不成独立 App。所以需要先把这个包放到一个 HTTPS 静态托管上，**只在安装时联网一次**，
装好后日常使用完全离线。

## 方案 A：GitHub Pages（免费，推荐）
1. 登录 github.com，新建一个公开仓库，例如 `driveos`。
2. 把本包里的全部文件（index.html、manifest.webmanifest、sw.js、icons 文件夹）
   上传到仓库根目录（Add file → Upload files）。
3. 仓库 Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`、目录 `/ (root)`，保存。
4. 等 1–2 分钟，得到地址：`https://你的用户名.github.io/driveos/`

## 方案 B：Netlify Drop（不用注册也能先试）
1. 电脑上打开 app.netlify.com/drop，把整个 `driveos-pwa` 文件夹拖进去。
2. 得到一个 `https://随机名.netlify.app` 地址。
（未注册时站点是临时的，长期用建议注册免费账号认领。）

## 在 iPad 上安装（两种方案相同）
1. iPad 横屏，用 **Safari** 打开上面的 HTTPS 地址（不要用 Edge 添加，独立模式以 Safari 为准）。
2. 先确认 Dashboard 显示正常，点一下导航卡片，确认能跳进 Organic Maps。
3. 点 Safari 的「分享」按钮 →「添加到主屏幕」。
   - iPadOS 26 会有「作为 Web App 打开 / Open as Web App」开关，保持打开。
   - 名称保持 DriveOS，点「添加」。
4. 回主屏幕，点 DriveOS 图标启动 —— 应该全屏、无地址栏。
5. 离线测试：开飞行模式（或关 Wi-Fi），杀掉 DriveOS 再从主屏幕打开，
   时钟应正常走；导航跳 Organic Maps 用已下载的离线地图。

## iPad 设置（MDM 已移除后）
- 设置 → 显示与亮度 → 自动锁定 → 永不
- 设置 → 显示与亮度 → 深色模式开，亮度按车内光线调
- Organic Maps 里提前下载好 Québec / Ontario 离线地图
- 车速：点 Dashboard 右下角车速卡片，首次会请求定位权限，允许后显示 GPS 车速（离线可用）

## 已知限制
- 天气是手动输入（点天气区域修改），保存在本机，不联网更新。
- 电池百分比：iPad Safari 不向网页提供，界面只提示看状态栏。
- 音乐卡片只负责打开 Apple Music，不能在 Dashboard 里控制播放。
- 更新 Dashboard 后，iPad 上可能要联网打开一次才会刷新缓存（sw.js 里改 CACHE 版本号可强制更新）。
