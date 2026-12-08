<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Abdallah Ghorap — Software Engineer | Backend (PHP, Laravel) | FinTech &amp; Payment Systems" src="assets/banner-dark.svg" width="100%">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/abdallahghorap19/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="mailto:abdallahghorap8@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white"></a>
  <a href="https://wa.me/201228739657"><img alt="WhatsApp" src="https://img.shields.io/badge/WhatsApp-Chat-25D366?style=for-the-badge&logo=whatsapp&logoColor=white"></a>
  <a href="Abdallah_Ghorap_CV.pdf"><img alt="Download CV" src="https://img.shields.io/badge/Download-CV%20(PDF)-10B981?style=for-the-badge&logo=readthedocs&logoColor=white"></a>
</p>

<p align="center">
  <a href="mailto:abdallahghorap8@gmail.com">abdallahghorap8@gmail.com</a> &nbsp;·&nbsp; <a href="tel:+201157202565">+20 115 720 2565</a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/abdallahghorap19/">linkedin.com/in/abdallahghorap19</a>
</p>

<p align="center">
  <b>3+ years</b> in production &nbsp;·&nbsp; <b>11K+</b> users served &nbsp;·&nbsp; <b>15+</b> platforms built &nbsp;·&nbsp; <b>10+</b> payment gateways &nbsp;·&nbsp; <b>5,900+</b> automated tests
</p>

---

### About

I build production Laravel systems where money moves: payment gateways, POS integration, wallets, payouts, settlements and merchant back-offices. I work on FinTech products in Egypt and enterprise platforms for clients in Saudi Arabia.

I care about the parts that keep payment systems trustworthy: idempotent webhooks, signed callbacks, audit trails, clean service boundaries and test suites that make refactoring safe. I mentor developers, lead code reviews, and work AI-first with Claude Code and Cursor under written architecture rules.

---

### Now building: PayGate at EbePayment

