# 灰烬誓约同步器

AstroBox 插件（API Level 4 / WASI 3），在《灰烬誓约》手环快应用和手机之间导出、导入单个存档槽。

## 版本

1.1.2

## 环境要求

- AstroBox 2.2.0 或更新版本
- 手环已安装 `com.hazenotea.ashenoath.watch` 1.2.2 或更新版本
- 游戏使用同步协议 2；旧版三槽整包文件不兼容

## 安装

- 在 AstroBox 插件市场安装
- 或使用本地 `.abp` 导入

## 使用

1. 打开插件，刷新并选择已连接设备
2. 点击“打开游戏同步模式”
3. 手环同步页点击“允许 AstroBox 同步”
4. 导出：选择要导出的槽位，插件读取后弹出保存文件对话框
5. 导入：选择单槽 JSON 文件，再选择导入到哪个手环槽位
6. 手环上再确认一次覆盖；只写入目标槽位，不改变当前游戏槽位

## 校验说明

同步文件带 CRC32、带盐指纹和结构/范围校验。插件和手环都会校验，能挡误损坏和随手改 JSON，但不是密码学意义上的防作弊。

## 权限

- `device`：读取已连接设备
- `thirdpartyapp`：查找并启动游戏快应用
- `interconnect`：向手环快应用发送消息
- `register_interconnect_recv`：接收手环快应用回包

## 市场仓库结构

```text
index.txt          # 内容为 dist
dist/
├── manifest.json
├── plugin.wasm
└── icon.png
```

插件市场聚合脚本读取本仓库的 `index.txt`，再读取 `dist/manifest.json`。

## 链接

- 游戏介绍：https://hazenotea.github.io/HNT-PW/post/ashen-oath.html
- 源码位于游戏项目的 `astrobox-plugin/` 目录
