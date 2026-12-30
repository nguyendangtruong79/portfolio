# AI Harness Context & Governance Gap Analysis

> **Trạng thái:** Đã hoàn thành [Blueprint v1](./blueprint-v1.md) và đối chiếu (Gap Analysis) với slide **AI Native Delivery Team: AI Governance**. Chưa nâng cấp lên v2 — lưu toàn bộ ngữ cảnh để tiếp tục ở phiên sau.

---

## 1. Yêu cầu đã chốt (Requirements Context)

- **Ngữ cảnh sử dụng:** Coding Agent / Engineering Harness (kiểm soát AI coding & delivery agents: rules, hooks, sandbox, CI gates).
- **Mức độ quyền hạn:** Read + Write có kiểm soát (gọi API/DB/tạo PR, bắt buộc Human-in-the-Loop approval với các action rủi ro cao).
- **Yêu cầu Audit & Safety (đầy đủ 4 nhóm):**
  1. **Full trace & replayability:** Ghi nhận đầy đủ prompt/context hash, tool calls, model version, token, cost/latency.
  2. **PII / Secret redaction & DLP:** Lọc và che dữ liệu nhạy cảm trước khi gửi LLM và trước khi lưu audit log.
  3. **Human-in-the-Loop (HITL) approval log:** Ghi vết người duyệt, vai trò, thời điểm, lý do, ticket reference và payload hash chống TOCTOU.
  4. **Compliance & Governance nghiêm ngặt:** Đáp ứng SOC2, ISO 27001/42001, HIPAA, GDPR, FinTech/Banking.
- **Định dạng đầu ra mong muốn:** Blueprint kiến trúc + cấu trúc thư mục + config/code mẫu (TypeScript / YAML).

---

## 2. Tài liệu tham chiếu: Slide AI Governance

![AI Native Delivery Team: AI Governance](./assets/ai-governance-slide.png)

### Tóm tắt cấu trúc slide
- **Tiêu đề:** *CMC GLOBAL — AI Native Delivery Team: AI Governance*
- **Thông điệp cốt lõi:** *"Our independent harness sits between people, AI agents and everything they touch — so AI delivery is fast, safe and auditable"*
- **Đầu vào — Engineers & AI agents:**
  - CMCG engineers
  - Coding & delivery agents
  - IDEs, CLIs and tools
- **Trung tâm — AI Harness (independent governance platform):**
  1. **Assets & Permissions:** Role-based access to repos, data, tools and environments; least privilege for every agent.
  2. **Token Management:** Budgets and quotas per project; model routing; usage analytics to cut cost.
  3. **Security Management:**
     - Prompt-injection defense with input / output guardrails
     - Fake and hallucinated package protection via verified registries
     - OWASP Top 10 checks on generated code
     - Secrets and data-leak protection
  4. **License & IP:** Open-source license scanning, code provenance and client-IP protection.
  5. **Drift Prevention:** Pinned model / prompt versions and automatic checks keep output on-standard.
- **Đầu ra tác động — What AI touches:**
  - LLMs & models
  - Code, data & assets
  - Package registries
  - Client environments
- **4 cam kết kết quả:**
  - Lower token cost
  - Secure by default
  - Audit-ready, client-safe
  - Consistent quality, no drift

---

## 3. Gap Analysis: Blueprint v1 vs. Slide

Đánh giá tổng quan: [blueprint-v1.md](./blueprint-v1.md) hiện phủ khoảng **55–60%** yêu cầu của slide.

### Điểm lệch kiến trúc chính
- **Blueprint v1** đang thiết kế theo dạng **repo-local (`.ai-harness/`)** cho từng dự án đơn lẻ.
- **Slide** yêu cầu mô hình **Independent Governance Platform** nằm độc lập ở giữa toàn bộ đội ngũ/agent và mọi tài nguyên trong bối cảnh delivery đa khách hàng.
- **Hướng kiến trúc v2:** Tách thành **2 tầng**:
  1. **Independent Control Plane (tập trung):** Multi-tenant client isolation, Enterprise AI Gateway (Routing + Budgets + ZDR + I/O Guardrails), Central Policy & Prompt Registry, Verified Package Proxy, License/IP Scanner, HITL Approval Service, WORM Audit & Analytics Store.
  2. **Thin Adapters (IDE, CLI, Delivery Agents, CI):** Plugin/Hook/MCP wrapper nhẹ kết nối mọi công cụ về nền tảng trung tâm.

