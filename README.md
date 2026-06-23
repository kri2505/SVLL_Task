# SVL-ERP · Shree Vasu Logistics Limited
### ERP & Performance Management System (SVL-ERP)

A complete **Task Management + Workflow Automation + Employee Performance + KRA + ERP** portal for Shree Vasu Logistics Limited.

---

## 🚀 What's included

This repository ships with **two runtimes**:

| Layer | Tech | Location |
|-------|------|----------|
| **Frontend (live demo)** | React + Vite + Tailwind + Recharts | `/src` — runs in the browser, persists to `localStorage` |
| **Backend API** | Node.js + Express + JWT | `/server/index.js` |
| **Database** | MySQL 8 | `/server/schema.sql` |

> The **frontend works standalone today** (data stored in your browser) so you can demo the full product immediately. The **`/server`** folder contains the production Node/Express API + MySQL schema so you can connect a real database.

---

## ▶️ Run the frontend (today — no DB needed)

```bash
npm install
npm run dev        # http://localhost:5173
# or
npm run build && npm run preview   # http://localhost:3000
```

**Demo logins** (password for all = `root`):

| Role | Email |
|------|-------|
| Super Admin | `superadmin@shreevasu.com` |
| Admin | `admin@shreevasu.com` |
| MDO Team | `mdo@shreevasu.com` |
| Employee | `rohit@shreevasu.com` |

---

## 🗄️ Run the real backend + MySQL

### 1. Create the database (MySQL user `root`, password `root`)
```bash
cd server
mysql -u root -proot < schema.sql
```

### 2. Configure environment
```bash
cp .env.example .env      # already set to root/root locally
npm install
npm start                 # API on http://localhost:4000
```

The API uses: `DB_USER=root`, `DB_PASSWORD=root`, `DB_NAME=svl_erp` (see `.env.example`).

### Key endpoints
```
POST   /api/auth/login                 # -> { token, user }
GET    /api/tasks        / POST        # create with workflow + checklist
POST   /api/tasks/:id/advance          # auto-move to next stage
POST   /api/tasks/:id/approve          # MDO quality gate + scoring
POST   /api/tasks/:id/reject           # rework -> back to stage 0
POST   /api/tasks/:id/files            # upload (multer, version history)
GET    /api/users        / POST / bulk # RBAC management
GET    /api/notifications              /read-all
GET    /api/kras  /api/daily-updates   /api/audit
GET    /api/analytics/overview
```

---

## 🧠 Core engines

| Engine | Behaviour |
|--------|-----------|
| **Scoring** | `penalty = |weightage| × days_late` (e.g. -10 → -10, -20, -30…). Genuine reason approved ⇒ penalty waived. Quality adds +10/+5/0/-5. |
| **Workflow** | Auto-advances Employee A → B → C → **MDO Validation** → Closed. Reject ⇒ loops back to Employee A. |
| **Recurring** | Templates (`monthly:20`) auto-generate instances on schedule via `node-cron`. |
| **Notifications** | In-app + Email (SMTP) + WhatsApp + Voice (Exotel/Twilio/Knowlarity). |
| **TAT** | Reminders at 7/3/1 days + automatic escalation when overdue. |
| **AI** | Delay-risk prediction + natural-language assistant ("who has most overdue tasks?"). |

---

## 📦 Modules

Authentication & RBAC · Task Management · Workflow Automation · Recurring Tasks · Notification Engine · Scoring Engine · MDO Validation · KRA Management · Employee Performance · Daily Updates · Dashboard & Analytics · Reports (CSV/JSON/PDF) · Audit Trail · Admin Control Panel · AI Assistant.

© Shree Vasu Logistics Limited.
