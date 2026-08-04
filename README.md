# antimicrox-doubletap

AntiMicroX 分支，新增**双击映射（Double Tap）**功能：一个按键在"单击 / 双击 / 按住"三种操作间切换。

## 功能

| 操作 | 行为 |
|------|------|
| 单击（按下立即触发） | 发送主键（默认 Alt） |
| 双击（时间窗内再次按下） | 发送副键（默认 空格，可配置） |
| 按住不放 | 主键连发（turbo） |

## 设置方法

1. 打开 AntiMicroX，进入 **高级按钮设置（Advanced Button Settings）**
2. 找到 **Double Tap** 区域：
   - **启用开关**：打开双击映射
   - **Primary Key**：单击 / 按住时发送的按键（默认 Alt）
   - **Second Key**：双击时发送的按键（默认 空格）
   - **Time Window**：双击判定时间窗（50–2000 ms，默认 500 ms）
3. 保存并应用配置

## 双击判定逻辑

- 按下按键 → **立即**发送主键（不等窗口，无延迟）
- 若在时间窗内**再次**按下同一按键 → 发送副键（替代本次单击的主键）
- 若按住不放 → 主键以 turbo 速率连发

## 构建

Windows 便携版与安装包由 GitHub Actions 自动构建（Qt 6.10 / MinGW），产物见 Releases / Actions Artifacts。

```bash
# 本地构建（Linux）
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
```

## 下载

- [Releases](https://github.com/zyt717/antimicrox-doubletap/releases)
- Windows 便携版：`antimicrox-3.6.1-PortableWindows-AMD64.zip`
- Windows 安装版：`antimicrox-3.6.1-Windows-AMD64.exe`

## 上游

基于 [AntiMicroX](https://github.com/AntiMicroX/antimicrox) v3.6.1。
