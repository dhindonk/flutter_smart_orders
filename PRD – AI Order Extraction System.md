# PRD – AI Order Extraction System

## 1. Document Control

* **Product Name**: AI Order Extraction System
* **Version**: v1.0 (Locked Scope)
* **Status**: Final – Ready for Development
* **Platform**: Mobile (Flutter)
* **Backend**: Supabase + AI Vision LLM + External POS API (Olsera)
* **Author Role**: Product Owner / Vibe Engineer

---

## 2. Background & Problem Statement

Restoran yang menerima pesanan dari platform pihak ketiga (GoFood & ShopeeFood) masih sangat bergantung pada input manual berdasarkan screenshot order. Proses ini:

* Lambat dan repetitif
* Rentan kesalahan manusia
* Tidak scalable untuk volume harian
* Bermasalah ketika koneksi internet tidak stabil

Sistem ini dibuat untuk **mengekstrak data order dari screenshot menggunakan AI**, lalu memberikan **alur verifikasi manual** sebelum data dikirim ke sistem POS.

---

## 3. Product Goals

### 3.1 Goals

* Mengurangi waktu input order
* Mengurangi kesalahan input manual
* Tetap aman walau AI tidak 100% akurat
* Mendukung offline-first workflow

### 3.2 Non-Goals (Out of Scope v1)

* Multi-user & role management
* Auto background sync
* Inventory real-time deduction
* Payment & reconciliation

---

## 4. User Profile

* **User Type**: Restaurant Owner / Admin
* **Auth**: Email & Password (Supabase)
* **Role**: Single role (no role management)
* **Usage Context**: Mobile, sering offline

---

## 5. Core Design Decisions (LOCKED)

### 5.1 Order Granularity

* **1 gambar = 1 order**
* **1 upload max 10 gambar = 10 order**

### 5.2 AI Responsibility

* AI **HANYA EKSTRAK** data
* AI **STRICT**, tidak mengira-ngira
* Jika data tidak terlihat → `null`
* Normalisasi dilakukan di aplikasi

### 5.3 Automation Level

* **Semi-automatic**
* Wajib review & edit sebelum submit

### 5.4 Currency Handling

* Currency selalu `IDR`
* Tidak disertakan di output AI

### 5.5 Platform Detection

* `source_platform = gofood | shopeefood`
* ShopeeFood memiliki `internal_order_id`
* GoFood tidak memiliki `internal_order_id`

---

## 6. High-Level Architecture

```
Flutter App
 ├─ Local Storage (Draft, Cache, Offline)
 ├─ AI Vision LLM (Image → JSON)
 ├─ Supabase (Auth, DB, Storage)
 └─ Olsera Open API
```

---

## 7. User Flow

### 7.1 Upload & Extraction

1. User memilih gambar (max 10)
2. Tekan tombol **Proses**
3. Loading (CircularProgressIndicator)
4. AI memproses setiap gambar

### 7.2 Review & Edit

1. Pop-up form muncul
2. Data sudah terisi otomatis
3. User bisa edit semua field
4. User simpan sebagai draft

### 7.3 Order Submission

1. User tekan **Submit Order**
2. Sistem melakukan pseudo-transaction
3. Status diperbarui

### 7.4 History & Sync

1. Order muncul di history
2. Status badge ditampilkan
3. Manual sync / pull-to-refresh

---

## 8. Order Lifecycle & Status

| Status      | Description       |
| ----------- | ----------------- |
| draft       | Belum disubmit    |
| processing  | Sedang sync       |
| synced      | Berhasil ke POS   |
| failed_sync | Gagal, bisa retry |

---

## 9. AI Canonical Output v1 (LOCKED)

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
      "unit_price": 0 | null,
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

## 10. Offline-First Strategy

* Semua draft disimpan lokal
* History disimpan di Supabase + cache lokal
* Edit & submit bisa tanpa internet
* Sinkronisasi manual

### Sync Methods

* Tombol **Sync**
* Pull-to-refresh

---

## 11. Pseudo-Transaction Strategy

Karena API POS tidak mendukung rollback:

1. Create order
2. Simpan `order_id`
3. Add items
4. Jika salah satu gagal:

   * Tandai `failed_sync`
   * Tidak retry otomatis

---

## 12. Local Product Storage

Digunakan untuk dropdown item saat edit:

```json
{
  "id": "p-001",
  "name": "Ayam Geprek",
  "price": 18000
}
```

* Hardcoded JSON
* Tidak tergantung internet

---

## 13. Security & Auth

* Supabase Auth
* Email & Password
* Token disimpan aman di device

---

## 14. Logging & Error Handling

* Log error AI extraction
* Log sync failure
* User-visible error message
* Retry manual only

---

## 15. Future Enhancements (v2+)

* Multi-user
* Role management
* Inventory sync
* Background sync
* Analytics & dashboard

---

## 16. Final Notes

Dokumen ini adalah **single source of truth**.

Perubahan besar hanya boleh dilakukan melalui:

* Versi baru (v2)
* Perubahan schema terkontrol

---

**END OF PRD**
