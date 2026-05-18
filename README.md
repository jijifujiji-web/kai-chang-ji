# 开场鸡

一个 SillyTavern 第三方扩展，用向导式流程生成小说开场。

## 功能

- 设置页入口按钮：打开全屏制作弹窗
- 小说类型：模板 + 自定义，可保存为模板
- 世界观类型：模板 + 自定义，可保存为模板
- 人物设定：可添加多个角色，可保存/载入角色模板
- 文风：模板 + 自定义，可保存为模板
- 生成字数：按用户输入组织提示词
- 调用 SillyTavern 当前 API / 模型 / 参数，不内置生成参数
- 生成结果可复制、下载 txt、尝试插入当前输入框

## 安装

把 `kaichangji` 文件夹放入：

`SillyTavern/data/<你的用户>/extensions/kaichangji`

或放入：

`SillyTavern/public/scripts/extensions/third-party/kaichangji`

重启 SillyTavern，打开扩展设置，找到“开场鸡”。

## 注意

本扩展使用 `SillyTavern.getContext().generateRaw()` 调用当前酒馆生成配置。若当前 API 未连接、模型不可用或参数过小，生成会失败或被截断。


## v1.0.9

已将正文生成提示词替换为 Hana（哈娜）/“繁花”花店记录者设定，并直接植入 `index.js` 的 `buildPrompt(data)`。
