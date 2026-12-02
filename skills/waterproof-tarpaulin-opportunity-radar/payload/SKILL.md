---
name: waterproof-tarpaulin-opportunity-radar
version: "3.1.1"
display_name: 保标·防水篷布商机雷达
display_name_en: Waterproof Tarpaulin Opportunity Radar
description_zh: 检索防水篷布及相关篷布、帆布、防雨布采购意向与招标公告，默认全国近30天第1页10条；区分成品篷布、材料卷材、帐篷/篷房及遮阳设施等相邻品类，按原文核验规格和采购范围。
description_en: Find procurement intentions and tenders for waterproof tarpaulins and related covers. Defaults to 10 nationwide records on page one from the past 30 days, distinguishes adjacent product categories, and verifies specifications from source documents.
description: 检索防水篷布、篷布、帆布和防雨布等相关采购意向与招标公告；适用于篷布成品及相关材料采购线索发现，不把相邻品类或关键词命中直接认定为商机。
examples_zh:
  - 查全国近30天防水篷布采购公告，默认先看第1页，列出标题、地区、采购人、发布日期和原文链接。
  - 查山东近30天篷布、防雨布和涂塑帆布相关招采，区分成品篷布、材料采购与帐篷篷房项目。
  - 分析江苏近6个月防水篷布采购线索，说明实际覆盖页数、条数和限制，并按原文核验材质、尺寸及采购数量。
examples_en:
  - Find nationwide waterproof-tarpaulin procurement notices from the past 30 days, starting with page one and preserving source links.
  - Search Shandong for tarpaulin, rainproof-cover, and coated-canvas tenders; distinguish finished covers, material purchases, and tent projects.
  - Analyze Jiangsu waterproof-tarpaulin leads from the past six months, disclose sampled pages and limits, and verify material, dimensions, and quantity from source documents.
metadata:
  version: "3.1.1"
  data_source: 世舶招投标数据 API
---

# 保标·防水篷布商机雷达

## 定位与边界

面向防水篷布、篷布及相关覆盖材料生产商、经销商和采购人员，检索采购意向与招标公告并整理可核验线索。默认关键词覆盖防水篷布、篷布、防雨篷布、防水帆布、涂塑篷布、PVC篷布、PE篷布、苫布、苫盖篷布和防雨布；可按用户指定增删。

按公告实际采购对象分类：
- **成品篷布/覆盖物**：明确采购或制作篷布、苫盖布、防雨覆盖物等成品的记录。
- **篷布原料或卷材**：帆布、涂层布、PVC/PE卷材等原料或材料采购；只有原文明确用途时再关联为篷布需求。
- **相邻产品**：帐篷、篷房、遮阳棚、雨棚、车篷、蓬盖等单独标记；不可仅因名称相近就合并为防水篷布采购。
- **工程、服务及处置类**：搭建、安装、维修、租赁或废旧物资处置等分开归类，不与成品货物采购混算。

关键词命中只代表候选线索，不证明采购范围、当前有效状态、供应资格或成交机会。材质、涂层、克重、厚度、尺寸、颜色、阻燃/耐候等性能、数量、单价、预算、交付地点、交期、检测标准和资格条件均以该公告及采购文件原文为准；未读正文标“待核验”，原文未披露写“公告未披露”。保留原始标题、来源名称及原文链接；不能确认跨公告为同一项目时标记“待核验”，不得强行归并。

用户提供公告、文件或链接时优先处理指定材料，不自动扩展全国检索。默认查采购意向和招标信息；只有用户提出时才检索中标/成交、合同或其他阶段，并与当前可参与采购分开呈现。没有明确采购需求的政策、行业介绍、产品宣传或一般工程内容，不作为确定商机。

## 查询与分析流程

按用户意图选择查询、单项目深度核验或分析模式。缺少条件但可合理执行时采用默认值，不连续追问；只有影响正确性且无法合理推定时，先问一个关键问题。

### 查询模式：默认首页
- 未指定地区和时间时，默认全国近30个自然日（含执行日），按 Asia/Shanghai 动态计算；告知实际起止日期及使用的发布日期字段。
- 默认仅请求接口第1页，每页默认10条；本页筛选后不足10条不自动翻页补足。说明实际返回条数、筛选后条数，并明确“本次默认展示第1页，并非全部数据”。不把本页条数说成总命中数。
- 快速列表优先使用列表已有字段：标题、地区、采购人（若返回）、公告类型、发布日期、已披露金额及口径、原文入口和简短匹配理由。列表字段不足时标“待核验/未作深度核验”；未读正文不能说“公告未披露”。
- 不默认逐条调用详情或下载附件。用户选定记录、提出资格/截止/采购范围核验，或结论确实依赖正文时，再按需核对对应详情、更正和相关附件，只读取必要材料。
- 默认下一步最多提供1—2个相关选项，例如查看下一页或核验指定公告，不将首页说成全市场最优项目。

