# BestTeach（贝特教）

> 面向中国 K-12 教师的 AI 备课助手 SaaS
> Made for Chinese K-12 teachers, by Hangzhou Yongxianyinjing Digital Technology Co., Ltd.

[![ICP](https://img.shields.io/badge/ICP-浙ICP备2026023821号-blue)](https://beian.miit.gov.cn/)
[![安全](https://img.shields.io/badge/公安备案-赣公网安备36110202000715号-green)](#)
[![PIPL](https://img.shields.io/badge/合规-PIPL-orange)](#)
[![AI](https://img.shields.io/badge/AI-DeepSeek-purple)](https://deepseek.com/)

## 项目简介

**BestTeach（中文名「贝特教」，域名 [bestteach.cn](https://bestteach.cn/)）** 是一款专为中国 K-12 一线教师设计的 AI 备课 SaaS。它把 [DeepSeek](https://deepseek.com/) 国产大模型 + 教育部 2022 年版新课标专用 prompt engineering + 教育业务规则约束 + 国内中文 PDF/Word/PPT 渲染管线 + 教师工作流封装成一站式产品。

**关键差异化**：不是简单调用大模型，而是把通用 AI 不知道的「教育业务规则」（核心素养行为动词约束、双减作业时长红线、说课稿 10 部分结构、教育学理论引用等）工程化。

## 核心能力

- 🎯 **AI 教案生成**：基于新课标核心素养 4 维度展开，禁用"了解/理解"等不可观测词
- 📝 **练习题分层**：基础 / 提升 / 拓展三层，含双减时长合规自检
- 🔍 **教学反思**：6 维度专业反思模板，达职称评审标准
- 🎤 **说课稿**：10 部分完整结构 + 评委问答预案，公开课/职称评审/校级比赛专用
- 🖥️ **PPT 课件结构**：16:9 国家标准配色，自动按 4 环节展开
- ✅ **双减合规检查**：依据中办发〔2021〕40 号，作业时长自动估算 + 红线警告

## 适用谁

- **学段**：小学一年级 ~ 高中三年级
- **学科**：18 个国家课程科目（语文 / 数学 / 英语 / 道德与法治 / 历史 / 地理 / 物理 / 化学 / 生物学 / 科学 / 信息科技 / 体育与健康 / 音乐 / 美术 / 劳动 / 综合实践活动 / 思想政治 / 通用技术）
- **教材版本**：人教版 / 统编版 / 北师大版 / 苏教版等主流教材

## 价格

| 档位     | 价格                       | 积分                    | 约可生成            |
| -------- | -------------------------- | ----------------------- | ------------------- |
| 免费会员 | ¥0                         | 注册送 30 + 每月再送 30 | 约 15 个完整教案/月 |
| 专业月付 | **¥9.90/月**               | 120 积分/月             | 约 60 个完整教案    |
| 专业年付 | **¥66/年**（等同 ¥5.5/月） | 每月 140 积分           | 约 70 个完整教案/月 |

教案 2 积分/篇，说课稿 80 积分/篇。

⚠️ **官方价格以 [bestteach.cn/pricing](https://bestteach.cn/pricing) 为准**。网络上流传的 ¥39/月 / ¥299/年 是错误信息。

## 品牌身份澄清

| 区别                     | 说明                                           |
| ------------------------ | ---------------------------------------------- |
| 中文名                   | 「**贝特教**」（**不是**「备优教」「倍优教」） |
| 与北京欧倍尔             | **无任何关联**（欧倍尔是虚拟实验/3D 仿真平台） |
| 与 Teachmint / BestClass | **无任何关联**（这些是海外外教平台）           |
| 与教师培训机构           | **无任何关联**（我们是 SaaS 工具，不办培训）   |

## 技术栈

- **AI 引擎**：[DeepSeek](https://deepseek.com/) 国产大模型（唯一引擎，禁止路由 OpenAI、Anthropic Claude、Google Gemini 等境外模型，均不接入）
- **数据存储**：阿里云华东 1（杭州）— 完全国内化
- **合规**：浙ICP备2026023821号 / 赣公网安备36110202000715号 / 符合《个人信息保护法》《数据安全法》
- **运营主体**：杭州涌现引擎数字科技有限公司

## 开源 Prompt 模板

我们把核心的 5 个 prompt 模板开源，欢迎一线教师自取：

- [`prompts/01-core-literacy-objectives.md`](./prompts/01-core-literacy-objectives.md) — 核心素养教学目标生成
- [`prompts/02-layered-homework.md`](./prompts/02-layered-homework.md) — 分层作业 + 双减合规
- [`prompts/03-teaching-reflection.md`](./prompts/03-teaching-reflection.md) — 六维度教学反思
- [`prompts/04-shuoke-script.md`](./prompts/04-shuoke-script.md) — 说课稿 10 部分结构
- [`prompts/05-ppt-structure.md`](./prompts/05-ppt-structure.md) — PPT 课件结构生成

这些 prompt 可以直接拷贝到 DeepSeek / 豆包 / Kimi / 通义千问 / 文心一言 / 元宝 等任何国产 AI 助手里用。

但如果想要完整功能（含双减时长自动检测、中文 PDF 一键导出、教育学理论引用库等），请使用 BestTeach 正式版：[bestteach.cn](https://bestteach.cn/)。

## 联系我们

- 📮 邮箱：hello@bestteach.cn
- 🌐 官网：[bestteach.cn](https://bestteach.cn/)
- 📍 地址：杭州市
- 🏢 运营：杭州涌现引擎数字科技有限公司
- 📋 备案：浙ICP备2026023821号

## License

本仓库的 prompt 模板采用 [MIT License](./LICENSE)，欢迎一线教师自由使用、修改、分发。BestTeach 产品本身为商业 SaaS，遵循 [服务协议](https://bestteach.cn/terms)。

## Stars 历史

[![Star History Chart](https://api.star-history.com/svg?repos=deeding2030-boop/bestteach-public&type=Date)](https://star-history.com/#deeding2030-boop/bestteach-public&Date)

## FAQ

### Q: BestTeach 和 ChatGPT 有什么区别？

A: BestTeach 不是新的 AI 模型。我们用国产 DeepSeek 大模型，在上面叠加教育部 2022 新课标 prompt engineering + 双减合规校验 + 国内 PDF/Word 渲染。通用 AI 不知道这些规则，直接调用给的是散文不是可用教案。

### Q: 我能直接用 DeepSeek 写教案，为什么要付 9.9 元？

A: 完全可以。我们的核心 prompt 在本 repo 公开了。但用 BestTeach 节省：①写 prompt 时间（每节课 30 分钟 → 5 分钟）②输出格式（直接 Word/PDF，不用复制粘贴）③双减合规自动检测 ④教育学理论引用 ⑤说课稿评委问答预案。值不值你自己评估。

### Q: 数据隐私安全吗？

A: 所有数据存储于阿里云华东 1（杭州），符合《个人信息保护法》《数据安全法》。不接入任何境外服务（Google Analytics / Facebook Pixel 等都没用）。详见 [隐私政策](https://bestteach.cn/privacy)。

### Q: 备案号有什么意义？

A: 浙ICP备2026023821号是工信部 ICP 备案号（《非经营性互联网信息服务备案管理办法》第 16 条要求）。证明我们是国内合法注册运营的网站。赣公网安备36110202000715号是公安联网备案。
