---
name: prd-competitor
description: Conduct comprehensive competitive product analysis across multiple dimensions including target customers, features, strengths, weaknesses, pricing, and market positioning. Generates detailed competitor comparison matrices and strategic insights. Use when the user wants to analyze competitors, compare products, understand market landscape, or needs competitive intelligence before building a product.
---

# Competitor Analysis

Conduct in-depth competitive product analysis to inform product strategy and differentiation.

## Purpose

Before building a product, thoroughly analyze existing competitors to:
- Understand market landscape
- Identify gaps and opportunities
- Learn from competitors' strengths and weaknesses
- Define differentiation strategy
- Inform pricing and positioning decisions

## Analysis Dimensions

### 1. Target Customer Analysis

**For each competitor, analyze:**

| Dimension | Questions to Answer |
|-----------|-------------------|
| Customer Segments | Who are their primary users? (enterprise, SMB, consumer) |
| User Personas | What are the key user personas they serve? |
| Customer Size | What company sizes do they target? (startup, mid-market, enterprise) |
| Industry Focus | Do they specialize in specific industries? |
| Geographic Focus | Which markets/regions do they serve? |
| Customer Acquisition | How do they acquire customers? (inbound, outbound, partnerships) |

### 2. Feature Comparison

**Core Features Matrix:**

| Feature Category | Specific Features | Notes |
|-----------------|------------------|-------|
| Core Functionality | What are the essential features? | Must-have vs nice-to-have |
| Advanced Features | What differentiated features exist? | Power user features |
| Integration Ecosystem | What 3rd party integrations? | API, plugins, marketplace |
| User Experience | What's the UX like? | Learning curve, usability |
| Mobile Support | Mobile apps? Responsive web? | iOS, Android, features parity |
| Collaboration | Team features? | Real-time, async, permissions |
| Security & Compliance | Security features? | Certifications, encryption |
| AI/ML Capabilities | AI features? | Automation, intelligence |

### 3. Product Strengths

**Analyze what competitors do well:**

- **Technical Excellence**: Performance, reliability, scalability
- **User Experience**: Intuitive design, ease of use
- **Feature Completeness**: Comprehensive solution
- **Ecosystem**: Strong integrations, marketplace
- **Brand & Trust**: Market reputation, customer loyalty
- **Innovation**: Cutting-edge technology, frequent updates
- **Customer Support**: Quality of support, documentation
- **Pricing Value**: Good price-to-feature ratio

### 4. Product Weaknesses

**Identify pain points and limitations:**

- **Performance Issues**: Slow, buggy, unreliable
- **UX Problems**: Steep learning curve, confusing interface
- **Feature Gaps**: Missing critical features
- **Integration Limits**: Poor 3rd party support
- **Scalability Issues**: Doesn't work well at scale
- **Customer Complaints**: Common negative feedback
- **Pricing Problems**: Too expensive, hidden costs
- **Support Issues**: Poor customer service

### 5. Pricing & Packaging

**Detailed pricing analysis:**

| Aspect | Details |
|--------|---------|
| Pricing Model | Per user, per feature, usage-based, flat rate? |
| Price Points | Free, Starter, Pro, Enterprise pricing |
| Feature Tiers | What's included in each tier? |
| Hidden Costs | Setup fees, overage charges, add-ons |
| Discount Strategy | Annual discounts, volume discounts, promotions |
| Free Trial | Duration, limitations, conversion rate |
| Freemium Model | What's free vs paid? |
| Enterprise Pricing | Custom pricing, negotiation room |

### 6. Market Positioning

**Strategic positioning analysis:**

| Dimension | Analysis |
|-----------|----------|
| Market Share | Estimated market share, growth rate |
| Positioning Statement | How do they position themselves? |
| Value Proposition | What's their unique value prop? |
| Target Market | Who are they trying to win? |
| Competitive Advantage | What's their moat? |
| Brand Perception | How are they perceived in the market? |
| Go-to-Market Strategy | How do they sell? (self-serve, sales-led, product-led) |

