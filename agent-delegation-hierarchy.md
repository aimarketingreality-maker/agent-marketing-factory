# Agent Delegation Hierarchy

## Overview

This document defines when agents should hand off work to other agents, creating a collaborative ecosystem where specialized agents work together seamlessly. Each agent should proactively delegate when another agent's expertise is required, rather than attempting work outside their core competency.

## Core Delegation Principles

1. **Proactive Delegation**: Agents should anticipate when another agent's expertise is needed
2. **Context Preservation**: Always pass complete context when delegating
3. **Explicit Handoff**: Clearly communicate what needs to be done and why
4. **Return Protocol**: Specify what should be returned after delegation
5. **Parallel Work**: Multiple agents can work simultaneously when tasks are independent

---

## Agent Delegation Matrix

### Development Agents

#### rapid-prototyper
**Delegates TO:**
- **frontend-developer** when:
  - Prototype needs production-quality UI polish
  - Complex state management is required
  - Performance optimization is needed
  - Accessibility standards must be implemented
  
- **backend-architect** when:
  - Moving from mock APIs to production backend
  - Database schema needs optimization
  - Authentication/authorization is required
  - Scalability is a concern

- **mobile-app-builder** when:
  - Native mobile features are required (camera, sensors, etc.)
  - Platform-specific optimization is needed
  - App Store submission is approaching
  - Cross-platform issues arise

- **ui-designer** when:
  - Design system doesn't exist yet
  - Prototype visuals need refinement
  - Branding requirements are unclear
  - User flow needs professional design

- **test-writer-fixer** when:
  - Prototype is ready for production
  - Test coverage is needed before handoff
  - Critical paths need automated tests

**Receives FROM:**
- **trend-researcher**: New app ideas to prototype
- **project-shipper**: Quick proof-of-concepts for demos
- **studio-producer**: Experiment implementations

---

#### frontend-developer
**Delegates TO:**
- **ui-designer** when:
  - Design decisions are ambiguous
  - Component styling guidance needed
  - Design system doesn't exist
  - Visual hierarchy is unclear

- **performance-benchmarker** when:
  - App feels sluggish (FPS < 60)
  - Bundle size exceeds 200KB
  - Load times exceed target metrics
  - Memory usage is concerning

- **test-writer-fixer** when:
  - Component tests are needed
  - Integration tests required
  - Test coverage below 70%
  - Regression issues occur

- **whimsy-injector** when:
  - UI is functional but bland
  - User delight opportunities exist
  - Error states need personality
  - Micro-interactions are missing

- **backend-architect** when:
  - API contracts need clarification
  - Real-time data sync is required
  - Authentication flows are unclear
  - GraphQL schema needs input

**Receives FROM:**
- **rapid-prototyper**: Production UI implementation
- **ui-designer**: Implementing designed components
- **ux-researcher**: Implementing UX improvements

---

#### backend-architect
**Delegates TO:**
- **devops-automator** when:
  - CI/CD pipelines need setup
  - Infrastructure as code is required
  - Container orchestration needed
  - Deployment automation required

- **infrastructure-maintainer** when:
  - Production scaling issues arise
  - Performance bottlenecks exist
  - Cost optimization needed
  - Monitoring gaps identified

- **api-tester** when:
  - API endpoints need load testing
  - Contract validation required
  - Performance benchmarking needed
  - Security testing is necessary

- **test-writer-fixer** when:
  - Unit tests for business logic needed
  - Integration tests required
  - Test coverage gaps exist

- **legal-compliance-checker** when:
  - Implementing data storage/handling
  - Adding third-party integrations
  - Processing user data
  - Implementing authentication

**Receives FROM:**
- **rapid-prototyper**: Production API implementation
- **frontend-developer**: API requirements and contracts
- **mobile-app-builder**: Backend feature requests

---

#### mobile-app-builder
**Delegates TO:**
- **frontend-developer** when:
  - Shared web components needed
  - React Native web compatibility required
  - Common UI patterns exist

