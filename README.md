# GIS Live Pro

**把一句制图需求变成可编辑的 ArcGIS Pro 工程。**

在 Pro 的 GIS Live 对话面板（或接入豆包等 MCP 客户端）用自然语言提出需求。地图和布局在原生窗口里实时更新，执行过的工具与用时会同步显示在面板里。

[**下载最新版本（支持在线启动器 / 离线完整版）**](https://github.com/wanpubg/arcgis-live/releases/latest)　[查看版本记录](https://github.com/wanpubg/arcgis-live/releases)

> **试一句**　用当前地图的 DEM 与山体阴影制作地形专题图，图例和比例尺放在指定位置，导出 PDF。

## 从地图到图件

![ArcGIS Pro 原生地形布局与 GIS Live 面板](images/arcgis-pro-live.jpg)

*左侧为外部 MCP 客户端协同控制，中间为 ArcGIS Pro 原生山地地形布局成图，右侧为 GIS Live 内嵌面板。*

**先查数据，再制图。** GIS Live 可以检查图层和坐标系，调用缓冲区、裁剪等地理处理工具，也可以根据站点、DEM 或土地覆盖数据制作专题图，支持**项目知识库**与**可复用工作流**。

**过程看得见，成果能继续编辑。** 你可以实时查看创建地图、加载山体阴影与高程分级设色的实际工具记录，并在 Pro 中继续调整 APRX 布局和图层。

<details>
<summary>查看更多实操过程与面板截图</summary>

1. **实时加载山体阴影与高程栅格**
![新建二维地图与加载山体阴影栅格](images/arcgis-pro-hillshade-live.jpg)

2. **高程七级分级设色与实时工具记录**
![高程七级分级设色与实时记录](images/arcgis-pro-thematic-live.jpg)

3. **GIS Live Pro 侧边栏（实际工具记录、项目知识库、可复用工作流、制图样式）**
![GIS Live Pro 侧边栏工作状态](images/pro-tool-log.png)

</details>

## 安装与激活

| 操作 | 说明 |
| --- | --- |
| 下载方式 | **在线快速启动器** `GIS-Live-Pro-Online-Setup.exe`（~14.6 MB，支持国内镜像 16 线程加速下载）或 **完整离线安装包** `GIS-Live-Pro-*-Setup.exe`（~99 MB）。 |
| 运行环境 | Windows x64、已授权的 ArcGIS Pro 3.4.x。安装或升级前请保存工程并关闭 Pro。 |
| 激活本机 | 打开 Pro 中的「GIS Live → 打开对话 → 设置 → 授权与更新」，复制设备码向发行方申请激活码。 |
| 配置模型 | 打开「模型连接」，填写模型 API 地址、模型 ID 和 API Key（升级会自动保留已有配置与授权）。 |
| 检查新版 | 在「设置 → 授权与更新」检查并下载最新版本。 |

**安装包公开下载，AI 对话和制图工具需要有效设备授权。** 同一台电脑在原目录升级会沿用有效授权、模型配置、成果目录、项目知识库与可复用工作流。

## 使用说明

**软件与数据。** GIS Live Pro 是独立开发的第三方工具。部分空间分析需要相应的 Esri 扩展许可。对话和任务所需的数据可能发送给所选模型服务，具体取决于任务及知识库、截图反馈设置。请勿把密钥、激活码或敏感数据发到 GitHub Issues。

**图件与部署。** 科研或正式业务使用前请复核数据来源、坐标系、分析参数和成果。部分预览安装包可能触发 Windows SmartScreen 提示。商业使用与批量部署请向发行方确认授权范围。
