---
name: "claude-desktop-zh"
description: "把 Claude Desktop (macOS) 汉化成简体中文的完整方案（javaht/claude-desktop-zh-cn 补丁）。当用户要求汉化 Claude 桌面版、Claude 界面变中文、Claude 汉化失败/界面仍是英文、或汉化后回滚时调用。"
---

# Claude Desktop 汉化（macOS）

用 javaht/claude-desktop-zh-cn 补丁把 Claude Desktop 汉化成简体中文。
实测版本：Claude Desktop 1.37937.3（2026-08-28 验证通过）。

## 方案选型结论（重要）

| 方案 | 结果 | 原因 |
|------|------|------|
| ClaudeCN（只改本地 i18n JSON） | ❌ 失败 | OAuth 登录后主窗口加载**远程 claude.ai 网页**，本地翻译文件不生效 |
| javaht/claude-desktop-zh-cn | ✅ 成功 | 补丁改主进程代码：locale 锁定 zh-CN + DOM 注入翻译远程内容 + 语言白名单 |

所以必须用 javaht 方案，不要再用只改翻译文件的工具。

## 执行流程

### 1. 前置检查

```bash
# Claude 不能在运行
pgrep -x "Claude" && echo "RUNNING - 需要先退出" || echo "OK"
# 确认应用存在且是当前用户所有（用户所有则无需 sudo）
ls -ld /Applications/Claude.app
```

如果 `/Applications/Claude.app` 属主是当前用户（非 root），全程**不需要 sudo**；若属主是 root 才需要 sudo。

### 2. 若被其他汉化工具改过，先恢复英文原版

判断是否已被污染：`/Applications/Claude.app/Contents/Resources/ion-dist/i18n/` 下存在 `en-US.original.json` 或 `en-US.json` 内容是中文，说明被 ClaudeCN 改过。

恢复来源（按优先级）：
- `~/Library/Application Support/ClaudeCN/backups/Claude-original.zip`（ClaudeCN 备份）
- `/Applications/Claude.backup-before-zh-CN-*.app`（javaht 补丁自动备份）

```bash
mkdir -p /tmp/claude_restore
ditto -x -k ~/Library/Application\ Support/ClaudeCN/backups/Claude-original.zip /tmp/claude_restore/
codesign --verify --deep /tmp/claude_restore/Claude.app   # 签名必须 OK
rm -rf /Applications/Claude.app
ditto /tmp/claude_restore/Claude.app /Applications/Claude.app
# 验证恢复干净：以下应无输出
ls /Applications/Claude.app/Contents/Resources/ | grep -i "zh-CN"
```

### 3. 获取补丁仓库

```bash
git clone https://github.com/javaht/claude-desktop-zh-cn /tmp/claude-desktop-zh-cn
# 已存在则 git -C /tmp/claude-desktop-zh-cn pull
```

### 4. 运行补丁（核心命令）

```bash
cd /tmp/claude-desktop-zh-cn && \
env -u PYTHONHOME -u PYTHONPATH /usr/bin/python3 scripts/patch_claude_zh_cn.py --lang zh-CN
```

⚠️ **两个致命坑（本机实测踩过）：**

1. **必须 `env -u PYTHONHOME -u PYTHONPATH`**。TRAE 环境注入的 Python 环境变量会让系统 `/usr/bin/python3` 报 `ModuleNotFoundError: No module named 'encodings'` 直接崩。
2. **绝对不能把输出 pipe 给 `head`**。SIGPIPE 会在最后一步 `backup_and_replace` 之前杀死脚本——补丁全部打完但**没有安装到 /Applications**，还以为成功了。要看输出就重定向到文件再 `tail`：
   ```bash
   ... patch_claude_zh_cn.py --lang zh-CN > /tmp/claude-patch-run.log 2>&1
   tail -15 /tmp/claude-patch-run.log
   ```

脚本全程约 2 分钟（扫描 2504 个前端 JS 文件），自动完成：
- 语言白名单注入 zh-CN（不然设置里选不到中文）
- 1150+ 处前端硬编码字符串替换
- 主进程 locale 锁定 + 远程 claude.ai DOM 翻译注入（这是能生效的关键）
- 安装 zh-CN.json 前端翻译（约 9500 条）
- ad-hoc 重签名（保留 entitlements）+ 清除 quarantine
- 写 `config.json` 的 `locale: zh-CN`
- 自动备份当前应用到 `/Applications/Claude.backup-before-zh-CN-<时间戳>.app` 并替换

成功标志（日志末尾）：
```
Backing up current app: /Applications/Claude.backup-before-zh-CN-*.app
Installing patched app: /Applications/Claude.app
Replaced app in 0.0s
Done. Select Language -> 简体中文 in Claude if it is not already selected.
```

### 5. 验证并启动

```bash
defaults read /Applications/Claude.app/Contents/Info.plist CFBundleShortVersionString
ls /Applications/Claude.app/Contents/Resources/ion-dist/i18n/ | grep zh-CN   # 应有 zh-CN.json
codesign --verify /Applications/Claude.app && echo SIGNATURE_OK
open -a Claude
```

启动后界面即中文。若个别区域仍英文，可在 Claude 的 Settings → Language 选「简体中文」（白名单已注入，能选到了）。

## 回滚

```bash
# 方式一：用 javaht 脚本自带恢复（恢复最老备份并删除其他备份）
cd /tmp/claude-desktop-zh-cn && env -u PYTHONHOME -u PYTHONPATH /usr/bin/python3 scripts/patch_claude_zh_cn.py --restore

# 方式二：手动恢复
rm -rf /Applications/Claude.app
ditto /Applications/Claude.backup-before-zh-CN-<时间戳>.app /Applications/Claude.app

# 方式三：从 ClaudeCN 原始 zip 恢复（见步骤 2）
```

## Claude Desktop 自动更新后失效怎么办

更新会覆盖补丁。重新执行步骤 3–5 即可（git pull 拿最新补丁适配新版本）。若新版本结构变化导致补丁报错，去 javaht/claude-desktop-zh-cn 的 Issues 看是否已适配。

## 语言变体

补丁支持 `--lang zh-CN / zh-TW / zh-HK`，默认简体。
