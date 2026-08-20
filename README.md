# 编辑部教材风格模板（B5 · 可套用）

一套模块化的中文教材 / 学术专著 LaTeX 模板：每章一个独立文件夹，全部排版样式收敛在单个 `template.sty`，换书只需改字段、换内容，无需动样式。

## 目录结构

```
template/
├── main.tex                 # 主文件：文档类 + 加载样式 + 组装各部件（一般不细改）
├── template.sty             # 整体样式：页面/标题/页眉页脚/定理/图表/超链接
├── refs.bib                 # 参考文献数据库（可选）
├── frontmatter/
│   ├── cover.tex            # 封面 + 版权页（文字自动取自 main.tex 字段）
│   └── preface.tex          # 前言
├── chapters/                # 正文章节：每章一个独立文件夹
│   ├── ch01-introduction/
│   │   └── main.tex         # 第一章 引言
│   ├── ch02-core-theory/
│   │   └── main.tex         # 第二章 核心理论
│   └── ch03-experiments/
│       └── main.tex         # 第三章 实验与分析
├── backmatter/
│   ├── appendix.tex         # 附录
│   └── references.tex       # 参考文献接口（默认不启用）
├── figures/                 # 公共图片文件夹
└── .gitignore
```

## 快速上手

1. **改封面信息**：打开 `main.tex`，修改「模板字段」中的 `\booktitle`、`\authorname`、`\publisher`、`\bookedition`、`\bookisbn`，封面与版权页会自动生效。
2. **写正文**：进入 `chapters/` 下对应章的 `main.tex` 撰写；新增一章时复制一个章节文件夹，改章名，并在 `main.tex` 中追加一行 `\input{chapters/新文件夹/main}`。
3. **放图片**：图片放入 `figures/`，正文用 `\includegraphics{文件名}`（图片缺失时仅显示占位文字，不报错）。
4. **参考文献**：在 `refs.bib` 录入条目，取消 `main.tex` 中参考文献一行的注释。

## 编译

使用 **XeLaTeX**（模板含中文与 TikZ 绘制，勿用 pdfLaTeX）：

```bash
xelatex main.tex            # 无参考文献时，跑两遍生成目录
# 有参考文献时：xelatex -> bibtex -> xelatex -> xelatex
```

## 修改样式

所有版式集中在 `template.sty`，文件头部标注了各配置的入口：

| 想改什么 | 位置 |
| --- | --- |
| 页面边距 / 纸张 | 第 1 节 `\geometry`（纸张类型请同步改 `main.tex` 的 `documentclass`） |
| 强调色 / 灰阶 | 第 2 节 `\definecolor` |
| 章 / 节标题版式 | 第 3、4 节 `\titleformat` |
| 目录样式 | 第 5 节 tocloft |
| 页眉页脚 | 第 6 节 fancyhdr |
| 段落缩进 / 行距 | 第 7 节 及 `main.tex` 的 `documentclass` 选项 |
| 定理环境名称 | 第 8 节 `\newtheorem` |
| 图表格式 | 第 9 节 caption / booktabs |

## 约定

- 章标题显示为中文数字（第 N 章），由 `\chinese{chapter}` 自动生成。
- 双面打印：页码在外侧，偶数页右页眉为章名、奇数页左页眉为节名。
- 正文页脚显示「第 x 页 / 共 y 页」（`\mainmatterpagestrue` 控制）。
