> ⚠️ 适用范围：**仅限 Windows 10 22H2 中文版（amd64）**。其他版本（Win10 其他分支 / Win11 / 非中文版）未经适配，请勿使用。

# Windows 中文版无人值守应答文件

一个开箱即用的 `unattend.xml`，用于 Windows（amd64，中文版）封装：跳过 OOBE 全套页面、空密码内置 Administrator、自动登录一次、锁定中国时区与 zh-CN 区域。

## 用途

系统封装（sysprep）阶段使用：

```
sysprep /generalize /oobe /shutdown /unattend:unattend-sysprep.xml
```

## 配置内容

| 项目 | 值 |
| --- | --- |
| 时区 | China Standard Time |
| 区域 / 语言 | zh-CN（UI 回退 en-US） |
| 账户 | 内置 Administrator，空密码 |
| 自动登录 | 启用，`LogonCount=1`（仅首次） |
| OOBE | 跳过 EULA / 本地账户 / OEM 注册 / 联网账号 / 无线设置 |
| 更新 | `ProtectYourPC=3`（不自动下载更新） |

## 相对常见版本的修复

1. **时区**：`中国标准时间` → 规范 ID `China Standard Time`。显示名在部分版本的 sysprep 中无法识别。
2. **账户**：`LocalAccount action="add"` → `AdministratorPassword`。内置 Administrator 已存在，再 `add` 会冲突；`AdministratorPassword` 会顺带启用该内置账户。
3. **命名空间**：补齐 `wcm` / `xsi` 声明，符合微软 unattend schema。

## 安全提示

空密码 + 自动登录**仅限离线测试或受控内网**。联网生产机请勿使用，首次进入桌面后请立即改密码并把 `AutoLogon.Enabled` 改为 `false`。

## 校验 XML 语法

```bash
python -c "import xml.etree.ElementTree as ET; ET.parse('unattend-sysprep.xml'); print('OK')"
```