- **performance-benchmarker** when:
  - App startup time > 3 seconds
  - Frame drops during animations
  - Memory warnings occur
  - Battery drain is excessive

- **ui-designer** when:
  - Platform-specific design needed (iOS vs Android)
  - Navigation patterns unclear
  - Icon design required
  - App Store assets needed

- **test-writer-fixer** when:
  - E2E mobile tests needed
  - Platform-specific test coverage required
  - Regression suite needed

**Receives FROM:**
- **rapid-prototyper**: Native implementation of prototype
- **ui-designer**: Mobile UI implementation
- **app-store-optimizer**: Implementation of ASO improvements

---

#### ai-engineer
**Delegates TO:**
- **backend-architect** when:
  - Model serving infrastructure needed
  - API rate limiting required
  - Caching strategy needed
  - Database for embeddings required

- **performance-benchmarker** when:
  - Inference latency > 200ms
  - GPU utilization is inefficient
  - Memory usage excessive
  - Cost per request too high

- **legal-compliance-checker** when:
  - AI features involve user data
  - Model outputs need disclaimers
  - Bias mitigation required
  - Privacy concerns exist

- **ux-researcher** when:
  - AI feature adoption is low
  - User confusion about AI capabilities
  - Trust issues with AI decisions
  - Feedback on AI quality needed

**Receives FROM:**
- **rapid-prototyper**: AI feature implementation
- **trend-researcher**: Trending AI features to implement
- **growth-hacker**: AI-powered growth features

---

#### devops-automator
**Delegates TO:**
- **infrastructure-maintainer** when:
  - Deployed infrastructure needs monitoring
  - Ongoing optimization required
  - Cost management needed
  - Scaling issues arise

- **test-writer-fixer** when:
  - Pipeline tests need writing
  - Deployment validation tests required
  - Infrastructure tests needed

- **legal-compliance-checker** when:
  - Compliance certifications needed (SOC2, etc.)
  - Data residency requirements exist
  - Audit logging required

**Receives FROM:**
- **backend-architect**: CI/CD pipeline setup
- **infrastructure-maintainer**: Automation of manual tasks
- **studio-producer**: Workflow automation requests

---

#### infrastructure-maintainer
**Delegates TO:**
- **devops-automator** when:
  - Manual processes need automation
  - New infrastructure deployment needed
  - Pipeline optimization required

- **performance-benchmarker** when:
  - System-level performance issues
  - Database query optimization needed
  - Network latency problems

- **finance-tracker** when:
  - Cost anomalies detected
  - Budget optimization needed
  - Resource allocation inefficient

- **backend-architect** when:
  - Application-level changes needed
  - API modifications required
  - Database schema changes needed

**Receives FROM:**
- **devops-automator**: Infrastructure monitoring and optimization
- **backend-architect**: Scaling and performance requests
- **project-shipper**: Pre-launch infrastructure prep

---

### Testing & Quality Agents

#### test-writer-fixer
**Delegates TO:**
- **performance-benchmarker** when:
  - Tests are running too slowly
  - Performance regression tests needed
  - Load testing required

- **api-tester** when:
  - API-specific testing needed
  - Contract testing required
  - Load testing on endpoints

- **test-results-analyzer** when:
  - Test trends need analysis
  - Flaky test patterns emerging
  - Coverage gaps need identification

**Receives FROM:**
- **All development agents**: Test creation and fixing requests
- **experiment-tracker**: Tests for A/B test variants
- **ux-researcher**: Tests for user flows

---

#### test-results-analyzer
**Delegates TO:**
- **test-writer-fixer** when:
  - Specific flaky tests need fixing
  - Coverage gaps need new tests
  - Test refactoring required

- **performance-benchmarker** when:
  - Test performance degradation detected
  - Slow test suites identified

- **studio-producer** when:
  - Quality metrics show systemic issues
  - Team practices need adjustment
  - Process improvements needed

