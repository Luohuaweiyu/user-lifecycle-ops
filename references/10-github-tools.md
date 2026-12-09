# 10 · GitHub 开源工具

> 检索日期：2026-12-06。检索用简单英文词有效（`RFM analysis customer segmentation` 6936 条、`cohort analysis retention python` 952 条），中文词返 0 条。

## 一、RFM 与分层

| 仓库 | 语言 | Star | 说明 | 适用性 |
|------|------|------|------|--------|
| `rsquaredacademy/rfm` | R | 69 | CRAN 包，RFM 分析与客户分群 | R 用户可直接用 |
| `sonwanesuresh95/rfm` | Python | 41 | RFM 分析与分群 Python 包 | 可直接用，注意维护频率 |
| `DionysiosZelios/RFM_analysis` | Notebook | 25 | 行为分群 + 促销响应预测 | 思路参考 |
| `daniel-isidro/customer_segmentation` | Notebook | 35 | RFM + Power BI | BI 看板参考 |

## 二、零售分析全家桶

| 仓库 | Star | 说明 |
|------|------|------|
| `Data-Simply/openretailscience` | 12 | **最贴近本主题**：RFM / HML / 阈值分层、gain-loss、cross-shop、cohort 留存、revenue tree、购物篮分析；支持 pandas 或数据库（Ibis） |
| `Nikhilkohli1/Digital-Marketing-Analytics` | 272 | 营销组合模型、归因、预算优化、RFM、uplift、社交分析 |
| `ManikaNagpal/Customer-Lifetime-Value-Retention-Analytics-with-Python` | — | LTV 建模、cohort、RFM、概率 CLV、营销 ROI |

## 三、Cohort 与留存

| 仓库 | Star | 说明 |
|------|------|------|
| `maladeep/cohort-retention-rate-analysis-in-python` | 23 | cohort 留存率分析 |
| `tranthienmy22/cohort-analysis-customer-retention` | 11 | 留存/订单量/收入多维 cohort |
| `Asif-Ishtiaque/Customer-Retention-Cohort-Analysis-Notebook` | 2 | 留存热力图、行为分群、漏斗、激活指标、收入影响建模 |
| `dipanjanchoudhury/mobile-game-retention-analysis` | 5 | 找"预测留存的激活阈值"（SQL + Python） |

## 四、流失预测

| 仓库 | 说明 | 注意 |
|------|------|------|
| `ishaghatule/customer-lifecycle-analytics` | 漏斗优化、cohort、分群、流失预测、LTV 估算 | 0 star，参考价值有限 |
| `marcinszalacha/kkbox-customer-lifecycle-intelligence` | KKBox 真实数据：分群、参与轨迹、校准流失预测、风险价值、留存优先级 | 数据集特定 |
| `sanjida-k/Churn-Retention-Mlops` | 流失预测 + SHAP 可解释 + 留存建议 + MLOps | 电信场景 |
| 各类 Telecom-Churn-Case-Study（数十个） | 电信流失预测教学案例 | **教学用途，不要当生产方案** |

## 五、自建 CRM（无预算时的选择）

| 仓库 | Star | 说明 |
|------|------|------|
| `melgarafael/DeskcommCRM` | 5679 | 自托管 AI 销售 CRM，WhatsApp 集成，MCP-ready |
| `Django-CRM/Django-CRM` | 2478 | MIT，含销售/工单/发票 |
| `relaticle/relaticle` | 1955 | AI agent 可读写的开源 CRM，REST API |
| `pdovhomilja/nextcrm-app` | 749 | AI-native 自托管 CRM + MCP server |
| `evolution-foundation/evo-crm-community` | 317 | 自托管 AI 客服平台 |

## 六、选型提醒（必读）

1. **这些仓库多是分析示例或通用 CRM，不等于开箱可用的生命周期运营系统。**
2. 上生产前必须评估：**数据模型、权限体系、备份恢复、合规（隐私/数据出境）**。
3. **不要为了用工具而用工具**：初期不贪多，一个系统跑通"客户档案 + 跟进记录 + SOP"就胜过七八个零散工具。系统太杂，数据孤岛反而是运营噩梦。
4. GitHub 上"企业级全面生命周期运营平台"基本没有成熟开源方案——**这块的能力主要在商业 SaaS（SCRM/MA/CDP）里**。
5. 检索技巧：用简单英文词（`RFM analysis customer segmentation`、`cohort analysis retention python`），长词组和中文词常返 0 条。
