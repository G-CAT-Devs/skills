# Example: PackPay v3 Integration

**Date:** 2026-12-04  
**API:** PackPay Bank Transfer (FanAva Card)  
**Status:** ✅ Completed Phases 1-5

This example demonstrates the complete workflow of the API Research and Planning skill applied to PackPay integration for the GCAT Shop.

---

## 📖 Context

GCAT Shop needed a bank card payment gateway (card-to-card transfers). PackPay was selected as the primary provider for Iranian banks.

---

## 🔍 Phase 1: Web Research & Documentation Gathering

**Sources Located:**
- Official API docs: packpay-api-docs-v2.json (OpenAPI 2.0 Swagger spec)
- Base URL: `https://developers.packpay.ir`
- Three API versions available:
  - v1: Legacy
  - v2: Standard bank endpoint
  - v3: FanAva Card (Iranian bank cards)

**Authentication:**
- OAuth2 refresh_token flow
- Required credentials: client_id, secret_id, refresh_token
- Token refresh endpoint: POST /oauth/token

**Rate Limits:**
- 60 requests per minute (noted in earlier research)
- Instant processing for most requests

---

## 📊 Phase 2: Specification Analysis & Comparison

### API Version Comparison

| Aspect | v2 (Standard) | v3 (FanAva) |
|--------|---------------|------------|
| **Endpoint** | `/developers/bank/api/v2/purchase` | `/developers/bank/api/v3/purchase` |
| **Target** | General bank transfers | Iranian bank cards |
| **mobileNumber** | Optional | ✅ **Required** |
| **Amount Unit** | Tomans or Rials | Tomans |
| **Callback** | Via reference_code | Via reference_code + token |
| **Status Check** | GET /purchase | POST /inquiry with token |
| **Best For** | General payments | Card-to-card in Iran |

**Decision:** Use **v3 (FanAva)** because:
1. Specifically designed for Iranian bank cards
2. GCAT primarily serves Iranian users
3. Direct card-to-card transfers are faster
4. Requires mobile number which we capture from users

### Required Parameters (v3)

```python
POST /developers/bank/api/v3/purchase
Query Parameters:
  - amount (required): int64, in Tomans
  - mobileNumber (required): string, 11-12 digits (09xxxxxxx or 989xxxxxxx)
  - callbackUrl (optional): string, return URL after payment
```

### Response Format

```json
{
  "status": ["0"],           // "0" = success, any other = error
  "message": ["successful"], // Human-readable message
  "reference_code": ["1558433316"]  // Use for tracking/verification
}
```

### Comparison with Existing Integration (CartBeCart)

| Feature | CartBeCart | PackPay v3 |
|---------|-----------|-----------|
| **API Type** | Card-to-card proxy | Bank card gateway |
| **Phone Required** | Optional | ✅ Required |
| **Amount in** | Rials (10x Tomans) | Tomans |
| **Response** | payment_url + payment_token | reference_code |
| **Redirect** | Via their URL | To PackPay dashboard |
| **Webhook** | Callback URL + signature | Callback URL + RefId |

**Key Difference:** PackPay requires mobile number; CartBeCart doesn't. This means validation layer needed.

---

## 🎨 Phase 3: Flow Design & Pattern Mapping