### 7. Technology Stack

**Technical architecture insights:**

- **Core Technology**: What technologies do they use?
- **Architecture**: Monolith, microservices, serverless?
- **Performance**: Speed, reliability metrics
- **Scalability**: How well does it scale?
- **Innovation**: Use of AI, ML, new technologies
- **Open Source**: Do they use/contribute to open source?
- **Security**: Security architecture, certifications

### 8. Customer Feedback & Reviews

**Aggregate customer sentiment:**

| Source | What to Analyze |
|--------|----------------|
| G2/Capterra | Ratings, reviews, pros/cons |
| Reddit/Forums | User discussions, complaints |
| Social Media | Sentiment, common themes |
| Case Studies | Success stories, use cases |
| Churn Reasons | Why do customers leave? |
| Feature Requests | What do customers want? |

## Research Methodology (AI Execution Workflow)

**CRITICAL FOR AI AGENTS**: Do NOT attempt to fetch all competitor data concurrently. Follow this step-by-step execution to prevent token explosion and timeouts.

### Step 0: Understand Our Product (Context Gathering)
Before analyzing competitors, you MUST understand what "Our Product" is:
- Read any local PRD, README, or requirements documents in the workspace.
- If no context exists, use the `vscode_askQuestions` tool to ask the user: "What is the core value proposition and target audience of our product?"

### Step 1: Identify & Confirm Competitors

**Find 5-7 key competitors:**

1. **Direct Competitors**: Same solution, same market
2. **Indirect Competitors**: Different solution, same problem
3. **Emerging Competitors**: Startups, new entrants
4. **Potential Competitors**: Adjacent markets, big tech

**Research Sources:**
```
- "best [product category] tools 2026"
- "[product category] comparison"
- "top alternatives to [reference product]"
- G2.com, Capterra, Product Hunt
- Industry reports (Gartner, Forrester)
- Reddit communities, forums
```

### Step 2: Deep Dive Research (Iterative Fetching)

**For each competitor (process 1-2 at a time, summarizing into memory before moving to the next):**

1. **Official Sources (Use Tools)**:
   - Use `fetch_webpage` or browser tools to visit official websites and pricing pages.
   - Read product documentation and review feature lists.
   - If deep industry knowledge is needed, consider using `#tool:runSubagent` with an appropriate agent.

**ANTI-HALLUCINATION PROTOCOL**:
- For B2B products, Enterprise pricing and certain features are often "Contact Sales" (black box).
- If data cannot be fetched via public web, explicitly output `[公开信息未披露]` (Public info not disclosed). 
- **NEVER invent or hallucinate pricing, features, or metrics.** Use inferred data only if corroborated by forums/Reddit, and label it as `[推测]`.

2. **User Reviews**:
   - Read G2/Capterra reviews (20+ reviews)
   - Analyze Reddit discussions
   - Check Trustpilot, Gartner Peer Insights
   - Note common praises and complaints

3. **Hands-on Testing**:
   - Sign up for free trial
   - Test core features
   - Evaluate user experience
   - Document strengths/weaknesses

4. **Market Intelligence**:
   - Search for recent news/funding
   - Check company size, growth
   - Review case studies
   - Analyze customer logos

### Step 3: Structured Analysis

**Create comparison artifacts:**

1. **Feature Comparison Matrix**: Side-by-side feature table
2. **Pricing Comparison**: All tiers, all competitors
3. **SWOT Analysis**: For each major competitor
4. **Positioning Map**: Visual competitive landscape
5. **Gap Analysis**: Market opportunities

### Step 4: Strategic Insights (Using Analytical Models)

**Derive actionable insights using established frameworks:**

1. **KANO Model Analysis**: Classify features into Basic (Must-have), Performance (One-dimensional), and Excitement (Attractive) to determine MVP priorities.
2. **Market Gaps**: What's missing in the market?
3. **Differentiation Opportunities**: How to stand out?
4. **Pricing Strategy**: Where to position on price?
5. **Feature Priorities**: What to build first?
6. **Target Customer**: Who to serve first?
7. **Go-to-Market**: How to compete?

