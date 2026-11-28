# 🎯 个人高考成绩追踪系统

[![CI](https://github.com/sx0528/grades/actions/workflows/ci.yml/badge.svg)](https://github.com/sx0528/grades/actions/workflows/ci.yml)

## ⬇️ 下载（无需懂编程）

前往 [Releases 页面](https://github.com/sx0528/grades/releases/latest) 下载：

| 文件 | 适合谁 | 用法 |
|------|--------|------|
| `GradeTracker-setup-x.x.x.exe` | 普通用户 | 双击安装，桌面出现快捷方式 |
| `GradeTracker-win64.zip` | 免安装用户 | 右键解压后双击 `GradeTracker.exe` |

首次运行若提示「Windows 已保护你的电脑」，点「更多信息 → 仍要运行」即可。

基于 Python + Streamlit 的本地高考成绩追踪与分析工具，支持新高考"3+3"与"3+1+2"两种模式，数据全部保存在本地。提供**学生端**（个人成绩追踪）与**教师端**（班级成绩一键导入与分析）双模式，并打包为 Windows 桌面程序。

## 功能

### 学生端

- **用户系统** — 姓名注册、密码登录（PBKDF2-SHA256 加盐哈希存储）
- **选科配置** — 按高考模式选择科目，仅需设置一次
- **成绩录入** — 语数英、选科（原始分/赋分后）、总分、班级/年级排名、考试类型
- **环比分析** — 与上次考试对比总分与排名变化、单科增减摘要
- **学科雷达图** — 最近一次 vs 历次平均 vs 目标分
- **赋分等级** — 按官方赋分区间映射 A~E 等级并追踪升降
- **目标与差距** — 设置目标总分/各科目标分，自动计算差距
- **位次百分位** — 配置班级/年级人数，换算"前 X%"并绘制趋势
- **趋势图表** — 总分趋势、排名趋势（支持按考试类型筛选）
- **数据管理** — 表格勾选删除、Excel/CSV 导入导出、数据完整性自动检查

### 教师端

- **班级设置** — 班级名称、统计科目、学生名单（核对未交成绩）
- **批量导入** — 全班成绩 Excel/CSV 一键导入：科目列自动识别、缺"总分"自动求和、
  非数字分数按缺考处理、同学生同日期重复导入自动覆盖、提供导入模板
- **班级分析** — 总分排名、各科平均分/及格率/优秀率（语数英按 150、其余按 100）、
  分数分布、平均分趋势、进退步榜
- **学生报告** — 单个学生环比卡片、各科趋势、雷达图（vs 班级平均）、
  班级对比表（各科差值+名次）、个人成绩单导出
- **单条录入** — 个别学生补录

### 桌面版

- `run_app.py` 为 PyInstaller 打包入口，`packaging/GradeTracker.iss` 为 Inno Setup 安装包脚本
- 打包后无需安装 Python，双击启动并自动打开浏览器；数据保存在程序目录旁

## 测试

```bash
# 端到端功能测试（学生端 + 教师端，32 项，在临时目录中隔离运行，不碰本地数据）
python grades_app/tests_functional.py
```

测试不依赖机器路径，也不需要预先准备数据：脚本会自建临时工作目录、注册用户、录入成绩、核对落盘结果，最后自动清理。

CI 配置在 `.github/workflows/ci.yml`：每次推送到 `main` 和每个 PR 都会在 Python 3.11 / 3.12 上跑一遍。打 `v*` 标签时由 `.github/workflows/release.yml` 先跑测试再自动创建 Release（附件为源码包，Windows 安装包仍需本地打包）。

## 技术栈

- Python / Streamlit / Pandas / Plotly / openpyxl
- 本地文件存储（JSON 配置 + CSV 数据）
- 测试：Streamlit AppTest 端到端
- 打包：PyInstaller + Inno Setup

## 运行方式

```bash
# 1. 克隆仓库
git clone https://github.com/sx0528/grades.git
cd grades

# 2. 安装依赖
pip install -r grades_app/requirements.txt

# 3. 启动应用
streamlit run grades_app/portal.py
```

## 数据说明

学生数据保存在 `grades_app/user_data/` 下：

- `users_config.json` — 用户账户、选科、目标分、人数基准等配置
- `<用户名>_<模式>.csv` — 各用户成绩明细

教师数据保存在 `grades_app/teacher_data/<教师名>_教师/` 下：

- `grades.csv` — 全班成绩明细（含各场次）

以上目录即数据库，定期用"导出 Excel"功能备份即可（卸载/重装程序不会清除数据）。

## 说明

本项目为高中时期开发的学习型项目，用于探索 Python 编程与 AI 辅助开发，仅供本地测试使用。欢迎建议与反馈。

## 许可

本项目基于 [MIT License](LICENSE) 开源。

## 作者

Xin Song