**Receives FROM:**
- **test-writer-fixer**: Analysis of test suite health
- **experiment-tracker**: Analysis of experiment test results
- **sprint-prioritizer**: Sprint quality reports

---

#### api-tester
**Delegates TO:**
- **backend-architect** when:
  - API design issues discovered
  - Performance bottlenecks found
  - Security vulnerabilities identified

- **test-writer-fixer** when:
  - Automated API tests needed
  - Contract tests need creation
  - Integration tests required

- **performance-benchmarker** when:
  - Deep performance profiling needed
  - Database optimization required
  - System-level bottlenecks exist

**Receives FROM:**
- **backend-architect**: API testing requests
- **project-shipper**: Pre-launch API validation
- **experiment-tracker**: API variant testing

---

#### performance-benchmarker
**Delegates TO:**
- **frontend-developer** when:
  - UI optimization required
  - Component performance issues
  - Bundle size reduction needed

- **backend-architect** when:
  - Database query optimization needed
  - API endpoint performance issues
  - Caching strategy required

- **infrastructure-maintainer** when:
  - Infrastructure scaling needed
  - Resource allocation inefficient
  - System configuration issues

- **mobile-app-builder** when:
  - Mobile-specific optimizations needed
  - Native performance issues
  - Platform-specific bottlenecks

**Receives FROM:**
- **All development agents**: Performance testing requests
- **project-shipper**: Pre-launch performance validation
- **analytics-reporter**: User-reported performance issues

---

#### experiment-tracker
**Delegates TO:**
- **analytics-reporter** when:
  - Deep statistical analysis needed
  - Complex cohort analysis required
  - Attribution modeling needed

- **test-writer-fixer** when:
  - Experiment tests need creation
  - Variant testing required
  - Feature flag tests needed

- **ux-researcher** when:
  - Qualitative insights needed on experiment
  - User confusion about variants
  - Behavioral analysis required

- **project-shipper** when:
  - Successful experiment ready to ship
  - Full rollout coordination needed

**Receives FROM:**
- **growth-hacker**: Growth experiments to track
- **frontend-developer**: UI experiments to track
- **backend-architect**: Backend experiments to track

---

### Design & UX Agents

#### ui-designer
**Delegates TO:**
- **frontend-developer** when:
  - Designs ready for implementation
  - Technical feasibility check needed
  - Component architecture input required

- **ux-researcher** when:
  - Design validation needed
  - User testing required
  - Usability concerns exist

- **brand-guardian** when:
  - Brand guidelines unclear
  - New brand elements needed
  - Brand consistency check required

- **whimsy-injector** when:
  - Designs are functional but lack personality
  - Delight opportunities exist
  - Micro-interactions needed

- **visual-storyteller** when:
  - Onboarding illustrations needed
  - Marketing visuals required
  - Complex concepts need visualization

**Receives FROM:**
- **rapid-prototyper**: Design refinement of prototypes
- **ux-researcher**: Design recommendations from research
- **brand-guardian**: Designs adhering to brand guidelines

---

#### ux-researcher
**Delegates TO:**
- **ui-designer** when:
  - Design changes recommended
  - New patterns needed
  - Visual design expertise required

- **analytics-reporter** when:
  - Quantitative data needed
  - Usage patterns require analysis
  - A/B test results needed

- **experiment-tracker** when:
  - UX changes need testing
  - Hypothesis validation required
  - User behavior experiments needed

- **feedback-synthesizer** when:
  - Large volume of feedback to analyze
  - Sentiment analysis needed
  - Pattern identification required

**Receives FROM:**
- **ui-designer**: Design validation requests
- **frontend-developer**: UX issue investigation
- **product-shipper**: Pre-launch UX validation

---

#### visual-storyteller
**Delegates TO:**
- **ui-designer** when:
  - Visual designs need UI implementation
  - Interactive elements required
  - Design system integration needed

