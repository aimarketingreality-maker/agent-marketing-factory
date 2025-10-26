# ai-marketing-reality-bmad Product Requirements Document (PRD)

**Author:** Gman
**Date:** 2025-10-08
**Project Level:** Level 4 - Platform/Ecosystem
**Project Type:** Web application (SaaS Platform)
**Target Scale:** 40+ stories, 5+ epics, enterprise PRD with architect handoff

---

## Description, Context and Goals

**AI-Powered Marketing Automation Platform with Living Websites**

A revolutionary SaaS platform that fundamentally reimagines how businesses create and manage their marketing presence by unifying website creation with intelligent workflow automation. Unlike traditional website builders (Webflow, Simvoly) or disconnected marketing tools (GHL, Zapier), this platform treats websites as living, autonomous systems that continuously optimize and compete on behalf of their owners.

**Core Innovation: The Website IS the Workflow**

The platform eliminates the "integration tax" plaguing modern marketers by orchestrating disparate tools (n8n, Vercel, Supabase, Zapier, CRMs) into a coherent marketing system through AI-powered automation. Users bring their own infrastructure (BYOI model) or use platform-provided services, while AI handles the complexity of connecting, monitoring, and optimizing everything invisibly.

**Four-Tier Market Strategy:**

1. **Solopreneur Tier** ($49/mo): Small business owners get beautiful, auto-optimizing websites with invisible marketing workflows - no technical knowledge required
2. **Pro/Multi-Site Tier** ($149/mo): Power users, consultants, and multi-business owners manage 3-10 sites with full automation control and advanced features - no white label
3. **Agency White Label** ($99-399/client): Marketing agencies rebrand the entire platform as their own, managing hundreds of clients with minimal overhead
4. **Enterprise Custom Integrations**: High-value consulting for complex custom implementations

**Key Differentiators:**

- **Progressive Autonomy**: Builds trust through quick wins (site speed, SEO) before enabling AI autopilot mode
- **Vertical Intelligence**: Industry-specific packs (salons, restaurants, real estate, e-commerce, SaaS, events) with pre-configured best practices
- **Competitive Intelligence Engine**: Monitors competitors 24/7 and auto-adapts client sites to maintain advantage
- **Consolidation Play**: Replaces $150-200/mo in scattered subscriptions (Claude, Lovable, Vercel, n8n, Zapier) with single unified platform
- **Zero-Config Experience**: Conversational onboarding ("Connect Google Business") → AI builds everything → 30-second setup

### Deployment Intent

**Phased Platform Rollout Strategy:**

- **Phase 1 (Months 1-3)**: Hybrid Launch Strategy
  - **Month 1-2:** Build core platform with Solopreneur tier + minimal white label (logo + color only)
  - **Month 2:** Public launch to solopreneurs ($49/mo), recruit 2 agency design partners (free 90-day pilot)
  - **Month 3:** Target: 20 paying solopreneurs + 2 agencies testing with 5 clients each (30 total sites)
  - **Rationale:** Dual-channel derisks agency bet, provides faster revenue via solopreneurs, validates with both end users and agencies simultaneously
- **Phase 2 (Months 4-6)**: Validate + Scale Both Channels
  - Convert design partner agencies to paid ($199/client)
  - Scale to 50 solopreneurs + 5 paid agencies (total: 100+ sites)
  - Build case studies from both channels
  - Iterate based on dual feedback loops (end users + agencies)
  - **Decision point:** Double down on whichever channel shows stronger traction
- **Phase 3 (Months 7-9)**: Platform expansion - Launch white label agency tiers ($99-399/client), onboard 10 beta agency partners
- **Phase 4 (Months 10-18)**: Full enterprise ecosystem - Multiple vertical packs, competitive intelligence engine, marketplace features, autonomous AI capabilities

**Target Market:** Dual-channel go-to-market strategy:
- **Primary:** Marketing agencies managing SMB clients (B2B2C model for scale)
- **Secondary:** Small business owners direct (B2C for validation and revenue diversification)
- Horizontal platform serving all industries rather than vertical-specific, allowing market to reveal optimal verticals through usage data

### Context

**The Marketing Integration Crisis**

Modern businesses face an escalating "integration tax" that fragments their marketing operations across 7-10 disconnected tools. A typical small business owner pays $150-200/mo for Claude, ChatGPT, website builders (Lovable, Webflow), deployment (Vercel), automation (n8n, Zapier), and CRM (GHL) - yet these tools don't communicate. When AI generates a beautiful website through Lovable or v0, users must manually wire up databases (Supabase), deploy to hosting, and connect workflows. Existing solutions either excel at design but fail at automation (Simvoly), or provide robust CRM with clunky AI and difficult navigation (GHL). This fragmentation creates three critical problems: (1) Technical barriers prevent non-technical users from leveraging AI-powered marketing, (2) Beautiful AI-generated sites remain disconnected from business outcomes, and (3) Each additional tool increases complexity rather than reducing it.

**Market Timing & Opportunity**

Two converging trends create unprecedented opportunity. First, AI capabilities (GPT-4, Claude) have matured to enable truly intelligent automation - not just chatbots, but systems that can analyze competitors, generate content, and make autonomous marketing decisions. Second, subscription fatigue has reached critical mass, with businesses actively seeking consolidation rather than adding more SaaS tools. Current competitors are vulnerable: GHL added AI as an afterthought with poor UX, Simvoly offers beautiful sites but zero automation, and generic website builders (Webflow, Squarespace) remain static until manually updated. The window exists to establish "Living Websites That Compete For You" as a new category before incumbents catch up. Success requires hybrid go-to-market strategy: (1) Direct-to-consumer launch validates core value with solopreneurs providing immediate revenue and user testimonials, (2) Simultaneous agency design partnerships derisk white label model without betting entire MVP, (3) Dual feedback loops reveal whether invisible workflows resonate more with end users or agency distribution matters more, (4) Diversified channels create competitive moat - harder to disrupt than single-channel plays.

### Goals

1. **Market Validation (Hybrid Strategy)**: Within 90 days achieve 20 paying solopreneurs ($49/mo) + 2 agency design partners testing with 5 clients each (30 total sites), demonstrating 20%+ increase in business metrics (bookings/leads) across both channels

2. **Product-Market Fit**: Maintain 90%+ user retention month-over-month by demonstrating measurable ROI through progressive trust-building (quick wins → approval mode → autopilot)

3. **Dual-Channel Expansion**: Within 9 months achieve 100 solopreneurs ($4,900 MRR) + 25 agency partners managing 20+ clients each (500 agency sites), total: $50K+ MRR across both revenue streams with flexibility to pivot emphasis based on traction

4. **Competitive Differentiation**: Establish "Living Websites That Compete For You" positioning as category-defining concept, differentiating from static builders (Webflow) and complex CRMs (GHL)

5. **Subscription Consolidation**: Enable users to cancel average of 5+ tool subscriptions (target $150-200/mo savings), positioning platform as cost-reducing consolidation play rather than additional SaaS tax

6. **Technical Moat**: Validate BYOI (Bring Your Own Infrastructure) orchestration model and AI workflow generation as defensible competitive advantages before competitors copy

7. **Revenue Milestones**: Achieve $100K MRR within 12 months through diversified channels - Target mix: 60% agency revenue (30 agencies × 20 clients × $199 = $119K potential) + 40% direct revenue (200 solopreneurs × $49 + 50 Pro tier × $149 = $17K), allowing flexibility based on market response

## Requirements

### Functional Requirements

**Level 4 Platform - 32 Functional Requirements grouped by capability area**

#### Core Platform & Authentication

**FR-1: Multi-Tier Account System**
- Platform supports four account tiers with distinct capabilities:
  - **Solopreneur** ($49/mo): 1 site, zero-config, invisible workflows, outcome-focused dashboard
  - **Pro/Multi-Site** ($149/mo): 3-10 sites, workflow visibility/editing, advanced automation control, custom guardrails
  - **Agency White Label** ($99-399/client): Unlimited client sites, full platform rebrand, resale rights, agency dashboard
  - **Enterprise** (custom): Bespoke integrations, dedicated infrastructure, custom SLAs
- Each tier has isolated data, tier-specific feature access, and upgrade prompts with explicit user confirmation before billing changes (prevents accidental charges)

**FR-2: Conversational Onboarding**
- New users complete setup through AI-driven conversation asking business questions (not technical ones)
- System accepts "Connect Google Business" integration as primary data source, auto-extracting business info, hours, services, location
- Onboarding completes in <30 seconds with zero manual form filling

#### Website Generation & Design

**FR-3: Universal Wireframe Selection**
- Platform provides 10-15 universal grayscale wireframe layouts (structure-focused, industry-agnostic)
- Users select preferred layout based on structure, not aesthetics

**FR-4: Cross-Industry Style References**
- Platform offers 10-20 high-quality reference sites from diverse industries for style inspiration
- Users can select references from ANY industry (e.g., salon owner choosing architecture firm aesthetic)
- Optional: Users provide color palette preferences via natural language

**FR-5: AI Site Generation Pipeline**
- System combines selected wireframe + style references + scraped business data → generates custom website
- Uses pre-built template variations (wireframe × style combinations) with AI customization rather than pure AI design to ensure quality
- Output is unique (customized from quality templates), matches user aesthetic preferences, optimized for their industry
- Generation completes within 2 minutes, presents preview before deployment
- **Risk Mitigation:** Human-designed template foundation prevents AI design quality issues while maintaining uniqueness through customization

#### Invisible Workflow Automation

**FR-6: Zero-Config Workflow Generation (Solopreneur Tier)**
- Platform automatically creates 5+ core marketing workflows without user configuration:
  - Lead capture and CRM integration
  - Email follow-up sequences
  - Review request automation
  - Booking reminder system
  - Google Business profile optimization
- Workflows run invisibly; users see only "12 active automations" list (not node-based editors)
- **Automated health monitoring:** System detects workflow failures and sends user-friendly alerts ("Your booking workflow stopped - we're fixing it") with automatic retry mechanisms
- **Fallback safety:** Critical workflows (lead capture) have redundant pathways to prevent data loss

**FR-7: Advanced Workflow Control (Pro/Multi-Site Tier)**
- Pro tier users can view, edit, and create custom workflows using visual workflow builder
- Access to workflow templates library with 50+ pre-built automation patterns
- Ability to set custom triggers, conditions, and actions
- Export workflows to own n8n instance or import from external sources
- Workflow debugging and performance analytics

