# Netease Playlist Organizer — Claude Code Skill

网易云音乐歌单操作环境搭建 Skill。

**目标：** 通过 Playwright 浏览器引导用户登录网易云音乐 web 端，注入 API 加密层（asrsea 算法），使 Claude Code 处于可自由操作歌单的状态。

## 安装

```bash
# 克隆仓库
git clone https://github.com/Rivehy/-.git netease-playlist-organizer

# 复制到 Claude Code skills 目录
cp -r netease-playlist-organizer ~/.claude/skills/netease-playlist-organizer
```

之后在 Claude Code 中即可通过 `/歌单整理助手` 命令或调用 `netease-playlist-organizer` skill 来使用。

## 能力

搭建完成后，可对网易云歌单进行任意操作：
- 列出/创建/删除歌单
- 添加/移动/删除歌曲
- 合并歌单、去重
- 批量取消收藏
- 按语言/标签分类整理

## 技术原理

- 使用 Playwright 浏览器 MCP 打开网易云音乐 web 端
- 通过逆向工程实现的 asrsea 加密算法调用 Web API
- AES-128-CBC 双重加密 + RSA 加密随机密钥
- 所有操作通过 XHR POST 到 `/weapi/*` 端点执行

## License

MIT
