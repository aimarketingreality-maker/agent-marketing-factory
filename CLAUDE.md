# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**AI-Powered Marketing Automation Platform ("Living Websites That Compete For You")**

A revolutionary SaaS platform that unifies website creation with intelligent workflow automation. The platform treats websites as autonomous systems that continuously optimize and compete on behalf of their owners, eliminating the "integration tax" of disconnected marketing tools.

**Four-Tier Market Strategy:**
- **Solopreneur** ($49/mo): Auto-optimizing websites with invisible workflows
- **Pro/Multi-Site** ($149/mo): 3-10 sites with workflow control
- **Agency White Label** ($99-399/client): Rebrand entire platform
- **Enterprise**: Custom integrations

## Core Architecture Principles

### Multi-Tenant White Label Architecture
- Complete data isolation between agency client instances
- Tenant-based routing (clients.agencyname.com structure)
- Zero cross-contamination between agency clients (security critical)
- Feature gating by tier (Solopreneur → Pro → Agency → Enterprise)

### Progressive Autonomy Model
The trust-building sequence is fundamental to retention:
1. **Week 1**: Auto-implement quick wins (speed, SEO) without asking
2. **Week 2-3**: Approval-based AI actions (review responses, content)
3. **Month 2+**: Configurable autopilot mode with guardrails

All autonomous actions must be:
- Reversible (30-day recovery windows)
- Auditable (complete action logs)
- Bounded (spending caps, approval thresholds)

### Mobile-First Design
- **Critical**: All core workflows must work one-handed on phones
- Touch targets minimum 44×44px
- Approval actions must be lock-screen actionable
- Dashboard vertical scroll only (no horizontal panning)
- Target: Sarah (salon owner) approves AI between cutting hair

## Key Technical Components

### 1. Site Generation Pipeline (Epic 2)
**Flow**: Wireframe selection → Style references → AI customization → Deploy

**Architecture Approach**:
- NOT pure AI generation (quality issues)
- Human-designed wireframe templates (10-15 universal layouts)
- AI customizes using style references + business data
- Target: <2 minutes from onboarding to deployable site (NFR-1)

**Key Files** (to be created):
- `/wireframes/` - Grayscale universal layouts
- `/styles/` - Cross-industry reference sites
- `/generation/` - AI customization engine

### 2. Workflow Automation Engine (Epic 3)
**Primary Integration**: n8n (platform-hosted for MVP)

**5 Core Universal Workflows** (must auto-generate):
1. Lead capture + CRM integration
2. Email follow-up sequences
3. Review request automation
4. Booking reminder system
5. Google Business profile optimization

**Critical Requirements**:
- 99.99% success rate for critical workflows (NFR-5)
- Auto-retry 3x with exponential backoff before alerting
- Redundant pathways (webhook + email fallback for leads)
- Health monitoring: detect failures <5min, alert <10min

**Key Implementation Notes**:
- Solopreneurs see "12 active automations" (list view, NOT node editors)
- Pro tier unlocks visual workflow builder
- FR-8 scoped to platform-hosted only for MVP (defer BYOI Phase 2+)

### 3. Results Dashboard (Epic 5)
**Philosophy**: Outcome-focused, NOT technical metrics

**Show**:
- "12 new leads this week" + context ("↑20% vs. average bakery sites")
- "Site faster than 92% of competitors"
- ROI calculations, revenue attribution

**Hide**:
- Webhook execution counts
- API call logs
- Technical performance metrics (TTFB, LCP)

**Dashboard Performance Targets**:
- Load in <1 second on 4G mobile (NFR-2)
- Multi-site portfolio: render 100+ sites without lag
- Real-time metric refresh <3 seconds

### 4. White Label System (Epic 6)
**Invisibility Test**: Client asks agency "What platform is this?" → assumes proprietary

**MVP Scope** (Month 1-2):
- Logo + brand color customization only
- Custom domain connection (clients.agencyname.com)

