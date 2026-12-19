# PDFLongImage · PDF 转长图

基于 Python 和 PyQt5 的图形界面工具，用于把多页 PDF 批量转换为高分辨率长图，原为 OpenPrepTools 工具合集中的 0005 号工具。

## 功能特点

- 支持单个 PDF、多个 PDF，或包含多个 PDF 的文件夹批量转换。
- 可设置 1～5 倍的图像缩放比例。
- 可设置每张长图拼接的页数，自定义输出目录。
- 多线程并行处理，带有转换进度条和日志输出。
- 自动保存和加载上次使用的路径、缩放比例等设置（`settings.json`）。
- 重命名 PDF 时按文件名自动输出，批量处理结束后给出失败文件汇总。

## 环境要求

- Python 3.8 及以上
- 依赖：`PyQt5`、`PyMuPDF`、`Pillow`

## 安装与运行

```bash
pip install -r requirements.txt
python pdf_long_image.py
```

`logo_6.ico` 为窗口图标，请与脚本放在同一目录。

## 许可证

本项目源码采用 [MIT](LICENSE) 许可证。运行时依赖 PyQt5（GPL）等第三方组件，请遵守相应组件许可证。

---

返回 [Opivern 项目索引](https://github.com/Opivern/Index)