### Bảng đối chiếu chi tiết

| Khối trên Slide | Trạng thái v1 | Đã có trong Blueprint v1 | Còn thiếu cho Blueprint v2 |
| :--- | :---: | :--- | :--- |
| **1. Assets & Permissions** | Một phần | Risk Tiers `T0–T3`, path/tool allowlist, sandbox least-privilege | Multi-client/project RBAC & tenant isolation; environment-scoped access (`dev`/`staging`/`client-env`/`prod`) với OIDC/JIT token; tách biệt Agent Identity theo vai trò (Coding, QA, DevOps, Delivery) |
| **2. Token Management** | Thiếu nhiều | `max_cost_usd_per_session`, log `tokens/costUsd` | Budget & quota phân cấp (Client → Project → Team → User) kèm alert/hard-cap; Intelligent Model Routing + prompt caching; Usage Analytics & Chargeback dashboard |
| **3a. Prompt-injection defense (I/O guardrails)** | Một phần | Red-team evals + deterministic pre-tool hook | Runtime Input/Output Guardrail Proxy quét nội dung untrusted (PR comment, Jira, log, MCP output, web doc) trước khi nạp vào LLM và kiểm duyệt output |
| **3b. Fake & hallucinated package protection** | Thiếu | Chỉ nhắc internal registry trong egress allowlist | Slopsquatting / Hallucinated Package Guard: chặn cài trực tiếp từ public registry; ép qua Verified Registry Proxy (Artifactory/Nexus/Verdaccio) + kiểm tra tồn tại, tuổi đời, provenance, lockfile |
| **3c. OWASP Top 10 on generated code** | Một phần | Mới có dòng comment `# semgrep` trong CI | Kích hoạt bắt buộc 2 tầng: Shift-left (Semgrep/SAST nhanh ngay trên AI diff ở `post-tool`/pre-commit) + Blocking CI Gate |
| **3d. Secrets & data-leak protection** | Đạt tốt | DLP 2 lớp (local + gateway), Luhn/Secret/PII redaction, ZDR, Gitleaks | Bổ sung entropy secret detection và từ khóa nhạy cảm riêng theo từng khách hàng |
| **4. License & IP** | Thiếu nặng | Mới có `AI-Trace-Id` trong commit/PR | OSS License Scanner & SBOM (CycloneDX/SPDX, chặn GPL/AGPL/SSPL); Code Provenance đầy đủ (AI vs Human ratio, SLSA/attestation); Client-IP Protection (cách ly RAG/memory theo tenant, kiểm tra verbatim duplication, ZDR/No-training) |
| **5. Drift Prevention** | Thiếu nặng | Mới pin `policyVersion` / `policySha256` | Pinned Model Snapshots (không dùng alias `latest`); Versioned Prompt & Skill Registry (lockfile + SHA-256); Automated Quality & Behavioral Drift Checks (golden evals + architecture/style conformance) |
| **What AI touches: Package registries & Client environments** | Thiếu | Chủ yếu tập trung vào LLM và repo local | Tích hợp rõ 2 luồng đích: Verified Package Registries và Client Environments (client policy overlay + egress broker) |

---

## 4. Kế hoạch nâng cấp Blueprint v2 (chưa thực hiện)

Khi sẵn sàng nâng cấp, triển khai theo checklist sau:
- [ ] Thiết kế lại sơ đồ kiến trúc 2 tầng (**Independent Control Plane** + **Thin IDE/CLI/CI Adapters**) với **Multi-Client Tenant Isolation**.
- [ ] Bổ sung module **Token Management** (`routing.yaml`, project budgets/quotas, prompt caching, cost analytics schema).
- [ ] Bổ sung **Runtime I/O Prompt-Injection Guardrail**, **Verified Package Proxy / Fake Package Guard** và kích hoạt **OWASP Top 10** shift-left + CI gate.
- [ ] Bổ sung module **License & IP** (SBOM + license policy, AI code provenance attestation, client-IP isolation).
- [ ] Bổ sung module **Drift Prevention** (pinned model snapshot lockfile, versioned prompt/skill registry, automated conformance & drift benchmark).
