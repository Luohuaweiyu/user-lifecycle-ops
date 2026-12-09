# 12 · 月度迭代检索清单

> 每月 3 号 07:00 自动执行。检索日期必须写进更新内容。

## 一、检索渠道清单

### 国内内容平台
小红书｜小绿书（微信图文）｜微博｜微信公众号｜微信视频号｜抖音｜快手｜今日头条｜哔哩哔哩

### 营销/行业媒体
数英网 digitaling.com｜梅花网 meihua.info｜广告门 adquan.com｜运营社｜运营派｜人人都是产品经理 woshipm.com｜36氪｜虎嗅

### 热榜聚合
今日热榜 tophub.today｜鱼塘热榜 mo.fish｜果汁排行榜 guozhivip.com/rank｜知微事见 ef.zhiweidata.com｜爱微榜（公众号排行）

### 数据/研究机构
Visionary Marketing（SaaS cohort 研究）｜Recurly State of Subscriptions｜ChartMogul｜Klaviyo / MailerLite 基准｜UXCam｜Mixpanel｜SaaS Capital｜Benchmarkit｜Grid｜The CS Pulse

### 国外
LinkedIn（CS/Retention 意见领袖）｜Lenny's Newsletter｜Gainsight / Planhat / Churnkey 博客｜HBR｜Bain

### 线下
行业大会、研学营、公开课（曼顿培训网、中培网、企赢培训学院、元数研学营等）

### 代码与工具
GitHub（用简单英文词检索，见下）

## 二、检索关键词

### 中文
`用户生命周期运营`｜`会员生命周期`｜`生命周期分层`｜`RFM 分层`｜`用户留存`｜`沉默唤醒`｜`流失召回`｜`首单激活`｜`复购率提升`｜`会员体系设计`｜`储值 积分 权益`｜`私域 SCRM`｜`用户运营 复盘`｜`生命周期 阈值`

### 英文
`customer lifecycle management`｜`lifecycle marketing`｜`retention benchmark`｜`churn prediction`｜`cohort analysis`｜`RFM segmentation`｜`customer lifetime value`｜`customer success`｜`win-back campaign`｜`NRR GRR benchmark`｜`onboarding activation`

### GitHub（简单英文词，长词组返 0 条）
`RFM analysis customer segmentation`｜`cohort analysis retention python`｜`customer lifecycle retention churn prediction`｜`CRM open source self hosted`

## 三、迭代判断标准（什么值得写进知识库）

### 必收
- 带**明确口径与出处**的基准数据（样本量、统计日期、指标定义）
- 有**反直觉结论**的方法论（与现有认知冲突，且有依据）
- 平台**规则变化**（影响合规与触达）
- 新的**失败案例复盘**（比成功案例更值钱）

### 必弃
- 无口径的"行业数据"（"据说""普遍认为"）
- 单一自媒体转述且无法交叉验证
- 卖课式包装（"月入百万""三天见效"）
- 与现有内容重复且无新增信息

### 必核（旧内容维护）
- 旧数字是否仍可追溯到来源
- 是否出现过时数据（如平台规则已变）
- 是否存在无依据内容（直接删）

## 四、迭代动作清单

1. 检索（WebSearch 中文 + 英文 + GitHub MCP）
2. 对照本清单筛选
3. 更新对应 references 文件，**每处新增标检索日期**
4. 核对旧数字、删除无依据内容
5. 提升 version（MINOR 递增）
6. 跑 `scripts/lifecycle_calc.py --demo` 验证脚本未坏
7. 重新打包 zip
8. 输出一份迭代简报：新增 / 修正 / 删除 / 未采纳及原因

## 五、迭代纪律（历史教训）

- **迭代不能只做加法**：必须回头核对旧数字还能不能追溯到来源。
- **两个可信来源冲突不要单选**：并列列出 + 标注日期与口径差异。
- **同一指标不同机构口径能差一个数量级**：必须标口径（如 NRR 中位数 101% vs 104%）。
- **红线自查用 grep，但命中≠违规**：要看上下文是"我们不承诺"还是"承诺"。
- **脚本改动后实跑**，别只看代码。
