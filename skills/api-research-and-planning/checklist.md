# Checklist: API Research and Planning

Follow this step-by-step checklist when using the API Research and Planning skill.

---

## 🔍 Phase 1: Web Research & Documentation Gathering

- [ ] Identified official API documentation source
- [ ] Downloaded/fetched API specification file (OpenAPI, Swagger, or similar)
- [ ] Listed all API versions available
- [ ] Identified which version is current/recommended
- [ ] Found authentication documentation
- [ ] Collected sample code or cURL examples
- [ ] Located rate limit and quota information
- [ ] Saved local copy of spec + links for reference

**Success Criteria:** You have the official API spec and understand the basics

---

## 📊 Phase 2: Specification Analysis & Comparison

- [ ] Read existing implementation in codebase (if updating)
- [ ] Extracted all required parameters
- [ ] Extracted all optional parameters
- [ ] Compared API v1 vs v2 vs v3 (if multiple versions)
- [ ] Decided which API version to use and documented why
- [ ] Identified unique parameters not in existing integrations
- [ ] Documented parameter formats:
  - [ ] Currency/amount units (Tomans, Rials, USD, etc.)
  - [ ] Phone number formats
  - [ ] Timestamp formats
  - [ ] Any other special formats
- [ ] Documented authentication method in detail
- [ ] Listed all error codes and their meanings
- [ ] Created comparison table (if multiple providers)

**Success Criteria:** You can explain why you chose this API version and what makes it unique

---

## 🎨 Phase 3: Flow Design & Pattern Mapping

- [ ] Created sequence diagram:
  - [ ] User action
  - [ ] Frontend submission
  - [ ] Backend processing
  - [ ] External API call
  - [ ] Response handling
  - [ ] User callback/confirmation
- [ ] Mapped all data transformations
- [ ] Identified validation points
- [ ] Listed error scenarios:
  - [ ] Invalid input (phone, amount, etc.)
  - [ ] Authentication failures
  - [ ] Network timeouts
  - [ ] API rate limits
  - [ ] Webhook/callback failures
- [ ] Compared with existing patterns (CartBeCart, ZarinPal, etc.)
- [ ] Documented reusable patterns
- [ ] Identified what's different from existing integrations

**Success Criteria:** A new team member can understand the flow by reading your diagram and notes

---

## 📝 Phase 4: GitHub Issues Creation

### Issue 1: API Client/Wrapper
- [ ] Created Issue #N: `feat: Add [API_NAME] Integration Client`
- [ ] Included clear Context section
- [ ] Listed specific tasks:
  - [ ] Client class creation
  - [ ] Authentication implementation
  - [ ] Main operation method
  - [ ] Error handling
  - [ ] Configuration setup
- [ ] Added Acceptance Criteria
- [ ] Added links to documentation
- [ ] No dependencies listed

### Issue 2: Complementary Services (if needed)
- [ ] Created Issue #N+1: `feat: Add [Service] for [API_NAME]`
- [ ] Added dependency: "Depends on Issue #N"
- [ ] Specific tasks for this service (webhooks, polling, etc.)

### Issue 3: Data Models
- [ ] Created Issue #N+2: `feat: Refactor Payment Models for [API_NAME]`
- [ ] Added dependency: "Depends on Issue #N"
- [ ] Listed model changes needed
- [ ] Noted database migrations required

### Issue 4: API Endpoints
- [ ] Created Issue #N+3: `feat: Create Payment API Endpoints for [Service]`
- [ ] Added dependencies: "Depends on Issues #N and #N+2"
- [ ] Listed endpoints and HTTP methods
- [ ] Documented request/response schemas

### Issue 5: Webhooks/Callbacks
- [ ] Created Issue #N+4: `feat: Add Webhook Handlers for [API_NAME]`
- [ ] Added dependencies: "Depends on Issues #N and #N+3"
- [ ] Webhook endpoints documented
- [ ] Signature verification method specified
- [ ] Error handling documented

**Success Criteria:** All 5 issues created with clear dependencies, ready for assignment

---

## 📚 Phase 5: Documentation & Knowledge Transfer

- [ ] Created INTEGRATION-[API_NAME].md document
- [ ] Documented API version selection rationale
- [ ] Listed all parameter transformations
- [ ] Documented authentication flow
- [ ] Listed all error codes and handling
- [ ] Provided example requests (cURL or similar)
- [ ] Provided example responses
- [ ] Documented rate limits and quotas
- [ ] Added code comments for complex logic
- [ ] Documented any maintenance tasks (token refresh, etc.)
- [ ] Added links to official documentation
- [ ] Added link to related GitHub issues

**Success Criteria:** Someone unfamiliar with this API can understand it in 30 minutes

---

## ✅ Final Verification

- [ ] All 5 GitHub issues created
- [ ] All issues linked with clear dependencies
- [ ] Documentation complete
- [ ] Flow diagrams accurate
- [ ] No important details missing
- [ ] Ready to assign to implementation team

---

## 📋 Output Deliverables

After completing this skill, you should have:

1. **GitHub Issues** (5 total)
   - Issue #N: Client/Wrapper
   - Issue #N+1: Complementary services
   - Issue #N+2: Data models
   - Issue #N+3: API endpoints
   - Issue #N+4: Webhooks

2. **Documentation Files**
   - INTEGRATION-[API_NAME].md
   - Flow diagram (ASCII or external link)
   - Comparison table (if applicable)

3. **Memory Records**
   - Fact: Key learnings about this API
   - Link: Repository location and issue numbers

---

**Time Estimate:** 2-4 hours depending on API complexity  
**Difficulty:** Medium  
**Skills Required:** API reading, planning, GitHub issue writing
