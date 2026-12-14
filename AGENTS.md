---
description: hw_export_rootfs 仓库打包封板逻辑与 rootfs-kit 双向同步规则
---

# hw_export_rootfs 工程协作规则

## 1. 打包与封板清理逻辑双向同步（强制）

本仓库（`only4local` 分支）中的根文件系统清理与离线封板逻辑位于 `hw_export_rootfs`（核心函数：`clead_target_rootfs()`、`seal_firstboot_remote_tools()`、`offline_purge_dpkg_pkg()`）。

**强制同步要求**：
- 只要对本仓库的打包清理、离线封板、首次开机标记清理（如 `/etc/firstboot_done`、`/etc/.rootfs_resized`）、远程软件指纹清理（如向日葵 `awesunhost` / `sunloginclient` / `awesun`、ToDesk 等）、`dummy0` MAC 规则清理、动态 WiFi 固件软链清理、系统缓存/日志清理或网络/垃圾桶敏感残留检测做了任何新增、修改或删除，**必须同步将等价变更落实到全流程打包工具仓库 `rootfs-kit`（`scripts/release_build.sh` 对应函数 `sanitize_board_stage()` / `seal_firstboot_remote_tools()` / `offline_purge_dpkg_pkg()` 以及 Web 端打包清理流程说明）**。
- 同步完成后，两个仓库均需完成语法检查（`bash -n`）、纯 Unix LF 换行校验及离线验证，并各自提交规范的 Git commit。
- 修改 `hw_export_rootfs` 时须同步递增脚本顶部 `showhelp()` 中的版本号与版本历史。

## 2. 离线封板安全原则

- 封板卸载与指纹清理动作**必须仅作用于目标挂载目录 `${ROOT_DIR}`（`${TEMP_MOUNT_POINT}`）**，绝不修改当前正在运行打包脚本的在线母机系统。
- 离线清理 `dpkg` 元数据时仅删除目标包自身记录的文件与私有安装目录，不得影响系统公共目录与其他已安装软件包。

## 3. 代码与提交规范

- 所有脚本文件必须保持纯 Unix LF 换行。
- Git commit 信息采用 Conventional Commits 英文前缀 + 中文描述（如 `feat: ...`、`fix: ...`、`docs: ...`）。