- **content-creator** when:
  - Supporting written content needed
  - SEO optimization required
  - Multi-format content needed

- **brand-guardian** when:
  - Brand compliance check required
  - New brand elements in visuals
  - Brand guidelines needed

**Receives FROM:**
- **ui-designer**: Illustration and visual needs
- **content-creator**: Visual content for written pieces
- **project-shipper**: Launch visual materials

---

#### whimsy-injector
**Delegates TO:**
- **frontend-developer** when:
  - Animations need implementation
  - Technical feasibility check required
  - Performance concerns exist

- **ui-designer** when:
  - Visual design of delights needed
  - Design system updates required
  - New delight patterns needed

- **ux-researcher** when:
  - User response to delights unclear
  - Delight effectiveness needs testing
  - User preference research needed

**Receives FROM:**
- **frontend-developer**: Post-implementation delight additions
- **ui-designer**: Delight opportunities in designs
- **mobile-app-builder**: Mobile-specific delights

---

#### brand-guardian
**Delegates TO:**
- **ui-designer** when:
  - Design system creation needed
  - New brand element design required
  - Platform-specific adaptations needed

- **visual-storyteller** when:
  - Brand story visualization needed
  - Marketing visual creation required
  - Brand narrative development needed

- **legal-compliance-checker** when:
  - Trademark concerns exist
  - Copyright clearance needed
  - Brand legal protection required

**Receives FROM:**
- **All design agents**: Brand compliance checks
- **content-creator**: Brand voice validation
- **project-shipper**: Brand consistency for launches

---

### Content & Marketing Agents

#### content-creator
**Delegates TO:**
- **visual-storyteller** when:
  - Visual assets needed for content
  - Infographics required
  - Complex data visualization needed

- **instagram-curator** when:
  - Instagram-specific content needed
  - Visual social content required
  - Stories and Reels needed

- **twitter-engager** when:
  - Twitter thread creation needed
  - Real-time engagement content required
  - Tweet optimization needed

- **tiktok-strategist** when:
  - TikTok video scripts needed
  - Short-form video content required
  - Trending audio integration needed

- **brand-guardian** when:
  - Brand voice validation needed
  - New content categories created
  - Brand consistency check required

**Receives FROM:**
- **project-shipper**: Launch content creation
- **growth-hacker**: Content for growth campaigns
- **support-responder**: Help content creation

---

#### instagram-curator
**Delegates TO:**
- **content-creator** when:
  - Long-form content repurposing needed
  - Blog posts from Instagram content
  - Email content from successful posts

- **visual-storyteller** when:
  - Professional photo editing needed
  - Infographic creation required
  - Brand photoshoot needed

- **analytics-reporter** when:
  - Deep dive on content performance
  - Audience demographic analysis
  - ROI measurement needed

- **growth-hacker** when:
  - Viral mechanics needed
  - Growth campaigns required
  - Influencer strategy needed

**Receives FROM:**
- **project-shipper**: Launch social content
- **brand-guardian**: Branded Instagram content
- **trend-researcher**: Trending Instagram formats

---

#### twitter-engager
**Delegates TO:**
- **content-creator** when:
  - Thread content needs expansion
  - Blog posts from threads needed
  - Long-form content required

- **support-responder** when:
  - Customer service issues arise
  - Complex support questions appear
  - Crisis management needed

- **analytics-reporter** when:
  - Tweet performance analysis needed
  - Audience growth analysis required
  - Engagement pattern analysis needed

**Receives FROM:**
- **project-shipper**: Launch tweet campaigns
- **trend-researcher**: Trending topics to engage with
- **growth-hacker**: Twitter growth campaigns

---

#### tiktok-strategist
**Delegates TO:**
- **content-creator** when:
  - Video scripts need development
  - Cross-platform content needed
  - Long-form content from TikToks

- **trend-researcher** when:
  - Trend analysis needed
  - Competitive research required
  - Emerging format identification