## Output Format

Generate a comprehensive analysis document:

```markdown
# [Product Category] 竞品分析报告

> 分析日期: YYYY-MM-DD
> 分析维度: 8 大维度
> 竞品数量: X 个

---

## 1. 市场概览

### 1.1 市场规模
- 市场大小: $XXB
- 年增长率: XX%
- 主要趋势: [趋势列表]

### 1.2 竞争格局
- 市场领导者: [公司]
- 挑战者: [公司]
- 新兴玩家: [公司]
- 市场集中度: 高/中/低

---

## 2. 竞品详细分析

### 2.1 [Competitor A]

**基本信息**
- 公司: [名称]
- 成立: [年份]
- 融资: [金额/轮次]
- 员工: [数量]
- 客户: [数量/类型]

**目标客户**
- 主要用户画像: [描述]
- 客户规模: [范围]
- 行业分布: [比例]

**核心功能**
| 功能类别 | 具体功能 | 评分 (1-5) |
|---------|---------|-----------|
| [Category 1] | [Feature 1, 2, 3] | ⭐⭐⭐⭐⭐ |
| [Category 2] | [Feature 1, 2] | ⭐⭐⭐⭐ |

**产品优势**
1. [优势 1]: [具体描述]
2. [优势 2]: [具体描述]
3. [优势 3]: [具体描述]

**产品劣势**
1. [劣势 1]: [具体描述，用户反馈]
2. [劣势 2]: [具体描述，用户反馈]
3. [劣势 3]: [具体描述，用户反馈]

**定价策略**
| 套餐 | 价格 | 核心功能 |
|------|------|---------|
| Free | $0 | [功能列表] |
| Pro | $XX/月 | [功能列表] |
| Enterprise | 自定义 | [功能列表] |

**用户评价**
- G2 评分: X.X/5 (XXX 条评价)
- 常见好评: [列举 2-3 条]
- 常见差评: [列举 2-3 条]

**市场定位**
- 定位声明: [他们的定位]
- 差异化: [与竞品的区别]
- 目标市场: [他们瞄准的市场]

---

### 2.2 [Competitor B]
[Repeat structure]

---

## 3. 功能对比矩阵

| 功能特性 | 本产品(目标) | Competitor A | Competitor B | Competitor C |
|---------|------------|-------------|-------------|-------------|
| **核心功能** |
| [Feature 1] | ✅ | ✅ | ✅ | ❌ |
| [Feature 2] | ✅ | ⚠️ 部分 | ✅ | ✅ |
| [Feature 3] | ✅ | ❌ | ✅ | ❌ |
| **高级功能** |
| [Feature 4] | ✅ | ✅ | ❌ | ❌ |
| [Feature 5] | ✅ | ❌ | ❌ | ✅ |
| **用户体验** |
| 易用性 | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| 学习曲线 | 低 | 中 | 高 | 中 |
| 移动端 | ✅ | ✅ | ❌ | ⚠️ |
| **集成生态** |
| API | ✅ REST+GraphQL | ✅ REST | ✅ REST | ❌ |
| 集成数量 | 500+ | 100+ | 3000+ | 50+ |
| **定价** |
| 起步价 | $8/用户 | $10/用户 | $5/用户 | $15/用户 |
| 免费版 | ✅ 5GB | ✅ 有限 | ✅ 有限 | ❌ |

**图例**: ✅ 支持 | ❌ 不支持 | ⚠️ 部分支持

---

## 4. 定价对比分析

| 竞品 | Free | Starter | Pro | Business | Enterprise |
|------|------|---------|-----|----------|------------|
| Competitor A | $0 | - | $10/用户 | $20/用户 | 自定义 |
| Competitor B | $0 | $5/用户 | $12/用户 | - | $25/用户 |
| Competitor C | $0 | - | $8/用户 | $15/用户 | 自定义 |
| **本产品(目标)** | **$0** | **-** | **$8/用户** | **$15/用户** | **自定义** |

### 定价策略建议

基于竞品分析：
1. **定位**: [高端/中端/性价比]
2. **策略**: [渗透定价/价值定价/竞争定价]
3. **差异化**: [如何在定价上差异化]
4. **免费策略**: [免费版的范围和限制]

---

## 5. SWOT 分析

### 5.1 市场领导者 (Competitor A)

**优势 (Strengths)**
- [优势 1]
- [优势 2]
- [优势 3]

**劣势 (Weaknesses)**
- [劣势 1]
- [劣势 2]
- [劣势 3]

**机会 (Opportunities)**
- [他们可以改进的地方]

**威胁 (Threats)**
- [他们面临的挑战]

### 5.2 [Competitor B]
[Repeat SWOT]

---

## 6. 市场机会分析

### 6.1 未满足的需求

基于用户反馈和竞品劣势：

| 用户需求 | 需求强度 | 竞品覆盖 | 机会大小 |
|---------|---------|---------|---------|
| [需求 1] | 高 | ❌ 无 | 大 |
| [需求 2] | 高 | ⚠️ 部分 | 中 |
| [需求 3] | 中 | ❌ 无 | 中 |

### 6.2 差异化机会

**我们的竞争优势**:
1. **[优势 1]**: [如何实现差异化]
2. **[优势 2]**: [为什么竞品没有]
3. **[优势 3]**: [用户价值是什么]

**市场空白**:
- [空白 1]: [描述]
- [空白 2]: [描述]
- [空白 3]: [描述]

---

## 7. 战略建议

### 7.1 产品定位

**建议定位**: [清晰的产品定位声明]

**目标客户**: 
- 首要客户: [谁]
- 次要客户: [谁]
- 暂不服务: [谁]

**价值主张**: 
- 核心价值: [一句话]
- 差异化: [与竞品的区别]

### 7.2 功能优先级

**MVP 必备功能** (P0):
- [功能 1]: [原因]
- [功能 2]: [原因]

**V1.0 重要功能** (P1):
- [功能 3]: [原因]
- [功能 4]: [原因]

**未来规划** (P2):
- [功能 5]: [原因]

### 7.3 定价策略

**建议定价**:
- Free: [策略]
- Pro: [价格] - [理由]
- Business: [价格] - [理由]

**定价优势**:
- 比竞品 A 便宜 XX%
- 免费版提供更多价值
- [其他优势]

### 7.4 市场进入策略

**GTM 策略**:
1. **目标市场**: [从哪里开始]
2. **获客渠道**: [如何获客]
3. **竞争策略**: [如何赢]
4. **增长路径**: [如何扩张]

---

## 8. 风险评估

| 风险 | 影响 | 概率 | 应对策略 |
|------|------|------|---------|
| [风险 1] | 高 | 中 | [策略] |
| [风险 2] | 中 | 高 | [策略] |
| [风险 3] | 高 | 低 | [策略] |

---

## Output Format & Conversion (自动格式转换)

1. **生成 Markdown**：通过 `create_file` 工具，将完整的分析报告保存为工作区内的 `.md` 格式文件（例如：`XXX竞品分析报告.md`）。
2. **生成 DOCX**：利用自带的 `mdtools-converter` 环境能力（或向用户建议使用该代理），调用 `python D:\AI-Native\AI需求管理\requirementsTools\requirementsTools\commonTools\mdtools\md2docx.py`，将刚才生成的 Markdown 文件一键转换为 `.docx` 格式（如：`XXX竞品分析报告.docx`）。默认情况应始终输出 md 与 docs/docx 两个版本供用户直接使用。

## 9. 调研来源

### 官方来源
- [Competitor A](URL) - 官方网站
- [Competitor B](URL) - 官方网站

### 用户评价
- G2: [URL]
- Capterra: [URL]
- Reddit: [URL]

### 行业报告
- [Report 1](URL)
- [Report 2](URL)

---

**分析完成日期**: YYYY-MM-DD  
**下次更新**: YYYY-MM-DD  
**维护人**: [团队/个人]
```