### Complete Payment Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                       USER BROWSER                               │
├─────────────────────────────────────────────────────────────────┤
│  1. Select product + enter phone number                          │
│     → POST /api/shop/checkout                                    │
│        {productId, quantity, phoneNumber, paymentMethod}         │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│                   GCAT DJANGO BACKEND                            │
├─────────────────────────────────────────────────────────────────┤
│  2. Validate order                                               │
│  3. Create shop_order in database                                │
│  4. Call PackPayClient.send_to_bank(                             │
│       amount=500000,          # Tomans                           │
│       mobile_number="989121234567",                              │
│       callback_url="https://shop.gcat.ir/order/GCAT-123456"      │
│     )                                                            │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│                      PACKPAY API                                 │
├─────────────────────────────────────────────────────────────────┤
│  5. POST /oauth/token                                            │
│     → Get/refresh access token                                   │
│  6. POST /developers/bank/api/v3/purchase?amount=500000&...      │
│     → Response: {status: "0", reference_code: "1558433316"}      │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│                   GCAT DJANGO BACKEND                            │
├─────────────────────────────────────────────────────────────────┤
│  7. Store reference_code in shop_order                           │
│  8. Return redirect URL to frontend:                             │
│     https://dashboard.packpay.ir/bank/purchase/send/?RefId=...   │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│                    PACKPAY DASHBOARD                             │
├─────────────────────────────────────────────────────────────────┤
│  9. User selects bank, enters card details                       │
│  10. User confirms payment                                       │
│  11. Bank processes transfer                                     │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│                   GCAT WEBHOOK ENDPOINT                          │
├─────────────────────────────────────────────────────────────────┤
│  12. POST /api/shop/webhooks/packpay                             │
│      {reference_code, status, amount, ...}                       │
│  13. Verify webhook signature                                    │
│  14. Update shop_order status = "paid"                           │
│  15. Fulfill order (deliver product/subscription)                │
└──────────────────────┬──────────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│               USER BROWSER (Redirect Back)                       │
├─────────────────────────────────────────────────────────────────┤
│  16. Redirect to: https://shop.gcat.ir/order/GCAT-123456         │
│  17. Show: "Payment successful!"                                 │
│  18. Display order details & download product                    │
└─────────────────────────────────────────────────────────────────┘
```

### Data Transformations

**Frontend → Backend:**
```python
input = {
  "productId": "sub-1-year",
  "quantity": 1,
  "phoneNumber": "09121234567"  # User enters
}
```

**Backend Validation:**
```python
# Normalize phone number to international format
if phone_number.startswith("0"):
    phone_number = "98" + phone_number[1:]
# Result: "989121234567"

