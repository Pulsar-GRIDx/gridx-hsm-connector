# GRIDx Direct HSM Connector

## Technical Feasibility Assessment: Bypassing PrismVend to Communicate Directly with TSM250

### Executive Summary

**VERDICT: YES, it is technically feasible to eliminate the PrismVend dependency.**

The TSM250 Hardware Security Module exposes a **PrismToken Thrift API** on port 9443 (TLS) that can be called directly by any application. PrismVend is purely a middleware layer that wraps this Thrift API with an HTTP/form-encoded interface and adds a meter database + tariff engine on top. GRIDx already has its own meter database and tariff engine, making PrismVend redundant.

### Architecture Overview

```
CURRENT ARCHITECTURE (with PrismVend):
GRIDx Server --> PrismVend Web API (HTTP :8080) --> PrismToken (Thrift :9443) --> TSM250 HSM

PROPOSED ARCHITECTURE (direct):
GRIDx Server --> PrismToken Thrift API (TLS :9443) --> TSM250 HSM
```

### What PrismVend Does vs What GRIDx Already Does

| Function | PrismVend | GRIDx | Can Bypass? |
|----------|-----------|-------|-------------|
| Token Generation (Credit) | Wraps issueCreditToken() | Already handles vend workflow | YES |
| Engineering Tokens | Wraps issueMseToken() | Already handles engineering workflow | YES |
| Key Change Tokens | Wraps issueKeyChangeTokens() | Already handles key change workflow | YES |
| Meter Database | SQLite DB of meter configs | MySQL MeterSecurityParams table | YES |
| Tariff Engine | Internal tariff tables | GRIDx TariffGroups + TariffBlocks | YES |
| Currency-to-Units Conversion | Uses tariff to convert | GRIDx already calculates kWh | YES |
| Token ID Management | PrismToken handles this | PrismToken still handles this | N/A |
| Vending Key Storage | In TSM250 via PrismToken | In TSM250 via PrismToken | N/A |
| Transaction Counter | Managed by TSM250 | Queried via getStatus() | YES |
| Token Verification | verifyToken() | Can call directly | YES |
| Key Management (KLF/VK) | Web UI for upload | Still needs PrismToken Web UI | PARTIAL |

### PrismToken Thrift API - Complete Method Map

The PrismToken Thrift API (PR-D2-1009 Rev 1.0.11) exposes these services on port 9443 via TLS:

| Method | Purpose | GRIDx Equivalent |
|--------|---------|------------------|
| `ping(sleepMs, echo)` | Connection test | Health check |
| `signInWithPassword(messageId, realm, username, password, sessionOpts)` | Authentication | Session management |
| `getStatus(messageId, accessToken)` | HSM status + TX counter | Connection validation |
| `parseIdRecord(messageId, accessToken, idRecord)` | Parse IDRecord to MeterConfig | Utility function |
| `loadTransactionLicense(messageId, accessToken, licenseText)` | Load TX license | Admin function |
| `issueCreditToken(messageId, accessToken, meterConfig, subclass, transferAmount, tokenTime, flags)` | **Generate credit token** | **Main vending operation** |
| `issueMeterTestToken(messageId, accessToken, subclass, control, mfrcode)` | Non-meter-specific engineering | NMSE tokens |
| `issueMseToken(messageId, accessToken, meterConfig, subclass, transferAmount, tokenTime, flags)` | **Meter-specific engineering** | **Engineering tokens** |
| `issueKeyChangeTokens(messageId, accessToken, meterConfig, newConfig)` | **Key change token set** | **Key changes** |
| `verifyToken(messageId, accessToken, meterConfig, tokenDec)` | Token verification | Verify tokens |
| `issueDitkChangeTokens(messageId, accessToken, meterConfig)` | DITK change (manufacturing) | Manufacturing only |
| `fetchTokenResult(messageId, accessToken, reqMessageId)` | Fetch result of previous call | Error recovery |
| `ctsResetTidList(messageId, accessToken, panPattern)` | Reset TID list (testing) | Testing only |

### Communication Protocol

- **Transport**: TFramedTransport over TTLSSocket (TLS 1.2)
- **Protocol**: TBinaryProtocol
- **Port**: 9443 (default)
- **Authentication**: signInWithPassword() returns accessToken (bearer token)
- **Session**: accessToken is short-lived (default 300 seconds, max 24 hours)

### What GRIDx Needs to Implement

1. **Apache Thrift Client** - Node.js Thrift client connecting to port 9443 with TLS
2. **Session Manager** - Sign in, maintain accessToken, refresh on expiry
3. **Token Issuance** - Call issueCreditToken() with MeterConfigIn struct
4. **Engineering Tokens** - Call issueMseToken() with subclass and transferAmount
5. **Key Change** - Call issueKeyChangeTokens() with current and new MeterConfigAmendment
6. **Health Check** - Call ping() or getStatus() for connection validation
7. **Tariff Integration** - GRIDx already converts N$ to kWh; pass transferAmount in units (not currency)