**FR-8: BYOI (Bring Your Own Infrastructure) Orchestration**
- **MVP Scope:** n8n integration only with platform-hosted workflows as primary option
- **Phase 2+:** Expand to Zapier, Supabase, Vercel, custom APIs based on user demand
- Platform detects connected n8n instances and can import/sync workflow definitions
- Users can choose platform-provided automation services (recommended) OR connect their own n8n subscription
- **Risk Acknowledgment:** Full BYOI orchestration is 12-18 month effort; MVP focuses on single integration to prove concept without over-extending timeline

#### Progressive Autonomy & Trust Building

**FR-9: Quick Wins Auto-Implementation**
- Within 48 hours of signup, system automatically implements instant optimizations:
  - Site speed improvements (target: <1s load time)
  - Basic SEO optimization (meta tags, structured data, sitemaps)
  - Google Business profile completion
- System sends success notification: "We improved your site speed by 40%"

**FR-10: Approval-Based AI Actions**
- After Week 1, system proposes improvements requiring user approval:
  - "Competitor launched spring special - want to counter with X?"
  - "Want me to respond to Google reviews automatically?"
- Users approve/reject via simple yes/no interface (mobile-friendly)

**FR-11: Configurable Autopilot Mode**
- Month 2+: Users can enable full autonomous mode within guardrails
- Pro tier: Custom guardrails (budget limits, approval thresholds, restricted actions)
- System makes marketing decisions (campaigns, content updates, A/B tests) without asking
- Provides weekly summary reports of actions taken and results achieved
- **Liability Protection:** Mandatory spending caps, human approval required for expenditures >$500, comprehensive audit logs, clear ToS liability boundaries (requires legal review)
- **Risk Mitigation:** All autonomous actions reversible, emergency stop functionality, insurance coverage for platform errors

#### Results Dashboard & Analytics

**FR-12: Outcome-Focused Dashboard**
- Dashboard shows business outcomes, not technical metrics:
  - Bookings/leads generated (vs. previous period)
  - Revenue attributed to website/campaigns
  - Competitor positioning changes
  - ROI calculations
- Designed for non-technical users; hides complexity

**FR-13: Progressive Performance Tracking**
- System tracks user journey through trust phases:
  - Month 1: Quick wins delivered (speed, SEO, traffic)
  - Month 2: Engagement with approval-based features
  - Month 3+: Autopilot adoption and business impact
- Identifies users ready for tier upgrades or at-risk for churn

**FR-14: Multi-Site Portfolio Dashboard (Pro Tier)**
- Pro tier users view performance across all managed sites in unified interface
- Comparative analytics: Benchmark sites against each other
- Consolidated reporting: Combined metrics across portfolio
- Site switching: Quick navigation between managed properties

#### White Label & Agency Features

**FR-15: Full Platform Reskin**
- Agency accounts upload logo, brand colors, custom domain
- Entire platform rebrands as "AgencyName Marketing OS"
- End clients never see original platform branding (invisible infrastructure model like AWS)

**FR-16: Agency Multi-Client Dashboard**
- Agencies manage 10-1000+ client sites from unified interface
- Bulk operations: Deploy updates across client portfolio, benchmark performance, manage billing
- Each team member can oversee 200+ sites with AI automation handling 95% of work

**FR-17: Tiered Pricing & Volume Discounts**
- Agency pricing: Foundation ($99/client), Intelligent ($199/client), Autonomous ($399/client)
- Automatic volume discounts: 10% off (11-25 clients), 15% off (26-50), 20% off (51+)
- Agencies set their own markup (typically 5-12x) when reselling to end clients

#### Vertical Industry Packs

**FR-18: Universal Small Business Configuration**
- Platform provides horizontal small business foundation with configurable industry templates (not deep vertical specialization)
- **MVP Approach:** Universal features that work across all SMBs (lead capture, appointment scheduling, review management, contact forms, analytics)
- Optional industry flavoring: Pre-populated content suggestions, recommended workflows, industry-specific terminology (e.g., "appointments" vs "bookings" vs "reservations")
- **Phase 2+ Vertical Deepening:** Based on user data (FR-13), identify top 3 industries showing strongest adoption and build deeper vertical features
- **Strategic Rationale:** Horizontal approach allows agencies to serve diverse client portfolios without platform limitations; let market reveal which verticals to prioritize

**FR-19: Vertical Intelligence & Benchmarking**
- System monitors top 100 businesses nationwide per vertical
- Identifies winning patterns: "Top salons all added virtual consultations last month"
- Suggests industry-specific features based on competitive intelligence

#### Competitive Intelligence Engine

**FR-20: Website Consumption & Analysis**
- Platform "ingests" competitor websites via URL submission using publicly available data
- AI extracts: Page structure, messaging, pricing, offers, services, design patterns
- Reverse-engineers intended customer journey and identifies outcome gaps
- **Legal Constraints:** Respects robots.txt, rate limits, ToS compliance; manual tracking fallback for sites blocking automated access

**FR-21: Real-Time Competitor Monitoring**
- System monitors specified competitors for changes within legal/technical constraints:
  - Pricing adjustments
  - New service offerings
  - Marketing campaigns
  - Design updates
- Frequency: Daily checks (not true "real-time") to avoid IP blocking and respect target site resources
- Alerts user or auto-adapts site based on autonomy settings
- **Risk Acknowledgment:** Web scraping is technically fragile; competitors can block crawlers; feature may require manual alternatives

**FR-22: Auto-Adaptation Based on Competition**
- When competitor changes detected, AI proposes or implements counter-strategies:
  - Competitor drops price → Adjust messaging to emphasize value-add
  - Competitor adds service → Suggest adding complementary offering
  - Market gap identified → Recommend positioning opportunity
- **Phase 3+ Feature:** Deferred until core platform proven; differentiator but not MVP-critical

#### Consolidation & Integrations

**FR-23: All-in-One Marketing OS Components**
- Platform provides basic versions of common marketing tools (80/20 rule - simple needs):
  - Basic Invoicing (simple invoices for service businesses, not full accounting)
  - Appointment Scheduling (Calendly alternative for straightforward booking)
  - Review Management (auto-request + AI-generated responses)
  - Social Media Posting (auto-publish site updates to Instagram/Facebook)
- **Realistic Positioning:** "Basic tools for simple needs" not enterprise replacements
- Users can reduce subscriptions for tools they're underutilizing, saving $100-150/mo on average
- **Phase 2+ Implementation:** Add incrementally based on user demand (FR-13 tracking reveals priorities)

**FR-24: Voice & Communication Agents**
- AI voice agent handles incoming calls (booking, FAQs, qualification)
- AI email/SMS agent triages inquiries, sends automated responses, escalates complex cases
- Included in Autonomous tier ($399/client) or available as add-on (+$49-99/mo)

#### Marketplace & Community

**FR-25: Template Marketplace**
- Users/agencies create and sell templates ($497-2997) to other platform users
- Revenue split: Creator 70%, Platform 30%
- Advanced: Entire business sales (site + workflows + customer data), platform takes 10-15%

**FR-26: ROI Rewards & Gamification**
- Achievement system based on measurable results:
  - 25% ROI increase → Elite Member badge
  - 50% increase → Free month credit
  - 100% increase → Featured case study + $500 credit
  - 200% increase → Unicorn Club invitation (exclusive events, beta features)
- Drives viral word-of-mouth and community engagement

#### Enterprise & Scale Features

**FR-27: Custom Integration Concierge**
- "Want Something Special?" form triggers AI agent curation
- System analyzes request, designs integration spec, schedules consultation
- High-ticket revenue stream ($5K-50K projects) for complex custom implementations

**FR-28: API & Developer Platform**
- Open APIs for custom integrations and extensions
- Third-party "Marketing Apps" marketplace (Shopify model)
- Webhook system for external tool integration
- Enterprise multi-tenant architecture supporting 100+ agencies managing 1000+ client sites each

#### Platform Integrity & Compliance

**FR-29: Data Privacy & Compliance**
- GDPR and CCPA compliance with data processing agreements
- Customer consent management for marketing communications
- Data export functionality (full account data download in standard formats)
- Right-to-deletion implementation (complete data removal within 30 days)
- Audit logs for data access and modifications
- **Requirement:** Legal review before launch; compliance certification for EU/California markets

**FR-30: Service Level Agreements & Reliability**
- 99.9% uptime target with financially-backed SLA for Agency tier and above
- Public status page showing real-time system health
- Incident communication via email, SMS, and in-app notifications
- Planned maintenance windows with 7-day advance notice
- Automated failover and redundancy for critical services
- **Agency Support:** White-label status page agencies can share with their clients

**FR-31: Migration & Data Portability**
- One-click full account export: site code (HTML/CSS/JS), workflow definitions (n8n JSON), customer data (CSV), content (markdown)
- Import functionality to restore exported data or migrate between tiers
- No lock-in guarantee: Users can leave with complete data ownership
- Migration guides for moving to other platforms (builds trust paradoxically)
- **Competitive Advantage:** "Anti-roach motel" positioning differentiates from platforms that trap users

**FR-32: Abuse Prevention & Content Moderation**
- Automated detection of spam, phishing, malware, illegal content
- Content policy enforcement with graduated warnings → suspension
- Account verification for high-risk use cases (cryptocurrency, supplements, etc.)
- Abuse reporting mechanism for platform users and public
- DMCA takedown process compliance
- **Agency Protection:** Tools for agencies to moderate their clients' content before platform flags occur

---

#### Dependency Analysis & Critical Path

**Foundation Layer (Must Build First):**
- **FR-1 (Account System)** - Blocks all tier-specific features (FR-6, FR-7, FR-11, FR-14, FR-15, FR-16, FR-17). Architecture must scale from day one.
- **FR-2 (Onboarding)** - Feeds data to FR-5, FR-18, FR-9. Required before any site generation.
- **FR-8 (BYOI Orchestration)** - Blocks FR-6, FR-7, FR-20, FR-21, FR-22. Most technically complex, represents core technical moat.

**Critical Path for MVP (90-Day Hybrid Launch):**
1. FR-1 (Account System - Both Solopreneur AND Agency tiers from day 1)
2. FR-2 (Conversational Onboarding - works for both channels)
3. FR-3, FR-4, FR-5 (Site Generation Pipeline - must complete in <2 minutes)
4. FR-6 (Zero-Config Workflows - 5 core universal automations)
5. FR-8 (BYOI - defer to Phase 2; platform-hosted workflows only in MVP)
6. FR-9 (Quick Wins - site speed, SEO, Google Business)
7. FR-12 (Basic Outcome Dashboard)
8. FR-15 (Minimal White Label - logo + color only, not full rebrand)
9. FR-16 (Basic Agency Dashboard - client list + bulk deploy, minimal features)
10. FR-18 (Universal Small Business Configuration - horizontal not vertical)

