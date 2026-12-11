# Skenario System Integration Testing

Seluruh Test Case belum dieksekusi dan tidak memiliki bukti Pass/Fail aktual.

| Test Case ID | Skenario | Test Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| SIT-001 | Backend mengirim Request ke Core Banking | Kirim aplikasi yang sudah approved lalu inspeksi payload Integration Service | Endpoint, header, field mapping, dan idempotency key benar | Not Executed | Not Executed |
| SIT-002 | Core Banking mengembalikan sukses | Mock `201` beserta transaction ID | Status internal menjadi `DISBURSED` | Not Executed | Not Executed |
| SIT-003 | Core Banking mengembalikan gagal final | Mock response gagal definitif | Status menjadi `DISBURSEMENT_FAILED` tanpa retry blind | Not Executed | Not Executed |
| SIT-004 | Core Banking tidak merespons | Delay response melewati timeout | Status `DISBURSEMENT_PENDING`; reconciliation dijadwalkan | Not Executed | Not Executed |
| SIT-005 | Network failure | Hentikan koneksi menuju Core Banking | Error transient ditangani; tidak ada duplicate transaction | Not Executed | Not Executed |
| SIT-006 | Data Mapping tidak sesuai | Kirim field atau enum yang tidak sesuai kontrak | Transformasi ditolak atau dipetakan sesuai error handling | Not Executed | Not Executed |
| SIT-007 | Duplicate transaction | Ulangi idempotency key dan external reference | Hanya satu transaksi; hasil awal dikembalikan | Not Executed | Not Executed |
| SIT-008 | Status transaksi tidak sinkron | Buat perbedaan status internal dan provider | Reconciliation mendeteksi serta menyelesaikan atau mengeksekalasi | Not Executed | Not Executed |
| SIT-009 | Invalid customer | Submit Customer unknown atau unauthorized | `403` atau `422`; tidak ada downstream transaction | Not Executed | Not Executed |
| SIT-010 | Invalid bank account | Kirim rekening tujuan tidak valid | `422` dan tidak ada transaksi pencairan | Not Executed | Not Executed |
| SIT-011 | Invalid transaction ID | Query transaction ID acak | `404 NOT_FOUND` | Not Executed | Not Executed |
| SIT-012 | Invalid approval status | Kirim decision approval tidak valid | `400` atau `422`; status tidak berubah | Not Executed | Not Executed |
| SIT-013 | Pencairan tanpa approval | Kirim pencairan tanpa approval valid | `409` atau `422`; Core Banking tidak dipanggil | Not Executed | Not Executed |
| SIT-014 | Status reconciliation belum final | Provider tetap PENDING melewati reconciliation window | Record tetap pending dan dieskalasi untuk manual review | Not Executed | Not Executed |