### What PrismVend Provides That the Thrift API Does NOT

1. **Meter Database** - PrismToken has NO meter database. GRIDx already has MeterSecurityParams.
2. **Tariff Tables** - PrismToken has NO tariff engine. GRIDx already has TariffGroups/TariffBlocks.
3. **Currency Conversion** - PrismToken expects transferAmount in STS units. GRIDx must convert.
4. **Bulk CSV Import** - PrismVend feature only. GRIDx already has bulk registration.
5. **Transaction Logging** - PrismToken logs nothing. GRIDx already has VendingTransactions + audit.
6. **Web UI for Key Management** - Still need PrismToken's TsmWeb UI for KLF uploads.

### Key Insight: issueCreditToken() Takes Units, Not Currency

PrismVend converts currency (N$) to units (kWh) using its tariff tables before calling PrismToken. When calling PrismToken directly, GRIDx must do this conversion itself:

```
For electricity (subclass 0):
  transferAmount = kWh * 10  (units are 0.1 kWh = 100Wh)
  
Example: 40.8 kWh electricity token
  transferAmount = 408
```

GRIDx already calculates kWh from the currency amount using its tariff engine in vendingRoutes.js.

### Security Assessment

- **Vending keys NEVER leave the TSM250** - Same security model regardless of PrismVend
- **TLS 1.2 encryption** on all Thrift communication
- **accessToken authentication** required for every API call
- **No additional security risk** from bypassing PrismVend - PrismVend doesn't add security
- **TokenID management** handled by PrismToken, preventing duplicate tokens

### Risk Assessment

| Risk | Severity | Mitigation |
|------|----------|------------|
| Thrift client compatibility | Medium | Use Apache Thrift npm package, well-tested |
| TLS certificate issues | Low | Self-signed cert handling already implemented |
| PrismToken version changes | Low | API version negotiation built into protocol |
| Key management still needs TsmWeb | Low | Only for initial setup, not daily operations |
| Transfer amount calculation | Medium | Already implemented in GRIDx tariff engine |
| Prism licensing requirements | High | Need PrismToken license (separate from PrismVend) |

### Licensing Consideration

**IMPORTANT**: Even when bypassing PrismVend, you still need:
1. A **PrismToken license** (the software that runs on the TSM250)
2. A **Transaction License** (loaded into the TSM250, controls TX counter)
3. The **TSM250 hardware** itself

What you eliminate is the **PrismVend license** (the web vending application layer). Contact Prism to confirm whether a standalone PrismToken license is available without PrismVend.

### Implementation Roadmap

**Phase 1: Proof of Concept (1-2 weeks)**
- Generate Node.js Thrift client from IDL file
- Connect to PrismToken on port 9443 with TLS
- Authenticate with signInWithPassword()
- Call ping() and getStatus() to verify connectivity
- Issue a test credit token via issueCreditToken()

**Phase 2: Full Integration (2-3 weeks)**
- Replace hsmService.js PrismVend HTTP client with Thrift client
- Implement all token operations via Thrift API
- Implement session management (accessToken refresh)
- Update connection health check to use Thrift ping()
- Maintain backward compatibility with PrismVend HTTP mode

**Phase 3: Testing & Validation (1 week)**
- Test with CTS (Compliance Test Specification) keys
- Verify token acceptance on GRIDx meters
- Load testing for throughput
- Error handling and retry logic

### Estimated Development Effort

| Task | Effort |
|------|--------|
| Thrift client generation + TLS setup | 2 days |
| Authentication + session management | 1 day |
| Credit token issuance | 2 days |
| Engineering tokens | 1 day |
| Key change tokens | 1 day |
| Token verification | 0.5 day |
| Health check + diagnostics | 0.5 day |
| Integration with existing GRIDx workflows | 2 days |
| Testing + validation | 3 days |
| **Total** | **~13 days** |

### Files in This Repository

```
src/thrift/
  PrismToken1.TokenApi.thrift    -- Official Thrift IDL from Prism
  prismtoken1-TokenApi.thrift    -- Alternative IDL file
docs/
  (reference documentation)
architecture/
  (architecture diagrams)
```

### Conclusion

GRIDx CAN become the primary vending platform communicating directly with the TSM250 via the PrismToken Thrift API. PrismVend is purely middleware that GRIDx can replace. The key requirements are:

1. A PrismToken license (without PrismVend)
2. Apache Thrift client implementation in Node.js
3. GRIDx handles meter database, tariff conversion, and transaction logging (already does)
4. PrismToken handles cryptographic operations, key storage, and TokenID management

All vending keys remain securely inside the TSM250. No security compromise.
