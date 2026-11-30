# MarkItDown OCR 插件

MarkItDown 的 LLM Vision 插件，用于从 PDF、DOCX、PPTX 和 XLSX 文件中嵌入的图片提取文本。

复用 MarkItDown 已支持的 `llm_client` / `llm_model` 模式（与图片描述相同）——无需新增 ML 库或二进制依赖。

## 功能

- **增强的 PDF 转换器**：从 PDF 内的图片提取文本，扫描文档支持整页 OCR 回退
- **增强的 DOCX 转换器**：对 Word 文档中的图片进行 OCR
- **增强的 PPTX 转换器**：对 PowerPoint 演示文稿中的图片进行 OCR
- **增强的 XLSX 转换器**：对 Excel 电子表格中的图片进行 OCR
- **上下文保留**：插入提取文本时保持文档结构和行文顺序

## 安装

需要 `markitdown>=0.1.8,<0.2.0`，该版本提供本插件使用的 Office 图片渲染钩子。安装插件会自动解析兼容的核心版本。

```bash
pip install markitdown-ocr
```

插件使用你已有的任意 OpenAI 兼容客户端。如尚未安装，请先安装：

```bash
pip install openai
```

## 用法

### 命令行

```bash
markitdown document.pdf --use-plugins --llm-client openai --llm-model gpt-4o
```

### Python API

像图片描述一样，将 `llm_client` 和 `llm_model` 传给 `MarkItDown()`：

```python
from markitdown import MarkItDown
from openai import OpenAI

md = MarkItDown(
    enable_plugins=True,
    llm_client=OpenAI(),
    llm_model="gpt-4o",
)

result = md.convert("document_with_images.pdf")
print(result.text_content)
```

如果未提供 `llm_client`，插件仍会加载，但会静默跳过 OCR——回退到标准内置转换器。

### 自定义提示词

为特殊文档覆盖默认提取提示词：

```python
md = MarkItDown(
    enable_plugins=True,
    llm_client=OpenAI(),
    llm_model="gpt-4o",
    llm_prompt="Extract all text from this image, preserving table structure.",
)
```

### 任意 OpenAI 兼容客户端

适用于任何遵循 OpenAI API 的客户端：

```python
from openai import AzureOpenAI

md = MarkItDown(
    enable_plugins=True,
    llm_client=AzureOpenAI(
        api_key="...",
        azure_endpoint="https://your-resource.openai.azure.com/",
        api_version="2024-02-01",
    ),
    llm_model="gpt-4o",
)
```

## 工作原理

调用 `MarkItDown(enable_plugins=True, llm_client=..., llm_model=...)` 时：

1. MarkItDown 通过 `markitdown.plugin` 入口点组发现插件
2. 调用 `register_converters()`，转发所有 kwargs（包括 `llm_client` 和 `llm_model`）
3. 插件用这些 kwargs 创建 `LLMVisionOCRService`
4. 注册四个 OCR 增强转换器，**优先级为 -1.0**——先于优先级 0.0 的内置转换器

转换文件时：

1. OCR 转换器接收文件
2. 从文档中提取嵌入图片
3. 每张图片连同提取提示词发送给 LLM
4. 返回的文本放在文档内容旁（XLSX 图片跟随其工作表的表格）
5. 若 LLM 调用失败，转换继续，仅缺少该图片的文本

DOCX、PPTX 和 XLSX 转换器继承各自核心实现，并覆盖同一个半私有方法 `_image_to_html`。核心负责原生内容、预处理和放置；插件提供转义后的 OCR HTML，经共享的 HTML 转 Markdown 渲染器处理。PDF 使用其独立的现有流水线。

## 支持的文件格式

### PDF

- 嵌入图片按位置提取（通过 `page.images` / 页面 XObject），就地 OCR，并按垂直阅读顺序与周围文本交错。
- **扫描版 PDF**（无可提取文本的页面）自动检测：每页以 300 DPI 渲染，作为整页图片发送给 LLM。
- **损坏的 PDF**（pdfplumber/pdfminer 无法打开，如 EOF 截断）改用 PyMuPDF 页面渲染重试，仍可恢复内容。

### DOCX

- 继承核心 DOCX 的预处理、样式、数学公式和 Mammoth 转换。
- Mammoth 将每张嵌入图片提供给 `_image_to_html`。OCR 片段在 Markdown 渲染前插入文档 HTML，而非替换到已完成的 Markdown 中。
- 块级片段必要时拆分所在段落，并保留在其表格单元格或列表项内。表格单元格换行遵循共享 HTML 转换器的现有局限。

### PPTX

- 支持图片形状、含图片的占位符形状以及组内图片。
- 继承核心的形状排序、原生文本、表格、图表和演讲者备注。
- 幻灯片内容现使用核心转换器的真实换行，而非旧插件的字面 `\n` 文本，并继承其空标题和空备注处理。
- 若配置了 `llm_client`，先请求 LLM 描述；未返回描述时回退到 OCR。

### XLSX

- 继承核心的工作簿修复和表格渲染；图片从同一修复后的工作簿读取。
- 图片列在工作表数据表之后的 `### Images in this sheet:` 小节下——不交错到表格行中。
- 工作表标题间距遵循核心转换器；不新增单元格位置标签。
- 旧版 `.xls` 文件仍由现有核心转换器处理，不做图片 OCR。

### 输出格式

每个提取的 OCR 块包装为：

```text
*[Image OCR]
<extracted text>
[End OCR]*
```

对于 Office 格式，识别文本在 Markdown 渲染前转义为字面 HTML 文本。因此 Markdown 转义和换行遵循共享 HTML 转换器：例如下划线可能被反斜杠转义，直接转换器结果使用 Markdown 硬换行。`MarkItDown` 随后会去除每行输出末尾的空白。识别为空时保留原生图片表示（XLSX 通常省略图片）。

重复的图片字节每次转换只识别一次，但结果会放在每个出现位置。缓存不跨文档或服务覆盖共享。

## 故障排查

### 输出中缺少 OCR 文本

最可能的原因是缺少 `llm_client` 或 `llm_model`。请检查：

```python
from openai import OpenAI
from markitdown import MarkItDown

md = MarkItDown(
    enable_plugins=True,
    llm_client=OpenAI(),   # required
    llm_model="gpt-4o",    # required
)
```

### 插件未加载

确认插件已安装并被发现：

```bash
markitdown --list-plugins   # should show: ocr
```

### API 错误

插件将 LLM API 错误作为警告传播并继续转换。请检查 API 密钥、配额，以及所选模型是否支持视觉输入。

对于 Office OCR，服务报告的错误会发出警告并保留原生图片渲染。自定义 OCR 服务抛出的异常会从直接转换器调用中传播；`MarkItDown` 可通过其常规回退行为重试另一个适用的转换器。

## 开发

### 运行测试

```bash
cd packages/markitdown-ocr
pytest tests/ -v
```

### 从源码构建

```bash
git clone https://github.com/microsoft/markitdown.git
cd markitdown
pip install -e 'packages/markitdown[docx,pptx,xlsx]' -e packages/markitdown-ocr
```

## 贡献

欢迎贡献！请参阅 [MarkItDown 仓库](https://github.com/microsoft/markitdown) 了解指南。

## 许可证

MIT — 见 [LICENSE](LICENSE)。

## 更新日志

### 0.1.0（初始发布）

- 针对 PDF、DOCX、PPTX、XLSX 的 LLM Vision OCR
- 扫描版 PDF 的整页 OCR 回退
- 上下文感知的内联文本插入
- 基于优先级的转换器替换（无需修改代码）