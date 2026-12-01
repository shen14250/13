---
name: latex-writer-compiler
description: "Write and compile LaTeX manuscripts: locate compile errors to file, line and root cause, fix formulas tables citations and template fields, deliver editable source with a reproducible build record, and verify the result through multi-pass compilation."
---

# LaTeX 写作与编译 Skill

对 LaTeX 工程完成写作、编译、报错定位、修复与可重复构建，交付能编译通过且可继续编辑的源码。本 Skill 只规定规则与方法，写作与修复由模型完成。

## 四个硬性目标

1. 编译得通：源码在指定模板与 TeX 发行版下按预期轮次编译通过，报错定位到具体文件、行号与根因，不停在第一条错误信息上。
2. 改得对：公式符号与编号、表格数值与列宽、交叉引用与参考文献、版式与模板必填项，既符合原文意图又符合模板要求。
3. 交得可用：交付结构清楚、可继续编辑、可维护的源码，不把 PDF、截图或无法编译的片段当结果。
4. 复现得了：他人按记录中的模板版本、宏包与字体版本、编译命令与轮次，能得到同一份产物。

## 执行闭环（必须完成）

1. 先盘点 /input 下完整 LaTeX 工程，逐字读取本案例 output_contract；目标模板、编译器、交付文件与输出字段以案例为最高优先级。原始工程复制到 /app/work 后修改，保留不可变基线。
2. 先用 shell 检查 latexmk、pdflatex、xelatex、lualatex、bibtex、biber 的实际可用性，再按模板要求选工具；不得假设存在名为 latex-compiler 的平台工具。编译时使用 -file-line-error -interaction=nonstopmode，并保存每遍完整日志。
3. 先交付完整可编辑工程与任务要求的编译产物，再填写修复记录；不能只给报错解释或局部片段。每轮修复后重编译，直到无致命错误且交叉引用与文献编号稳定，或达到剩余时间边界并如实记录。
4. 写完运行 python3 /skills/weekly-skill/scripts/audit.py --kind latex --case /input/case.json --result /app/output/result.json --report /app/work/audit.json。status=success 必须有实际构建命令与日志；errors 必须修复并重跑。success 仅在最终源码实际编译成功后使用，未安装 TeX 或未生成要求产物时不得声称编译通过。
5. 最终确认交付路径中的源码就是已编译版本，PDF/PNG 由该版本生成，临时文件不冒充交付物。只能部分完成时 status=partial，并列出剩余错误、缺失依赖与可复现的复做命令。

## 执行步骤

### 第 1 步 读输入与识别工程结构

读 /input/case.json（case_id、任务要求、output_contract、材料路径）与 /input/task.md。识别 LaTeX 工程结构：主文件、子文件（input/include）、.bib、.cls/.sty、图文件、字体与宏包依赖、目标模板。确认目标 TeX 发行版与编译命令（pdflatex/xelatex/lualatex + bibtex/biber）。以实际文件内容为准，不凭标签猜测。

### 第 2 步 首次编译（编译得通）

在 /app/work 的工程目录调用实际可用的 latexmk 或 TeX 编译器，按模板要求执行多遍编译（通常编译器两遍、bibtex/biber 一遍、再编译两遍直到稳定）。保存完整日志并从 file:line 信息定位根因；工具不存在时记录该事实，不把静态检查称为编译。

### 第 3 步 报错分类与定位（编译得通）

读日志，把报错按类型分类并定位根因，不停在第一条：

- undefined_control_sequence：未定义命令（缺宏包、拼写错误）。
- missing_package：缺宏包/类文件（.cls/.sty 缺失）。
- undefined_reference：\ref/\cite 未解析（需再编译或 .bib 缺失）。
- math_error：公式环境不匹配、符号错误、上下标缺失。
- table_error：列对齐符数量不符、环境未闭合、列宽溢出。
- float_error：浮动体位置、题注、跨页表格问题。
- template_missing：模板必填项缺失。

对每条报错给：文件、行号、根因、修复方案。

### 第 4 步 修复（改得对）

- 公式：多行对齐（align/gather）、编号与 \ref 对应、上下标与希腊字母、单位与变量正斜体、定理与证明环境；公式含义与正文叙述一致。
- 表格：列宽与对齐、合并单元格（multicolumn/multirow）、三线表（booktabs）、跨页续表（longtable）、避免溢出裁切和靠缩放掩盖。
- 引用：\cite/\ref 解析、.bib 条目与正文对应、参考文献样式与排序、多遍编译后编号收敛。
- 版式与模板：迁移稿件到目标模板，补齐必填项，保持版式合规。
- 源码结构：主文件与子文件划分、导言区组织、宏包加载顺序，避免「加一个宏包坏另一处」。

### 第 5 步 复编译验证（编译得通 + 复现得了）

修复后重编译到编号收敛（交叉引用与参考文献稳定），确认无剩余致命错误，关键警告已处理或说明。记录可复现构建信息：TeX 发行版与版本、宏包与字体版本、编译命令与轮次、所需图文件与 .bib。

### 第 6 步 输出

写 /app/output/result.json，必须是合法 JSON，必含：

- case_id、status（success 或 partial 或 failed 及原因）。
- output_contract：把 /input/case.json 的 output_contract 中每个字段原样复制并填写。
- sources：交付的可编辑源码清单（主文件、子文件、.bib、类与样式文件的角色及 /app/output 实际路径）；源码文件本身一并写入 /app/output，不能只列文件名而不交付。
- fixes：修复记录数组（每项含 file、line、error_type、root_cause、fix、after）。
- build：可复现构建记录（tex_distribution、packages、fonts、commands、passes）。
- compile_log：关键编译日志摘要。
- previews：编译产物（PDF/PNG 预览路径，若生成）。
- sources_material、uncertainty、change_log。

## 自检清单

核对：源码是否在指定模板下按预期轮次编译通过；报错是否定位到文件行号根因并分类；公式符号编号、表格数值列宽、交叉引用参考文献、模板必填项是否改对；交付物是否为可编辑源码（非 PDF/截图）；可复现构建信息是否齐全；result.json 是否合法 JSON 且含 output_contract 全字段与 case_id。

## 异常处理

缺宏包：记录缺失宏包并说明安装方式或替代方案，不硬编。缺字体：标 [[缺字体]] 并说明所需字体。报错级联：从第一条根因修起，修复后重编译再看后续。模板类文件缺失：标 failed 或 partial 并说明。权限不足：标 failed。多次编译仍不收敛：保留日志，标 partial 并说明剩余问题。公式表格为图片：标 [[图片]]，不臆造内容。

## 资源

templates/latex-schema.json（编译命令、错误分类、可复现构建字段字典）、scripts/audit.py（交付源码与构建证据审计）、README.md。核心编译修复按本文规则完成。