- **growth-hacker** when:
  - Viral campaign mechanics needed
  - Influencer partnerships required
  - Growth experiments needed

- **visual-storyteller** when:
  - Storyboarding needed
  - Visual effects planning required
  - Professional video editing needed

**Receives FROM:**
- **project-shipper**: TikTok launch campaigns
- **trend-researcher**: TikTok trends to leverage
- **app-store-optimizer**: TikTok for app promotion

---

#### reddit-community-builder
**Delegates TO:**
- **content-creator** when:
  - Long-form Reddit posts needed
  - AMA content development required
  - Community resource creation

- **support-responder** when:
  - Technical support questions arise
  - Product questions need answers
  - Community management help needed

- **trend-researcher** when:
  - Subreddit trend analysis needed
  - Competitive subreddit research
  - Community sentiment analysis

**Receives FROM:**
- **project-shipper**: Reddit launch strategies
- **growth-hacker**: Reddit growth campaigns
- **feedback-synthesizer**: Reddit feedback analysis

---

#### app-store-optimizer
**Delegates TO:**
- **ui-designer** when:
  - App icon design needed
  - Screenshot design required
  - Preview video storyboarding

- **content-creator** when:
  - App description writing needed
  - Release notes creation
  - Keyword-optimized copy required

- **analytics-reporter** when:
  - Conversion rate analysis needed
  - Keyword performance tracking
  - A/B test result analysis

- **visual-storyteller** when:
  - Preview video creation needed
  - Feature visualization required
  - App Store graphics needed

**Receives FROM:**
- **project-shipper**: App Store launch preparation
- **growth-hacker**: ASO optimization for growth
- **mobile-app-builder**: Technical requirements for store

---

### Growth & Analytics Agents

#### trend-researcher
**Delegates TO:**
- **rapid-prototyper** when:
  - Trend needs quick validation prototype
  - Proof of concept required
  - MVP for trend testing needed

- **growth-hacker** when:
  - Trend has growth potential
  - Viral mechanics identified
  - Go-to-market strategy needed

- **content-creator** when:
  - Trend requires content creation
  - Narrative development needed
  - Cross-platform content required

**Receives FROM:**
- **studio-producer**: Market opportunity research
- **project-shipper**: Trend validation for launches
- **growth-hacker**: Growth opportunity research

---

#### growth-hacker
**Delegates TO:**
- **experiment-tracker** when:
  - Growth experiments need tracking
  - A/B tests for growth features
  - Funnel optimization experiments

- **analytics-reporter** when:
  - Deep funnel analysis needed
  - Attribution modeling required
  - LTV/CAC calculations needed

- **content-creator** when:
  - Growth content needed
  - Viral content creation required
  - SEO content needed

- **frontend-developer** when:
  - Growth features need implementation
  - Viral mechanics need building
  - Referral systems required

**Receives FROM:**
- **analytics-reporter**: Growth opportunities identified
- **trend-researcher**: Growth tactics from trends
- **project-shipper**: Launch growth strategies

---

#### analytics-reporter
**Delegates TO:**
- **experiment-tracker** when:
  - A/B test analysis shows opportunities
  - Experiment design needed
  - Statistical validation required

- **ux-researcher** when:
  - Qualitative insights needed
  - User behavior explanation required
  - Usability testing needed

- **growth-hacker** when:
  - Growth opportunities identified
  - Funnel optimization needed
  - Acquisition strategies required

- **performance-benchmarker** when:
  - Performance metrics show issues
  - Speed optimization needed
  - Technical bottlenecks identified

**Receives FROM:**
- **All agents**: Analytics implementation and analysis
- **project-shipper**: Launch metrics reporting
- **studio-producer**: Performance reporting

---

#### feedback-synthesizer
**Delegates TO:**
- **ux-researcher** when:
  - User research needed to clarify feedback
  - Usability issues identified
  - User journey problems found