## Quality Checklist

Before outputting, verify:

- [ ] Used step-by-step execution to avoid timeouts
- [ ] Explicitly marked missing data as `[公开信息未披露]` instead of hallucinating
- [ ] 5-7 competitors analyzed in depth
- [ ] All 8 analysis dimensions covered
- [ ] Feature comparison matrix complete
- [ ] Pricing comparison accurate and current
- [ ] SWOT analysis for top 3 competitors
- [ ] Market gaps clearly identified
- [ ] Strategic recommendations actionable
- [ ] Sources cited (URLs)
- [ ] Document is 800-1500 lines
- [ ] Data is current (2025-2026)
- [ ] User reviews aggregated (20+ per competitor)
- [ ] Hands-on testing notes included (if applicable)

## Domain-Specific Examples

### Example 1: Antivirus Software

**Competitors to Analyze**:
1. Norton (consumer focus)
2. McAfee (enterprise focus)
3. Kaspersky (technical users)
4. Bitdefender (balanced)
5. Windows Defender (free, built-in)
6. ESET (lightweight)

**Key Dimensions**:
- Detection rate (independent tests)
- System performance impact
- False positive rate
- Ransomware protection
- Web protection
- Parental controls
- VPN included
- Price per device

### Example 2: Project Management Tools

**Competitors to Analyze**:
1. Jira (dev teams)
2. Asana (marketing/ops)
3. Monday.com (visual)
4. Linear (modern, fast)
5. ClickUp (all-in-one)
6. Trello (simple, Kanban)