[PayGate](https://ebepayment.com) is a payment-integration platform. Merchants and platforms integrate once with a signed API to create payment links, receive signed webhooks, confirm status, refund and charge saved cards. My part covers the gateway API, the merchant back-office, the integration between EBE POS machines and the platform, and the [public developer docs](https://docs.ebepayment.com/welcome).

```php
// 1. sign: ref_number + amount  (HMAC-SHA256, the shared secret never travels)
$signature = hash_hmac('sha256', $refNumber . (string) (float) $amount, $sharedSecret);

// 2. POST /api/v1/payments/create  →  { "success": true, "data": { "payment_url": "https://…" } }
// 3. signed webhook to notification_url  →  4. confirm with /v1/payment/status
```

- **Gateway layer:** 10+ processors behind one service contract, with purpose-bound HMAC signatures, signed webhooks and reconciliation.
- **EBE POS integration:** terminals registered by serial, TID and MID, with a daily per-terminal sync of POS and settlement transactions reconciled against PayGate records.
- **Saved cards and refunds:** card tokens returned in the signed webhook, refunds that hold the merchant's balance, and duplicate refunds rejected with `409`.
- **Developer docs:** quick start, signature test vectors in PHP and Node.js, webhooks, statuses and errors, plus an OpenAPI 3.1 spec and a Postman collection.

---

### Experience

| Role | Company | Period |
|---|---|---|
| **Backend Developer (Laravel)** — 9 Laravel 11/13 platforms for Saudi clients, 5,900+ automated tests | Awamer Alshabaka – AAIT (Contract) · Remote, KSA | 05/2026 – 12/2026 |
| **Backend Developer (Laravel)** — payment-integration platform, POS integration, developer docs | [PayGate · EbePayment](https://ebepayment.com) · Cairo | 04/2026 – Present |
| **Backend Developer (Laravel)** — FinTech super-app: 11K+ users, 1K+ merchants, 8K+ transactions | [AlohaDot](https://alohadot.com/en) (one company with PayGate) · Cairo | 07/2024 – Present |
| **Backend Developer (Laravel)** — multi-country ride-hailing and delivery, 800+ routes, 6 gateways | oneLymo – AlohaDot Group (Contract) · Remote | 12/2025 – 06/2026 |
| **Backend Developer (Laravel, Part-Time)** — POS integrations, 25% faster APIs, SendGrid notifications | [Fly All Over](https://flyallover.com/) · USA, Remote | 04/2025 – 02/2026 |
| **PHP Web Developer** — secure internal portals, 20–30% faster queries, mentored 2–3 juniors | Egyptian Armed Forces (Military Service) · Cairo | 07/2023 – 06/2024 |

---

### Selected work

| Project | What it is | Highlights |
|---|---|---|
| **FinTech & Social Super-App** | Wallet, payments, chat, merchant stores and social feed (AlohaDot) | Paymob incl. Apple Pay, Fawry, Kashier, InstaPay, PayTabs · settlements · KYC · real-time |
| **PayGate** | Payment-integration platform (EbePayment) | 10+ processors · HMAC-signed API · POS integration · [API docs](https://docs.ebepayment.com/welcome) |
| **Digital Savings-Groups (ROSCA)** | Rotating savings groups for KSA | Trust scoring · payout scheduling · 120+ endpoints · 520+ tests |
| **Enterprise E-Permit & Gate Access** | QR-signed PDF permits verified at gates | ~10 permit types · multi-department approvals · 830+ tests |
| **Clinics & Appointments** | Doctor booking and clinic management, KSA | Calendar sync · payment holds · Odoo invoicing · 660+ tests |
| **Motorcycle Service Center** | Customer and technician apps | Bookings · parts quotes · VAT invoicing · Socket.IO chat · 840+ tests |
| **Digital Services Brokerage** | Escrow-style marketplace | Delivery proofs · disputes · seller wallets · 910+ tests |
| **Ride-Hailing & Delivery** | Passenger, driver, fleet and dispatcher apps (oneLymo) | Surge pricing · live dispatch · no-token hosted checkout |
| **[Al-Salam Charity System](https://github.com/abdallahGhorap1212/al-salam-charity)** | Donations, beneficiaries and aid distribution | Laravel 12 · RBAC · barcode beneficiary cards · RTL public site |
| **[Insta Games](https://instagames.me/)** | HTML5 games portal | Mobile carrier billing · SMS/PIN subscriptions |

---

### Tech stack

**Backend**<br>
<img alt="PHP" src="https://img.shields.io/badge/PHP%208-777BB4?style=flat-square&logo=php&logoColor=white">
<img alt="Laravel" src="https://img.shields.io/badge/Laravel%208–13-FF2D20?style=flat-square&logo=laravel&logoColor=white">
<img alt="Livewire" src="https://img.shields.io/badge/Livewire-FB70A9?style=flat-square&logo=livewire&logoColor=white">
<img alt="Node.js" src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white">
<img alt="Socket.IO" src="https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white">
<img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white">
<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
<img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white">
<img alt="PHPUnit" src="https://img.shields.io/badge/PHPUnit-5%2C900%2B%20tests-3C9CD7?style=flat-square">

**Payments**<br>
<img alt="Paymob" src="https://img.shields.io/badge/Paymob%20·%20Apple%20Pay-0F172A?style=flat-square&logo=applepay&logoColor=white">
<img alt="Fawry" src="https://img.shields.io/badge/Fawry-FFC20E?style=flat-square">
<img alt="Kashier" src="https://img.shields.io/badge/Kashier-1E293B?style=flat-square">
<img alt="InstaPay" src="https://img.shields.io/badge/InstaPay-5B21B6?style=flat-square">
<img alt="PayTabs" src="https://img.shields.io/badge/PayTabs-0EA5E9?style=flat-square">
<img alt="MyFatoorah" src="https://img.shields.io/badge/MyFatoorah-2563EB?style=flat-square">
<img alt="Stripe" src="https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white">
<img alt="Braintree" src="https://img.shields.io/badge/Braintree-000000?style=flat-square">
<img alt="Cashfree" src="https://img.shields.io/badge/Cashfree-6933D3?style=flat-square">
<img alt="Thawani" src="https://img.shields.io/badge/Thawani-14B8A6?style=flat-square">
<img alt="Khalti" src="https://img.shields.io/badge/Khalti-5C2D91?style=flat-square">
<img alt="HMAC" src="https://img.shields.io/badge/HMAC--SHA256%20webhooks-10B981?style=flat-square">

**Real-time, integrations and DevOps**<br>
<img alt="Pusher" src="https://img.shields.io/badge/Pusher%20·%20WebSockets-300D4F?style=flat-square&logo=pusher&logoColor=white">
<img alt="Firebase" src="https://img.shields.io/badge/Firebase%20FCM-FFCA28?style=flat-square&logo=firebase&logoColor=black">
<img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white">
<img alt="Azure" src="https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white">
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
<img alt="Nginx" src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white">
<img alt="Linux" src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black">
<img alt="Sentry" src="https://img.shields.io/badge/Sentry-362D59?style=flat-square&logo=sentry&logoColor=white">
<img alt="OpenAPI" src="https://img.shields.io/badge/OpenAPI%203.1-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white">
<img alt="Postman" src="https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white">
<img alt="Odoo" src="https://img.shields.io/badge/Odoo%20ERP-714B67?style=flat-square&logo=odoo&logoColor=white">

**AI-assisted engineering**<br>
<img alt="Claude Code" src="https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=claude&logoColor=white">
<img alt="Cursor" src="https://img.shields.io/badge/Cursor-000000?style=flat-square&logo=cursor&logoColor=white">
<img alt="Spec-driven" src="https://img.shields.io/badge/Spec--driven%20AI%20agent%20workflows-334155?style=flat-square">

---

### Education

**B.Eng., Mathematics & Computer Engineering** — Al-Azhar University, Cairo (2017 – 2022)<br>
Head of IT, Microsoft Student Partners · Head of HR, Google Developer Student Clubs (Al-Azhar)

<p align="center"><sub>Cairo, Egypt · Remote-ready · <a href="Abdallah_Ghorap_CV.pdf">Download CV</a></sub></p>
