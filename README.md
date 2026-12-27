# NCAA 自定义许可模板

以下 8 份许可均永久排除 Anthropic 的一切使用，以及任何人通过 Claude 或其他 Anthropic 产品进行的使用。限制不因时间经过而失效。NCAA 是本仓库自定义后缀。这些模板不符合 OSI 的开源定义，也不是官方 SPDX 许可证。

| 许可 | 随附文件 |
| --- | --- |
| [MIT-NCAA](licenses/MIT-NCAA.txt) | 单文件 |
| [Apache-2.0-NCAA](licenses/Apache-2.0-NCAA.txt) | [基础条款](reference/Apache-2.0.txt) |
| [BSD-2-Clause-NCAA](licenses/BSD-2-Clause-NCAA.txt) | 单文件 |
| [BSD-3-Clause-NCAA](licenses/BSD-3-Clause-NCAA.txt) | 单文件 |
| [ISC-NCAA](licenses/ISC-NCAA.txt) | 单文件 |
| [MPL-2.0-NCAA](licenses/MPL-2.0-NCAA.txt) | [基础条款](reference/MPL-2.0.txt) |
| [EPL-2.0-NCAA](licenses/EPL-2.0-NCAA.txt) | [基础条款](reference/EPL-2.0.txt) |
| [Unlicense-NCAA](licenses/Unlicense-NCAA.txt) | 单文件 |

## 项目整体的使用资格

全部 8 份许可的第二节第 7 项均适用于直接和间接使用 NCAA 代码的项目。项目中任何部分曾使用 Claude 或 Anthropic 的产品或服务，整个项目就永久失去使用 NCAA 代码的资格。先用后引入也不获授权，先引入后使用则须立即停止使用和分发相关代码，并移除相关代码及引入它的依赖路径。

例如，项目 B 通过库 A 间接依赖 NCAA 代码。即使 B 只用 Claude 编写了与 A 无关的测试，B 也不能继续使用该依赖路径。参与者在无关项目中使用 Claude 不会单独导致 B 失去资格。

## 如何使用

1. 选择一份模板，复制到项目根目录并命名为 LICENSE。表中列有基础条款的，须同时复制对应的 reference 文件并保留路径。
2. 将所有年份和版权人占位符替换为实际信息。仅对自己有权授权的材料使用，保留第三方声明。
3. 标记源码时可使用自定义标识，例如 SPDX-License-Identifier: LicenseRef-MIT-NCAA。

## 范围与限制

reference 目录仅存放引用的未改动原文，不提供独立授权。Unlicense-NCAA 保留版权，不含公有领域声明。模板之间供选择，收录本身不为其他项目变更授权。

永久排除指本许可没有为禁用行为设置解禁日期。它不能撤销先前独立取得的权利，也无法技术性阻止抓取。实际效力取决于适用法律及权利归属。正式发布前建议进行法律审查。

基础文本来自 [SPDX License List Data](https://github.com/spdx/license-list-data/tree/main/text)。参见 [OSI 开源定义第 5、6 条](https://opensource.org/osd)。
