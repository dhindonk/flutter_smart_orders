# Database Schema – Supabase (Offline-first AI Order Extraction)

Dokumen ini menjelaskan struktur database utama yang digunakan untuk:

* Menyimpan hasil ekstraksi AI
* Mendukung offline-first mobile app
* Menyediakan history, edit, dan manual sync
* Menyimpan status integrasi dengan Olsera

---

## 🧱 Core Design Principles

* **Append-only history** → tidak menghapus data order
* **AI output ≠ Olsera payload** (canonical JSON terpisah)
* **Offline-first** → semua data penting ada lokal & Supabase
* **Idempotent sync** → aman untuk retry

---

## 🗂️ Tables Overview

1. users (Supabase Auth)
2. orders
3. order_items
5. sync_logs
6. product_cache (offline dropdown)

---

## 📄 DBML Schema

```dbml
Table users {
  id uuid [pk]
  email varchar
  created_at timestamp
}

Table orders {
  id uuid [pk]
  user_id uuid [ref: > users.id]

  source_platform varchar // gofood | shopeefood | grabfood | manual
  platform_order_id varchar [null]

  status varchar // pending | waiting_driver | driver_arrived | completed | cancelled

  order_time timestamp

  customer_name varchar [null]

  subtotal numeric
  discount numeric
  discount_type varchar // restaurant_discount | promo_subsidy | voucher | other | none
  total numeric

  order_note text [null]

  olsera_order_id bigint [null]
  olsera_sync_status varchar // not_synced | partial | synced | failed

  is_edited boolean

  created_at timestamp
  updated_at timestamp
}

Table order_items {
  id uuid [pk]
  order_id uuid [ref: > orders.id]

  name varchar
  quantity int
  unit_price numeric [null]
  notes text [null]
}

Table sync_logs {
  id uuid [pk]
  order_id uuid [ref: > orders.id]

  step varchar // create_order | add_items | update_status | payment
  request_payload jsonb
  response_payload jsonb

  success boolean
  error_message text [null]

  created_at timestamp
}

Table product_cache {
  id uuid [pk]
  name varchar
  price numeric
  created_at timestamp
}
```

---

## 🔄 Data Flow Mapping

AI Output → orders.ai_raw_output

User Edit Form → orders + order_items

Create Order Olsera → orders.olsera_order_id

Add Items Olsera → sync_logs

---

## 📶 Offline Strategy

* orders + order_items disimpan lokal (SQLite)
* Sync manual / pull-to-refresh
* Conflict resolution = last edit wins (client)

---

## 🔐 Security Notes

* Supabase RLS: user hanya bisa akses data miliknya
* Tidak ada multi-role (sementara)

---
  