# LaTeX 写作与编译 Skill（latex-writer-compiler）

对 LaTeX 工程完成写作、编译、报错定位、修复与可重复构建。重点解决四个难点：

| 难点 | 机制 |
|-|-|
| 编译得通 | 多遍编译闭环，报错定位到文件/行号/根因并按类型分类 |
| 改得对 | 公式符号编号、表格列宽合并、交叉引用参考文献、模板必填项逐项修复 |
| 交得可用 | 交付可编辑 .tex 源码（非 PDF/截图）+ 完整修复记录 |
| 复现得了 | 记录 TeX 发行版、宏包、字体、编译命令与轮次 |

## 目录

```
SKILL.md                     Skill 本体（规则、工作流、异常处理）
templates/latex-schema.json  编译命令、错误分类、可复现构建字段字典
README.md                    本文档
```

## 使用流程

1. 读 /input/case.json、/input/task.md，识别工程结构（主/子文件、.bib、.cls、图、宏包、模板）。
2. 首轮编译（pdflatex/xelatex 链 + bibtex/biber）。
3. 报错分类定位（undefined_control_sequence、missing_package、undefined_reference、math_error、table_error、float_error、template_missing）。
4. 逐项修复（公式/表格/引用/版式/源码结构）。
5. 复编译至编号收敛，记录可复现构建信息。
6. 写 /app/output/result.json（sources + fixes + build + compile_log + previews）。

## 结果自检

写完运行 `python3 /skills/weekly-skill/scripts/audit.py --kind latex --case /input/case.json --result /app/output/result.json --report /app/work/audit.json`。只有实际编译成功并有命令与日志时才标 success；未安装 TeX 时如实标 partial 或 failed。

## 限制

- 缺宏包/字体如实记录并说明安装方式，不硬编。
- 报错级联从第一条根因修起，修复后重编译再看后续。
- 正式案例与白板由平台提供，本仓库不预置任何正式案例答案。
