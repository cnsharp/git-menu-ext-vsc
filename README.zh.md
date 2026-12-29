# Git Menu Ext 中文介绍

**Git Menu Ext** 是一款为 Visual Studio Code 打造的 Git 增强扩展，在源码管理（Source Control）视图与编辑器/资源管理器的右键菜单中，补充了分支管理、提交操作、文件导出等一系列常用动作，让日常 Git 工作流更顺手。

## 核心功能

### 复制分支名
一键将当前分支名称复制到剪贴板，方便在命令行、CI 配置或沟通工具中快速引用。
位置：状态栏分支名旁的复制按钮。

### 删除分支（Delete Branches）
按关键字批量删除本地分支，并可选择同时删除匹配的远程分支。
1. 输入关键字（如 `release-`）
2. 选择是否一并删除远程分支
3. 预览匹配结果并确认
当前分支始终被跳过，匹配分支一律强制删除（`-D`）。

### 删除过期分支（Delete Outdated Branches）
扫描 `git branch -vv`，列出远程跟踪分支已不存在（`gone`）的本地分支并清理。
- 完全合并的分支用 `-d` 删除
- 未合并的分支用 `-D` 删除（列表中以警告图标标记）
多选列表可视化展示候选分支，安全可控。

### 压缩提交（Squash Commits）
将最近若干次提交合并为一个。
1. 选择目标提交——它与 HEAD 之间的所有提交都将被压缩
2. 编辑提交信息（自动预填去重后的各提交信息）
3. 确认压缩
支持压缩到根提交（无父提交），扩展会自动创建新的无父提交，避免 `reset --soft <root>~1` 失败。

### 编辑提交信息（Edit Commit Message）
改写**未推送**的提交信息，保护已发布的提交历史。
1. 仅展示未推送的提交（已存在于远程分支的不会出现）
2. 编辑信息后保存即生效，关闭标签则取消
- 工作区需保持干净
- 不支持合并提交，且其后存在合并提交的提交也不可编辑
- 非 HEAD 提交会保留原作者/日期，后续提交保持不变（基于 `commit-tree` + `rebase --onto`）

### 导出变更文件（Export Changed Files）
导出两个提交之间所有变更的文件，便于打包交给他人或部署。
1. 选择较旧与较新的提交
2. 配置：文件扩展名过滤、输出目录、是否打包为 zip
3. 输出命名为 `{项目}-{旧哈希}-{新哈希}.zip` 或目录树

### 编辑器右键菜单（Git）
在编辑器中右键唤出 **Git** 子菜单：
- **暂存更改 / 取消暂存 / 丢弃更改 / 查看差异**
- **与分支比较…**：与指定分支上的版本对比
- **查看文件历史**：在侧边面板浏览该文件提交历史，点击任意提交查看与上版本的 diff

### 资源管理器右键菜单（Git）
在文件上右键即可：
- **与分支比较…**
- **查看文件历史**
非 Git 或忽略文件会在执行时校验。

## 环境要求
- VS Code 1.85 及以上
- 已安装 Git 并加入 PATH

## 安装方式
- **VSIX 安装**：`code --install-extension git-menu-ext-*.vsix`，或在扩展面板中选择「从 VSIX 安装…」
- **应用市场**：在 VS Code 扩展视图搜索「Git Menu Ext」，或访问 [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=CnSharpStudio.git-menu-ext)

## 构建（开发用）
需要 Node.js 18+：
```bash
npm install
npm run compile
npx vsce package --allow-missing-repository
```
产出 `git-menu-ext-*.vsix`。

---

许可证：MIT
