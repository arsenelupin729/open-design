# Deep Connect Design System v1
Portable clean-room draft for Zhongkechuang / Deep Connect.
This document does not depend on the existing repository, current screenshots, or the previous visual system. It defines the approved Phase 8-OD-B direction: **Infrastructure Command Room**.
## 1. Direction
**Name:** Infrastructure Command Room
**Thesis:** Deep Connect should feel like an enterprise AI infrastructure service control room: route-based, credible, structured, and connected to real-world delivery.
The system absorbs:
- Direction A: dark infrastructure command center, service route rail, controlled cinematic motion.
- Direction B: backbone / facility / carrier handoff weight.
- Direction C: Token Gateway / Policy Lane / Audit Trail product language.
- Direction D: enterprise consulting clarity and procurement-friendly flow.
- Direction E: a small amount of signal-brand identity without Web3, cyberpunk, or neon excess.
## 2. Brand Principles
1. **Infrastructure-first**: express carrying capacity, connection, and delivery before visual effects.
2. **Enterprise credible**: trust is built through resource types, process, scope, and boundaries, not fake proof.
3. **AI-native, not flashy**: AI is communicated through compute paths, governance, and delivery structure.
4. **Route-based clarity**: every major capability is a path, node, lane, or handoff.
5. **Real-world delivery**: IDC, ICT, network, and on-site work must feel physically grounded.
6. **No fake metrics**: examples are allowed; simulated truth is not.
7. **Motion as system activation**: animation should feel like a system coming online, not a show.
## 3. Color Tokens
Use hex in the portable spec; implementation may convert to OKLCH while preserving contrast.
```css
:root {
  --dc-bg-main: #07111f;
  --dc-bg-infrastructure: #0b1728;
  --dc-bg-deep: #040a12;
  --dc-bg-ice: #f4f8fc;
  --dc-surface-base: #0f1c2e;
  --dc-surface-raised: #14263b;
  --dc-surface-ice: #ffffff;
  --dc-surface-soft: #f8fbfd;
  --dc-border-soft: rgba(244, 248, 252, 0.14);
  --dc-border-strong: rgba(37, 191, 211, 0.36);
  --dc-border-light: #d8e3ec;
  --dc-accent-primary: #25bfd3;
  --dc-accent-secondary: #2f6fd6;
  --dc-signal-green: #4ed6b8;
  --dc-boundary-warning: #c89632;
  --dc-success-safe: #2f9e74;
  --dc-text-primary: #f4f8fc;
  --dc-text-secondary: rgba(244, 248, 252, 0.74);
  --dc-text-muted: rgba(244, 248, 252, 0.58);
  --dc-text-dark: #102033;
  --dc-text-dark-muted: #526274;
  --dc-disabled: rgba(244, 248, 252, 0.32);
}
```
### Usage
- Primary background: `--dc-bg-main`.
- Infrastructure sections: `--dc-bg-infrastructure`.
- Explanatory and form sections: `--dc-bg-ice`.
- Primary accent: `--dc-accent-primary`, limited to CTA, path nodes, and current route.
- Secondary accent: `--dc-accent-secondary`, used for product surfaces and navigation focus.
- Boundary warning: `--dc-boundary-warning`, used for frontend-only and truthfulness notices.
- Success-safe: `--dc-success-safe`, only for selected or within-scope states. Do not use it for real submission success.
## 4. Typography
### Font Direction
- Chinese: `Noto Sans SC`, `Source Han Sans SC`, `PingFang SC`, `Microsoft YaHei`, sans-serif.
- English: `Aptos`, `SF Pro Display`, `Segoe UI`, system-ui, sans-serif.
- Technical labels: `SFMono-Regular`, `Cascadia Mono`, `ui-monospace`, Menlo, monospace.
Avoid reflex defaults as a brand decision: Inter, Plus Jakarta Sans, IBM Plex, Space Grotesk, DM Sans, Outfit, and editorial serifs unless an implementation environment already requires them.
### Scale
```text
Display / H1: clamp(44px, 6vw, 88px), line-height 1.04-1.10, letter-spacing -0.02em to -0.03em
H2: clamp(32px, 3.4vw, 52px), line-height 1.12, letter-spacing -0.02em
H3: 24-30px, line-height 1.18-1.24
Body: 16-18px, line-height 1.55-1.65
Small: 13-14px, line-height 1.5
Caption: 12px, line-height 1.45
Technical label: 11-12px, letter-spacing 0.06em-0.08em
```
Rules:
- Body line length: 50-75 characters.
- Chinese headings should wrap by meaning, not by arbitrary width.
- All-caps labels require tracking.
- Do not place a tiny uppercase eyebrow above every section. One named system label is enough.
## 5. Spacing
```text
Base unit: 4px
Inline control gap: 8-12px
Component gap: 16-24px
Panel gap: 24-32px
Section padding desktop: 112-160px
Section padding mobile: 64-88px
Container: 1200px
Wide container: 1440-1680px
Narrow copy container: 680-760px
```
Rules:
- Hero and IDC sections may be full-bleed.
- Content should not stretch infinitely on 2048 screens.
- Use side signal layers and infrastructure anchors on ultra-wide screens.
- Avoid card pile-up; prefer rails, lanes, handoff blocks, and process paths.
## 6. Grid
### 375 Mobile
- One column.
- Hero service rail becomes vertical service path stack.
- No internal horizontal scroll.
- CTA remains reachable above the route stack.
### 768 Tablet
- Two-column only when both columns remain readable.
- Token gateway lane can wrap into two rows.
- IDC backbone becomes vertical or stepped timeline.
### 1024 Small Desktop
- 12-column grid begins.
- Navigation can use contextual dropdown.
- Avoid spreading three equally weighted columns.
### 1440 Desktop
- Primary design target.
- Hero H1 remains main anchor.
- Service rail sits below hero copy.
- AI / Token uses left route selector + right gateway stage.
- IDC uses left trust structure + right backbone model.
### 1728 / 2048 Wide
- Content width max: 1440-1680px depending on section.
- Add side signal anchors and background backbone layers.
- Hero should keep one dominant main stage; side signal anchors must not occupy equal layout columns or compress the H1 / CTA / service rail.
- Ultra-wide hero rail may span the full design stage below the copy so the page reads as an infrastructure command surface, not three cards squeezed into columns.
- Do not increase body copy width.
## 7. Surface, Border, Glass
### Glass
Use glass only for:
- Header navigation.
- Contextual dropdown.
- Small floating route labels.
Do not use glass as the default card style.
### Borders
- Dark surface border: `rgba(244, 248, 252, 0.10-0.16)`.
- Active path border: `rgba(37, 191, 211, 0.32-0.48)`.
- Light surface border: `#d8e3ec`.
### Shadows
- Use shadows only for dropdowns, modals, and high-elevation panels.
- Avoid border + large soft shadow on every card.
### Glow
- Low-radius glow is allowed for path nodes and the primary CTA.
- Do not create neon floods or cyberpunk halos.
## 8. Route / Line / Node System
This is the core visual grammar.
### Use Cases
- Hero service rail.
- Token gateway lane.
- IDC backbone.
- Delivery process.
- Contact inquiry preview path.
### Rules
```text
Line weight: 1px resting, 2px active path
Node size: 8px small, 12px route, 18-26px major handoff
Node shape: circle for route, clipped rectangle for facility handoff
Hover state: border brightens, label opacity increases
Active state: selected route only
Disabled state: muted text and dashed connector
Reduced motion: all lines and nodes visible by default
```
Allowed path labels:
- 评估路径
- 治理路径
- 交付路径
- 咨询路径
- 示例请求
- 前端预览
- 接入治理
- 项目支持
Forbidden state labels:
- 在线
- 运行中
- 实时
- 今日可用
- 低延迟
- SLA
- 库存可用
- 已接入
## 9. Components
### Header Navigation
Purpose: product and service route selection.
Visual rules:
- Lightweight glass over dark hero.
- One contextual dropdown per top-level item.
- No full-site sitemap mega menu.
Interaction rules:
- Hover and focus open current item only.
- Escape closes dropdown.
- Focus order matches visual order.
- Mobile becomes accordion.
Do not show:
- Global sitemap panel.
- Customer logo wall.
- Certification strip.
### Hero Stage
Purpose: establish Deep Connect as an enterprise AI infrastructure service provider.
Visual rules:
- Deep navy stage.
- H1 is the primary visual anchor.
- Service rail supports the H1 rather than competing with it.
- Side signal anchors are allowed on ultra-wide screens.
Content rules:
- Explain who the company serves and what path the visitor can take.
- Avoid generic slogans.
Do not show:
- GPU inventory.
- GPU quantity.
- Pricing.
- Real-time status.
- Rotating globe.
- Particle or code rain.
### Hero Service Rail
Purpose: summarize the four main paths.
Required routes:
1. AI 算力资源协同
2. Token / API 接入治理
3. IDC 网络与现场交付
4. 企业场景组合方案
Visual rules:
- Low-height horizontal rail on desktop.
- Vertical service path stack on mobile.
- Use number, title, short path label, and optional arrow.
Do not show:
- Running states.
- Online states.
- Inventory states.
### CTA Buttons
Primary actions:
- 生成咨询摘要预览
- 合作咨询
Secondary actions:
- 查看能力路径
- 查看服务路线
Do not use:
- 立即开通
- 启动实例
- 提交成功
### Capability Route Selector
Purpose: help different audiences find the right route.
Options should reflect user jobs:
- AI 应用团队
- 企业 IT / 数字化团队
- 政企 / 园区 / 学校项目团队
- 渠道 / 数字权益伙伴
### Token Gateway Panel
Purpose: express Token/API governance as a productized access-control plane.
Required language:
- 需求
- 鉴权策略
- Token 计量
- 调用审计
- 安全边界
- 咨询摘要
Do not show:
- Real API keys.
- Real logs.
- Real latency.
- Quota.
- Success rate.
- Real monitoring data.
### API Policy Card
Purpose: explain policy and governance without implying live backend state.
Content rules:
- Use "示例请求".
- Use "前端预览，不代表真实资源状态".
### Audit Trail Preview
Purpose: show that audit is part of governance.
Do not use:
- Real user names.
- Real timestamps.
- Production logs.
### IDC Backbone Model
Purpose: express IDC, operator resources, dedicated line, cloud network, and delivery support.
Visual rules:
- Backbone line.
- Facility handoff nodes.
- Resource / carrier / field delivery structure.
Do not show:
- Maps.
- Global nodes.
- Operator logos.
- SLA / uptime.
- Certifications.
### Facility Handoff Block
Purpose: connect digital infrastructure to physical delivery.
Content:
- Resource boundary.
- Carrying path.
- Delivery mechanism.
### Delivery Flow Rail
Purpose: make enterprise consultation and project delivery understandable.
Recommended sequence:
1. 需求沟通
2. 资源评估
3. 方案确认
4. 项目支持
5. 交付复盘
### Trust Boundary Block
Purpose: build credibility through honesty.
Required language:
- 不代表真实资源状态
- 不代表已提交
- 不代表已发送
- 不代表已进入正式流转
### Contact Inquiry Preview Form
Purpose: frontend-only inquiry summary preview.
Interaction rules:
- Empty field errors are Chinese and readable.
- Preview generation is a local UI state.
- Generated preview is neutral, not success-coded.
- No spinner or progress state that implies backend processing.
Do not show:
- 提交成功
- 已发送
- 工单已创建
- 我们会尽快联系你
- 已通知顾问
- 自动报价已生成
- 后端已处理
## 10. Motion
Motion should feel like system activation.
### Hero Boot
```text
Duration: 700-900ms
Ease: ease-out-quint / cubic-bezier(0.22, 1, 0.36, 1)
Behavior: stage, grid, and signal layers settle behind already-visible content
```
### Route Rail Activation
```text
Duration: 600-800ms
Behavior: rail line appears, nodes settle in sequence
Delay: after H1 and CTA are visible
```
### Gateway Lane Activation
```text
Duration: 500-700ms
Behavior: parent panel first, policy nodes stagger 80ms, audit preview last
```
### IDC Backbone Handoff
```text
Duration: 600-900ms
Behavior: backbone line appears, facility nodes settle without bounce
```
### Contact Preview
```text
Duration: 180-240ms
Behavior: preview card updates locally; no long loading or success animation
```
### Reduced Motion
- All content visible by default.
- No route-line drawing dependency.
- No parallax.
- No scroll hijacking.
- No smooth-scroll requirement.
- No fake loading.
## 11. Responsive
### Mobile
- Route rail becomes vertical.
- Gateway lane becomes stacked key-value.
- IDC backbone becomes vertical handoff timeline.
- Contact form keeps labels above fields.
- No internal scrollbars.
- Minimum tap target: 44px.
### Tablet
- Use two-column layout only when labels and form controls remain readable.
- Avoid three dense cards in one row.
### Desktop
- Use contextual dropdown navigation.
- Keep one dominant focal point per section.
- Avoid equal-weight card fields.
### Ultra-wide
- Use side signal anchors.
- Maintain content max width.
- Do not add fake content to fill space.
## 12. Accessibility
- Body text contrast: at least 4.5:1.
- Large text contrast: at least 3:1.
- Focus-visible ring required for nav, CTA, dropdown items, route selectors, and form controls.
- Form inputs require associated labels.
- Placeholder text is not a label.
- Keyboard navigation must reach all interactive controls.
- Escape closes contextual dropdown.
- Color is never the only indicator.
- `prefers-reduced-motion` must be respected.
- Provide skip-to-main-content link for nav-heavy implementations.
## 13. Content Truthfulness
Allowed:
- 资源咨询
- 方案评估
- 接入治理
- 计量与审计
- 项目交付支持
- 企业咨询
- 前端咨询摘要预览
- 示例请求
- 不代表真实资源状态
- 不代表已提交
- 不代表已发送
- 不代表已进入正式流转
Forbidden:
- GPU 库存
- GPU 数量
- GPU 价格
- 真实延迟
- quota
- SLA / uptime
- 全球节点覆盖
- 客户 logo
- 认证墙
- 客户案例
- 真实监控
- 真实 API key
- 真实日志
- 真实表单提交
- 提交成功
- 工单已创建
- 顾问已通知
- 自动报价
- 后端已处理
## 14. Forbidden Visual Patterns
- Purple / pink AI gradients.
- Web3, crypto, cyberpunk.
- Particle rain.
- Code rain.
- Rotating globe.
- Overdone glassmorphism.
- Fake dashboards.
- Metric hero template.
- Logo carousel.
- Certification wall.
- Generic blue-white SaaS template.
- Repeated identical card grids.
- Colored side-stripe cards.
- Gradient text.
- Emoji as UI icons.
- Cards with both 1px border and large decorative shadow.
- Border radius above 20px on panels unless it is a phone frame or pill control.
## 15. Codex Handoff
Before implementation:
1. Treat this file as the clean-room source of truth.
2. Do not read or copy old tokens when building a new direction board.
3. Create high-fidelity HTML direction boards first.
4. Only after design approval, translate into implementation.
Implementation boundaries:
- No new dependencies without approval.
- No backend.
- No real form submission.
- No fake infrastructure proof.
- No deploy, push, or commit without approval.

## Provenance

Formalized by Open Design from candidate 1fb9f64c-8c7e-4282-be1f-a5daae39e05d.
