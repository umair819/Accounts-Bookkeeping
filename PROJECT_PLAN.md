# 📊 Accounts & Bookkeeping Software (Pakistan / Urdu)
**Project Status:** 🔴 Not Started  
**Priority:** ⭐⭐⭐⭐⭐ Very High  
**Target Market:** Small businesses, freelancers, traders, shopkeepers in Pakistan  
**Tech Stack (Planned):** Python (Flask) + SQLite + HTML/CSS/JS + Electron

---

## 📋 Project Overview

QuickBooks, Xero aur FreshBooks — yeh sab expensive aur complex hain.
Pakistan ke chhote business owners ko chahiye:
- Simple Urdu/English interface
- Double-entry bookkeeping without the confusion
- FBR-compatible tax support (Sales Tax, Income Tax)
- WhatsApp pe reports share karo
- Completely offline kaam kare

Yeh ek **recurring SaaS** bhi ban sakta hai aur ek **one-time desktop license** bhi.

---

## ✅ Features To Develop (Kya Banana Hai)

### 1. 🔐 Login & Company Setup
- [ ] Admin login
- [ ] Company profile setup (name, NTN, STRN, address, logo)
- [ ] Multiple company support (accountant ke liye)
- [ ] Financial year setting (July-June for Pakistan)
- [ ] Currency: PKR default

### 2. 📒 Chart of Accounts (Khata Book)
- [ ] Pre-built chart of accounts (Pakistan standard)
- [ ] Account categories: Assets, Liabilities, Equity, Income, Expenses
- [ ] Add custom accounts
- [ ] Account groups and sub-accounts
- [ ] Account balance view

### 3. 📝 Journal Entries (Roznama / Vouchers)
- [ ] Cash Payment Voucher (CPV)
- [ ] Cash Receipt Voucher (CRV)
- [ ] Bank Payment Voucher (BPV)
- [ ] Bank Receipt Voucher (BRV)
- [ ] Journal Voucher (JV) — debit/credit entries
- [ ] Voucher numbering (auto + manual)
- [ ] Voucher print karo

### 4. 🧾 Invoicing (Sales Invoice)
- [ ] Create sales invoice (customer name, items, qty, rate, total)
- [ ] GST/tax line on invoice
- [ ] Invoice numbering
- [ ] Invoice print (A4 + thermal)
- [ ] Send invoice via WhatsApp / Email
- [ ] Invoice status: Draft, Sent, Paid, Overdue
- [ ] Invoice aging report

### 5. 🛍️ Purchase Management
- [ ] Purchase bill entry (vendor, items, amount)
- [ ] Vendor payment recording
- [ ] Purchase return entry
- [ ] Vendor ledger / outstanding

### 6. 👥 Customers & Vendors Ledger
- [ ] Customer list (name, phone, email, address, NTN)
- [ ] Customer account balance
- [ ] Customer statement (all transactions)
- [ ] Vendor list same as above
- [ ] Aging analysis (0-30, 31-60, 61-90 days)
- [ ] Send statement via WhatsApp

### 7. 🏦 Bank & Cash Management
- [ ] Multiple bank accounts
- [ ] Cash account
- [ ] Bank reconciliation
- [ ] Bank deposit / withdrawal entries
- [ ] Petty cash management

### 8. 💸 Expenses Tracking
- [ ] Daily expense entry
- [ ] Expense categories (Rent, Salaries, Utilities, Transport, etc.)
- [ ] Recurring expenses (monthly rent auto-entry)
- [ ] Expense reports

### 9. 💰 Payroll (Basic)
- [ ] Employee list with basic salary
- [ ] Monthly payroll processing
- [ ] Salary slip print karo
- [ ] Salary payment entry (auto ledger update)
- [ ] EOBI / PESSI deduction (optional)

### 10. 🧮 Tax Management (FBR Compliant)
- [ ] Sales Tax (17% GST) calculation
- [ ] Sales Tax return data (monthly)
- [ ] Withholding Tax (WHT) tracking
- [ ] Income Tax estimate
- [ ] FBR IRIS report export (CSV/Excel)

### 11. 📊 Financial Reports
- [ ] Trial Balance
- [ ] Profit & Loss Statement (Income Statement)
- [ ] Balance Sheet
- [ ] Cash Flow Statement
- [ ] Day Book (daily transactions)
- [ ] General Ledger
- [ ] Customer / Vendor ledger
- [ ] Sales Register
- [ ] Purchase Register
- [ ] Expense Report
- [ ] All reports exportable to PDF/Excel

### 12. 📱 WhatsApp Integration
- [ ] Send invoice to customer via WhatsApp
- [ ] Send statement to customer via WhatsApp
- [ ] Daily summary to owner
- [ ] Payment reminders to customers
- [ ] Monthly P&L summary to owner

### 13. 🔄 Data Management
- [ ] Excel/CSV import for opening balances
- [ ] Excel export for all reports
- [ ] Database backup (auto + manual)
- [ ] Restore from backup

