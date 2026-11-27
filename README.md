# GIS Live Pro

**把一句制图需求变成可编辑的 ArcGIS Pro 工程。**

在 Pro 的 GIS Live 对话面板用自然语言提出需求。地图和布局在原生窗口里更新，工具步骤、用时和成果可以在面板里查看。

[**下载 Windows 安装包**](https://github.com/wanpubg/arcgis-live/releases/latest)　[查看版本记录](https://github.com/wanpubg/arcgis-live/releases)

> **试一句**　用当前地图的站点图层制作一张分布图，图例和比例尺放在图框内，导出 PDF。

## 从地图到图件

![ArcGIS Pro 实际导出的高程与土地覆盖双面板专题图](arcgis-pro-dual-panel.png)

*高程分级与土地覆盖对照图，来自 ArcGIS Pro 制图验收。*

**先查数据，再制图。** GIS Live 可以检查图层和坐标系，执行缓冲区、裁剪，也可以根据站点、DEM 或土地覆盖数据制作专题图。

**过程看得见，成果能继续编辑。** 下载的图件可用于后续排版，保存的 APRX 可在 Pro 中继续调整。实际工具记录会显示保存、导出和检查过程。

<details>
<summary>查看实际工具记录</summary>

![白色工作台里的实际工具记录，含 PNG、PDF 导出和保存工程](pro-tool-log.png)

*在 0.8.5 界面回看已完成的雨量站制图验收记录。*

</details>

## 安装与激活

| 操作 | 位置 |
| --- | --- |
| 下载并安装 | Windows x64、已授权的 ArcGIS Pro 3.4.x。先保存工程并关闭 Pro，再打开安装器。 |
| 激活本机 | 在 Pro 打开「GIS Live → 打开对话 → 授权与更新」，复制设备码向发行方申请激活码。 |
| 配置模型 | 打开「模型连接」，填写模型 API 地址、模型 ID 和 API Key。 |
| 检查新版 | 0.8.4 或更新版本可在「授权与更新」中检查新版。 |

**安装包公开下载，AI 对话和制图工具需要有效设备授权。** 同一台电脑在原目录升级会沿用有效授权。新电脑使用自己的设备码申请激活。

## 使用说明

**软件与数据。** GIS Live Pro 是独立开发的第三方工具。部分空间分析需要相应的 Esri 扩展许可。任务所需的数据可能发送到所选模型服务，具体取决于任务及知识库、截图反馈设置。请勿把密钥、激活码或敏感数据发到 GitHub Issues。

**图件与部署。** 科研或正式业务使用前请复核数据来源、坐标系、分析参数和成果。部分预览安装包可能触发 Windows SmartScreen 提示。商业使用与批量部署请向发行方确认授权范围。


## 许可与责任

[软件许可](LICENSE.md) · [商业授权](LICENSE-COMMERCIAL.md) · [隐私与责任](PRIVACY-AND-RESPONSIBILITY.md) · [第三方许可与商标](THIRD-PARTY-NOTICES.md)
