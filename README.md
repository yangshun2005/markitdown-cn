

> **[中文化] markitdown**
>
> 此项目是 [microsoft/markitdown](https://github.com/microsoft/markitdown) 的中文翻译版本。
> - 原项目 Stars: 199086
> - 主语言: Python
> - 许可证: MIT
> - 翻译日期: 2026-11-30
> - 原始 README: [README_en.md](README_en.md)
>
> 说明：下方 README 正文为**原项目文档的中文翻译**，力求忠于原文；本页顶部的「中文快速上手」为**面向中文用户的补充导读**（非原文内容），目的是让你不用读完整篇 README 就能先把项目跑起来。
>
> 如有翻译不准确之处，欢迎提 Issue 或 PR。

---


## 🚀 中文快速上手（补充导读，非原文）

### 这是什么 / 解决什么问题

MarkItDown 是微软开源的轻量级 Python 工具，用于把各种文件转换成 Markdown，供 LLM 和文本分析流程使用。它重点保留文档结构（标题、列表、表格、链接等），输出面向文本分析工具而非高保真人工阅读。支持 PDF、PowerPoint、Word、Excel、图片、音频、HTML、CSV/JSON/XML、ZIP、YouTube URL、EPub 等格式。

### 快速上手（最短路径）

1. 创建并激活虚拟环境（以标准 Python 为例）：
   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```
2. 安装（含全部可选依赖）：
   ```bash
   pip install 'markitdown[all]'
   ```
3. 转换文件并输出到终端：
   ```bash
   markitdown path-to-file.pdf > document.md
   ```
4. 或用 `-o` 指定输出文件：
   ```bash
   markitdown path-to-file.pdf -o document.md
   ```
5. 也可通过管道输入：
   ```bash
   cat path-to-file.pdf | markitdown
   ```

### 环境要求

- **操作系统**：原文未明确限定；官方 Dockerfile 基于 `python:3.13-slim-trixie`（Debian）。
- **Python 版本**：3.10 至 3.14。
- **依赖**：按需安装可选依赖，如 `[pdf]`、`[docx]`、`[pptx]`、`[xlsx]`、`[xls]`、`[outlook]`、`[audio-transcription]`、`[youtube-transcription]`、`[az-doc-intel]`、`[az-content-understanding]`，或 `[all]` 全装。
- **Docker 运行时依赖**：Dockerfile 中安装了 `ffmpeg` 和 `libimage-exiftool-perl`。
- **网络提示**：图片描述和语音转录依赖网络托管服务；国内网络环境可能需要更换 pip 镜像源或配置加速下载。

### 常见坑与注意事项

- **安全风险**：MarkItDown 以当前进程权限执行 I/O，会访问进程本身可访问的资源；在不可信环境中需净化输入，并调用范围最窄的 `convert_*` 函数（如 `convert_stream()`、`convert_local()`）。
- **图片描述与语音转录依赖网络服务**：这两项功能并非纯本地运行。
- **可选依赖需按格式安装**：只装 `markitdown` 而不加 `[all]` 或对应格式的 extra，相应格式可能无法转换。
- **插件默认关闭**：需用 `--use-plugins` 启用；`markitdown-ocr` 插件若未提供 `llm_client`，OCR 会被静默跳过并回退到内置转换器。

---



---

# MarkItDown

[![PyPI](https://img.shields.io/pypi/v/markitdown.svg)](https://pypi.org/project/markitdown/)
![PyPI - Downloads](https://img.shields.io/pypi/dd/markitdown)

> [!IMPORTANT]
> MarkItDown 以当前进程的权限执行 I/O。与 `open()` 或 `requests.get()` 一样，它会访问进程本身可访问的资源。在不可信环境中请对输入进行净化处理，并调用用例所需的最窄 `convert_*` 函数（例如 `convert_stream()` 或 `convert_local()`）。更多信息请参阅文档的[安全注意事项](#security-considerations)章节。

MarkItDown 是一个轻量级 Python 工具，用于将各种文件转换为 Markdown，以供 LLM 及相关文本分析流水线使用。在这方面，它最接近 [textract](https://github.com/deanmalmgren/textract)，但侧重于以 Markdown 保留重要的文档结构和内容（包括：标题、列表、表格、链接等）。虽然输出通常相当美观且对人类友好，但它的目标是供文本分析工具使用——对于需要高保真、供人类阅读的文档转换，它可能不是最佳选择。

MarkItDown 目前支持从以下格式转换：

- PDF
- PowerPoint
- Word
- Excel
- 图片（EXIF 元数据和图像描述）
- 音频（EXIF 元数据和语音转录）
- HTML
- 基于文本的格式（CSV、JSON、XML）
- ZIP 文件（遍历其内容）
- YouTube URL
- EPub
- ……以及更多！

注意：图像描述和语音转录依赖网络托管服务。

## 为什么选择 Markdown？

Markdown 极其接近纯文本，标记或格式极少，但仍能表示重要的文档结构。主流 LLM（如 OpenAI 的 GPT-4o）原生“使用”Markdown，并经常在回复中主动融入 Markdown。这表明它们已在大量 Markdown 格式文本上训练，能很好地理解它。附带的好处是，Markdown 约定也非常节省 token。

## 前置条件
MarkItDown 需要 Python 3.10 至 3.14。建议使用虚拟环境以避免依赖冲突。

使用标准 Python 安装时，可通过以下命令创建并激活虚拟环境：

```bash
python -m venv .venv
source .venv/bin/activate
```

如果使用 `uv`，可这样创建虚拟环境：

```bash
uv venv --python=3.12 .venv
source .venv/bin/activate
# 注意：在此虚拟环境中安装包时，请务必使用 'uv pip install' 而非 'pip install'
```

如果使用 Anaconda，可这样创建虚拟环境：

```bash
conda create -n markitdown python=3.12
conda activate markitdown
```

## 安装

使用 pip 安装 MarkItDown：`pip install 'markitdown[all]'`。也可以从源码安装：

```bash
git clone git@github.com:microsoft/markitdown.git
cd markitdown
pip install -e 'packages/markitdown[all]'
```

## 用法

### 命令行

```bash
markitdown path-to-file.pdf > document.md
```

或使用 `-o` 指定输出文件：

```bash
markitdown path-to-file.pdf -o document.md
```

也可以管道传入内容：

```bash
cat path-to-file.pdf | markitdown
```

### 可选依赖
MarkItDown 提供可选依赖，用于启用各种文件格式。本文档前面已通过 `[all]` 选项安装了所有可选依赖。但你也可以单独安装以获得更多控制。例如：

```bash
pip install 'markitdown[pdf, docx, pptx]'
```

将只安装 PDF、DOCX 和 PPTX 文件的依赖。

目前可用的可选依赖如下：

* `[all]` 安装所有可选依赖
* `[pptx]` 安装 PowerPoint 文件的依赖
* `[docx]` 安装 Word 文件的依赖
* `[xlsx]` 安装 Excel 文件的依赖
* `[xls]` 安装旧版 Excel 文件的依赖
* `[pdf]` 安装 PDF 文件的依赖
* `[outlook]` 安装 Outlook 邮件的依赖
* `[az-doc-intel]` 安装 Azure Document Intelligence 的依赖
* `[az-content-understanding]` 安装 Azure Content Understanding 的依赖
* `[audio-transcription]` 安装 wav 和 mp3 文件音频转录的依赖
* `[youtube-transcription]` 安装获取 YouTube 视频转录的依赖

### 插件

MarkItDown 也支持第三方插件。插件默认禁用。列出已安装的插件：

```bash
markitdown --list-plugins
```

启用插件：

```bash
markitdown --use-plugins path-to-file.pdf
```

查找可用插件，可在 GitHub 搜索标签 `#markitdown-plugin`。开发插件请参阅 `packages/markitdown-sample-plugin`。

#### markitdown-ocr 插件

`markitdown-ocr` 插件为 PDF、DOCX、PPTX 和 XLSX 转换器增加 OCR 支持，使用 LLM Vision 从嵌入图片中提取文本——与 MarkItDown 已用于图像描述的 `llm_client` / `llm_model` 模式相同。无需新的 ML 库或二进制依赖。

**安装：**

```bash
pip install markitdown-ocr
pip install openai  # 或任何 OpenAI 兼容客户端
```

**用法：**

传入与图像描述相同的 `llm_client` 和 `llm_model`：

```python
from markitdown import MarkItDown
from openai import OpenAI

md = MarkItDown(
    enable_plugins=True,
    llm_client=OpenAI(),
    llm_model="gpt-4o",
)
result = md.convert("document_with_images.pdf")
print(result.markdown)
```

如果未提供 `llm_client`，插件仍会加载，但 OCR 会被静默跳过，转而使用标准内置转换器。

详细文档请参阅 [`packages/markitdown-ocr/README.md`](packages/markitdown-ocr/README.md)。

### Azure Content Understanding

[Azure Content Understanding](https://learn.microsoft.com/azure/ai-services/content-understanding/) 提供更高质量的转换，支持结构化字段提取（YAML front matter）、多模态支持（文档、图片、音频、视频）以及可配置的分析器。

安装：`pip install 'markitdown[az-content-understanding]'`

#### 何时使用 Content Understanding

当你需要内置转换器或 Document Intelligence 转换器无法提供的能力时，Content Understanding 是理想选择：

- **音频和视频文件** —— CU 是视频的唯一选择，也是音频更高质量的云选项。内置转换器不支持视频，音频转录也仅为基础功能。
- **结构化字段提取** —— [预构建](https://learn.microsoft.com/azure/ai-services/content-understanding/concepts/prebuilt-analyzers)或[自定义构建](https://learn.microsoft.com/azure/ai-services/content-understanding/how-to/customize-analyzer-content-understanding-studio?tabs=portal)的分析器可提取领域特定字段（发票金额、收据日期、合同条款），并序列化为 YAML front matter。内置转换器和 Doc Intel 集成均不暴露字段。
- **更高质量的文档提取** —— 基于云的布局分析和 OCR，适用于扫描版 PDF、复杂表格和多页文档。
- **所有模态的单一 API** —— 一个 `cu_endpoint` 即可处理文档、图片、音频和视频，并自动路由分析器。

| 能力 | 内置转换器 | Azure Document Intelligence | Azure Content Understanding |
|------------|---------------------|-----------------------------|-----------------------------|
| 文档转换 | 离线、格式特定提取 | 云布局提取 | 云多模态提取 |
| 结构化字段 | 不可用 | 来自模型或查询字段的 YAML front matter | 来自分析器字段的 YAML front matter |
| 自定义分析器/模型 | 不可用 | 通过 `docintel_model_id` 支持 | 通过 `cu_analyzer_id` 支持 |
| 音频和视频 | 基础音频，无视频 | 不支持 | 音频和视频分析器 |
| 成本 | 仅本地计算 | 计费的 Azure API 调用 | 计费的 Azure API 调用 |

**CLI：**

```bash
markitdown path-to-file.pdf --use-cu --cu-endpoint "<content_understanding_endpoint>"
```

端点也可在环境中设置一次，这样调用方只需 `--use-cu`：

```bash
export MARKITDOWN_CU_ENDPOINT="<content_understanding_endpoint>"
markitdown path-to-file.pdf --use-cu
```

**Python API：**

```python
from markitdown import MarkItDown

# 零配置 —— 按文件类型自动选择分析器
md = MarkItDown(cu_endpoint="<content_understanding_endpoint>")
result = md.convert("report.pdf")   # 文档 → prebuilt-documentSearch
result = md.convert("meeting.mp4")  # 视频 → prebuilt-videoSearch
result = md.convert("call.wav")     # 音频 → prebuilt-audioSearch
print(result.markdown)
```

**使用自定义分析器**（用于领域特定字段提取）：

```python
md = MarkItDown(
    cu_endpoint="<content_understanding_endpoint>",
    cu_analyzer_id="my-invoice-analyzer",
)
result = md.convert("invoice.pdf")
print(result.markdown)
# 输出包含带提取字段的 YAML front matter：
# ---
# contentType: document
# fields:
#   VendorName: CONTOSO LTD.
#   InvoiceDate: '2019-11-15'
# ---
# <!-- page 1 -->
# ...
```

设置 `cu_analyzer_id` 后，转换器会根据分析器的模态自动将其限定到兼容的文件类型。不兼容的类型（例如用文档分析器处理音频文件）会自动路由到默认预构建分析器。

**成本说明：** 对 CU 路由格式的每次 `convert()` 调用都是一次计费的 Azure API 调用。使用 `cu_file_types` 限制哪些格式路由到 CU：

```python
from markitdown.converters import ContentUnderstandingFileType

md = MarkItDown(
    cu_endpoint="<content_understanding_endpoint>",
    cu_file_types=[ContentUnderstandingFileType.PDF],  # 仅 PDF 使用 CU
)
```

关于 Azure Content Understanding 的更多信息请见[此处](https://learn.microsoft.com/azure/ai-services/content-understanding/)。

### Azure Document Intelligence

使用 Microsoft Document Intelligence 进行转换：

```bash
export AZURE_API_KEY="<document_intelligence_api_key>"
markitdown path-to-file.pdf -o document.md -d -e "<document_intelligence_endpoint>"
```

端点也可在环境中设置一次，这样调用方只需 `-d`：

```bash
export MARKITDOWN_DOCINTEL_ENDPOINT="<document_intelligence_endpoint>"
markitdown path-to-file.pdf -o document.md -d
```

如果未设置 `AZURE_API_KEY`，MarkItDown 使用 `DefaultAzureCredential`。

从 CLI 选择模型、配置分析附加功能或请求字段：

```bash
markitdown document.pdf --use-docintel \
  --endpoint "<document_intelligence_endpoint>" \
  --docintel-model-id prebuilt-layout \
  --docintel-features "ocrHighResolution,styleFont" \
  --docintel-query-fields "Title,Author"
```

默认不启用任何分析附加功能。使用 `--docintel-features` 选择启用，
或用 `--docintel-features none` 显式请求不启用附加功能。分析附加功能
和查询字段仅适用于 OCR 支持的输入，如 PDF 和图片。

可用的功能值为 `barcodes`、`formulas`、`keyValuePairs`、
`languages`、`ocrHighResolution` 和 `styleFont`。`formulas`、
`ocrHighResolution` 和 `styleFont` 功能会产生额外费用，`queryFields`
附加功能也是如此，其定价与其他附加功能不同。
详情请参阅
[Document Intelligence 附加功能文档](https://learn.microsoft.com/azure/ai-services/document-intelligence/concept/add-on-capabilities?view=doc-intel-4.0.0)
和[定价](https://azure.microsoft.com/pricing/details/document-intelligence/)。

关于如何设置 Azure Document Intelligence 资源的更多信息请见[此处](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/how-to-guides/create-document-intelligence-resource?view=doc-intel-4.0.0)

### Python API

Python 中的基本用法：

```python
from markitdown import MarkItDown

md = MarkItDown(enable_plugins=False) # 设为 True 以启用插件
result = md.convert("test.xlsx")
print(result.markdown)
```

在 Python 中使用 API 密钥进行 Document Intelligence 转换：

```python
from azure.core.credentials import AzureKeyCredential
from markitdown import MarkItDown

md = MarkItDown(
    docintel_endpoint="<document_intelligence_endpoint>",
    docintel_credential=AzureKeyCredential("<document_intelligence_api_key>"),
)
result = md.convert("test.pdf")
print(result.markdown)
```

省略 `docintel_credential` 时，若设置了 `AZURE_API_KEY` 则使用它，否则使用
`DefaultAzureCredential`。

配置模型、分析附加功能和结构化查询字段：

```python
from azure.ai.documentintelligence.models import DocumentAnalysisFeature
from markitdown import MarkItDown

md = MarkItDown(
    docintel_endpoint="<document_intelligence_endpoint>",
    docintel_model_id="prebuilt-layout",
    docintel_features=[
        DocumentAnalysisFeature.OCR_HIGH_RESOLUTION,
        DocumentAnalysisFeature.STYLE_FONT,
    ],
    docintel_query_fields=["Title", "Author"],
)
result = md.convert("test.pdf")
print(result.markdown)
```

省略 `docintel_features` 或设为 `docintel_features=[]` 以请求不启用分析
附加功能。提供查询字段时，MarkItDown 会自动启用所需的 `queryFields` 附加功能。
返回结构化字段的模型会将其作为 YAML front matter 前置到 Markdown。
单个文档使用顶层 `fields` 映射。当服务返回多个文档时，front matter
改为包含按服务顺序排列的 `documents` 列表，每个文档有单独的 `fields` 映射。
未提取到字段的文档在该列表中保留空映射；当所有文档字段均为空时不输出
front matter。选择组表示为所选值的列表。

使用大型语言模型进行图像描述（目前仅适用于 pptx 和图片文件），请提供 `llm_client` 和 `llm_model`：

```python
from markitdown import MarkItDown
from openai import OpenAI

client = OpenAI(max_retries=5)
md = MarkItDown(llm_client=client, llm_model="gpt-4o", llm_prompt="optional custom prompt")
result = md.convert("example.jpg")
print(result.markdown)
```

`max_retries` 控制 OpenAI 客户端对可重试错误的自动重试（默认为 2）；`5` 允许最多六次带退避的尝试。请参阅 [OpenAI SDK 重试文档](https://github.com/openai/openai-python#retries)。

如果任一次尝试成功，图像转换会正常继续。如果客户端在耗尽重试后抛出错误，或遇到不可重试的错误，MarkItDown 会尝试其他适用的转换器，仅当全部失败时才抛出 `FileConversionException`。

### Docker

```sh
docker build -t markitdown:latest .
docker run --rm -i markitdown:latest < ~/your-file.pdf > output.md
```

## 贡献

在开始重要工作之前，请阅读[贡献什么](#what-to-contribute)，其中描述了本仓库的范围内外。

本项目欢迎贡献和建议。大多数贡献需要你同意
贡献者许可协议（CLA），声明你有权且实际授予我们
使用你的贡献的权利。详情请访问 https://cla.opensource.microsoft.com。

提交 Pull Request 时，CLA 机器人会自动判断你是否需要提供
CLA 并相应地装饰 PR（例如状态检查、评论）。只需遵循机器人
提供的说明。使用我们的 CLA 时，所有仓库只需执行一次。

本项目已采用 [Microsoft 开源行为准则](https://opensource.microsoft.com/codeofconduct/)。
更多信息请参阅[行为准则 FAQ](https://opensource.microsoft.com/codeofconduct/faq/)，或
联系 [opencode@microsoft.com](mailto:opencode@microsoft.com) 提出其他问题或评论。

### 贡献什么

MarkItDown 是一个 Python 工具，用于将文件转换为 Markdown 以供 LLM 及相关文本分析流水线使用。本仓库旨在提供可集成到其他系统中的 Python 库——而非构建在其上的最终用户应用。

#### 范围内

- 提升现有转换器的保真度（新格式的添加较为谨慎——尤其是当它们引入新依赖时。大多数情况下，新格式可通过[第三方插件](#extending-markitdown-without-changing-this-repository)更好地支持。）
- Bug 修复、性能改进和安全修复
- `markitdown` 命令行界面
- `markitdown-mcp` 包
- 测试、文档和开发者工具

#### 范围外

我们无法接受额外的应用、服务或服务器。这包括：

- Web 服务器、REST 或 HTTP API，以及托管转换服务
- Web 前端和基于浏览器的用户界面
- 桌面和移动应用（PyQt、PySide、Tkinter、Electron、Flutter 等）

这类项目确实很有用，我们更希望看到它们蓬勃发展而非被拒之门外。如果你有兴趣为 MarkItDown 提供 Web 服务、API 或图形应用，请将其作为依赖 [PyPI 上的 `markitdown`](https://pypi.org/project/markitdown/) 的独立包或项目来维护。

### 不修改本仓库扩展 MarkItDown

MarkItDown 支持第三方插件，因此新格式的支持可以独立于本仓库发布和安装：

```sh
markitdown --list-plugins
markitdown --use-plugins path-to-file.pdf
```

请参阅 `packages/markitdown-sample-plugin` 开始，并为你的仓库打上 `#markitdown-plugin` 标签，以便他人