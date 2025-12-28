# 📦 Database Schema & System Specific (FINAL)

Dokumen ini adalah **versi TERBARU & FINAL** berdasarkan diskusi terakhir.
Menjadi **kontrak implementasi mutlak** untuk:

* Mobile App (Flutter)
* Backend / Sync Layer
* AI Orchestration

---

# PART A — DATABASE SCHEMA

## 🎯 Design Principles

1. ❌ **No AI raw output storage**
2. ✅ **Only user-confirmed data persisted**
3. 📶 **Offline-first friendly**
4. 🔄 **Pseudo-transaction safe**
5. 🧾 **Audit via logs, not duplicated payloads**

---

## 🗄️ Tables Overview

| Table                       | Purpose              |
| --------------------------- | -------------------- |
| users                       | Supabase Auth        |
| orders                      | Order header         |
| order_items                 | Order detail         |
| sync_logs                   | Olsera sync audit    |
| local_sync_queue (optional) | Offline retry buffer |

---

## 👤 users

Managed by **Supabase Auth**

* Email + Password
* Tanpa role (sementara)

---

## 🧾 orders

```sql
orders (
  id                uuid PK,
  user_id           uuid FK → users.id,

  source_platform   enum('gofood','shopeefood'),
  platform_order_id varchar NULL,

  customer_name     varchar NULL,

  status enum(
    'pending',
    'waiting_driver',
    'driver_arrived',
    'completed',
    'cancelled',
    'failed_extraction'
  ),

  order_time        timestamp,

  subtotal          numeric,
  discount          numeric,
  discount_type enum(
    'restaurant_discount',
    'promo_subsidy',
    'voucher',
    'other',
    'none'
  ),
  total             numeric,

  notes             text NULL,

  olsera_order_id   varchar NULL,

  created_at        timestamp,
  updated_at        timestamp
)
```

### Notes

* `platform_order_id` **boleh null**
* `olsera_order_id` **null sampai sync sukses**
* ❌ Tidak menyimpan AI output

---

## 📦 order_items

```sql
order_items (
  id          uuid PK,
  order_id    uuid FK → orders.id,

  name        varchar,
  quantity    integer,
  unit_price  numeric NULL,
  notes       text NULL
)
```

---

## 🔄 sync_logs

```sql
sync_logs (
  id            uuid PK,
  order_id      uuid FK → orders.id,

  step enum(
    'create_order',
    'add_item',
    'update_status'
  ),

  request_payload   jsonb,
  response_payload  jsonb,

  success       boolean,
  error_message text NULL,

  created_at    timestamp
)
```

Digunakan untuk:

* Debug
* Retry
* Audit

---

## 📱 local_sync_queue (OPTIONAL)

Disimpan **di device (SQLite)**

```json
{
  "order_id": "uuid",
  "action": "create | update | retry",
  "retry_count": 0,
  "last_attempt": "timestamp"
}
```

---

# PART B — SYSTEM SPECIFIC DOCUMENT

## 🎯 System Goal

Membangun sistem **mobile offline-first** yang mampu:

* Ekstrak order dari screenshot GoFood / ShopeeFood
* User review & edit data
* Sync ke Olsera (multi-step)
* Aman dari partial failure

---

## 🧩 High Level Architecture

```
[Flutter App]
  ├─ Image Upload
  ├─ Local Storage
  ├─ Review Form
  ├─ Manual Sync / Pull Refresh

[AI Orchestrator]
  ├─ Vision LLM
  ├─ JSON Validator
  └─ Canonical Output v1

[Supabase]
  ├─ Auth
  ├─ orders
  ├─ order_items
  └─ sync_logs

[Olsera API]
  ├─ Create Order
  └─ Add Items
```

---

## 🤖 AI Processing Rules (STRICT)

AI **HANYA BOLEH**:

* OCR
* Ekstraksi struktur
* Mapping ke Canonical Output

AI **DILARANG**:

* Menghitung ulang harga
* Menormalisasi nama
* Mengisi asumsi

Jika tidak terlihat:

```
value = null
```

---

## 🔒 Canonical Output v1 (LOCKED)

```json
{
  "source_platform": "gofood | shopeefood",
  "order": {
    "platform_order_id": "string | null",
    "status": "pending | waiting_driver | driver_arrived | completed | cancelled"
  },
  "timestamps": {
    "order_time": "YYYY-MM-DDTHH:mm:ss"
  },
  "customer": {
    "name": "string | null"
  },
  "items": [
    {
      "name": "string",
      "quantity": 1,
      "unit_price": null,
      "notes": "string | null"
    }
  ],
  "pricing": {
    "subtotal": 0,
    "discount": 0,
    "discount_type": "restaurant_discount | promo_subsidy | voucher | other | none",
    "total": 0
  },
  "notes": {
    "order_note": "string | null"
  }
}
```

---

## 📝 Review & Submit Flow

1. Upload image
2. AI process
3. Popup review form
4. User edit
5. Save local
6. Sync manual

⚠️ **Tidak boleh auto-submit tanpa review**

---

## 🔄 Pseudo-Transaction Olsera

1. Create Order
2. Save `olsera_order_id`
3. Add items (loop)

Failure:

* Tidak rollback
* Log di `sync_logs`
* Bisa retry

---

## 📶 Offline Strategy

* Local-first storage
* Manual sync button
* Pull-to-refresh

Conflict:
**Last edit wins**

---

## 🔐 Security

* Supabase Auth
* RLS per user

---

## ❌ Non-Goals

* Inventory
* Auto-sync
* Multi-store

---

Dokumen ini adalah **FINAL BASELINE**.
Semua PRD, prompting AI, dan implementasi **WAJIB** mengacu ke sini.
