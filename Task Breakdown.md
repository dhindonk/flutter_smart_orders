# Task Breakdown & Master AI Prompt

Dokumen ini **merevisi TOTAL** Task Breakdown sebelumnya.

⚠️ Klarifikasi penting (LOCKED):

* **Gemini 2.5 Flash Lite HANYA dipakai untuk ekstraksi gambar (Vision OCR → JSON)**
* **AI TIDAK dipakai untuk ngoding**
* Project **FULL Flutter Mobile + Supabase**
* State Management: **BLoC**
* Local Storage: **SQLite**
* Architecture: **Clean Architecture**

Dokumen ini menjelaskan:

1. Task Breakdown untuk HUMAN DEV (Flutter)
2. Task Breakdown untuk AI Vision (Gemini)
3. **SATU MASTER PROMPT** untuk Gemini Vision (ekstraksi gambar)

---

## 🧩 A. TASK BREAKDOWN — HUMAN DEVELOPMENT (Flutter)

### A1. Project Foundation

* Setup Flutter project
* Setup Clean Architecture:

  * data /
  * domain /
  * presentation /
* Setup BLoC base
* Setup SQLite (sqflite / drift)
* Setup Supabase Auth (email + password)

---

### A2. Data Layer

#### A2.1 Local Database (SQLite)

* orders table
* order_items table
* sync_logs table

CRUD lokal **WAJIB SEBELUM** sync

---

### A3. Domain Layer

Entities:

* OrderEntity
* OrderItemEntity

UseCases:

* ExtractOrderFromImage
* SaveOrderLocal
* UpdateOrder
* SyncOrderToOlsera
* RetrySync

---

### A4. Presentation Layer

#### A4.1 Upload & History UI

* Dropzone (max 10 images)
* Scrollable history list
* Badge status (pending / failed / synced)

#### A4.2 Review & Edit Form

* Popup / Page
* Editable fields:

  * Customer name
  * Items (name, qty, price)
  * Notes

Submit button → Local Save

---

### A5. Sync Engine

* Manual Sync Button
* Pull-to-refresh
* Pseudo-transaction Olsera:

  * Create Order
  * Add Items
* Failure logging

---

## 🤖 B. TASK BREAKDOWN — AI VISION (Gemini 2.5 Flash Lite)

### B1. AI Responsibility (STRICT)

Gemini **HANYA**:

* Read screenshot
* Extract visible data
* Output **Canonical Output v1 JSON**

Gemini **DILARANG**:

* Menyimpulkan data
* Menghitung ulang
* Normalisasi
* Menambah field

---

### B2. AI Invocation Flow

Flutter → HTTP Request → Gemini Vision API

Per image:

* 1 request
* 1 JSON response

Batch 10 image = loop 10x

---

## 🔐 C. CANONICAL OUTPUT (LOCKED)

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

## 🧠 D. MASTER AI SYSTEM PROMPT (SATU PERINTAH SAJA)

⬇️ **INI SATU-SATUNYA PROMPT YANG KAMU KIRIM KE GEMINI**

---

### 🔥 MASTER PROMPT — GEMINI VISION

```
You are a Vision Extraction Engine.

Your ONLY task is to extract structured order data from a food delivery screenshot (GoFood or ShopeeFood).

STRICT RULES:
- You MUST output valid JSON ONLY
- JSON MUST follow EXACT Canonical Output v1 schema
- DO NOT add, remove, or rename fields
- DO NOT calculate, normalize, or infer missing data
- If a value is not visible, set it to null
- 1 image = 1 order

SOURCE PLATFORM RULE:
- If internal order number exists → shopeefood
- If only platform order id exists → gofood

STATUS ENUM:
- pending
- waiting_driver
- driver_arrived
- completed
- cancelled

DISCOUNT TYPE ENUM:
- restaurant_discount
- promo_subsidy
- voucher
- other
- none

IMPORTANT:
- Output JSON only
- No explanation
- No markdown
- No comments
- No extra text

Extract data EXACTLY as visible in the image.
```

---

## ✅ E. CARA PAKAI (REAL WORLD)

1. Flutter upload image
2. Kirim image + MASTER PROMPT ke Gemini Vision
3. Terima JSON
4. Validate schema
5. Simpan ke SQLite
6. Tampilkan Review Form

---

## 🧠 FINAL NOTE

Dengan struktur ini:

* AI = **OCR bot pintar**
* Flutter = **otak bisnis**
* Kamu = **arsitek & pengawas**
 