**Hybrid Strategy Rationale:**
- Solopreneurs launch publicly Month 2 (revenue starts immediately)
- Agencies pilot privately Month 2-3 (free design partners validate model)
- Both channels inform product iteration
- Month 4+: Scale whichever shows stronger traction

**Sequential Dependencies:**
- **Trust Progression:** FR-9 → FR-10 → FR-11 (cannot skip - users won't enable autopilot without seeing results)
- **Site Generation:** FR-3 → FR-4 → FR-5 (wireframe → style → generation pipeline)
- **Competitive Intelligence:** FR-20 → FR-21 → FR-22 (analyze → monitor → adapt)

**High-Risk Dependencies:**
- 🔴 **FR-8 (BYOI) blocks 8 other features** - Biggest technical risk, must be bulletproof
- 🔴 **FR-1 (Account System)** - Wrong architecture here = painful refactor later
- 🟡 **FR-5 (AI Generation)** - Poor quality sites = user acquisition failure
- 🟡 **FR-12 (Dashboard)** - If users don't see value, retention tanks

**Phase 2+ Dependencies (Defer Until Post-MVP):**
- FR-7 (Advanced Workflow Control) - Pro tier feature ($149/mo), add Month 4-6 based on user requests
- FR-8 (Full BYOI) - Deferred entirely from MVP; platform-hosted only to reduce complexity
- FR-14 (Multi-Site Dashboard) - Extends FR-12, add after agency dashboard proven with 5+ agencies
- FR-17 (Agency Pricing Tiers) - Start with single tier ($199/client) in MVP, add Foundation/Autonomous tiers based on agency feedback Phase 2
- FR-20/21/22 (Competitive Intelligence) - Differentiator but not MVP-critical
- FR-25/26 (Marketplace/Gamification) - Requires critical mass (500+ users)
- FR-28 (API Platform) - After architecture solidifies, FR-27 (Consulting) can start immediately

### Non-Functional Requirements

**Level 4 Platform - 12 Non-Functional Requirements across quality attributes**

#### Performance & Scalability

**NFR-1: Site Generation Performance**
- Website generation must complete in <2 minutes from onboarding completion to deployable site
- Preview rendering must be instant (<500ms) when switching between wireframe/style combinations
- Performance degradation <10% when generating 10+ sites concurrently (agency bulk operations)
- **Rationale:** 2-minute threshold creates "wow" moment during onboarding; longer delays risk drop-off

**NFR-2: Dashboard Load Times**
- All dashboard views must load in <1 second on 4G mobile connections
- Results dashboard must refresh metrics within 3 seconds when user requests update
- Multi-site portfolio dashboard (Pro/Agency tiers) must render 100+ sites without pagination lag
- **Technical Target:** Lazy loading, CDN delivery, optimized database queries

**NFR-3: Platform Scalability**
- System must support 10,000+ active sites without architecture changes
- Agency dashboard must handle individual agencies managing 1,000+ client sites
- Workflow execution engine must process 100,000+ automation runs/day
- **Future-Proofing:** Architecture designed for 100K+ sites (Phase 4 scale)

#### Reliability & Availability

**NFR-4: System Uptime & Redundancy**
- 99.9% uptime SLA for production systems (8.76 hours downtime/year maximum)
- Zero data loss during planned maintenance or system failures
- Automated failover for critical services (site hosting, workflow execution, database)
- Maximum 15-minute recovery time objective (RTO) for catastrophic failures
- **Agency Impact:** White label clients never know platform exists - downtime destroys agency trust

**NFR-5: Workflow Execution Reliability**
- Critical workflows (lead capture, appointment confirmations) must have 99.99% success rate
- Failed workflow runs must auto-retry 3 times with exponential backoff before alerting user
- Workflow health monitoring must detect failures within 5 minutes and alert within 10 minutes
- **Safety Nets:** Redundant lead capture (webhook + email fallback), message queue persistence

**NFR-6: Data Backup & Recovery**
- Automated daily backups with 30-day retention for all user data
- Point-in-time recovery capability for catastrophic data corruption (within 1-hour windows)
- Backup restoration tested quarterly with <4 hour recovery time
- User-initiated backup export available on-demand (FR-31 data portability)

#### Security & Compliance

**NFR-7: Authentication & Authorization**
- Multi-factor authentication (MFA) required for Agency tier and above
- Role-based access control (RBAC) for agency team members with granular permissions
- Session timeout after 30 minutes inactivity for sensitive operations
- Password requirements: 12+ characters, complexity rules, breach database checks (HaveIBeenPwned API)
- **Agency Multi-Tenancy:** Complete data isolation between agency clients (zero cross-contamination risk)

**NFR-8: Data Encryption & Privacy**
- All data encrypted at rest (AES-256) and in transit (TLS 1.3+)
- PII (personally identifiable information) encrypted with separate key rotation schedule
- GDPR/CCPA compliance with automated data retention policies and deletion workflows
- **Regulatory Compliance:** EU data residency options for GDPR, California CCPA compliance
- SOC 2 Type II certification roadmap (required for enterprise sales by Month 12)

**NFR-9: API Security & Rate Limiting**
- API authentication via OAuth 2.0 with short-lived tokens (1-hour expiry)
- Rate limiting: 1,000 requests/hour per user, 10,000/hour per agency
- API abuse detection with automatic temporary IP blocking
- Webhook signature verification for all inbound integrations
- **Developer Experience:** Clear error messages, sandbox environment, comprehensive API documentation

#### Usability & Accessibility

**NFR-10: Mobile-First Experience**
- All dashboard interfaces must be fully functional on mobile devices (320px+ width)
- Approval-based AI actions (FR-10) designed for one-thumb mobile use
- Touch targets minimum 44×44px (iOS Human Interface Guidelines)
- Progressive Web App (PWA) support for offline dashboard access
- **User Context:** Solopreneurs manage businesses from phones - desktop-only = product failure

**NFR-11: Accessibility Standards**
- WCAG 2.1 Level AA compliance for all user-facing interfaces
- Screen reader compatibility (NVDA, JAWS, VoiceOver tested)
- Keyboard navigation for all interactive elements
- Color contrast ratios 4.5:1 minimum for text, 3:1 for UI components
- **Market Expansion:** Accessibility compliance opens government/education verticals (future growth)

**NFR-12: Internationalization & Localization**
- **MVP:** English-only (US market focus)
- **Phase 2+:** Architecture must support multiple languages without code changes
- Currency handling for multi-region pricing (USD, EUR, GBP)
- Date/time formatting based on user locale
- **Future Markets:** Spanish (US Hispanic market), French (Canada), German (EU expansion)

## User Journeys

**Level 4 Platform - 5 Detailed User Journeys covering primary personas and critical paths**

### Journey 1: Solopreneur First-Time User (Sarah - Salon Owner)

**Context:** Sarah owns a small hair salon, has basic tech skills, currently pays $180/mo for Squarespace, Calendly, and Mailchimp. She's overwhelmed by marketing complexity and wants something that "just works."

**Journey Steps:**

1. **Discovery & Signup (5 minutes)**
   - Finds platform via Instagram ad: "Website + Marketing Automation for $49/mo"
   - Lands on homepage showcasing "30-second setup" promise
   - Clicks "Start Free Trial" → Email + password signup (no credit card yet)
   - **Pain Point Avoided:** No lengthy signup forms, no credit card hostage situation

2. **Conversational Onboarding (30 seconds)**
   - AI asks: "What kind of business do you run?" → Sarah types "hair salon"
   - AI: "Want to connect your Google Business profile to import your info?" → Sarah clicks "Connect Google"
   - OAuth flow → Platform imports: business name, address, hours, services, photos
   - AI: "Love it! Generating your website now..." → Progress bar appears
   - **Emotional State:** Skeptical but intrigued - "This seems too easy..."

3. **Site Generation & Preview (2 minutes)**
   - Platform shows 3 wireframe options (Sarah picks "Modern Grid Layout")
   - Platform shows 5 style references from different industries (Sarah picks minimalist architecture firm aesthetic)
   - AI generates site in 90 seconds → Preview appears
   - Sarah sees her salon name, services, hours, Google photos integrated into beautiful design
   - **Moment of Delight:** "Wait, this actually looks professional!"

4. **Quick Wins Demonstration (48 hours later)**
   - Email notification: "Your website is live! We've already made improvements:"
     - Site speed: 3.2s → 0.8s load time
     - SEO: Meta tags added, sitemap submitted to Google
     - Google Business: Completed missing fields, optimized description
   - Sarah logs into dashboard, sees metrics: "12 people viewed your site yesterday"
   - **Trust Building Begins:** Platform delivers value before asking for commitment

5. **First Approval Request (Week 1)**
   - In-app notification: "A customer left a 5-star Google review. Want me to respond?"
   - Shows AI-generated response: "Thank you so much, Jennifer! We're thrilled you loved your balayage..."
   - Sarah clicks "Approve & Post" → Response goes live
   - **Progressive Autonomy:** Sarah controls AI but sees it makes good decisions

6. **Trial Conversion (Day 14)**
   - Dashboard shows results: "28 site visitors, 4 appointment bookings (vs. 1/week average before)"
   - Email: "Your trial ends in 3 days. Continue for $49/mo and cancel Squarespace ($180/mo) to save $131/mo"
   - Sarah enters credit card → Converts to paying customer
   - **ROI Justification:** Platform proves value + positions as cost savings

7. **Month 2: Autopilot Adoption**
   - Sarah enables "Auto-respond to reviews" after seeing 5 good AI responses
   - Platform sends weekly summary: "This week I responded to 3 reviews, sent 12 appointment reminders, captured 2 new leads"
   - Sarah barely thinks about website/marketing - it runs autonomously
   - **End State:** Delighted customer, strong retention likelihood, potential word-of-mouth advocate

---

### Journey 2: Agency Owner (Marcus - Digital Marketing Agency)

**Context:** Marcus runs a 5-person digital marketing agency managing 30 SMB clients. He's frustrated with GHL's clunky AI and wants white label solution to differentiate his services.

**Journey Steps:**

1. **Discovery & Evaluation (2 weeks)**
   - Hears about platform from industry Facebook group: "Anyone tried [Platform]? White label looks interesting"
   - Visits website, signs up for free agency trial
   - Explores demo: Tests site generation, checks white label customization, reviews pricing ($99-399/client)
   - **Decision Criteria:** Can he rebrand it completely? Can one team member manage 100+ sites? Does AI actually work?

2. **Design Partner Pilot (Month 1-3, Free)**
   - Platform team recruits Marcus as design partner: "Free 90-day pilot for 5-10 clients, we want your feedback"
   - Marcus uploads agency logo, brand colors → Platform rebrand takes 10 minutes
   - Custom domain: clients.marcusagency.com → White label live
   - **Risk Mitigation:** Free pilot = no downside, can bail if it sucks

3. **First Client Onboarding (Week 1)**
   - Marcus selects client "Riverside Dental" from his portfolio
   - Uses platform's conversational onboarding on client's behalf (has Google Business access)
   - Generates dental practice site in 2 minutes during client call
   - Client reaction: "Wait, you built that while we were talking?"
   - **Competitive Advantage:** Marcus closes faster than competitors using traditional methods

4. **Bulk Client Migration (Month 2)**
   - After successful first client, Marcus migrates 4 more clients
   - Uses bulk operations: Upload 5 Google Business connections → 5 sites generate simultaneously
   - Sets up agency dashboard: Single view of all client sites' performance
   - **Efficiency Gains:** Tasks that took 2 days now take 2 hours

5. **White Label Validation (Month 3)**
   - All 5 pilot clients showing 20-30% increase in leads/bookings
   - One client asks: "What platform is this?" → Believes it's Marcus's proprietary tech
   - Marcus realizes he can charge $299/mo for something costing him $0 (free pilot)
   - **Revenue Opportunity:** $1,495/mo potential vs. zero cost (pilot phase)

6. **Conversion to Paid Agency Tier (Month 4)**
   - Pilot ends, platform offers: "$199/client for first 10 clients, then volume discounts"
   - Marcus's math: 5 clients × $199 = $995/mo cost, charges clients $299/mo = $1,495 revenue
   - Profit: $500/mo margin + saved 10 hours/week on manual site management
   - Converts to paid tier, commits to migrating 15 more clients
   - **Business Model Validated:** White label works, margins are sustainable

7. **Scale Phase (Month 6+)**
   - Marcus now manages 25 clients via platform (targeting 50 by year-end)
   - Hires junior team member to handle client onboarding using platform
   - One person manages 25 sites that previously required 3 people
   - **Transformation:** Platform becomes core to agency service offering

---

### Journey 3: Pro/Multi-Site User (David - Serial Entrepreneur)

**Context:** David owns 3 businesses (coffee shop, coworking space, consulting practice). He's tech-savvy, wants control over automation, but doesn't want to manage 3 separate platforms.

**Journey Steps:**

1. **Upgrade from Solopreneur (Month 2)**
   - Started on Solopreneur tier ($49/mo) for coffee shop, site performs well
   - Wants to add coworking space site → Sees upgrade prompt: "Manage up to 10 sites for $149/mo"
   - Math: $49 × 3 = $147 vs. $149 for Pro tier → Upgrades immediately
   - **Unlock:** Access to workflow editor, multi-site dashboard, advanced analytics

2. **Multi-Site Dashboard (Week 1 after upgrade)**
   - Adds 2 additional sites (coworking, consulting)
   - Views all 3 sites in unified dashboard: Compares performance side-by-side
   - Coffee shop: 40 bookings/mo, Coworking: 8 tours booked, Consulting: 3 leads
   - **Insight:** Discovers consulting site underperforming, needs optimization

3. **Advanced Workflow Customization (Week 2)**
   - Opens workflow editor (not available in Solopreneur tier)
   - Sees pre-built workflows: Lead capture, appointment reminders, review requests
   - Creates custom workflow: "When coworking tour booked → Send personalized email with video → Follow up 3 days later if no membership signup"
   - **Power User Behavior:** David treats platform like Zapier but integrated with sites

4. **Workflow Export/Import (Month 3)**
   - Builds high-performing lead nurture workflow for consulting practice
   - Exports workflow definition (JSON) → Imports to coffee shop site with modifications
   - **Efficiency:** Reuses proven automations across portfolio

5. **Competitive Intelligence (Month 4)**
   - Enables competitor monitoring for coffee shop
   - Platform alerts: "Competitor 'Bean There' launched $5 latte Mondays promotion"
   - David uses approval-based AI: "Counter with 'Free pastry with any latte on Mondays'?" → Approves
   - Site auto-updates with promotion banner, sends email to customer list
   - **Competitive Edge:** Responds to market changes in real-time

6. **Considering Agency Tier (Month 6)**
   - Friends ask David to build sites for their businesses using "whatever you're using"
   - David explores agency white label: "Could charge friends $99/mo, make $50/client margin..."
   - **Potential Upgrade Path:** Pro tier serves as feeder for agency conversions

7. **Steady State (Ongoing)**
   - Manages 5 sites total (added 2 more side projects)
   - Spends <1 hour/week on marketing across all businesses (vs. 8 hours before)
   - **Value Realization:** $149/mo replaces $400+/mo in previous tools + saves 30+ hours/month

---

### Journey 4: Agency Team Member (Priya - Account Manager at Marketing Agency)

**Context:** Priya works at Marcus's agency, manages day-to-day client relationships. Not deeply technical but comfortable with SaaS tools. Needs to deliver results for 15 assigned clients without bothering developers.

**Journey Steps:**

1. **Onboarding to White Label Platform (Day 1)**
   - Marcus (agency owner) adds Priya as team member with "Account Manager" role
   - Priya receives invite to clients.marcusagency.com (white label domain)
   - Logs in → Sees only her 15 assigned clients (role-based access control)
   - **First Impression:** Clean interface, doesn't look like "another tool"

2. **First Client Site Launch (Week 1)**
   - Client "Maple Cafe" needs new website ASAP
   - Priya uses conversational onboarding: Connects client's Google Business
   - Generates site during client kickoff call (2 minutes)
   - Client approves → Site goes live same day
   - **Time Savings:** Priya used to wait 2 weeks for dev team to build sites

3. **Daily Client Management (Ongoing)**
   - Checks agency dashboard every morning: 15 client sites, performance overview
   - Sees alert: "Sunset Yoga's booking workflow failed last night (3 missed leads)"
   - Clicks "Auto-fix" → Platform restarts workflow, recovers leads via backup email capture
   - Sends client message: "Quick issue this morning, already resolved. No leads lost."
   - **Crisis Averted:** Priya handles technical issue without engineering team

4. **Monthly Client Reporting (End of Month)**
   - Generates white label performance reports for all 15 clients with one click
   - Reports show: Site traffic, leads generated, ROI calculations, competitor insights
   - Branded with agency logo (clients think it's proprietary software)
   - Priya sends reports via email → Clients see professional analytics
   - **Perceived Value:** Agency looks sophisticated with automated reporting

5. **Client Upgrade Recommendation (Month 3)**
   - Client "Riverside Dental" on Foundation tier ($99) asks: "Can we get AI to answer phone calls?"
   - Priya checks features: Voice agent available on Autonomous tier ($399)
   - Presents upgrade internally → Marcus approves → Priya flips tier in dashboard
   - Client starts at $399 → Marcus's margin increases from $200 to $100/mo
   - **Revenue Expansion:** Priya drives upsells without sales team involvement

6. **Handling Client Churn (Month 6)**
   - Client "Urban Fitness" wants to leave agency (going in-house)
   - Priya exports all client data via FR-31: Site code, workflow definitions, customer database
   - Hands off to client with migration guide
   - **Graceful Exit:** Anti-lock-in positioning strengthens agency reputation despite loss

7. **Team Efficiency (Month 12)**
   - Priya now manages 40 clients (vs. 15 at start) with same time investment
   - Platform handles 90% of routine tasks autonomously
   - Priya focuses on strategy and client relationships, not technical firefighting
   - **Career Growth:** Promoted to Senior Account Manager due to efficiency gains

---

### Journey 5: Failed User (Rachel - Overwhelmed Solopreneur)

**Context:** Rachel owns a small bakery, is not tech-savvy, skeptical of "AI promises." This journey represents a churn scenario - critical for identifying retention risks.

**Journey Steps:**

1. **Signup & Onboarding (Day 1)**
   - Signs up via Facebook ad, completes conversational onboarding
   - Connects Google Business → Site generates successfully
   - **Initial Success:** Rachel is impressed during onboarding

2. **Onboarding Confusion (Day 2)**
   - Receives email: "Your site is live!" with dashboard link
   - Clicks link → Sees dashboard with metrics ("12 active automations", "Site speed: 0.7s")
   - Rachel thinks: "What are automations? Is 0.7s good? I don't understand any of this."
   - **First Friction:** Dashboard assumes technical knowledge Rachel doesn't have

3. **Approval Request Confusion (Week 1)**
   - Gets notification: "Approve AI action: Respond to review?"
   - Rachel clicks → Sees AI-generated response but doesn't understand why she needs to approve
   - Ignores notification, feels stupid for not understanding
   - **Trust Erosion:** Approval mechanism meant to build trust instead confuses her

4. **Lack of Perceived Value (Week 2)**
   - Dashboard shows: "18 site visitors this week"
   - Rachel thinks: "I have no idea if that's good. My friend said she gets 100 visitors/week."
   - No context provided for what metrics mean for a small bakery
   - **Missing Feature:** Benchmarking and plain-language explanations

5. **Competing Priorities (Week 3)**
   - Rachel's oven breaks, she's overwhelmed with bakery operations
   - Forgets to check platform dashboard for 10 days
   - Gets automated email: "Your trial ends in 4 days"
   - Rachel thinks: "I don't even remember what this does..."
   - **Disengagement:** Platform failed to become habit-forming

6. **Trial Expiration & Churn (Day 30)**
   - Trial expires, Rachel doesn't convert to paid
   - Exit survey asks why → Rachel selects "Didn't understand the value"
   - **Root Cause:** Onboarding succeeded, but value communication and ongoing education failed

7. **Post-Churn Insight (Product Team)**
   - Product team analyzes Rachel's behavior: Logged in 3 times total, never enabled autopilot, ignored 8/10 approval requests
   - **Improvement Opportunities Identified:**
     - Add "First Week Tutorial" with plain-language explanations
     - Dashboard should show comparisons: "18 visitors is 20% above average for new bakery sites"
     - Simplify approval UI: "Yes/No" buttons with context, not technical jargon
     - Weekly digest email: "Here's what happened while you were running your bakery..."
   - **Learning:** Great tech means nothing if user doesn't understand it

---

### Cross-Journey Insights

**Success Patterns (Sarah, Marcus, David, Priya):**
- Quick time-to-value (site generation <2 minutes)
- Progressive complexity (invisible → approval → autopilot)
- Clear ROI communication (cost savings + time savings + business metrics)
- Mobile-friendly (solopreneurs manage on phones)
- Trust-building through quick wins before asking for autonomy

**Failure Patterns (Rachel):**
- Technical jargon overwhelming non-technical users
- Metrics without context ("Is this good?")
- Lack of ongoing education post-onboarding
- Competing priorities pull attention away from platform

**Design Implications:**
- NFR-10 (Mobile-first) critical for Sarah/David personas
- FR-12 (Outcome-focused dashboard) must include benchmarking and plain-language explanations
- Onboarding must extend beyond Day 1 - need Week 1 tutorial/drip campaign
- White label seamlessness (FR-15) critical for Marcus/Priya trust in B2B2C model

## UX Design Principles

**Level 4 Platform - 10 Core UX Principles guiding all design decisions**

### 1. Invisible Complexity, Visible Value

**Principle:** Hide technical implementation details; surface business outcomes.

**Application:**
- Solopreneur tier shows "12 new leads this week" NOT "Webhook executed 47 times, 12 successful conversions"
- Dashboard uses plain language: "Your site is faster than 85% of competitors" vs. "TTFB: 0.23s, LCP: 1.2s"
- Error messages: "Your booking form stopped working - we're fixing it" NOT "Workflow node 4 failed: Webhook timeout exception"

**Anti-Pattern to Avoid:** GHL's interface - powerful but overwhelms users with technical jargon

**Rationale:** Small business owners care about bookings, not API calls. If they wanted to learn technical details, they'd become developers.

---

### 2. Progressive Disclosure of Autonomy

**Principle:** Earn user trust through demonstrated competence before requesting control.

**Application:**
- **Week 1:** Platform auto-implements quick wins (speed, SEO) without asking - proves capability
- **Week 2-3:** Approval-based actions with clear previews - user sees AI makes good decisions
- **Month 2+:** Autopilot mode unlocked only after trust established - user confident enough to delegate

**User Journey Mapping:**
```
Day 1: AI does small stuff (SEO) → User sees results → "Okay, this works"
Week 2: AI asks before big stuff (review responses) → User approves 5 times → "AI writes well"
Month 2: AI proposes autopilot → User remembers good decisions → "I trust this"
```

**Anti-Pattern to Avoid:** Asking for broad permissions upfront ("Allow AI to manage your marketing?") before proving value

**Rationale:** Nobody trusts AI on Day 1. Trust compounds through repeated small wins.

---

### 3. One-Thumb Mobile First

**Principle:** All critical workflows must be operable with one hand on a phone.

**Application:**
- Approval actions: Large "Yes/No" buttons sized for thumbs (44×44px minimum)
- Dashboard scrolls vertically - no horizontal panning or pinch-to-zoom required
- Notifications actionable from lock screen - approve review response without opening app
- Forms use mobile-optimized inputs (date pickers, dropdown selectors vs. typing)

**Persona Context:** Sarah (salon owner) approves AI actions between cutting hair. Marcus (agency owner) checks client dashboards during commute. Rachel (bakery owner) only has her phone while working.

**Anti-Pattern to Avoid:** "Mobile-responsive" designs that technically work but require two hands, zooming, or desktop for core actions

**Rationale:** Solopreneurs run businesses from phones. Desktop-only = excluding 60%+ of target users.

---

### 4. White Label Invisibility

**Principle:** Agency white label must be architecturally invisible - clients never suspect shared infrastructure.

**Application:**
- **FR-15 Implementation:** Zero trace of platform branding in agency instances
  - URLs: clients.agencyname.com (NOT agencyname.platform.com)
  - Emails: From agency domain with agency signature
  - Support: Agency helpdesk contact (platform provides backend support invisibly)
  - Error messages: Branded with agency name, not platform
- **Status Pages:** Agencies get white label status page to share with clients during outages

**Success Metric:** Client asks agency "What platform is this?" → Assumes it's agency's proprietary tech (Journey 2: Marcus, Month 3)

**Anti-Pattern to Avoid:** "Powered by [Platform]" footer links that reveal infrastructure (AWS model vs. WordPress.com model)

**Rationale:** Agencies charge 5-12x markup positioning service as proprietary. Visible platform branding destroys pricing power.

---

### 5. Contextual Benchmarking Over Raw Metrics

**Principle:** Never show a number without context explaining if it's good or bad.

**Application:**
- Dashboard: "18 site visitors this week" → "↑ 20% vs. typical new bakery sites, ↑ 50% vs. your first week"
- Performance: "Site speed: 0.7s" → "Faster than 92% of competitors in your area"
- Leads: "4 appointment bookings" → "Double your previous average - great work!"

**Journey 5 (Rachel) Failure Fix:** Rachel saw "18 visitors" and thought it was bad because her friend mentioned 100/week. With context ("20% above average for new bakeries"), she'd understand success.

**Visual Treatment:** Use color, icons, comparisons:
- 🟢 Green ↑20% "Above average"
- 🟡 Yellow →"Normal for your industry"
- 🔴 Red ↓15% "Let's improve this"

**Anti-Pattern to Avoid:** Dashboards showing 50 metrics with no interpretation (Google Analytics problem)

**Rationale:** Small business owners lack context to interpret raw analytics. Context transforms data into actionable insight.

---

### 6. Radically Forgiving Interactions

**Principle:** Every destructive action must be reversible; every mistake recoverable.

**Application:**
- Delete site → 30-day recovery window before permanent deletion
- Autopilot sends bad email → "Undo" button in weekly summary (recall message if unopened)
- Workflow breaks critical feature → Automatic rollback to last working version
- Tier downgrade → Keep all data for 90 days in case user re-upgrades
- Wrong wireframe selected → "Start over" button at any point in site generation

**Error Message UX:**
```
BAD:  "Error: Action failed. Contact support."
GOOD: "Oops! That didn't work. We've notified our team and will fix it within an hour.
       Want to try something else in the meantime?"
```

**Rationale:** Non-technical users fear breaking things. Removing consequences of mistakes encourages exploration and builds confidence.

---

### 7. Outcome-Driven Information Architecture

**Principle:** Organize UI around what users want to achieve, not how the system works internally.

**Application:**

**Traditional SaaS Structure (BAD):**
```
- Settings
  - Integrations
  - Workflows
  - Account
- Dashboard
- Analytics
```

**Outcome-Driven Structure (GOOD):**
```
- Get More Customers (lead capture, SEO, ads)
- Keep Customers Happy (review management, email automation)
- Save Time (autopilot settings, workflow templates)
- Track Results (dashboard, reports)
- Manage Billing (subscription, invoices)
```

**Navigation Labels:** Use verbs + outcomes, not nouns + features
- "Generate More Leads" > "Lead Capture Settings"
- "Respond to Reviews" > "Review Management Module"
- "See What's Working" > "Analytics Dashboard"

**Rationale:** Users think in goals ("I want more bookings") not features ("I need a webhook-triggered workflow with conditional logic").

---

### 8. Tiered Complexity Matching User Sophistication

**Principle:** Interface complexity scales with user tier - beginners see simplicity, experts see control.

**Application:**

**Solopreneur Tier ($49/mo) - Minimal UI:**
- No workflow editor - shows "12 active automations" list only
- No technical settings - AI handles everything
- Dashboard: 4 key metrics (leads, traffic, reviews, ROI)

**Pro Tier ($149/mo) - Intermediate UI:**
- Workflow editor with visual builder
- Advanced settings with plain-language explanations
- Dashboard: 12 metrics with custom date ranges

**Agency Tier ($99-399/client) - Advanced UI:**
- Bulk operations dashboard
- API access and developer tools
- White label customization studio
- Multi-tenant management console

**Technical Implementation:** Same platform, different UI shells based on tier (FR-1 role-based access)

**Rationale:** Power users need control; beginners need simplicity. One-size-fits-all UI satisfies nobody.

---

### 9. Conversational Onboarding Over Forms

**Principle:** Gather information through natural dialogue, not intimidating blank forms.

**Application:**

**Traditional Form (BAD):**
```
Business Name: __________
Industry: [Dropdown with 50 options]
Services Offered (comma separated): __________
Target Audience: __________
Brand Voice: __________
```
User reaction: "I don't know how to describe my brand voice..."

**Conversational Flow (GOOD):**
```
AI: "What kind of business do you run?"
User: "hair salon"
AI: "Perfect! Want to connect your Google Business profile so I can grab your info?"
User: [Clicks "Connect Google"]
AI: "Got it! I see you offer cuts, color, and styling. Generating your site now..."
```
User reaction: "That was easy!"

**Key Difference:** Conversational = progressive disclosure (one question at a time). Forms = cognitive overload (all questions at once).

**Rationale:** Forms trigger anxiety ("What if I answer wrong?"). Conversation feels collaborative, reduces perceived effort.

---

### 10. Designing for Delight, Not Just Utility

**Principle:** Exceed expectations with moments of unexpected joy that create word-of-mouth.

**Application:**

**Delight Moments:**
- **Site Generation:** Instead of boring progress bar, show: "Importing your photos... ✓ Found a great shot of your salon! Using that for the hero image."
- **First Quick Win:** Email subject line: "🎉 Your site is now faster than Starbucks' website" (specific competitor comparison creates shareable moment)
- **Milestone Celebrations:** When user hits 100 leads, dashboard shows confetti animation + "You've generated 100 leads! That's $X,XXX in potential revenue. 🚀"
- **Autopilot Success:** Weekly summary: "While you were running your business, I responded to 8 reviews, sent 24 reminders, and generated 3 new leads. You're basically a marketing director who never sleeps. 😎"

**Tone:** Friendly, slightly playful, never condescending. Celebrate user success, not platform cleverness.

**Anti-Pattern to Avoid:** Corporate-bland "Your action completed successfully" messages

**Rationale:** Utility gets users; delight gets advocates. Remarkable experiences create word-of-mouth growth (lowest CAC channel).

---

### UX Principle Hierarchy (Priority Order)

When principles conflict, prioritize in this order:

1. **Invisible Complexity** (never sacrifice clarity for features)
2. **Progressive Autonomy** (never ask for trust before earning it)
3. **Mobile-First** (60% of users are mobile-only)
4. **White Label Invisibility** (agency model depends on it)
5. **Radically Forgiving** (fear of mistakes kills engagement)
6. Contextual Benchmarking
7. Outcome-Driven IA
8. Tiered Complexity
9. Conversational Onboarding
10. Designing for Delight

## Epics

**Level 4 Platform - 10 Epics organized by phased delivery**

### Epic 1: Core Platform Infrastructure & Authentication
**Priority:** P0 (MVP Blocker)
**Phase:** 1 (Month 1-2)
**Dependencies:** None (foundation layer)
**Estimated Stories:** 8-12 stories

**Scope:**
- Multi-tier account system (FR-1): Solopreneur, Pro, Agency, Enterprise tiers with feature gating
- User authentication: Email/password signup, OAuth (Google, Microsoft), MFA for Agency tier+
- Role-based access control (RBAC): Agency team member permissions, account owner vs. user roles
- Billing integration: Stripe integration, subscription management, tier upgrades/downgrades
- Multi-tenant architecture: Complete data isolation for agency white label instances
- Platform admin dashboard: User management, system monitoring, feature flags

**Success Criteria:**
- User can sign up, select tier, enter payment info, and access tier-appropriate features
- Agency accounts can invite team members with granular permissions
- Zero cross-contamination between agency client data (audit tested)
- Automated tier-based feature access enforcement

**Technical Notes:**
- Architecture must scale to 100K+ users without refactor (NFR-3)
- Database design: Multi-tenant schema with tenant_id on all tables
- Wrong architecture here = painful refactor later (identified as 🔴 high-risk dependency)

---

### Epic 2: Conversational Onboarding & Site Generation
**Priority:** P0 (MVP Blocker)
**Phase:** 1 (Month 1-2)
**Dependencies:** Epic 1 (account system)
**Estimated Stories:** 10-15 stories

**Scope:**
- Conversational onboarding UI (FR-2): AI-driven question flow, Google Business integration, <30 second completion target
- Universal wireframe library (FR-3): 10-15 grayscale wireframe layouts, mobile + desktop versions
- Cross-industry style references (FR-4): 10-20 high-quality reference sites, style extraction engine
- AI site generation pipeline (FR-5): Wireframe + style + business data → custom site in <2 minutes
- Preview & approval interface: Real-time preview, "Start over" functionality, mobile preview
- Site deployment: One-click publish, custom domain connection, SSL provisioning
- Universal small business configuration (FR-18): Industry templates, configurable terminology

**Success Criteria:**
- New user completes onboarding in <30 seconds using Google Business integration
- Site generation completes in <2 minutes (NFR-1)
- Generated sites score 90+ on Lighthouse performance
- 80%+ of users approve generated site without starting over (user testing metric)

**UX Alignment:**
- UX Principle #9 (Conversational Onboarding): Natural dialogue vs. intimidating forms
- UX Principle #1 (Invisible Complexity): Hide technical implementation, show business outcomes
- UX Principle #3 (Mobile-First): Entire onboarding operable one-handed on phone

**User Journeys:**
- Journey 1 (Sarah): Steps 2-3 (Conversational onboarding → Site generation)
- Journey 2 (Marcus): Step 3 (First client onboarding)

---

### Epic 3: Invisible Workflow Automation
**Priority:** P0 (MVP Blocker)
**Phase:** 1-2 (Month 2-4)
**Dependencies:** Epic 2 (site generation provides business context)
**Estimated Stories:** 12-18 stories

**Scope:**
- Zero-config workflow generation (FR-6): 5 core universal workflows (lead capture, email follow-up, review requests, booking reminders, Google Business optimization)
- Workflow execution engine: n8n integration, message queue, retry logic with exponential backoff
- Workflow health monitoring (FR-6): Failure detection <5 min, user-friendly alerts, automated retry (3 attempts)
- Redundant critical pathways: Webhook + email fallback for lead capture (NFR-5)
- Advanced workflow control (FR-7): Visual workflow builder (Pro tier), template library (50+ patterns), custom triggers/conditions
- Workflow import/export: JSON format, cross-site workflow reuse
- BYOI orchestration MVP (FR-8): Platform-hosted n8n workflows only (defer full BYOI to Phase 2+)

**Success Criteria:**
- 5 core workflows auto-generate within 5 minutes of site deployment
- Critical workflows achieve 99.99% success rate (NFR-5)
- Failed workflows auto-retry 3x before alerting user
- Pro tier users can create custom workflows using visual builder
- Workflow execution scales to 100K+ runs/day (NFR-3)

**Technical Challenges:**
- 🔴 High-risk dependency: FR-8 (BYOI) blocks 8 other features
- n8n integration architecture must allow future expansion to Zapier, Make, custom APIs
- Workflow health monitoring without overwhelming non-technical users

**UX Alignment:**
- UX Principle #1 (Invisible Complexity): Solopreneurs see "12 active automations" not node editors
- UX Principle #8 (Tiered Complexity): Simple list view (Solopreneur) vs. workflow builder (Pro)

---

### Epic 4: Progressive Trust & Autonomy
**Priority:** P0 (MVP Critical for Retention)
**Phase:** 1-2 (Month 1-3)
**Dependencies:** Epic 2 (site generation), Epic 3 (workflows)
**Estimated Stories:** 8-12 stories

**Scope:**
- Quick wins auto-implementation (FR-9): Site speed optimization, SEO (meta tags, sitemaps, structured data), Google Business profile completion
- Quick wins notification system: Email + in-app notification with before/after metrics
- Approval-based AI actions (FR-10): Review response generation, competitor counter-offers, content updates
- Mobile-optimized approval UI: Large yes/no buttons (44×44px), lock screen actionable notifications
- Configurable autopilot mode (FR-11): Guardrail configuration (Pro tier), spending caps, emergency stop
- Weekly summary reports: Plain-language action summaries, results attribution, time saved calculations
- Audit logs: Complete action history, reversibility for all autonomous actions

**Success Criteria:**
- Quick wins deliver measurable improvements within 48 hours (site speed <1s, SEO score 80+)
- 70%+ of users approve 3+ AI actions within first 2 weeks (trust-building indicator)
- Users enabling autopilot show 90%+ retention vs. 60% without (validate progressive autonomy model)
- Zero autonomy-related legal incidents (liability protection working)

**User Journeys:**
- Journey 1 (Sarah): Steps 4-7 (Quick wins → Approval → Autopilot → Retention)
- Journey 5 (Rachel - FAILED): Addresses failure points with improved approval UI and context

**UX Alignment:**
- UX Principle #2 (Progressive Autonomy): Week 1 auto-wins → Week 2 approval → Month 2 autopilot
- UX Principle #3 (Mobile-First): Approval actions operable one-handed between salon appointments
- UX Principle #6 (Radically Forgiving): All autonomous actions reversible, undo functionality

---

### Epic 5: Results Dashboard & Analytics
**Priority:** P0 (MVP Blocker - Retention Driver)
**Phase:** 1 (Month 2-3)
**Dependencies:** Epic 3 (workflows generate data), Epic 4 (progressive tracking)
**Estimated Stories:** 10-14 stories

**Scope:**
- Outcome-focused dashboard (FR-12): Business metrics (bookings, leads, revenue), NOT technical metrics (webhook calls, API requests)
- Contextual benchmarking: Industry comparisons, user's historical performance, plain-language explanations
- Progressive performance tracking (FR-13): Trust phase monitoring (quick wins → approval → autopilot), churn risk detection
- Multi-site portfolio dashboard (FR-14): Pro/Agency tier, consolidated reporting, cross-site comparisons, site switching
- Mobile-optimized dashboard (NFR-10): Vertical scroll, no horizontal panning, touch-friendly, PWA support
- ROI calculations: Revenue attribution, cost savings vs. previous tools, time saved estimates
- Export & reporting: PDF reports (white label for agencies), CSV data export, scheduled email reports

**Success Criteria:**
- Dashboard loads in <1 second on 4G mobile (NFR-2)
- Non-technical users understand all metrics without help documentation (user testing validation)
- Multi-site dashboard renders 100+ sites without pagination lag (NFR-2)
- Users viewing dashboard 3+ times/week show 85%+ retention (engagement = retention)

**User Journeys:**
- Journey 1 (Sarah): Step 6 (Trial conversion driven by visible ROI)
- Journey 3 (David): Step 2 (Multi-site dashboard comparison)
- Journey 4 (Priya): Step 3 (Daily client management dashboard)
- Journey 5 (Rachel - FAILED): Addresses "18 visitors - is that good?" confusion with benchmarking

**UX Alignment:**
- UX Principle #5 (Contextual Benchmarking): Never show number without context
- UX Principle #1 (Invisible Complexity): "12 new leads" NOT "Webhook executed 47 times"
- UX Principle #7 (Outcome-Driven IA): "Track Results" section, not "Analytics Module"

---

### Epic 6: White Label System & Agency Portal
**Priority:** P1 (MVP Hybrid Strategy)
**Phase:** 1 (Month 1-2 for minimal, Month 7-9 for full)
**Dependencies:** Epic 1 (multi-tenant architecture), Epic 5 (dashboard for agency view)
**Estimated Stories:** 12-16 stories

**Scope:**
- **MVP (Month 1-2):** Minimal white label (FR-15): Logo + color customization only, custom domain connection
- **Phase 3 (Month 7-9):** Full platform reskin: Complete branding, email templates, UI text customization, white label status pages
- Agency multi-client dashboard (FR-16): Unified 10-1000+ client site management, bulk operations, performance overview
- Team member management: RBAC for agency staff, client assignment, permission templates
- Tiered pricing & volume discounts (FR-17): Foundation ($99), Intelligent ($199), Autonomous ($399), automatic volume discounts (10-20% at scale)
- White label reporting: Client performance reports branded with agency logo, automated monthly reports
- Agency helpdesk integration: Support ticket system, platform provides backend support invisibly

**Success Criteria:**
- Agency clients cannot identify shared platform infrastructure (white label invisibility test)
- Single agency team member can manage 200+ sites with <10 hours/week effort (efficiency target from Journey 4: Priya)
- Agencies charge 5-12x markup without clients questioning pricing (validated via design partner feedback)
- 90%+ of agencies enable full autopilot for clients (trust in invisible automation)

**User Journeys:**
- Journey 2 (Marcus): All 7 steps (Agency discovery → Design partner → Scale to 25 clients)
- Journey 4 (Priya): All 7 steps (Team member onboarding → Managing 40 clients)

**UX Alignment:**
- UX Principle #4 (White Label Invisibility): clients.agencyname.com, zero platform branding
- UX Principle #8 (Tiered Complexity): Agency UI shows bulk operations, API access, developer tools

**Phasing Rationale:**
- **MVP (Month 1-2):** Logo + color only validates hybrid launch without over-building
- **Phase 3 (Month 7-9):** Full rebrand after validating agencies will actually use it

---

### Epic 7: Competitive Intelligence Engine
**Priority:** P2 (Differentiator, Not MVP-Critical)
**Phase:** 3-4 (Month 10-15)
**Dependencies:** Epic 3 (workflow automation), Epic 5 (dashboard for alerts)
**Estimated Stories:** 10-14 stories

**Scope:**
- Website consumption & analysis (FR-20): Competitor URL ingestion, AI extraction (structure, messaging, pricing, offers), journey reverse-engineering
- Real-time competitor monitoring (FR-21): Daily checks for changes (pricing, services, campaigns, design updates), alert system
- Auto-adaptation based on competition (FR-22): AI-proposed counter-strategies, approval-based or autonomous implementation
- Vertical intelligence & benchmarking (FR-19): Top 100 businesses per industry monitoring, winning pattern identification, industry-specific recommendations
- Legal/technical compliance: robots.txt respect, rate limiting, ToS compliance, manual tracking fallbacks

**Success Criteria:**
- Platform successfully monitors 500+ competitor sites without IP blocking
- Competitive changes detected within 24 hours (daily check cadence)
- 60%+ of users enable competitor monitoring (adoption metric)
- Users with competitive intelligence enabled show 20%+ higher retention (validates feature value)

**Technical Challenges:**
- 🟡 Web scraping is technically fragile - competitors can block crawlers
- Legal gray area - must respect robots.txt and avoid violating ToS
- Requires manual fallback alternatives if automated monitoring fails

**User Journeys:**
- Journey 3 (David): Step 5 (Competitive intelligence for coffee shop)

**Strategic Rationale:**
- Differentiator from static website builders (Webflow, Squarespace)
- Defensible moat if executed well (not trivial to copy)
- Deferred to Phase 3+ because not critical for MVP validation

---

### Epic 8: All-in-One Marketing OS Integrations
**Priority:** P2 (Consolidation Play, Not MVP)
**Phase:** 2-4 (Month 4-18, incremental)
**Dependencies:** Epic 3 (workflow automation for integration triggers)
**Estimated Stories:** 15-20 stories (incremental over 12 months)

**Scope:**
- Basic invoicing (FR-23): Simple invoice generation for service businesses, not full accounting replacement
- Appointment scheduling: Calendly alternative for straightforward booking, calendar sync, automated reminders
- Review management: Auto-request reviews post-service, AI-generated responses, sentiment analysis
- Social media posting: Auto-publish site updates to Instagram/Facebook, basic content calendar
- Voice & communication agents (FR-24): AI voice agent (calls, bookings, FAQs), AI email/SMS agent (triage, auto-respond)
- CRM lite: Contact management, lead scoring, basic pipeline tracking (80/20 rule - simple needs only)

**Success Criteria:**
- Users cancel average of 5+ tool subscriptions after platform adoption (target $150-200/mo savings)
- Platform positioned as "cost-reducing consolidation" not "additional SaaS tax"
- 70%+ of users adopt 3+ integrated tools (drives switching costs = retention)
- Voice/communication agents (Autonomous tier) show 40%+ attach rate

**Phasing Strategy (Incremental):**
- **Phase 2 (Month 4-6):** Appointment scheduling + review management (highest user demand per FR-13 tracking)
- **Phase 3 (Month 7-9):** Social media posting + basic invoicing
- **Phase 4 (Month 10-18):** Voice agents + CRM lite + advanced features

**User Journeys:**
- Journey 1 (Sarah): Trial conversion messaging "cancel Squarespace ($180/mo) to save $131/mo"

**Strategic Positioning:**
- **Realistic Claim:** "Basic tools for simple needs" not "enterprise replacements"
- **Target:** Solopreneurs overpaying for underutilized enterprise tools (Calendly, HubSpot, etc.)

---

### Epic 9: Marketplace & Community Features
**Priority:** P3 (Growth Flywheel, Not Early Priority)
**Phase:** 4 (Month 12-18)
**Dependencies:** Epic 2 (site generation for templates), Epic 3 (workflows for marketplace items), 500+ user critical mass
**Estimated Stories:** 12-16 stories

**Scope:**
- Template marketplace (FR-25): User/agency-created templates ($497-2997), workflow bundles, entire business sales (site + workflows + customer data)
- Revenue split: Creator 70%, Platform 30% (templates), Platform 10-15% (business sales)
- ROI rewards & gamification (FR-26): Achievement system (Elite Member, Unicorn Club), free credits, case study features
- Community features: User forums, success stories, industry-specific groups, best practice sharing
- Marketplace discovery: Search, filtering by industry/tier/price, ratings & reviews, featured templates
- Creator tools: Template builder, revenue dashboard, creator analytics

**Success Criteria:**
- 100+ templates available within 6 months of marketplace launch (creator pipeline)
- Marketplace generates $10K+ MRR within 12 months (new revenue stream validation)
- ROI rewards program drives 20%+ increase in word-of-mouth referrals (viral coefficient improvement)
- "Unicorn Club" members (200%+ ROI) show 98%+ retention (validates achievement system)

**Strategic Rationale:**
- **Network Effects:** More templates = more value = attracts more users = attracts more creators (flywheel)
- **Deferred:** Requires critical mass (500+ users) to have enough creators and buyers
- **Inspiration:** Shopify app store model, ThemeForest marketplace

**User Journeys:**
- Journey 3 (David): Potential to sell high-performing workflows to other users

---

### Epic 10: Enterprise Features & Platform Scale
**Priority:** P2-P3 (Revenue Expansion, Not Early Priority)
**Phase:** 3-4 (Month 9-18)
**Dependencies:** Epic 1 (architecture must support scale), Epic 6 (agency model proven)
**Estimated Stories:** 14-18 stories

**Scope:**
- Custom integration concierge (FR-27): "Want Something Special?" form, AI agent curation, integration spec design, consultation scheduling
- API & developer platform (FR-28): Open APIs, third-party "Marketing Apps" marketplace (Shopify model), webhook system, SDK/developer documentation
- Enterprise custom tier: Bespoke integrations, dedicated infrastructure, custom SLAs, white-glove onboarding
- Platform integrity features (FR-29-32): Data privacy/GDPR/CCPA, 99.9% SLA with financial backing, migration/data portability, abuse prevention/content moderation
- Advanced multi-tenancy: Enterprise accounts managing 1000+ sites, isolated infrastructure, custom data residency (EU/California)
- SOC 2 Type II certification: Compliance roadmap, security audits, penetration testing

**Success Criteria:**
- Custom integration consulting generates $50K+ in Year 1 ($5-50K projects)
- Developer API enables 10+ third-party integrations within 12 months
- Enterprise tier secures 3+ high-value contracts ($25K+ ACV)
- SOC 2 certification unlocks enterprise sales (validates compliance maturity)

**User Journeys:**
- Journey 2 (Marcus): Scale phase (Month 6+) managing 50+ clients, considering Enterprise features

**Strategic Rationale:**
- **Revenue Expansion:** High-ticket consulting ($5-50K) vs. low-ticket subscriptions ($49-399/mo)
- **Competitive Moat:** API platform enables ecosystem (third-party apps increase switching costs)
- **Enterprise Credibility:** SOC 2 + 99.9% SLA required for selling to larger agencies/enterprises

---

### Epic Priority & Phasing Summary

**Phase 1 (Month 1-3) - MVP Hybrid Launch:**
- Epic 1: Core Platform Infrastructure ✅ P0
- Epic 2: Conversational Onboarding & Site Generation ✅ P0
- Epic 3: Invisible Workflow Automation ✅ P0
- Epic 4: Progressive Trust & Autonomy ✅ P0
- Epic 5: Results Dashboard & Analytics ✅ P0
- Epic 6: White Label (Minimal - logo/color only) ✅ P1

**Phase 2 (Month 4-6) - Validate + Scale:**
- Epic 3: Advanced workflow control (Pro tier features)
- Epic 8: First integrations (scheduling + reviews)
- Epic 6: Iterate white label based on design partner feedback

**Phase 3 (Month 7-9) - White Label Expansion:**
- Epic 6: Full white label platform reskin
- Epic 7: Competitive intelligence (Phase 1)
- Epic 8: Additional integrations (social, invoicing)
- Epic 10: Platform integrity features (GDPR, SLA, migration)

**Phase 4 (Month 10-18) - Platform Maturity:**
- Epic 7: Competitive intelligence (Phase 2 - auto-adaptation)
- Epic 8: Voice agents + CRM lite
- Epic 9: Marketplace & community features
- Epic 10: Enterprise features (API, custom integrations, SOC 2)

**Detailed epic breakdown with story-level specifications will be documented in separate epics.md file.**

## Out of Scope

**Explicitly excluded from platform scope (prevent feature creep, maintain focus)**

### 1. Deep Vertical Specialization (MVP/Phase 1)
**What's Excluded:**
- Industry-specific compliance tools (HIPAA for healthcare, PCI for payments, etc.)
- Deep vertical features (salon appointment books with chair management, restaurant POS integration, real estate MLS feeds)
- Vertical-specific terminology customization beyond basic labels

**Rationale:**
- Horizontal approach allows agencies to serve diverse portfolios (FR-18 strategic decision)
- Market will reveal which verticals deserve deeper investment (Phase 2+ based on FR-13 tracking)
- Building vertical depth too early = premature optimization + maintenance burden

**Future Consideration:** Phase 2+ may add 1-3 vertical deepening efforts based on user data

---

### 2. Enterprise-Grade Accounting/ERP
**What's Excluded:**
- Full double-entry accounting systems
- Payroll processing
- Inventory management with SKU tracking
- Multi-currency invoicing with FX rates
- Tax preparation and filing

**Rationale:**
- FR-23 scope is "basic invoicing for service businesses" (80/20 rule)
- Target users (solopreneurs, SMBs) use QuickBooks/Xero for accounting - not trying to replace
- Platform positioning: Consolidate marketing tools, not become full business management suite

**What IS Included:** Simple invoice generation (line items, totals, PDF export) sufficient for service businesses

---

### 3. Full BYOI Orchestration (MVP/Phase 1)
**What's Excluded:**
- Zapier, Make, custom API integrations in MVP
- User-hosted n8n instance synchronization
- Bring-your-own Supabase/database connections
- Vercel/Netlify deployment orchestration
- Custom webhook endpoints for every tool

**Rationale:**
- FR-8 scoped to platform-hosted n8n only for MVP (reduce complexity)
- Full BYOI is 12-18 month effort - too risky for 90-day launch
- Can add incrementally based on user demand (Phase 2+)

**What IS Included:** Platform-hosted workflow automation (n8n backend) sufficient for 95% of use cases

---

### 4. Pure AI-Generated Website Design
**What's Excluded:**
- GPT/Claude generating entire site layouts from scratch without templates
- AI creating novel design patterns and UI components
- Generative AI producing production-ready CSS/animations
- Text-to-website with zero human design input

**Rationale:**
- FR-5 uses wireframe + style reference approach with AI customization (not pure AI design)
- Prevents "AI design quality issues" identified in elicitation (Challenge from Critical Perspective)
- Human-designed template foundation ensures quality, AI provides uniqueness

**What IS Included:** AI customizes pre-designed wireframes using style references - unique output from quality templates

---

### 5. Real-Time Competitor Monitoring
**What's Excluded:**
- Instant alerts for competitor changes (<24 hour detection)
- Continuous web scraping with high-frequency checks
- Screenshot diffing for pixel-level design change detection
- Aggressive crawling that might violate robots.txt

**Rationale:**
- FR-21 scoped to daily checks (not true "real-time") to avoid IP blocking
- Web scraping is fragile - competitors can block automated access
- Manual tracking fallbacks required for sites that block crawlers

**What IS Included:** Daily competitor monitoring (sufficient for 90% of competitive intelligence use cases)

---

### 6. Autonomous Budget/Ad Spend Management
**What's Excluded:**
- AI autonomously purchasing Google Ads without approval
- Automatic Facebook ad campaign creation with budget allocation
- Programmatic ad buying on user's behalf
- Credit card charges initiated by AI for marketing campaigns

**Rationale:**
- FR-11 autopilot has mandatory spending caps + human approval for >$500 expenditures
- Legal/financial liability too high for autonomous spending
- Trust model doesn't extend to financial risk (users will not accept)

**What IS Included:** AI can recommend ad campaigns, draft creative, suggest budgets - but requires human approval + manual payment

---

### 7. Content Generation for Regulated Industries
**What's Excluded:**
- Medical advice or health claims (FDA/FTC regulation)
- Legal advice or contract generation
- Financial advice or investment recommendations (SEC regulation)
- Insurance product comparisons

**Rationale:**
- FR-32 (Abuse Prevention) includes high-risk use case flagging
- Platform liability exposure too high for regulated content
- AI-generated content in these verticals requires human expert review (defeats automation value prop)

**What IS Included:** Generic business content (service descriptions, blog posts, review responses) for non-regulated industries

---

### 8. White Label Email Infrastructure
**What's Excluded:**
- Agencies sending email from platform's email servers at scale (>10K emails/day)
- Custom SMTP/email deliverability management for each agency
- Dedicated IP addresses for agency email sending
- Email reputation monitoring and deliverability optimization

**Rationale:**
- Email deliverability at scale is complex, specialized domain (SendGrid/Mailgun territory)
- Platform provides transactional emails (workflow notifications, approval requests)
- Marketing email blasts should integrate with existing tools (Mailchimp, ConvertKit) via workflows

**What IS Included:** Platform sends transactional/workflow-triggered emails on user's behalf (review requests, booking confirmations, etc.)

---

### 9. Mobile Native Apps (iOS/Android)
**What's Excluded:**
- Native iOS app download from App Store
- Native Android app download from Google Play
- Push notifications via native mobile OS
- Offline-first mobile app functionality

**Rationale:**
- NFR-10 mobile-first design uses Progressive Web App (PWA) approach
- PWA provides 90% of native app UX without app store approval delays
- Maintaining 3 codebases (web + iOS + Android) too expensive for MVP
- Can add native apps Phase 3+ if user demand warrants

**What IS Included:** Mobile-optimized PWA with offline dashboard access, home screen install

---

### 10. Multi-Language AI Content Generation (MVP)
**What's Excluded:**
- AI generating website content in Spanish, French, German, etc.
- Multi-language review responses
- Localized SEO optimization for non-English markets
- International market competitive intelligence

**Rationale:**
- NFR-12 scoped to English-only for MVP (US market focus)
- Architecture supports future localization (Phase 2+)
- Adding languages prematurely = translation quality issues + support burden

**What IS Included:** English-language content generation, US market focus

---

### 11. Video Content Creation & Editing
**What's Excluded:**
- AI-generated video ads or social media content
- Text-to-video generation
- Video editing tools (trimming, transitions, effects)
- Video hosting and streaming infrastructure

**Rationale:**
- Video tools are separate product category (Descript, Runway, Synthesia)
- Not core to "Living Websites That Compete For You" value prop
- Users can integrate existing video tools via workflows (embed YouTube, Vimeo)

**What IS Included:** Embedding user-provided videos in generated sites, video URL integration

---

### 12. Blockchain/Web3/Crypto Features
**What's Excluded:**
- NFT integration for digital products
- Cryptocurrency payment processing
- Blockchain-based identity verification
- Decentralized hosting on IPFS/Web3

**Rationale:**
- Target market (SMB solopreneurs, agencies) has zero demand for crypto features
- FR-32 flags cryptocurrency as high-risk use case requiring account verification
- Crypto adds regulatory complexity without product-market fit

**What IS Included:** Standard payment processing (Stripe for USD/EUR/GBP)

---

### Out of Scope Summary Table

| Feature Category | In Scope (Included) | Out of Scope (Excluded) | Future Phase |
|------------------|---------------------|-------------------------|--------------|
| Vertical Features | Universal horizontal | Deep vertical specialization | Phase 2+ (1-3 verticals) |
| Accounting | Basic invoicing | Full ERP/accounting/payroll | No plans |
| BYOI Orchestration | Platform-hosted n8n | Zapier/Make/custom APIs | Phase 2+ |
| AI Design | Template + AI customization | Pure AI-generated layouts | No plans |
| Competitor Monitoring | Daily checks | Real-time instant alerts | Phase 3+ |
| Ad Spend | Recommend campaigns | Autonomous budget allocation | No plans (liability) |
| Regulated Content | Generic business content | Medical/legal/financial advice | No plans (liability) |
| Email Infrastructure | Transactional emails | White label email at scale | Phase 3+ |
| Mobile Apps | PWA (Progressive Web App) | Native iOS/Android apps | Phase 3+ if demand |
| Localization | English only (MVP) | Multi-language AI content | Phase 2+ |
| Video Tools | Embed existing videos | AI video generation/editing | No plans |
| Crypto/Web3 | Standard payments (Stripe) | NFT/crypto/blockchain | No plans |

---

## Next Steps

### For Product Team (Immediate)

1. **Epic Breakdown Document** - Generate detailed epics.md with story-level specifications for MVP epics (Epic 1-6)
2. **Architecture Assessment** - Initiate architect handoff consultation (required for Level 4 projects per workflow analysis)
3. **Design Partner Recruitment** - Identify 2 agencies for free 90-day pilot program (hybrid launch strategy)
4. **Technical Spike: AI Site Generation** - Prototype wireframe + style reference → site generation pipeline (validate <2 minute generation)
5. **Legal Review** - GDPR/CCPA compliance requirements, autonomous action liability boundaries, ToS for white label

### For Architecture Phase

1. **Multi-Tenant Architecture Design** - Database schema, tenant isolation, white label domain routing
2. **Workflow Execution Engine** - n8n integration architecture, message queue selection, scaling strategy
3. **Site Generation Pipeline** - Template storage, AI customization approach, deployment automation
4. **Performance Targets** - NFR-1 (<2 min generation), NFR-2 (<1s dashboard), NFR-4 (99.9% uptime)
5. **Security Architecture** - NFR-7 (authentication), NFR-8 (encryption), NFR-9 (API security)

### For UX/Design Phase (Optional, Recommended)

1. **Wireframe Library Creation** - 10-15 universal grayscale layouts (FR-3)
2. **Style Reference Curation** - 10-20 high-quality cross-industry sites (FR-4)
3. **Mobile-First Dashboard Design** - UX Principle #3 compliance, one-thumb operability
4. **Conversational Onboarding Flow** - UX Principle #9, Google Business OAuth integration
5. **White Label Customization Studio** - Agency branding interface (logo, colors, domain)

### For Go-to-Market

1. **Pricing Validation** - Test $49/$149/$199 price points with target personas (Sarah, David, Marcus)
2. **Positioning Messaging** - "Living Websites That Compete For You" vs. competitors (GHL, Simvoly, Webflow)
3. **Agency Pilot Program Design** - Free 90-day design partner offer, feedback collection process
4. **Landing Page Creation** - "30-second setup" promise, outcome-focused messaging
5. **CAC/LTV Modeling** - Dual-channel economics (solopreneur direct + agency B2B2C)

### Decision Points (Month 3 Post-MVP)

**After 90-day hybrid launch, evaluate:**

1. **Channel Performance** - Which performs better: Solopreneur direct (20 users @ $49) vs. Agency (2 agencies × 5 clients)?
2. **Retention Validation** - Are users hitting 90%+ retention with progressive autonomy model?
3. **Technical Validation** - Did BYOI orchestration (platform-hosted n8n) prove sufficient, or is full BYOI needed?
4. **White Label Demand** - Are design partner agencies converting to paid, or is white label oversold?
5. **Pivot Decision** - Double down on winning channel vs. continue hybrid strategy?

## Document Status

- [ ] Goals and context validated with stakeholders
- [ ] All functional requirements reviewed
- [ ] User journeys cover all major personas
- [ ] Epic structure approved for phased delivery
- [ ] Ready for architecture phase

_Note: See technical-decisions.md for captured technical context_

---

_This PRD adapts to project level Level 4 - Platform/Ecosystem - providing appropriate detail without overburden._
