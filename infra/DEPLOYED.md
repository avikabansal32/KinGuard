# Deployment status

Hosted Railway deployment is live and verified (2026-12-01):

- **Demo URL:** https://kinguard-production-00aa1454.up.railway.app/app
- **Health endpoint:** https://kinguard-production-00aa1454.up.railway.app/api/healthz
- **Base commit + local `railway.toml`:** `f7445305d49c2d6a9f6bceb7cacddfe5b6267e0b` (commit `railway.toml` and this file before closing submission)
- **Runtime configuration:** `KINGUARD_STORE_BACKEND=memory`, `GOOGLE_GENAI_USE_VERTEXAI=FALSE`, `KINGUARD_PAYMENT_MODE=razorpay` (`rzp_test_` test mode), `KINGUARD_TPA_MODE=simulated`, `KINGUARD_WHATSAPP_MODE=off`, `KINGUARD_FIREBASE_APPCHECK_DEBUG=false` with `ReCaptchaEnterpriseProvider` (`kinguard-production-00aa1454.up.railway.app` allowlisted).
- **Verified checks against live Railway URL:**
  - `GET /api/healthz` -> `200 ok` (`firebase_hybrid_ai: configured (fallback gemini-3.5-flash-lite)`, `signing_key: configured`)
  - `GET /api/firebase-config` -> `200`, `configured: true`, `app_check_debug: false`
  - `POST /api/demo/seed?episode=true` -> `200`; `GET /api/cases/{id}/brief` -> `401` unauth / `200` with demo bearer; `GET /api/cases/{id}/verify` -> `200` (`verified: true`); `POST /api/intake` -> `401` unauth / `200` with demo bearer; writable `GET /handoff/{token}` -> `200` (`hybrid.js` loaded)
  - Headless Chrome against live `/app` -> all 6 tabs (`now`, `brief`, `routing`, `record`, `claim`, `audit`) rendered with zero JS exceptions, and `S.hybrid.model.generateContent(..., {language:'auto'})` succeeded with `inferenceSource: 'in_cloud'` under production App Check.
  - Note: desktop Chrome on-device Gemini Nano (`on_device`) still requires an interactive desktop Chrome 139+ session with Nano weights downloaded.

Receipt and completeness checkpoint writes are atomic. Old chains without checkpoints fail closed. Do not automatically reconstruct checkpoints from possibly truncated rows: review against independent retained evidence, or start fresh synthetic cases. Database-wide rollback including the checkpoint requires an external anchor to detect; this app does not provide one.

Cloud Run (`infra/deploy_cloud_run.sh`) remains unverified while GCP billing is disabled on `kinguard-hack`. Video and Devpost remain separate deliverables.
