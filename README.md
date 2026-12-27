# 免费 AI 额度领鸡蛋｜Free LLM API Credits & Trials

Find worthwhile free LLM API credits and AI trials, with eligibility, expiry dates, and claim links checked.

免费额度到处都是，找半天、领一圈，模型还不好用？这个 skill 帮你挑值得领的免费 AI token，查清条件、找到入口。**只收 DeepSeek V4.1 同级（第一梯队）的模型**，国内外都覆盖，太蠢的大模型不收录。

## 今天想领哪种鸡蛋

- **给小项目找 API 额度**：“我想试个 AI 小工具，看看现在有哪些免费 API 可以领。”按 API 类别筛选，先核实额度、期限和领取条件。
- **试试别家的模型**：“最近有什么值得领的模型体验额度？”从当前候选里挑可用入口，方便你领完再动手比较。
- **找应用积分和代金券**：“我不接 API，就想看看哪些 AI 应用有免费积分。”按实际使用方式挑，不把所有活动混在一起。
- **只领最值得的几个**：“今天只想领一轮鸡蛋，帮我打开优先级最高的入口。”先查活动还在不在，再集中打开；也可以查看全部候选慢慢挑。

## 默认入口

高优先级平台、具体额度和有效期集中在 [`references/platforms.md`](references/platforms.md)，执行时实时核验。

## 使用

```bash
python3 scripts/open_free_token_sites.py --tier high
```

更多参数见 [`SKILL.md`](SKILL.md)。

## 使用自己的邀请链接

`references/default_links.json` 可带作者公开邀请链接。传入自己的 JSON 配置后，同名平台会使用你的链接：

```json
{
  "bigmodel": "https://www.bigmodel.cn/invite?icode=...",
  "siliconflow": "https://cloud.siliconflow.cn/i/..."
}
```

```bash
python3 scripts/open_free_token_sites.py --config ~/.free-token-eggs-links.json
```

## 安装

```bash
git clone https://github.com/ruodou233/free-token-eggs.git ~/.workbuddy/skills/free-token-eggs
```

也可用 `~/.codex/skills/` 或 `~/.claude/skills/`。

<!-- skill-support -->
<a id="skill-help"></a>

## 需要帮忙，或想给我提个建议？

我是错误乱码。这个技能免费分享给你。

你点进去发现活动已结束，或走到最后才知道要绑卡？留个活动名，我好去核对。

遇到困难或想提建议，可以[在 GitHub 公开留言](https://github.com/ruodou233/free-token-eggs/issues/new)，也欢迎直接提 PR。哪怕只留一句话也行。不用 GitHub 的话，在小红书找「错误乱码」、微信公众号找「能工智人错误乱码」，或在 B 站找「若逗道人」。

不知道怎么写，就跟助手说“帮我把刚才的问题整理成给作者的留言”。先看草稿，删掉隐私再发送。只在聊天里说，我还收不到。

**[查看版本](https://github.com/ruodou233/free-token-eggs/tags)** · [更新说明](https://github.com/ruodou233/free-token-eggs/releases)　想让助手用时自动检查，可以说“以后用这个技能时，允许检查 GitHub 上的新版”。支持运行 Python 3.9+ 的助手可用技能目录里的 `python3 -I scripts/skill_update.py --online` 读取本仓库的公开版本清单，结果按仓库在本机缓存 24 小时。GitHub 能看到请求来源，脚本不上传对话或本地文件，也不会安装更新。可以说“以后不用提示，也不要检查更新”。模型或外部服务可能另行收费。
<!-- /skill-support -->

## License

MIT
