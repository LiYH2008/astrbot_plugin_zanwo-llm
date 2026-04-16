</div>

<div align="center">

![:name](https://count.getloli.com/@astrbot_plugin_zanwo-llm?name=astrbot_plugin_zanwo-llm&theme=minecraft&padding=7&offset=0&align=top&scale=1&pixelated=1&darkmode=auto)

# astrbot_plugin_zanwo-llm

_✨ [astrbot](https://github.com/AstrBotDevs/AstrBot) 赞我插件 ✨_

[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![GitHub](https://img.shields.io/badge/作者-Futureppo-blue)](https://github.com/Futureppo)
[![GitHub](https://img.shields.io/badge/作者-LiYH2008-blue)](https://github.com/LiYH2008)

</div>

## 📦 插件简介

【仅QQ】QQ名片赞，同时用户可以订阅点赞，订阅后bot每天自动为用户点赞。可在 控制面板>插件配置 开启白名单群聊, 开启后只有在白名单群聊中才能使用插件。

插件除命令触发外，也支持被 AstrBot 的 LLM 作为工具调用。只要模型已开启工具调用能力，用户发送类似“你给我QQ名片点下赞”这样的自然语言请求时，LLM 也可以自主调用插件执行点赞。

## ⌨️ 命令与自然语言调用

|     命令      |      说明        |
|:-------------:|:------------------------------------:|
|     赞我       | 给用户点赞（可不带前缀）  |
|     赞@XXX       | 给用户点赞，可以同时@多个人  |
| /订阅点赞      | 订阅后bot每天自动为用户点赞    |
| /取消订阅点赞   | 取消订阅后bot每天不再自动为用户点赞 |
| /订阅点赞列表   | 查看当前订阅点赞的用户ID列表 |
| /谁赞了bot      | 查看谁赞了bot |

### 自然语言示例

- 你给我QQ名片点下赞
- 帮我点一下QQ名片赞
- 给这个QQ号点赞：123456789


## 📌 注意事项

- 点赞限制：非好友每天只能点50人，每人50个赞

## ❓ 常见问题

### Q: 为什么点赞失败？

- 可能是因为用对方隐私设置未开启陌生人点赞权限，
- 或者已达到QQ点赞次数限制
- 或者是你没加bot好友，而bot今日给陌生人点赞量也已到达上限

---

## 🐔 联系作者

- **反馈**：欢迎在 [GitHub Issues](https://github.com/LiYH2008/astrbot_plugin_zanwo-llm/issues) 提交问题或建议

---

## 🌟 支持

- Star 这个项目！

## 📜 开源协议

本项目采用 [GNU Affero General Public License v3.0](LICENSE)

自Futureppo/astrbot_plugin_zanwo修改而来。