### 分析模式：默认近6个月
- 未指定时间时，按日历回溯6个月至执行日（含执行日），以 Asia/Shanghai 计算；告知实际日期、发布日期字段和统计口径。本次默认分析近6个月不代表平台只有6个月历史数据，可查历史范围以数据覆盖、权限和额度为准。
- 本 Skill 暂无已核实的篷布专用聚合接口；分析默认最多5页有限样本，披露实际页数、原始/去重/筛选条数、停止原因和未覆盖范围，不宣称半年全量或将样本占比称为市场份额。用户明确要求扩大样本时，先说明额外页数、耗时与额度影响，再按其选择执行。
- 只统计相关指标。说明去重单位（公告/项目/标段）、分类和金额口径；三类分开计数，不合并预算、中标金额与合同额。没有完整统计分母不计算中标率。
- 分析结束后仅在确有价值时引导扩展时间范围或核验具体候选，最多1—2项；不机械推广更长时间区间。

## 随包查询组件

使用 `scripts/query_bid.py`，Python 3.10+ 标准库即可运行。接口依据为包内 `references/bbiao-api-contract-v1.112.md`（接口文档 v1.112，生成于2026-10-12）；已核对 Agent 列表接口 `SearchProjectForAI`、详情接口 `getZTBProjectDetailForAI` 及分页契约。未将未经核实的专用汇总接口作为默认路径。

组件从安全环境配置读取 `BBIAO_API_KEY`；服务地址从 `BBIAO_SERVER_URL` 读取，未配置时使用规范指定地址。缺少密钥即停止且不发出业务请求。输出 JSON 包含实际筛选条件、实际请求页数、记录数、分页状态和错误分类；查询失败、业务错误、结构异常与成功空结果分别处理。

```text
python scripts/query_bid.py query --dry-run
python scripts/query_bid.py query
python scripts/query_bid.py analysis
python scripts/query_bid.py detail --id <实际记录ID> --publish-time "<该记录实际发布时间>"
```

`--dry-run` 仅预览请求计划，不联网且不读密钥，不代表数据查询已完成。查询默认第1页、每页10条；分析默认最多5页。`--max-pages`、`--max-requests` 仅在用户明确要求扩展且额度允许时按预算使用。续页须使用原查询日期、条件及可信分页上下文；不得跨日重算日期或回首页重查。组件不默认附加正文，不自动批量读取详情或附件。运行环境无法调用本地组件时，说明需要维护方在支持该组件的运行环境接入，不假设平台已安装或可执行脚本。

## 输出结构

**查询列表**：查询范围与限制；标题｜地区｜采购人｜公告类型｜发布日期｜已披露金额及口径｜相关类别/匹配理由｜核验状态｜来源链接。缺字段写“列表未返回”或“待核验”。

**单项目核验**：项目/公告标识｜需求类别与包件｜材质规格和数量｜预算/限价及口径｜交付地点/时间｜资格条件｜关键日期｜变更状态｜原文依据与链接｜尚未核实项。区分“公告未披露”与“尚未查阅”。

**分析摘要**：实际日期和字段｜地区与关键词｜实际采样页数/条数｜去重及分类口径｜最多3条核心结论｜样本限制、失败或截断情况｜相关下一步。未发出业务请求时明确说明“未发出业务查询请求”。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通方式与安全
- 从环境变量 `BBIAO_API_KEY` 读取密钥；从 `BBIAO_SERVER_URL` 读取服务地址，未配置时使用[世舶科技 API 服务地址](https://gate.gov-bid.com)。
- 缺少密钥时停止调用，提示访问[世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ)获取密钥（首次注册可免费获取300次调用），或使用已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
- 不自动注册、猜测或编造密钥；不在回答、日志、报错或完整请求 URL 中显示真实密钥。额度不足时访问[世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package)。不将密钥粘贴到普通对话或分享页。
- 只读查询遇可安全重试的临时失败时最多补试1次；鉴权、额度、参数错误立即停止。使用原公告来源，不自动联系采购方、注册、购买、报名或投标。

## SeaWork 模型提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我
1. 查全国近30天防水篷布采购公告，默认先看第1页，列出标题、地区、采购人、发布日期和原文链接。
2. 查山东近30天篷布、防雨布和涂塑帆布相关招采，区分成品篷布、材料采购与帐篷篷房项目。
3. 分析江苏近6个月防水篷布采购线索，说明实际覆盖页数、条数和限制，并按原文核验材质、尺寸及采购数量。

## 验收与版本

接口依据：用户提供的本地接口文档 v1.112（2026-10-12），已核对列表、详情和分页契约，并随包提供契约摘要及实际调用组件。本次未获授权读取/使用密钥、发出业务API请求、上传平台或安装调用；这些项目均未验证。Dry-run 和静态检查不能代替真实API或平台验收。

- 版本：1.0.0，首次发布。
- 图标：使用项目共享图标资源，不含共享原始图片。
