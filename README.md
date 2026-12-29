# 课程资料整理工具（Course Material Organizer）

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](./LICENSE)

## 一句话简介

这是一个计划使用 Python 编写的轻量级命令行（CLI）工具，旨在帮助高校学生按**课程名称、学期与文件日期**自动归类、重命名和检索分散在本地电脑中的课件、实验报告与复习资料。

## 项目状态

**当前状态：设计阶段 / 开发中（尚未发布可用版本）。**

- 本仓库目前为《开源软件开发实践》课程的实验项目与前期架构仓库。
- 当前仅完成了项目需求规划、开源许可证合规分析与文档结构搭建，**核心 Python 代码尚未实现**，请勿将其作为成熟生产工具直接用于重要文件批处理。

## 安装或获取

**当前为设计阶段，暂无安装包与可执行发行版。**

- **计划运行环境**：Python 3.10 及以上版本（跨平台支持 Windows / macOS / Linux，优先使用 Python 标准库 `pathlib`、`argparse`、`shutil` 等，尽量保持零外部依赖）。
- **你现在可以做什么（下一步入口）**：
  1. 克隆或浏览本仓库，了解项目规划与合规分析：
     ```bash
     git clone [https://github.com/mingyueqishan/](https://github.com/mingyueqishan/)24039100050-license-lab.git
     cd 24039100050-license-lab
     ```
  2. 阅读 [**项目设计与开发路线图（DESIGN.md）**](./DESIGN.md)，查看核心命令设计与目录归档规则规划。
  3. 阅读 [**许可证选择与合规分析（compliance-analysis.md）**](./compliance-analysis.md)，了解本项目的开源授权决策依据。

## 使用说明

由于核心功能尚未编码完成，**以下为当前阶段可执行的最小核查操作**（待 v0.1.0 开发完成后，此处将更新为经实测验证的 CLI 运行命令）：

1. 打开仓库根目录的 [`DESIGN.md`](./DESIGN.md)，查看计划支持的命令行子命令设计（如按课程扫描、试运行预览 `--dry-run`、自动归档等）。
2. 如果你对默认目录归档规则（如 `学期/课程名/资料类型/`）有改进建议，请直接前往本仓库的 [Issues 页面](https://github.com/mingyueqishan/24039100050-license-lab/issues) 提交需求描述。

> 说明：为保证文档真实可核查，本节不展示尚未实现或未经实际运行的安装与执行命令。

## 项目结构与依赖

### 当前仓库文件结构

```text
24039100050-license-lab/
├── LICENSE                  # Apache License 2.0 许可证全文
├── README.md                # 项目说明文档（当前文件）
├── DESIGN.md                # 项目初步设计方案与后续开发路线图
└── compliance-analysis.md   # 开源目标自评与候选许可证对比分析文档