**Phase 3 Full Rebrand** (Month 7-9):
- Complete UI text customization
- Email template branding
- White label status pages
- Zero trace of platform branding anywhere

**Critical**: URLs must NEVER be agencyname.platform.com format

## UX Design Principles (Priority Order)

When principles conflict, prioritize in this order:

1. **Invisible Complexity** - Hide technical details, show business outcomes
2. **Progressive Autonomy** - Earn trust before requesting control
3. **Mobile-First** - 60% of users are mobile-only
4. **White Label Invisibility** - Agency model depends on it
5. **Radically Forgiving** - All destructive actions reversible

### Key Anti-Patterns to Avoid

**Never Do**:
- Show technical jargon to Solopreneur tier ("Webhook timeout exception")
- Display metrics without context ("18 visitors" → needs "↑20% vs. average")
- Ask for broad permissions before proving value
- Make desktop-only interfaces for core functions
- Include "Powered by [Platform]" branding in white label
- Pure AI-generated designs without template foundation

**Always Do**:
- Plain language error messages ("Your booking form stopped - we're fixing it")
- Contextual benchmarking for every metric
- Build trust through small wins before big asks
- One-thumb mobile operability
- Complete white label invisibility
- Template + AI customization approach

## Development Workflow (To Be Established)

### Project Structure (Recommended)
```
/apps
  /web           - Main web application (Next.js)
  /dashboard     - User dashboard
  /agency        - Agency portal
/packages
  /ui            - Shared UI components
  /workflows     - n8n workflow definitions
  /templates     - Wireframe + style templates
/services
  /api           - Backend API
  /generation    - Site generation engine
  /automation    - Workflow execution
```

### Technology Stack (Inferred from PRD)
- **Frontend**: Next.js/React (Vercel deployment mentioned)
- **Backend**: Node.js/TypeScript
- **Database**: PostgreSQL (multi-tenant schema with tenant_id)
- **Workflows**: n8n (self-hosted instance)
- **AI**: OpenAI GPT-4 / Anthropic Claude
- **Payments**: Stripe
- **Auth**: NextAuth or similar (OAuth + MFA for Agency tier)
- **Hosting**: Vercel (frontend), self-hosted (n8n, database)

### Key Development Commands (To Be Established)
```bash
# Install dependencies
npm install

# Development
npm run dev

# Build
npm run build

# Tests
npm run test
npm run test:e2e

# Linting
npm run lint

# Database migrations
npm run db:migrate
npm run db:seed
```

## Critical Performance Targets

### NFR-1: Site Generation Performance
- Complete generation in <2 minutes
- Preview rendering <500ms
- 10+ concurrent generations with <10% degradation

### NFR-2: Dashboard Load Times
- All views <1 second on 4G mobile
- Metrics refresh <3 seconds
- Multi-site (100+ sites) no pagination lag

### NFR-3: Platform Scalability
- Support 10,000+ active sites without architecture changes
- Single agency managing 1,000+ client sites
- 100,000+ workflow runs/day

### NFR-4: System Uptime
- 99.9% uptime SLA (8.76 hours downtime/year max)
- <15 minute recovery time objective (RTO)
- Zero data loss during failures

### NFR-5: Workflow Reliability
- 99.99% success rate for critical workflows
- Auto-retry 3x before alerting
- Failure detection <5min, alert <10min

## Security & Compliance

### Authentication (NFR-7)
- MFA required for Agency tier and above
- Role-based access control (RBAC) for agency teams
- Session timeout: 30 minutes for sensitive operations
- Password: 12+ chars, complexity rules, breach database checks

### Data Encryption (NFR-8)
- At rest: AES-256
- In transit: TLS 1.3+
- PII: separate key rotation schedule
- GDPR/CCPA compliance required

### Multi-Tenant Isolation
- **Critical**: Zero cross-contamination between agency clients
- Database: tenant_id on all tables
- Row-level security policies
- Audit tested before production

## Phased Delivery Strategy

### Phase 1 - MVP (Month 1-3)
**Goal**: 20 paying solopreneurs + 2 agency design partners (30 total sites)

