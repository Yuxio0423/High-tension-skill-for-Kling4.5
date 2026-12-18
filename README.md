# High Tension Skill for Kling 4.5 · 二维动画动作导演

把一句剧情、漫画或首尾帧写成可直接交给视频模型的中文动作提示词。重点是让观众看清力量从哪里来、如何穿过空间、碰到了什么，以及碰撞之后有什么变化。

## 快速开始

- **普通聊天模型**：上传 [通用母提示词](通用母提示词.txt)，再发送下面的剧情。把生成的正文粘贴到视频模型。
- **支持 Skill 的工具**：加载 [anime-action-director](anime-action-director/SKILL.md) 所在目录，保留其中的 references 文件夹。
- **工作流**：参考 [JSON 输入示例](anime-action-director/references/request.json) 和 [调用说明](先读我.txt)。

> 按照附件方法，写一条 12 秒、16:9 的文生视频提示词。雨夜，女剑客在屋脊拦截一支飞箭，只拔一次剑。最后用身后那盏没灭的灯证明她护住了人。无对白、无爆炸，限 650 字，只给可直接使用的正文。

使用首尾帧时，按顺序提供两张图或描述两端构图，注明是否需要一镜到底。可对照 [同一场戏的两种拍法与常见问题](anime-action-director/references/examples.md)。

本仓库提供提示词编写方法，不调用视频服务。
