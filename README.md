# zTranslate

> **Z 系开源项目导航**：本项目属于 Z 系开源生态。项目入口 [zpascal.net/](https://zpascal.net/) · 能力与下载总览 [zpascal.net](https://zpascal.net/) · 桌面工作台 [Z-Studio](https://zpascal.net/zstudio.html) · 开源主页 [GitHub @PassByYou888](https://github.com/PassByYou888) · 问题反馈 [Issues](https://github.com/PassByYou888/zTranslate/issues)

> 中文版：[README.md](README.md) | English version: [README_en.md](README_en.md)

## 开源协议

> **开发理念：以人类为中心，借助 AI 的力量。** 老张的所有项目都坚持这一原则：离开 AI 之后，人类仍然可以胜任并接手现有的开发。例如，你现在使用一个仓库的代码继续开发，可以完全脱离 AI，依靠源码、文档和常规工程流程独立完成；AI 只是加速开发的力量，不是接手项目的门槛。

zTranslate遵守Apache2.0协议

---

## 介绍

支持Delphi/Lazarus的form文本内容自动国际化，支持.dfm,.fmx,.lfm

支持delphi/fpc源码自动国际化,支持.pas,.inc,.dpr,.pp

支持c源码自动国际化,支持.c,.cpp,.cc,.cs,.h,.hpp

支持自动化校对

完整自定义翻译内容和可视化翻译操作

支持基于百度翻译引擎的自动化批量翻译

支持将翻译内容导出成文本，并且能接口外包人员做国际化翻译

安全纠错系统，不会破坏源代码

完整的zDB数据库支持系统，能最小化使用百度翻译api频率，能充分节约成本开销

完整的zDB远程更新系统，对百度翻译质量不满意，可以自行修改，支持一键存储和提取

---

## c++/c/pascal工程已经全部测试完成

已经实测完成翻译1400万代码行的unreal4.0引擎，编译通过

已经实测完成翻译delphi内置的vcl,fmx的全部代码，编译通过

已经实测完成翻译fpc内置的fcl,lcl的全部代码，编译通过

已经实测完成翻译diocp的全部代码，编译通过

已经实测完成翻译crossSocket的全部代码，编译通过

c#工程尚未测试

java工程尚未支持

---

## 编译

编译zTranslate编译需要zServer4D的主工程支持
 https://github.com/PassByYou888/ZServer4D

[zTranslate编译指南](https://github.com/PassByYou888/zTranslate/blob/master/Document/zTranslate%E7%BC%96%E8%AF%91%E6%8C%87%E5%8D%97.pdf)

已经编好的可执行文件包
 https://github.com/PassByYou888/zTranslate/releases

---

## 使用

**注意：百度翻译需要修改配置baidu.cfg，打开该文件以后，根据指引操作即可**

[国际化开源项目的操作指南](https://github.com/PassByYou888/zTranslate/blob/master/Document/%E4%BD%BF%E7%94%A8zTranslate%E5%B0%86%E6%9C%AC%E5%9C%9F%E9%A1%B9%E7%9B%AE%E8%87%AA%E5%8A%A8%E6%9B%B4%E6%8D%A2%E4%B8%BA%E5%9B%BD%E9%99%85%E9%A1%B9%E7%9B%AE.pdf)

[校对编辑环境中的Origin Filter和Translateion Filter匹配用法](https://github.com/PassByYou888/zTranslate/blob/master/Document/%E6%A0%A1%E5%AF%B9%E7%BC%96%E8%BE%91%E7%8E%AF%E5%A2%83%E4%B8%AD%E7%9A%84Origin%20Filter%E5%92%8CTranslateion%20Filter%E5%8C%B9%E9%85%8D%E7%94%A8%E6%B3%95.pdf)

---

## 更新说明

### 2019-10

百度翻译API更新：因为百度翻译限制翻译频率为1秒一次，百度远程API调用机制已经同步更新，在Release页面可以找到已经编译好的可执行文件

### 2019-4

修复备注文本的编码bug

### 2018-2-18

lazarus的.lfm支持

修正基于utf8的多国语言代码文件支持(日俄韩德法)

### 2018-2-14

新增一个机翻选项：只翻译选中条目，只翻译勾中条目，全部翻译

校对编辑环境中的Origin Filter可以支持:符号，表示只显示勾中条目

### 2018-2-13

新增对支持Unix,Linux中无\r(#13)的换行符的代码支持

在校对编辑器中新增匹配表达式

修正校对编辑器中的Undo功能

在zTranslate的首界面，可以直接添加.dpr

在机翻大工程中，终于可以泡杯茶休息：使用机翻处理大规模工程不会再出现半途任务停止的现象，如果机翻半途任务停止，系统会自动重连，重连以后恢复任务，与手机应用和手游机制一样

在大规模机翻中，使用F12打开的QuickTranslate窗口，可以直接插入翻译队列，不会再发生等待情况

在大规模机翻中，翻译状态条会自动滚屏，黑窗提示会滚出翻译结果

### 2018-2-12 

新增delphi/dfm/fmx支持

修复quick Translate中的fixed不更新cache服务器的问题

全部代码编辑器改用memo来替代原来的synedit

----------

请不要直接联系作者

使用zExpression有疑问请加互助qq群490269542，

by.qq600585
2018-2

---

## 项目依赖关系

- 构建与运行所需的工具链、第三方组件与模型等依赖见上文对应章节。
- 相关仓库与项目：[ZServer4D](https://github.com/PassByYou888/ZServer4D)。

---

## 技术体系构成

按项目源码文件归类：

- AI 体系（S17）
- 工具链与发布工具体系（S20）

---

## 代码量统计

- 代码行（非空、非注释）：1,856 行
- 物理行：2,161 行
- 代码文件：7 个
- 语言构成：Pascal 1,845 行（99.4%）；Shell/Bat/PS 11 行（0.6%）
- 统计口径：代码行为非空且非注释行，不统计二进制、窗体与工程描述文件。

---

## AI 重生成成本假设估算

> 说明：本仓库代码不一定是全部由 AI 生成，很多可能由人工编写；以下仅为“如果本项目全部代码由 AI 从零重新生成”的假设性估算，不代表实际发生费用。价格按 2026 年 12 月 API 标价（1 美元 ≈ 7.1 元人民币）；假设白天工作（不使用 DeepSeek 夜间空闲折扣），按统计学估算，平均每个项目会失败 3 次以上；这里按 3 次失败保守计算（1 次成功 + 3 次失败重试，共 4 次尝试），每轮尝试按源码 token 的输入 5 倍、输出 2 倍计算，不含缓存与 Batch 折扣。
>
> 所有项目都不是凭空造出来的，而是在反反复复的失败、跌倒与重试中不断尝试做出来的，这也是 AI 智能体开发项目的常态。在智能体与 AI 时代普及之前，作者经常推翻自己的设计与架构；每一次推翻都是一次进步，每一次推翻也都是从头再来。大家可以从 ZServer4D，以及从 ZNet 到 ZNetV2 等项目的演进中看到这种蛛丝马迹。

- 源码规模：约 19,218 tokens（按 3.34 字符/token 抽样换算）
- 假设 token 消耗：输入约 384,360 tokens、输出约 153,744 tokens
- DeepSeek（deepseek-v4-pro 白天价）：约 ¥7.61（$1.07）
- Claude（Claude Sonnet 5.5/5.6）：约 ¥16.37（$2.31）
- GPT（GPT-6.2 Sol）：约 ¥16.37（$2.31）

---

## 运行截图

- ** DFM/FMX格式翻译支持 **

![3](https://github.com/PassByYou888/zTranslate/raw/master/3.JPG)

- ** DFM/FMX格式校对工作 **

![2](https://github.com/PassByYou888/zTranslate/raw/master/2.JPG)

- ** c/shaer/cpp/c#支持 **
![4](https://github.com/PassByYou888/zTranslate/raw/master/4.JPG)

- ** 关于 **

![1](https://github.com/PassByYou888/zTranslate/raw/master/1.jpg)

---

## 授权与法律风险自评清单

> 本清单为工程自评，不构成法律意见，也不构成权利无瑕疵担保；使用或分发前请阅读根 `LICENSE`、`THIRD_PARTY_NOTICES.md` 与 `LICENSES/`。

- **根许可**：Apache-2.0（见根目录 `LICENSE`）；第三方组件保留其原许可。
- **源码再分发**：保留根 `LICENSE`、版权声明、源文件头归属与第三方许可提示；修改第三方文件须保留原声明并注明修改。
- **二进制与模型分发**：随包附带本仓库的许可与第三方声明；若 Release 附件包含第三方库/模型，按上游要求附带其许可全文与归属。
- **商业/闭源分发**：核对根许可与全部第三方许可的署名、源代码提供、专利及再分发义务。
- **专利与标准**：如涉及编解码、算法、模型或行业标准，仓库许可不授予专利许可，商业分发前自行做 FTO/专利评估。
- **无担保**：软件按“现状”提供，不附带适销性、特定用途适用性或不侵权担保，使用风险自担。
- **结论**：如不能接受上述任一残余风险，请先替换相关组件、取得授权或停止使用/分发。

## 关于作者

**老张（QQ: 600585）** — 独立开发者（PassByYou888），长期维护 Z 系开源项目。项目与反馈：<https://github.com/PassByYou888>。
