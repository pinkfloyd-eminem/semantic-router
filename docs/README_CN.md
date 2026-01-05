<div align="center">

<img src="../website/static/img/code.png" alt="vLLM Semantic Router" width="100%"/>

[![Documentation](https://img.shields.io/badge/docs-read%20the%20docs-blue)](https://vllm-semantic-router.com)
[![Hugging Face](https://img.shields.io/badge/🤗%20Hugging%20Face-Community-yellow)](https://huggingface.co/LLM-Semantic-Router)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Crates.io](https://img.shields.io/crates/v/candle-semantic-router.svg)](https://crates.io/crates/candle-semantic-router)
![Test And Build](https://github.com/vllm-project/semantic-router/workflows/Test%20And%20Build/badge.svg)
[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/vllm-project/semantic-router)

**📚 [完整文档](https://vllm-semantic-router.com) | 🚀 [快速开始](https://vllm-semantic-router.com/docs/installation) | 📣 [博客](https://vllm-semantic-router.com/blog/) | 📖 [学术论文](https://vllm-semantic-router.com/publications/)**

</div>

---

*最新动态* 🔥

- [2025/12/16] 合作公告：[AMD × vLLM Semantic Router：共建系统级智能](https://blog.vllm.ai/2025/12/16/vllm-sr-amd.html)
- [2025/12/15] 新博客：[Token级真相：生产环境LLM的实时幻觉检测](https://blog.vllm.ai/2025/12/14/halugate.html)
- [2025/11/19] 新博客：[信号-决策驱动架构：重塑大规模语义路由](https://blog.vllm.ai/2025/11/19/signal-decision.html)
- [2025/11/03] 论文发表：[面向异构LLM工作负载的类别感知语义缓存](https://arxiv.org/abs/2510.26835)
- [2025/10/27] 新博客：[使用可扩展LoRA扩展语义路由](https://blog.vllm.ai/2025/10/27/semantic-router-modular.html)
- [2025/10/12] 论文 [When to Reason: Semantic Router for vLLM](https://arxiv.org/abs/2510.08731) 被 NeurIPS 2025 MLForSys 接收
- [2025/10/08] 合作公告：vLLM Semantic Router 与 [vLLM Production Stack](https://github.com/vllm-project/production-stack) 团队达成合作
- [2025/09/01] 项目发布：[vLLM Semantic Router：LLM推理的下一阶段](https://blog.vllm.ai/2025/09/11/semantic-router.html)

---

## 项目目标

我们正在为混合模型（Mixture-of-Models, MoM）构建**系统级智能**，将**集体智能**引入**LLM系统**，解答以下问题：

1. 如何捕获请求、响应和上下文中缺失的信号？
2. 如何组合这些信号以做出更好的决策？
3. 如何让不同模型之间更高效地协作？
4. 如何保护现实世界和LLM系统免受越狱攻击、隐私泄露和幻觉的影响？
5. 如何收集有价值的信号并构建自学习系统？

![vLLM Semantic Router Banner](../website/static/img/banner.png)

### 系统定位

它位于现实世界与模型之间：

![level](../website/static/img/level.png)

### 系统架构

当前架构概览：

![architecture](../website/static/img/architecture.png)

## 快速开始

### 安装

> [!TIP]
> 建议您设置 Python 虚拟环境来管理依赖。

```bash
$ python -m venv vsr
$ source vsr/bin/activate
$ pip install vllm-sr
```

如果看到以下帮助信息，则表示安装成功：

```bash
$ vllm-sr

       _ _     __  __       ____  ____
__   _| | |_ _|  \/  |     / ___||  _ \
\ \ / / | | | | |\/| |_____\___ \| |_) |
 \ V /| | | |_| | |  |_____|___) |  _ <
  \_/ |_|_|\__,_|_|  |     |____/|_| \_\

vLLM Semantic Router - vLLM 智能路由

Usage: vllm-sr [OPTIONS] COMMAND [ARGS]...

  vLLM Semantic Router CLI - vLLM 端点的智能路由和缓存

Options:
  --version  显示版本并退出
  --help     显示帮助信息并退出

Commands:
  config  打印生成的配置
  init    初始化 vLLM Semantic Router 配置
  logs    显示 vLLM Semantic Router 服务日志
  serve   启动 vLLM Semantic Router
  status  显示 vLLM Semantic Router 服务状态
  stop    停止 vLLM Semantic Router
```

> [!TIP]
> 您可以通过设置 HF_ENDPOINT、HF_TOKEN 和 HF_HOME 环境变量来配置 Hugging Face 凭证。

```bash
# 设置环境变量（可选）
export HF_ENDPOINT=https://huggingface.co  # 或使用镜像：https://hf-mirror.com
export HF_TOKEN=your_token_here  # 仅用于受限模型
export HF_HOME=/path/to/cache  # 可选：自定义缓存目录

# 启动服务 - 模型会自动下载
# 环境变量会自动传递到容器
vllm-sr serve
```

## 文档 📖

如需完整文档（包括详细的设置说明、架构指南和 API 参考），请访问：

完整文档请阅读 **[Docs](https://vllm-semantic-router.com/)**

文档包括：

- **[安装指南](https://vllm-semantic-router.com/docs/installation/)** - 完整的安装说明
- **[系统架构](https://vllm-semantic-router.com/docs/overview/architecture/system-architecture/)** - 技术深度解析
- **[模型训练](https://vllm-semantic-router.com/docs/training/training-overview/)** - 分类模型工作原理
- **[API 参考](https://vllm-semantic-router.com/docs/api/router/)** - 完整的 API 文档
- **[仪表盘](https://vllm-semantic-router.com/docs/overview/dashboard)** - vLLM Semantic Router 仪表盘

## 社区 👋

如有问题、反馈或想要贡献，请加入 vLLM Slack 的 `#semantic-router` 频道。

### 社区会议 📅

我们每两周举办一次社区会议，与不同时区的贡献者同步：

- **每月第一个周二**：美东时间上午 9:00-10:00（适合美东、欧洲和亚太地区的贡献者）
  - [Zoom 链接](https://us05web.zoom.us/j/84122485631?pwd=BB88v03mMNLVHn60YzVk4PihuqBV9d.1)
  - [Google 日历邀请](https://us05web.zoom.us/meeting/tZAsdeuspj4sGdVraOOR4UaXSstrH2jjPYFq/calendar/google/add?meetingMasterEventId=4jjzUKSLSLiBHtIKZpGc3g)
  - [ics 文件](https://drive.google.com/file/d/15wO8cg0ZjNxdr8OtGiZyAgkSS8_Wry0J/view?usp=sharing)
- **每月第三个周二**：美东时间下午 1:00-2:00（适合美东和加州的贡献者）
  - [Zoom 链接](https://us06web.zoom.us/j/86871492845?pwd=LcTtXm9gtGu23JeWqXxbnLLCCvbumB.1)
  - [Google 日历邀请](https://us05web.zoom.us/meeting/tZIlcOispzkiHtH2dlkWlLym68bEqvuf3MU5/calendar/google/add?meetingMasterEventId=PqWz2vk7TOCszPXqconGAA)
  - [ics 文件](https://drive.google.com/file/d/1T54mwYpXXoV9QfR76I56BFBPNbykSsTw/view?usp=sharing)
- 会议录像：[YouTube](https://www.youtube.com/@vLLMSemanticRouter/videos)

欢迎加入我们，讨论最新进展、分享想法，共同推进项目发展！

## 引用

如果您在研究或项目中发现 Semantic Router 有帮助，请考虑引用：

```
@misc{semanticrouter2025,
  title={vLLM Semantic Router},
  author={vLLM Semantic Router Team},
  year={2025},
  howpublished={\url{https://github.com/vllm-project/semantic-router}},
}
```

## Star 历史 🔥

我们于 2025 年 8 月 31 日开源了这个项目。我们热爱开源和协作 ❤️

[![Star History Chart](https://api.star-history.com/svg?repos=vllm-project/semantic-router&type=Date)](https://www.star-history.com/#vllm-project/semantic-router&Date)

## 赞助商 👋

感谢我们的赞助商的支持：

---

[**AMD**](https://www.amd.com) 为我们提供 GPU 资源和 [ROCm™](https://www.amd.com/en/products/software/rocm.html) 软件，用于训练和研究前沿路由模型、增强端到端测试以及构建在线模型演示平台。

<div align="center">
<a href="https://www.amd.com">
  <img src="../website/static/img/amd-logo.svg" alt="AMD" width="40%"/>
</a>
</div>

---
