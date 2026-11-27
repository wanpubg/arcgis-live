# GIS Live Pro

在 ArcGIS Pro 里告诉 AI 你想做什么，GIS Live 会调用工具完成制图或空间分析。你可以在原生地图窗口看到变化，也可以在对话面板查看实际执行的工具和结果。

**[下载最新版安装包](https://github.com/wanpubg/arcgis-live/releases/latest)** · [查看版本更新](https://github.com/wanpubg/arcgis-live/releases)

## 可以做什么

- 制作站点分布图、地形图和双面板专题图。
- 执行缓冲区、裁剪等空间分析。
- 检查图例、比例尺、指北针和经纬度标注，导出 PNG 或 PDF。

## 安装与使用

1. 准备 Windows x64 和已授权的 ArcGIS Pro 3.4.x。
2. 从 Releases 下载 `GIS-Live-Pro-*-Setup.exe`，保存工程并关闭 Pro，然后运行安装器。
3. 重新打开 Pro，选择「GIS Live → 打开对话」，按提示激活并配置模型连接。
4. 可以先试一句「检查当前地图有哪些图层」，再开始制图。

已安装 0.8.4 或更新版本，可在「授权与更新」中检查新版。Releases 中的 `latest.json` 供软件自动检查更新。

## 使用与授权说明

- **ArcGIS Pro 授权**：GIS Live Pro 是独立开发的第三方工具。使用时需要自行取得适用的 ArcGIS Pro 许可，部分分析功能还需要相应的 Esri 扩展许可。
- **软件授权**：GIS Live Pro 采用设备激活。商业使用、批量部署和再分发的许可范围，请向发行方确认。
- **模型与数据**：连接第三方模型后，对话内容和任务所需的工具结果可能发送到所选模型服务。使用项目知识库或开启截图反馈时，相关摘录和截图也可能随请求发送。请勿在 GitHub Issues 中提交 API Key、激活码或敏感项目数据。
- **预览版与成果复核**：部分预览安装包尚未添加 Windows 发布者签名，安装时可能出现 SmartScreen 提示。用于科研、公开发布或正式业务前，请核对数据来源、坐标系、分析参数和地图成果。
