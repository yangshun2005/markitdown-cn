# 测试组织

当回归问题可以用输入文件加预期或禁止的输出字符串表达时，优先使用共享的转换矩阵：

- 将输入文件放在 `test_files/`，在 `_test_vectors.py` 中定义用例。
- `test_cli_vectors.py` 通过 CLI 执行适用的向量。
- `test_module_vectors.py` 通过库的文件、流和 URI 入口执行这些向量。

需要自定义设置、mock、转换选项或结构断言的测试，应放入对应格式的现有文件。辅助函数和 fixture 保留在该文件中，除非多个测试套件确实需要共享。相关测试添加到合适的章节，不要为每个 bug 或功能新建文件。

| 测试文件 | 范围 |
| --- | --- |
| `test_docx.py` | Word 文档、数学公式、样式、批注和图片钩子 |
| `test_pptx.py` | PowerPoint 幻灯片、标题、备注、图表、SVG 和图片钩子 |
| `test_xlsx.py` | 电子表格兼容性和图片钩子，包括 XLS 边界 |
| `test_pdf.py` | PDF 表格、编号、页面清理和提取回退 |
| `test_csv.py` | CSV 转义、空行和行尾符 |
| `test_html.py` | HTML 渲染、链接、图片和 Wikipedia 页面 |
| `test_rss.py` | RSS 和 Atom 正文、标题、元数据和链接 |
| `test_epub.py` | EPUB 归档路径、元数据和嵌入图片 |
| `test_outlook_msg.py` | Outlook MSG 属性和编码 |
| `test_image.py` | 图片说明和媒体元数据 |
| `test_youtube.py` | YouTube URL、提取、转录和回退 |
| `test_zip.py` | ZIP 条目和嵌套转换选项 |
| `test_docintel.py` | Document Intelligence 路由和客户端选项 |
| `test_cu.py` | Content Understanding 路由、转换和注册 |
| `test_cli_misc.py` | 向量矩阵之外的 CLI 行为，包括服务标志 |
| `test_module_misc.py` | 库基础设施、跨格式选项和无专用套件的格式 |

`test_module_misc.py` 包含流元数据、URI 处理、字符集检测、跨格式 LLM 选项，以及现有的 notebook 和音频回归测试。存在专用套件时，格式相关测试应放入该套件。

在 `packages/markitdown` 下运行测试套件：

```sh
hatch test
```

运行单个格式：

```sh
hatch test tests/test_docx.py
```

现有的远程、凭据、平台和可选依赖跳过条件仍然适用。合并时应保留测试主体、参数化、fixture 和跳过条件；对比收集到的用例以及测试结果，以发现意外丢失或被覆盖的测试。

`test_files/pdf_cleanup_{plain,form,mixed}.pdf` fixture 包含从 `test.pdf` 和 `REPAIR-2022-INV-001_multipage.pdf` 复制的页面。它们在不修改任一源 fixture 的情况下测试真实 PDF 解析、回退和清理。在安装了 PyMuPDF 的环境中，用 `python tests/test_files/generate_pdf_cleanup_fixtures.py` 重新构建；PyMuPDF 仅用于重建文件，运行核心测试不需要。