# Skenario API Testing

Seluruh baris berikut merupakan rancangan pengujian. Kolom Actual Result dan Status
tetap `Not Executed` karena belum ada pengujian aktual.

| Test Case ID | Skenario | Test Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| API-001 | Valid Request | Kirim data lengkap dan JWT/idempotency key valid | `201` dan status `SUBMITTED` | Not Executed | Not Executed |
| API-002 | Missing required field | Hapus `customer_id` | `422` dengan detail field | Not Executed | Not Executed |
| API-003 | Invalid data type | Kirim `loan_amount` sebagai string | `400` atau `422` | Not Executed | Not Executed |
| API-004 | Invalid token | Kirim JWT expired atau malformed | `401 UNAUTHORIZED` | Not Executed | Not Executed |
| API-005 | Unauthorized access | Akses application milik Customer lain | `403 FORBIDDEN` | Not Executed | Not Executed |
| API-006 | Duplicate submission | Ulangi payload dan idempotency key yang sama | Tidak membuat duplikat; mengembalikan hasil asli atau `409` | Not Executed | Not Executed |
| API-007 | Invalid loan amount | Kirim nol, negatif, atau melampaui limit | `422` | Not Executed | Not Executed |
| API-008 | Invalid tenor | Kirim tenor tidak didukung atau bukan integer | `422` | Not Executed | Not Executed |
| API-009 | Application not found | Query application ID acak | `404 NOT_FOUND` | Not Executed | Not Executed |
| API-010 | Pagination | Uji page, size, dan boundary | Metadata pagination valid; nilai invalid ditolak | Not Executed | Not Executed |
| API-011 | Invalid approval status | Kirim decision approval tidak dikenal | `400` atau `422` | Not Executed | Not Executed |
| API-012 | Disbursement without approval | Kirim pencairan sebelum approval | `409` atau `422`, tanpa pemanggilan Core Banking | Not Executed | Not Executed |
