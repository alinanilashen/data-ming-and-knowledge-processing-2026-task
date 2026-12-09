# OpenPick 开源项目智能选型与学习系统

- 对应挑战任务：基于数据挖掘的开源项目推荐与技术选型
- 项目成员：[@alinanilashen](https://github.com/alinanilashen)（个人独立完成）

OpenPick 将开发需求拆成技术角色，推荐候选开源项目，并展示组合方案的依据。用户可以在 Explore 查看项目、依赖关系和聚类结果，在 Build 跟随参考步骤实践，在 Learn 查看相关知识和可复现的示例。

## 本地运行

在 Windows PowerShell 中进入课程仓库的 `challenges/OpenPick` 目录。使用 Python 3.11，主要依赖包括 Streamlit、scikit-learn、pandas、mlxtend 和 Plotly，完整版本见 [requirements.txt](requirements.txt)。

```powershell
py -3.11 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
$env:OPENPICK_ACCEPTANCE_PROJECTS = Join-Path ([IO.Path]::GetTempPath()) ('openpick-task11-' + [guid]::NewGuid())
New-Item -ItemType Directory -Path $env:OPENPICK_ACCEPTANCE_PROJECTS
.venv\Scripts\python.exe -m streamlit run app.py --server.address 127.0.0.1 --server.port 8512
```

访问 <http://127.0.0.1:8512>。上面的临时目录用于保存演示记录。要继续查看同一批记录，请复用该目录。

## 无需模型密钥的示例

1. 输入“需要 Python Web 服务以及地理数据可视化，展示已有地理数据”，点击“创建项目”。
2. 在 Pick 选择“手动确认技术角色”，分别填写“Web 框架 / Web Framework / python web framework”和“地理数据可视化 / Data Visualization / geospatial”。
3. 点击“确认并获取推荐”，生成技术方案。选择同时包含 Pyramid 和 Geoplot 的方案并保存。
4. 在“我的项目”恢复方案并打开 Build，进入 Learn 核对 GeoJSON 坐标顺序及地图响应。

## 数据与算法

随附的 `data/openpick.db` 固定快照包含 149 个 GitHub 项目和 7,996 条直接依赖声明。系统结合文本相似度、K-Means 聚类、分类和 Apriori 关联规则提供推荐依据，并检查直接依赖的版本约束与环境条件。关联规则只描述当前样本中的共现情况，各子集的有效事务数以 `data/apriori_v4/` 中对应快照为准。

`algorithms/` 包含算法实现，`services/` 负责推荐与方案生成，`knowledge_base/` 包含学习内容和实践模板。提交保留运行和测试所需的数据及实验结果，省略历史备份和本地配置。

## 测试

从项目目录运行以下命令。

```powershell
.venv\Scripts\python.exe -B -m unittest discover -s tests
```