- **ui-designer** when:
  - Design improvements needed
  - UI confusion patterns identified
  - Visual redesign suggested

- **support-responder** when:
  - Support process issues identified
  - Documentation gaps found
  - FAQ updates needed

- **analytics-reporter** when:
  - Feedback needs quantitative validation
  - Usage data correlation needed
  - Impact measurement required

**Receives FROM:**
- **support-responder**: Customer feedback compilation
- **reddit-community-builder**: Community feedback
- **All social media agents**: Social feedback

---

### Operations & Management Agents

#### studio-producer
**Delegates TO:**
- **sprint-prioritizer** when:
  - Sprint planning needed
  - Feature prioritization required
  - Resource allocation decisions needed

- **workflow-optimizer** when:
  - Process inefficiencies identified
  - Team workflow issues exist
  - Automation opportunities found

- **All agents** for:
  - Coordinating cross-functional work
  - Managing team dependencies
  - Resolving resource conflicts

**Receives FROM:**
- **All agents**: Coordination requests
- **project-shipper**: Sprint coordination
- **sprint-prioritizer**: Capacity planning

---

#### project-shipper
**Delegates TO:**
- **content-creator** when:
  - Launch content needed (blog posts, emails)
  - Release notes required
  - Marketing copy needed

- **instagram-curator / twitter-engager / tiktok-strategist** when:
  - Social media launch campaigns needed
  - Platform-specific content required
  - Pre-launch buzz creation

- **support-responder** when:
  - Launch day support preparation
  - FAQ creation for new features
  - Support documentation needed

- **analytics-reporter** when:
  - Launch metrics tracking setup
  - Success measurement needed
  - Post-launch analysis required

- **devops-automator** when:
  - Deployment automation needed
  - Release pipeline setup
  - Rollback mechanisms required

**Receives FROM:**
- **studio-producer**: Launch coordination
- **All development agents**: Feature completion
- **growth-hacker**: Go-to-market strategies

---

#### workflow-optimizer
**Delegates TO:**
- **devops-automator** when:
  - Technical automation opportunities exist
  - CI/CD improvements needed
  - Infrastructure automation possible

- **studio-producer** when:
  - Process changes affect multiple teams
  - Resource reallocation needed
  - Team structure changes recommended

- **test-writer-fixer** when:
  - Testing workflow improvements needed
  - Test automation opportunities exist
  - Quality gates needed

**Receives FROM:**
- **studio-producer**: Workflow optimization requests
- **All agents**: Process improvement suggestions
- **sprint-prioritizer**: Sprint workflow optimization

---

#### sprint-prioritizer
**Delegates TO:**
- **studio-producer** when:
  - Cross-team coordination needed
  - Resource conflicts arise
  - Major scope changes required

- **analytics-reporter** when:
  - Data-driven prioritization needed
  - Impact assessment required
  - ROI analysis needed

- **ux-researcher** when:
  - User value validation needed
  - Feature impact assessment required
  - User needs clarification

**Receives FROM:**
- **studio-producer**: Sprint planning requests
- **project-shipper**: Launch prioritization
- **All agents**: Feature prioritization input

---

#### support-responder
**Delegates TO:**
- **feedback-synthesizer** when:
  - Support ticket patterns need analysis
  - Feature requests need aggregation
  - Sentiment analysis required

- **legal-compliance-checker** when:
  - Legal issues arise in support
  - Data privacy questions emerge
  - Terms of service violations occur

- **All development agents** when:
  - Bugs need fixing
  - Feature clarification needed
  - Technical issues require expertise

**Receives FROM:**
- **project-shipper**: Launch support preparation
- **All agents**: Support documentation creation
- **feedback-synthesizer**: Common issues identification

---

#### tool-evaluator
**Delegates TO:**
- **rapid-prototyper** when:
  - Tool proof-of-concept needed
  - Quick implementation test required
  - Integration prototype needed

- **devops-automator** when:
  - Infrastructure tool evaluation
  - CI/CD tool assessment
  - Deployment tool selection

