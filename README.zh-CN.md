# AutoCSR

**简体中文** · [English](./README.md)

AutoCSR 帮助临床数据团队从原始资料生成可编辑的临床研究报告（CSR）。系统将数据导入、清洗、分析、大纲、撰写、审阅和导出放在同一个项目里，支持按 ICH E3 结构生成 Word 草稿。报告中的统计结论和引用仍需人工审核，项目导出的文件不等同于已通过监管审查的申报材料。

## 可以做什么

- **整理数据**：导入 SDTM、ADaM、Excel、PDF 表单等资料，逐条接受、修改或拒绝清洗建议；将确认的规则导出为 `cleansing_pipeline.yaml`，供后续批次复用。
- **分析与撰写**：生成描述性统计、疗效和安全性分析等结果，编辑报告大纲，再按章节生成草稿。审阅时可以对照分析结果和引用来源。
- **协作审阅**：在段落中写批注，通过对话编辑章节，比较历史版本，并在需要时回滚。
- **导出与归档**：导出 DOCX、表图列表（TLF）或 eCTD M5.3.5 目录包；也支持 PDF、HTML、PPTX 和 Markdown。导出前可以预览 Word 样式。
- **体验示例**：首页提供肿瘤、罕见病、疫苗、儿科和心血管五类演示项目，使用合成数据。界面可在中文与英文之间切换。

## 本地启动

需要 Python 3.11 或更高版本。前端建议使用 Node.js 22.12 或更高的 22.x 版本。

在第一个终端启动后端：

```bash
git clone https://github.com/mycyg/AutoCSR.git
cd AutoCSR

python3 -m venv backend/.venv
source backend/.venv/bin/activate
python -m pip install -e "backend[test]"
cp backend/app/config/settings.example.yaml backend/app/config/settings.yaml

# 如需调用真实模型，在当前终端配置 LLM_API_KEY，
# 并按需设置 LLM_BASE_URL、LLM_MODEL，或编辑 settings.yaml。
cd backend
python -m uvicorn app.server.main:app --host 127.0.0.1 --port 8766
```

Windows PowerShell 下，可用 `python -m venv backend/.venv` 创建虚拟环境，用 `.\backend\.venv\Scripts\Activate.ps1` 激活，并用 `Copy-Item` 代替 `cp`。

在第二个终端，从仓库根目录启动前端：

```bash
cd frontend
npm install
npm run dev
```

打开 <http://127.0.0.1:5174>。选择合成数据示例或新建项目，依次进入**上传、清洗、分析、大纲、撰写、审查、导出**。在导出页面生成 DOCX 后，可从导出历史中下载；如果 Word 尚未刷新目录，选中目录并更新域。

## 不用密钥体验报告流程

在仓库根目录运行以下命令。脚本会在本地启动临时服务，以合成数据和模拟模型响应验证从撰写、对话编辑到 DOCX 导出的流程，不需要模型密钥。

```bash
source backend/.venv/bin/activate
python scripts/m5_e2e_test.py
```

成功后脚本会打印 DOCX 路径，可以检查封面、目录、章节和附录。

## 配置与真实数据

| 配置 | 用途 |
| --- | --- |
| `llm.base_url`、`llm.model` | 设置模型端点和模型名称。环境变量 `LLM_BASE_URL` 和 `LLM_MODEL` 可以覆盖配置。 |
| `llm.api_key` | 建议用环境变量 `LLM_API_KEY` 提供。不要提交真实密钥或本地 `settings.yaml`。 |
| `server.data_dir` | 项目数据目录。默认是仓库下的 `data/`，单个项目保存在 `data/projects/<pid>/`。 |
| `pipeline.llm_data_redaction` | 控制清洗建议环节提交给模型的数据范围。示例配置使用 `strict`。 |

示例配置以本机开发为目标。试用时先选合成数据。处理真实临床数据前，应确认所用模型端点、发送字段与日志留存符合组织要求；对外部署前，还需配置身份验证及访问控制，参见部署和合规指南。

## 更多文档

现有专题指南为英文：

- [快速上手](./docs/quickstart.md)
- [系统架构](./docs/architecture.md)
- [部署与备份](./docs/deployment.md)
- [审计与合规](./docs/compliance.md)
- [API](./docs/api.md)
- [开发贡献](./docs/contributing.md)

欢迎提交 Issue 和 PR，贡献前请参阅 [CONTRIBUTING.md](./CONTRIBUTING.md)。代码采用 [MIT 许可证](./LICENSE)。