### 14. ⚙️ Settings
- [ ] Company details
- [ ] Tax rates setup
- [ ] Invoice templates
- [ ] Financial year management
- [ ] User roles (Admin, Accountant, View-only)

### 15. 🔒 Licensing
- [ ] 30-day trial
- [ ] License key per company
- [ ] SaaS version (monthly subscription)

---

## 🛠️ Tech Stack Details

| Layer | Technology |
|-------|-----------|
| Backend | Python + Flask |
| Database | SQLite (desktop) / PostgreSQL (SaaS) |
| Frontend | HTML + CSS + JS |
| Packaging | Electron + PyInstaller |
| Reports | PDF generation + Excel export |
| WhatsApp | Baileys Node.js |

---

## 📁 Planned Folder Structure

```
Accounts-Bookkeeping/
├── app.py                    # Flask backend
├── database.py               # All DB models
├── db_config.json
├── frontend/
│   ├── index.html            # Dashboard
│   ├── chart_of_accounts.html
│   ├── vouchers.html         # Journal entries
│   ├── invoices.html         # Sales invoices
│   ├── purchases.html
│   ├── customers.html
│   ├── vendors.html
│   ├── bank.html             # Bank & cash
│   ├── payroll.html
│   ├── tax.html
│   ├── reports.html
│   └── settings.html
├── reports/
│   ├── trial_balance.py
│   ├── profit_loss.py
│   └── balance_sheet.py
├── whatsapp/
│   └── wa-server.js
├── generate_license_key.py
├── 1. Start_App.bat
└── PROJECT_PLAN.md
```

---

## 💰 Monetization Plan

| Plan | Price | Features |
|------|-------|----------|
| Trial | Free (30 days) | All features, 1 company |
| Single Company | Rs. 8,000 - 12,000 | One-time license |
| Accountant Pack | Rs. 20,000 - 30,000 | Unlimited companies |
| SaaS Monthly | Rs. 500 - 1,500/month | Cloud version |
| Annual SaaS | Rs. 5,000 - 15,000/year | Best value |

---

## 🎯 Development Phases

| Phase | Tasks | Status |
|-------|-------|--------|
| Phase 1 | Company setup + Chart of Accounts + Vouchers | 🔴 Not Started |
| Phase 2 | Customers + Vendors + Ledgers | 🔴 Not Started |
| Phase 3 | Invoicing + Purchase management | 🔴 Not Started |
| Phase 4 | Bank reconciliation + Payroll | 🔴 Not Started |
| Phase 5 | Financial reports (TB, P&L, BS) | 🔴 Not Started |
| Phase 6 | Tax module + FBR compliance | 🔴 Not Started |
| Phase 7 | WhatsApp + Licensing + Packaging | 🔴 Not Started |

---

## 📝 Notes & Ideas

- Naam rakhein: **HisaabPro** ya **KhataBook Pro** ya **PakAccounts**
- Urdu interface toggle — bahut bada differentiator hoga
- FBR compliance = accountants recommend karenge apne clients ko
- SaaS version mein online backup automatic ho ga
- Target accountants as resellers — unhe commission do (20-30%)

---

## 🔐 Final Phase: Security & Licensing System (Launch Se Pehle Lazim)

> **Is phase ko complete kiye baghair software sell nahi karna!**
> **Note:** School-App jaisi same Python architecture — same `license_manager.py` reuse karo.

### Steps:

#### Step 1 — PC ID Generation (Python)
- [ ] `license_manager.py` — `MachineGuid` → SHA256 (same as School-App)
- [ ] Multiple company support → same PC ID par multiple company licenses

#### Step 2 — Trial (Server-Side, 30 days)
- [ ] 30-day trial (Accounts software ke liye zyada time chahiye evaluate karne ke liye)
- [ ] Server pe register — file nahi
- [ ] "Trial — X days remaining"

#### Step 3 — License Activation
- [ ] `XXXX-XXXX-XXXX-XXXX` key (per company ya accountant pack)
- [ ] `POST /activate` → `{key, pc_id, company_count}` → encrypted save

#### Step 4 — SaaS vs Desktop
- [ ] Desktop: PC ID based license (same system)
- [ ] SaaS: Username/password login → server side session (no PC binding needed)

#### Step 5 — Startup Validation
- [ ] PC ID verify + expiry + 3-din online check
- [ ] 7-din offline grace (accountants power cuts mein bhi kaam karte hain)

#### Step 6 — Deactivation + Lock
#### Step 7 — Code Protection (PyArmor + PyInstaller)
#### Step 8 — Admin License Panel

### Phase Table:
| Phase | Tasks | Status |
|-------|-------|--------|
| Phase 8 | PC ID + Trial (30-day, server) | 🔴 Not Started |
| Phase 8 | License activation (desktop) | 🔴 Not Started |
| Phase 8 | SaaS auth system | 🔴 Not Started |
| Phase 8 | Startup validation | 🔴 Not Started |
| Phase 8 | Deactivation + lock | 🔴 Not Started |
| Phase 8 | Admin license panel | 🔴 Not Started |
| Phase 8 | PyArmor + PyInstaller build | 🔴 Not Started |
