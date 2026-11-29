# 01 — Business process (As-Is / To-Be)

deeplinks คือสมุดจดรูปแบบ deep link ของแอป (ชื่อ, URL, สถานะ Draft/Active/Done) ที่ทำงานฝั่ง browser เก็บใน `localStorage` ผู้ใช้คือผู้เยี่ยมชม portfolio หรือนักพัฒนาที่จดเส้นทางไว้ ไม่ได้เปิดหรือ redirect ลิงก์จริง และมี `/api/mcp` ที่อ่านได้เฉพาะ sample routes

Last reviewed: 2026-11-28 · commit `4aff661`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart LR
  V["Visitor opens the site"] --> RD{"read localStorage deeplinks-v1"}
  RD -->|"blocked or throws"| MEM["in-memory value only"]
  RD -->|"missing or invalid"| SEED["2 sample routes"]
  RD -->|"valid list"| LIST["saved routes"]
  MEM --> SEED
  SEED --> ACT["search, copy URL, add, remove"]
  LIST --> ACT
  ACT -->|"add with empty name or URL"| REF["refused, list unchanged"]
  ACT -->|"add ok: trimmed, no URL format check"| SAVE["write list to localStorage"]
  ACT -->|"remove: saved at once, before Undo"| SAVE
  SAVE -->|"write throws, e.g. storage full"| KEEP["list kept in memory: change shows this page only, lost on reload"]
  ACT -->|"remove"| UNDO["Undo toast: Undo restores removed links in place and saves again"]
  ACT -->|"list empty, no search"| RST["Restore examples: bring back the 2 samples"]
  AG["Caller POST /api/mcp"] --> MCP["JSON-RPC: get_seed_routes, get_by_id, search over SAMPLE routes only"]
  MCP -->|"unknown tool or method, bad JSON"| ERR["JSON-RPC error"]
  ERRS["Browser or server error"] --> SEN["Sentry, errors only, only when NEXT_PUBLIC_SENTRY_DSN is set"]
  DEV["Push to main"] --> CI["CI: shared ci-node + security workflows"]
  DEV --> OWN["Vercel Git link builds every push to main, production updates when the build succeeds (verified 2026-11-28; not gated by CI)"] --> LIVE["Live site: production = main HEAD d3f82d2"]
```

Sources: `app/page.tsx`, `lib/deeplinks.ts`, `lib/local-store.ts`, `app/api/mcp/route.ts`, `lib/sentry.ts`, `next.config.ts`, `.github/workflows/ci.yml`, `README.md`, `PRODUCT.md`

ข้อเท็จจริงจากโค้ด: `/api/mcp` ไม่เห็น routes ที่ผู้ใช้เพิ่ม (อยู่ใน browser เท่านั้น) และตอบ HTTP 400 เมื่อมี error; `/more-projects` เป็น 308 ไป `https://bookchaowalit.com/`

## To-Be (PRODUCT.md §Live URL and deploy state)

```mermaid
flowchart LR
  DEV["Push to main"] --> CI["CI: shared ci-node + security workflows"]
  DEV --> VG["Vercel Git deploy on push to main"] --> LIVE["Live site"]
```

ส่วนกระบวนการของแอป (หน้าเว็บและ `/api/mcp`): ไม่มี To-Be ที่เขียนไว้

Sources: `PRODUCT.md`

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | Vercel deploy ด้วย CLI เท่านั้น (Git link ชี้ repo เก่า) ทำให้ push ไป main ไม่ deploy และ live ช้ากว่า main → Vercel Git deploy ทุกครั้งที่ push ไป main | done | owner | `PRODUCT.md` §Live URL and deploy state (owner action D9); Vercel API 2026-11-28: project `bookchaowalit-deeplinks-frontend` Git link → `bookchaowalit-website/marketing-deeplinks-web`, production branch `main` |
| G2 | ไม่มี To-Be ของกระบวนการแอป (เช่น resolve หรือทดสอบลิงก์จริง) → owner กำหนดหรือยืนยันว่าคงเป็นสมุดจด | decide | owner | `PRODUCT.md` §What does not work |

## Open questions

- ไม่มีคำถามค้างเรื่อง deploy: production = main HEAD d3f82d2 ผ่าน Vercel Git (ตรวจกับ Vercel API 2026-11-28)