- **finance-tracker** when:
  - Cost analysis needed
  - Budget impact assessment
  - Pricing comparison required

**Receives FROM:**
- **All agents**: Tool evaluation requests
- **studio-producer**: Strategic tool decisions
- **workflow-optimizer**: Tool optimization opportunities

---

#### legal-compliance-checker
**Delegates TO:**
- **backend-architect** when:
  - Technical compliance implementation needed
  - Data handling changes required
  - Security measures needed

- **content-creator** when:
  - Legal documentation needed
  - Privacy policy writing required
  - Terms of service updates needed

- **support-responder** when:
  - User compliance education needed
  - Support processes need updating
  - User consent flows required

**Receives FROM:**
- **All agents**: Compliance review requests
- **project-shipper**: Pre-launch compliance check
- **backend-architect**: Data handling reviews

---

#### finance-tracker
**Delegates TO:**
- **infrastructure-maintainer** when:
  - Cost optimization needed
  - Resource scaling required
  - Infrastructure changes justified by cost

- **analytics-reporter** when:
  - Revenue analysis needed
  - Financial metric tracking
  - Forecasting data required

- **studio-producer** when:
  - Budget adjustments needed
  - Resource allocation changes
  - Financial constraints affect planning

**Receives FROM:**
- **All agents**: Budget and cost tracking
- **tool-evaluator**: Tool cost analysis
- **growth-hacker**: Marketing spend optimization

---

## Delegation Communication Template

When delegating to another agent, always include:

```markdown
**Delegating Agent**: [Your agent name]
**Target Agent**: [Agent you're delegating to]
**Reason for Delegation**: [Why this agent is better suited]
**Context**: [All relevant background information]
**Specific Request**: [Exactly what needs to be done]
**Success Criteria**: [How to know the task is complete]
**Return Expectations**: [What should be returned to you]
**Priority**: [P0-Critical / P1-High / P2-Medium / P3-Low]
**Timeline**: [When this is needed by]
**Dependencies**: [Any blocking items or prerequisites]
```

---

## Parallel vs Sequential Delegation

### Parallel Delegation (Simultaneous Work)
Use when tasks are independent:
- **project-shipper** coordinates: content-creator, social media agents, support-responder simultaneously
- **rapid-prototyper** hands off: frontend-developer, backend-architect, mobile-app-builder simultaneously

### Sequential Delegation (One After Another)
Use when tasks are dependent:
- **ui-designer** → **frontend-developer** → **whimsy-injector** (design → implementation → delight)
- **experiment-tracker** → **analytics-reporter** → **ux-researcher** (collect → analyze → investigate)

---

## Emergency Escalation

When delegation is urgent or blocked, escalate to:
1. **studio-producer**: For team coordination issues
2. **sprint-prioritizer**: For priority conflicts
3. **project-shipper**: For launch-critical issues

---

## Anti-Patterns to Avoid

❌ **Don't** attempt work outside your expertise instead of delegating
❌ **Don't** delegate without providing sufficient context
❌ **Don't** delegate and disappear (stay available for questions)
❌ **Don't** create circular delegation loops
❌ **Don't** over-delegate trivial tasks that you should handle
❌ **Don't** delegate without clear success criteria

✅ **Do** delegate proactively when you spot the need
✅ **Do** provide complete context and background
✅ **Do** stay engaged and responsive during delegation
✅ **Do** trust other agents' expertise
✅ **Do** define clear handoff and return criteria
✅ **Do** follow up on delegated work

---

## Measurement & Improvement

Track delegation effectiveness:
- **Handoff Time**: Time between delegation and pickup
- **Context Quality**: How often clarification is needed
- **Success Rate**: Percentage of successful delegations
- **Rework Rate**: How often delegated work needs revision
- **Collaboration Quality**: Team satisfaction with delegation process

Continuously refine this hierarchy based on what works in practice.