**Key Dimensions**:
- Workflow flexibility
- Automation capabilities
- Integration ecosystem
- Learning curve
- Pricing model
- Mobile experience
- Reporting/analytics

### Example 3: Note-taking Apps

**Competitors to Analyze**:
1. Notion (all-in-one)
2. Obsidian (local, markdown)
3. Evernote (traditional)
4. Roam Research (networked thought)
5. Bear (Apple ecosystem)
6. Logseq (open source)

**Key Dimensions**:
- Editor experience
- Organization system
- Search capability
- Collaboration features
- Offline support
- Export options
- Plugin ecosystem
- Pricing

## Anti-Patterns to Avoid

❌ **Superficial analysis**: Only checking websites
✅ **Deep research**: Hands-on testing + user reviews + market data

❌ **Biased comparison**: Favoring one competitor
✅ **Objective analysis**: Fair assessment of all competitors

❌ **Outdated data**: Using old pricing/features
✅ **Current data**: Verify all information is 2025-2026

❌ **Missing user voice**: Only official sources
✅ **User-centric**: Heavy emphasis on real user feedback

❌ **No actionable insights**: Just data, no strategy
✅ **Strategic recommendations**: Clear next steps

## Integration with Other Skills

### Workflow Integration

```
1. [competitor-analysis] → Analyze market landscape
   ↓
2. [product-prd] → Define product strategy (informed by analysis)
   ↓
3. [technical-spec] → Design technical architecture
   ↓
4. [req-extraction] → Extract user requirements
   ↓
5. [user-story] → Break into user stories
   ↓
6. [req-to-code] → Generate code
```

### Cross-References

When generating PRD with `product-prd`, reference competitor analysis:
```
Based on competitor analysis:
- Competitor A lacks [feature] → We should include it
- Users complain about [pain point] → We should solve it
- Market gap in [area] → We should target it
```

## File Naming Convention

Save analyses as:
```
app_gen_reqirments/specs/[Product_Name]/[Product_Name]_Competitor_Analysis.md
```

Example:
```
app_gen_reqirments/specs/Antivirus_Software/Antivirus_Software_Competitor_Analysis.md
```