# Calculate amount
price_toman = 500000
price_rial = price_toman * 10  # = 5,000,000
```

**Backend → PackPay:**
```python
{
  "amount": 500000,              # Tomans (not Rials!)
  "mobileNumber": "989121234567", # Normalized
  "callbackUrl": "https://shop.gcat.ir/order/GCAT-123456"
}
```

**PackPay Response:**
```json
{
  "status": ["0"],
  "reference_code": ["1558433316"],
  "message": ["successful"]
}
```

**Backend Stores:**
```python
shop_order.payment_reference = "1558433316"
shop_order.payment_method = "packpay"
shop_order.payment_status = "pending"
shop_order.save()
```

### Error Scenarios

**1. Invalid Phone Number**
```
Input: "123" (too short)
Validation: ❌ Phone must be 11-12 digits
Response: 400 Bad Request
```

**2. Authentication Failure**
```
PackPay API Response: status = "402"
Message: "توکن نامعتبر"
Backend: Retry with token refresh
If still fails: Return 502 to user
```

**3. Insufficient Amount**
```
Order total: 500000 Tomans
PackPay returns: status = "400"
Message: "سرویسی با این مشخصات موجود نمی باشد"
Backend: Return 400 to user
```

**4. Network Timeout**
```
Timeout after 10 seconds
Backend: Store order as "pending"
Backend: Queue async verification task
User: "Payment processing, check back soon"
```

**5. Webhook Signature Mismatch**
```
PackPay sends: callback to /webhooks/packpay
Backend: Verify signature
If invalid: Return 401, don't process
If valid: Update order, fulfill
```

---

## 📝 Phase 4: GitHub Issues Created

### Issue #13: Add PackPay Integration Client
**Link:** [G-CAT-Devs/BaseDjangoApi#13](https://github.com/G-CAT-Devs/BaseDjangoApi/issues/13)

**Description:**
- Implement PackPayClient class with OAuth2 token refresh
- Main method: `send_to_bank(amount_toman, mobile_number, callback_url)`
- Support sandbox and production modes
- Handle error responses properly

### Issue #9: Add CartBeCart Integration (for comparison)
**Link:** [G-CAT-Devs/BaseDjangoApi#9](https://github.com/G-CAT-Devs/BaseDjangoApi/issues/9)

**Dependency:** None (parallel to PackPay)

### Issue #10: Refactor Payment Models
**Link:** [G-CAT-Devs/BaseDjangoApi#10](https://github.com/G-CAT-Devs/BaseDjangoApi/issues/10)

**Dependencies:** Depends on #13, #9
- Add payment_reference field
- Support multiple gateway types
- Add payment_status choices

### Issue #11: Create Payment API Endpoints
**Link:** [G-CAT-Devs/BaseDjangoApi#11](https://github.com/G-CAT-Devs/BaseDjangoApi/issues/11)

**Dependencies:** Depends on #10
- POST /api/checkout endpoint
- Route to appropriate gateway based on paymentMethod

### Issue #12: Add Webhook Handlers
**Link:** [G-CAT-Devs/BaseDjangoApi#12](https://github.com/G-CAT-Devs/BaseDjangoApi/issues/12)

**Dependencies:** Depends on #11
- POST /webhooks/packpay
- POST /webhooks/cartbecart
- Signature verification
- Order fulfillment

---

## 📚 Phase 5: Documentation & Knowledge Transfer

### Documentation Created

**File:** `INTEGRATION-PACKPAY.md`

**Contents:**
- API version selection rationale
- Phone number validation rules
- Amount unit conversion (Toman vs Rial)
- Authentication flow with token refresh
- Error codes and handling
- Example requests and responses
- Rate limits (60/min)
- Maintenance tasks (token rotation)

**Key Notes:**
```markdown
## Phone Number Validation
PackPay requires international format (98XXXXXXXXX).
Accept both formats from user:
- 09121234567 → convert to 989121234567
- 989121234567 → use as-is

## Amount Units
- Shop prices stored in: USD
- Cart shows: Tomans (USD * exchange_rate)
- Backend converts: Tomans
- PackPay expects: Tomans (NOT Rials!)
- Common mistake: Sending 5,000,000 (Rials) instead of 500,000 (Tomans)

## Error Response Codes
- 0: Success
- 400: Bad request (invalid params)
- 401: Unauthorized (token expired)
- 402: Invalid token
- 403: Forbidden
- 404: Not found
```

---

## 🎓 Lessons Learned

1. **v3 is Different:** API v3 (FanAva) requires parameters that v2 doesn't. Research all versions.
2. **Phone Numbers Matter:** Iranian banks require phone numbers in specific format.
3. **Unit Conversions:** Always double-check currency units (Tomans, Rials, USD).
4. **Token Refresh:** OAuth2 tokens expire; implement automatic refresh before each request.
5. **Comparison Helps:** Reviewing CartBeCart helped identify what's unique about PackPay.

---

## 📊 Metrics

| Metric | Value |
|--------|-------|
| **Research Time** | 1 hour |
| **Analysis Time** | 1 hour |
| **Flow Design Time** | 1 hour |
| **GitHub Issues Created** | 6 total (1 updated) |
| **Documentation Pages** | 1 (INTEGRATION-PACKPAY.md) |
| **Endpoints Identified** | 3 (/purchase, /inquiry, /verify) |
| **Error Codes Documented** | 7 |
| **Integration Readiness** | ✅ 100% (ready for dev) |

---

## 🚀 Next Steps

1. **Assign Issue #13** to backend developer
2. **Implement PackPayClient** (estimated 4 hours)
3. **Create PR** with tests
4. **Code review** against GCAT standards
5. **Merge** and proceed to Issue #9

---

**Skill Used:** api-research-and-planning v1.0  
**Workflow Duration:** ~3-4 hours  
**Status:** ✅ Complete, ready for implementation