**Must-Have Epics**:
- Epic 1: Core Platform Infrastructure
- Epic 2: Conversational Onboarding & Site Generation
- Epic 3: Invisible Workflow Automation
- Epic 4: Progressive Trust & Autonomy
- Epic 5: Results Dashboard
- Epic 6: Minimal White Label (logo + color only)

**Success Criteria**:
- <30 second onboarding with Google Business
- <2 minute site generation
- 5 auto-generated workflows
- 90%+ month-over-month retention

### Phase 2 - Validate + Scale (Month 4-6)
- Convert design partner agencies to paid
- Scale to 50 solopreneurs + 5 paid agencies (100+ sites)
- Add Pro tier features (workflow editor)
- First integrations (scheduling + reviews)

### Phase 3 - White Label Expansion (Month 7-9)
- Full platform reskin (complete white label)
- Launch agency tiers ($99-399/client)
- Competitive intelligence engine
- 10 beta agency partners

### Phase 4 - Platform Maturity (Month 10-18)
- Marketplace & community features
- Enterprise features (API, custom integrations)
- SOC 2 Type II certification
- Voice/communication agents

## Important Constraints & Out of Scope

### Out of Scope for MVP
- Full BYOI orchestration (platform-hosted n8n only)
- Pure AI-generated designs (use template + AI customization)
- Real-time competitor monitoring (daily checks only)
- Autonomous ad spend (requires human approval >$500)
- Multi-language content (English-only MVP)
- Native mobile apps (PWA only)

### Legal/Liability Boundaries
- No autonomous budget allocation without approval
- No content generation for regulated industries (medical, legal, financial)
- Mandatory spending caps on autopilot
- Human approval required for expenditures >$500
- Comprehensive audit logs for all autonomous actions

## Key User Personas

### Sarah - Solopreneur (Salon Owner)
- **Tier**: Solopreneur ($49/mo)
- **Tech Level**: Basic
- **Needs**: "Just works", mobile-first, invisible automation
- **Journey**: Onboarding → Quick wins → Approval → Autopilot → Retention
- **Success Metric**: 90%+ retention, manages from phone

### Marcus - Agency Owner
- **Tier**: Agency White Label ($199/client)
- **Tech Level**: Intermediate
- **Needs**: Complete rebrand, manage 100+ clients, efficiency
- **Journey**: Design partner → 5 clients → Scale to 25+
- **Success Metric**: 5-12x markup, clients think it's proprietary

### David - Pro/Multi-Site (Serial Entrepreneur)
- **Tier**: Pro ($149/mo)
- **Tech Level**: Advanced
- **Needs**: Workflow control, multi-site dashboard, customization
- **Journey**: Upgrade from Solopreneur → 5 sites → Custom workflows
- **Success Metric**: Saves 30+ hours/month, replaces $400+/mo tools

### Priya - Agency Team Member
- **Tier**: Agency (Account Manager role)
- **Tech Level**: Intermediate
- **Needs**: Manage 40 clients without dev team, white label reporting
- **Journey**: Onboard → Manage 15 clients → Scale to 40
- **Success Metric**: 90% routine tasks automated

## Competitive Positioning

**Category**: "Living Websites That Compete For You"

**Differentiation**:
- vs. **GHL**: Better AI, cleaner UX (GHL is powerful but overwhelming)
- vs. **Simvoly**: Automation (Simvoly has beautiful sites but zero workflows)
- vs. **Webflow/Squarespace**: Autonomous (they're static until manually updated)
- vs. **Zapier/n8n**: Integrated (we unify site + workflows, not separate tools)

**Consolidation Play**: Replace $150-200/mo in scattered subscriptions with single unified platform

## References

- Full PRD: `PRD.md` (87KB, 1630 lines)
- Level: 4 - Platform/Ecosystem
- Target Scale: 40+ stories, 5+ epics, enterprise PRD
- Revenue Target: $100K MRR within 12 months
