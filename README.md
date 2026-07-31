# GlobePay-Banking-repo
globepay/
├── apps/
│   ├── web/                                Next.js 15 + React 18 + Tailwind + Framer Motion + Recharts + Zustand + React Query
│   │   ├── src/app/
│   │   │   ├── page.tsx                    ← public landing (Hero + 13 sections)
│   │   │   ├── dashboard/                  ← customer dashboard (balance, charts, quick actions, tx, inbox)
│   │   │   ├── admin/                      ← admin portal (analytics, queue, users, audit, roles)
│   │   │   ├── wallets | cards | crypto | savings | investments | loans | send | exchange | bills
│   │   │   ├── transactions | notifications | security | assistant | profile
│   │   │   └── login | register | forgot   ← auth screens + 2FA + password strength
│   │   ├── src/components/
│   │   │   ├── landing/                    13 polished landing sections (Hero, FeatureCards, WhyGlobePay,
│   │   │   │                               Security, MultiCurrency, Investment, Cards, Business,
│   │   │   │                               DownloadCTA, Testimonials, FAQ, Contact, Footer)
│   │   │   ├── dashboard/Shell.tsx         hero card, 4 stats, 3 charts (area/pie/bar), quick-actions grid, tx table, inbox
│   │   │   ├── admin/Shell.tsx             KPI grid, tx chart, approval queue, roles, system health, users table, audit
│   │   │   ├── app/                        Wallets, Cards (freeze/unfreeze/fund/delete), Crypto, Savings,
│   │   │   │                               Investments (with disclaimer), Loans (calculator + amortisation),
│   │   │   │                               Send, Exchange, Bills/Airtime, Transactions, Notifications,
│   │   │   │                               Assistant (intent-routed mock AI), Security, Profile
│   │   │   ├── auth/                       Login, Forgot, Register (split-screen, password-strength meter, 2FA step)
│   │   │   ├── layout/Navbar.tsx | Footer.tsx
│   │   │   └── ui/                         ThemeToggle (light/dark), Skeleton, Stat
│   │   └── src/lib/                        data.ts · mockApp.ts · theme.tsx · utils.ts (formatMoney/relative)
│   └── api/                                NestJS 10 (REST + Swagger) · JWT + refresh + 2FA · Throttler · Helmet
│       └── src/
│           ├── modules/                    auth, users, wallets, transactions, beneficiaries, deposits,
│       │                                   withdrawals, investments, loans, savings, cards, crypto (btc/eth/
│       │                                   usdt/trx), notifications, kyc, referrals, ai, admin, exchange, health
│       ├── common/                         guards (jwt, roles), decorators (@CurrentUser, @Roles, @Public),
│       │                                   filters (AllExceptionsFilter)
│       ├── providers/                      payments/{stripe,flutterwave,paystack}, crypto, ai, storage (R2/S3)
│       ├── prisma/                         PrismaService (with ping)
│       ├── app.module.ts                   wires all 17 modules + global guards
│       └── main.ts                         helmet, CORS, validation, Swagger at /docs, /health + /ready
├── packages/
│   ├── database/                           Prisma client + idempotent seed (admin, 3 customers, wallets,
│   │                                       beneficiaries, cards, savings, investments, loan, deposits,
│   │                                       referrals, notifications, audit)
│   ├── types/                              shared enums & DTOs mirroring Prisma
│   ├── config/                             Zod-validated env loader
│   └── ui/                                 design tokens (gradients, glass, motion)
├── prisma/schema.prisma                    15 entities · enums · indexes · composite uniques
├── docker-compose.yml                      PostgreSQL 16 + Redis 7 + Adminer + web + api + nginx
├── docker/{web,api}.Dockerfile             multi-stage builds
├── nginx/nginx.conf                        reverse-proxy web ↔ api ↔ docs
├── .github/workflows/ci.yml                prisma generate + migrate + build matrix
├── scripts/bootstrap.sh                    one-shot local bootstrap
├── .env.example                            every env var documented, all placeholders
├── README.md                               architecture, run commands, honest matrix, disclaimer
└── LICENSE                                 MIT
