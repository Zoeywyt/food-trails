# 食迹地图 · Food Trails

把想去的餐饮或景点收藏起来，去过后按次记录点单、路线、感想和照片。地图标记区分类别及想去/去过状态。

- [网页版](https://food-trails-cwz-2026.courteousring34.chatgpt.site)
- [完整源码 ZIP](food-trails-source.zip)
- [下载 Windows EXE](https://github.com/Zoeywyt/food-trails/releases/download/v0.1.0/FoodTrails.exe)

## 使用方式

1. 选择城市，搜索店铺或景点，在结果中添加到心愿单或标记已去过；也可手动添加地点。
2. 从心愿单打开地点，点击“去过了，记第一次到访”，比较原先期待与实际体验。以后可继续记录每次到访。
3. 餐饮记录必点清单、点单、味道；景点记录想做的事与实际路线。每次到访最多添加 3 张照片，点击缩略图设为封面。
4. “完整记录”按时间线查看与编辑；“城市食光回顾”按月查看地点、照片和感想。
5. 网页点击“导出备份”保存 JSON，桌面版点击“导入备份”迁入地点、到访和照片。首次打开只有少量示例地点。

## Windows EXE

从 [v0.1.0 发布页](https://github.com/Zoeywyt/food-trails/releases/tag/v0.1.0) 下载 FoodTrails.exe，双击运行。需要 Windows 10/11 与 Microsoft Edge WebView2 Runtime。数据在 %LOCALAPPDATA%\FoodTrails\webview，与 EXE 分离；更新时替换 EXE 即可。网页浏览器数据不会自动进入桌面版，请使用上述 JSON 备份。

自行构建：下载[源码 ZIP](food-trails-source.zip)，Windows 安装 Python 3.10+，解压后运行 desktop/build-windows.bat，生成 desktop/dist/FoodTrails.exe。

## 高德地图 API Key 配置

1. 按[高德官方《创建应用和 Key》教程](https://lbs.amap.com/api/webservice/create-project-and-key)登录或注册开发者账号。在控制台进入“应用管理”→“创建新应用”，选择该应用并点“添加 Key”，**服务平台选择 Web 服务**，然后复制 Key。程序调用地点搜索、行政区查询和静态地图，不使用 Web端（JS API）Key。
2. 桌面版：首次启动在弹窗粘贴 Key，之后存于本机 %LOCALAPPDATA%\FoodTrails\amap-key.txt。也可修改该文件中的一行 Key 并重启，或设置环境变量 AMAP_WEB_SERVICE_KEY。取消输入仍可查看、编辑和导入记录，地图和在线搜索需要 Key。
3. 自行部署网页版：在 Worker 运行环境添加名为 AMAP_WEB_SERVICE_KEY 的 Secret，值为 Web 服务 Key。当前在线站点已配置。不要把 Key 写入 GitHub、HTML 或 Actions。
4. 若启用高德 IP 白名单，桌面版需允许本机出口 IP，网页版需允许服务端出口 IP；按高德控制台的规则设置。

## 源码与测试

[源码 ZIP](food-trails-source.zip) 内有 dist/index.html 网页、worker/index.js 高德代理、scripts/build.mjs 构建脚本、desktop/main.py 本地桌面服务及 tests/。用 node scripts/build.mjs 构建网页 Worker，用 node --test tests/*.mjs 运行测试。Windows 构建在 .github/workflows/windows-build.yml。源码与 EXE 不含你的 Key 或私人记录。
