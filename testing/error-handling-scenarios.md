# Standar Error Handling

## Format Response

```json
{
  "success": false,
  "error": {
    "code": "INVALID_REQUEST",
    "message": "Request validation failed",
    "details": [],
    "timestamp": "2026-12-11T10:00:00+07:00",
    "trace_id": "TRACE-123456"
  }
}
```

## Pemetaan HTTP Status

| Status | Contoh Code | Makna | Penanganan |
|---|---|---|---|
| 400 | `INVALID_REQUEST` | JSON atau schema tidak valid | Perbaiki request; kembalikan detail field |
| 401 | `UNAUTHORIZED` | JWT/service credential tidak valid | Perlu Authentication ulang |
| 403 | `FORBIDDEN` | Identity valid tetapi tanpa Authorization | Jangan retry dengan hak yang sama |
| 404 | `NOT_FOUND` | Resource tidak ditemukan | Gunakan pesan generik |
| 409 | `CONFLICT` | Duplicate atau state bertentangan | Kembalikan hasil asli atau reject payload berbeda |
| 422 | `BUSINESS_VALIDATION_FAILED` | Schema valid tetapi business validation gagal | Kembalikan field-level details |
| 500 | `INTERNAL_ERROR` | Kesalahan internal tidak terduga | Retry hanya bila operasi aman |
| 502 | `UPSTREAM_BAD_RESPONSE` | Response provider tidak valid | Periksa kontrak provider; circuit breaker dapat terbuka |
| 503 | `SERVICE_UNAVAILABLE` | Dependency atau kapasitas tidak tersedia | Retry dengan backoff untuk operasi aman |
| 504 | `TIMEOUT` | Operation melewati deadline | Tidak melakukan retry blind; jalankan reconciliation |

HTTP `202` dapat digunakan untuk transaksi yang diterima tetapi hasilnya masih pending.
`202` bukan bukti bahwa pencairan berhasil.

## Timeout, Retry, dan Circuit Breaker

- Terapkan connection timeout dan response timeout.
- Timeout tidak membuktikan sukses atau kegagalan.
- Retry menggunakan exponential backoff dan jitter.
- Batasi retry dan total waktu.
- Jangan retry pencairan secara blind.
- Circuit breaker terbuka pada sustained failure threshold.
- Setelah recovery interval, gunakan half-open dengan probe terbatas.

## Idempotency

- Wajib untuk submit aplikasi, approval, dan pencairan.
- Simpan key, request digest, result, dan expiry.
- Key sama dengan payload sama mengembalikan hasil lama.
- Key sama dengan payload berbeda menghasilkan `409`.
