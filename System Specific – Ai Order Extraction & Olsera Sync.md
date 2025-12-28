# System Specific Document

## AI-based Order Extraction → Mobile App → Olsera Integration

Dokumen ini menjelaskan **spesifikasi teknis sistem** secara end-to-end berdasarkan PRD yang telah disepakati.
Dokumen ini menjadi **aturan mutlak** untuk backend, mobile app, dan AI orchestration layer.

---

## 1. 🎯 System Goal

Membangun sistem mobile **offline-first** yang mampu:

* Mengekstrak data order dari screenshot GoFood / ShopeeFood menggunakan AI Vision
* Menyediakan UI review & edit sebelum submit
* Mengirim order ke Olsera (multi-step API)
* Menyimpan history, retry, dan status sync secara aman

---

## 2. 🧩 High Level Architecture

```
[Mobile App (Flutter)]
   ├─ Image Upload (max 10)
   ├─ Local Storage (SQLite / Hive)
   ├─ AI Processing Request
   ├─ Review & Edit Form
   ├─ Manual Sync / Pull Refresh
   │
[AI Orchestrator]
   ├─ Vision LLM
   ├─ Strict JSON Validator
   └─ Canonical Output v1
   │
[Supabase]
   ├─ Auth (Email + Password)
   ├─ orders, order_items
   ├─ sync_logs
   │
[Olsera Open API]
   ├─ Create Order
   ├─ Add Item(s)
   └─ (future) Update Status / Payment
```

---

## 3. 📷 Image Upload Rules

* 1 gambar = 1 order
* 1 upload batch max 10 gambar
* Setiap gambar menghasilkan:

  * 1 row `orders`
  * 1+ row `order_images`

Jika AI gagal parse:

* Order tetap dibuat
* Status = `failed_extraction`
* User wajib edit manual

---

## 4. 🤖 AI Processing Specification

### 4.1 AI Scope (STRICT)

AI **HANYA BOLEH**:

* OCR
* Structural extraction
* Field mapping ke Canonical Output

AI **DILARANG**:

* Normalisasi harga
* Menghitung ulang total
* Mengubah nama item
* Menambah item yang tidak terlihat

Jika data tidak terlihat:

```
value = null
```

---

### 4.2 Canonical Output (LOCKED)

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

## 5. 📝 Review & Edit Flow (Mobile)

### 5.1 Flow

1. User upload image(s)
2. AI processing → CircularProgressIndicator
3. Result parsed & validated
4. **Popup Review Form muncul**
5. User boleh edit:

   * Customer name
   * Items (name, qty, price)
   * Notes
6. Submit Order

⚠️ **Submit tidak boleh auto tanpa review**

---

## 6. 🔄 Pseudo Transaction Olsera

Karena Olsera tidak menyediakan rollback:

### 6.1 Sync Steps

1. Create Order
2. Save `olsera_order_id`
3. Add Item(s)

   * Jika qty beda → loop API

### 6.2 Failure Handling

| Step                    | Result  | Action        |
| ----------------------- | ------- | ------------- |
| Create Order gagal      | stop    | log + retry   |
| Add Item sebagian gagal | partial | simpan log    |
| Semua sukses            | synced  | update status |

Semua request & response:

```
sync_logs
```

---

## 7. 📶 Offline-first Strategy

### 7.1 Local First

* Semua order & item disimpan lokal dulu
* Supabase hanya mirror

### 7.2 Sync Strategy

* Tombol manual sync
* Pull-to-refresh
* Idempotent retry

Conflict:

* **Last client edit wins**

---

## 8. 🏷️ Order Status State Machine

```
pending
  ↓
waiting_driver
  ↓
driver_arrived
  ↓
completed

(cancelled bisa dari state mana saja)
```

Mapping ke Olsera dilakukan terpisah.

---

## 9. 🔐 Security & Auth

* Supabase Email + Password
* Tanpa role (sementara)
* RLS: user hanya akses data milik sendiri

---

## 10. ⚠️ Non-Goals

* Tidak real-time sync otomatis
* Tidak multi-store
* Tidak inventory management

---
Dokumen ini bersifat **FINAL** dan menjadi dasar semua implementasi & AI prompting.
