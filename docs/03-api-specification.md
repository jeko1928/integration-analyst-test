# API Specification

## Dasar Kontrak

- Protocol: HTTPS REST
- Format: `application/json`
- Versi API: `v1`
- Customer Authentication: Bearer JWT
- Core Banking Authentication: [ASUMSI] OAuth2 client credentials atau mekanisme terkonfirmasi
- Format tanggal: ISO 8601
- Base URL: [ASUMSI] `https://api.example.test`

Dummy data dan placeholder endpoint tidak boleh digunakan pada environment produksi.

## Header Umum

| Header | Required | Penjelasan |
|---|---:|---|
| Authorization | Ya | Bearer JWT atau service credential |
| Accept | Tidak | `application/json` |
| Content-Type | Untuk Request body | `application/json` |
| Idempotency-Key | Submit aplikasi, approval, dan pencairan | UUID yang stabil untuk mencegah duplikasi |
| X-Trace-ID | Tidak | Trace/correlation ID; server dapat membuat bila tidak ada |

## 1. Submit Loan Application

| Item | Definisi |
|---|---|
| Method dan URL | `POST /api/v1/loans/applications` |
| Description | Membuat pengajuan pinjaman |
| Authentication | Bearer JWT |
| Path Parameter | Tidak ada |
| Query Parameter | Tidak ada |
| Success | `201 Created`; `202 Accepted` bila assessment diproses asynchronous |
| Error | `400`, `401`, `409`, `422`, `500`, `502`, `503`, `504` |

Request fields meliputi `customer_id`, `loan_amount`, `tenor_months`,
`destination_account`, optional `purpose`, dan optional `channel_reference`.

```json
{
  "customer_id": "CUST-10001",
  "loan_amount": 25000000,
  "tenor_months": 12,
  "destination_account": "1234567890",
  "purpose": "WORKING_CAPITAL",
  "channel_reference": "MOBILE-REF-001"
}
```

Response sukses:

```json
{
  "success": true,
  "data": {
    "application_id": "LA-20261211-0001",
    "status": "SUBMITTED",
    "customer_id": "CUST-10001",
    "loan_amount": 25000000,
    "tenor_months": 12,
    "destination_account": "1234567890",
    "created_at": "2026-12-11T10:00:00+07:00"
  }
}
```

## 2. Get Loan Application Detail

| Item | Definisi |
|---|---|
| Method dan URL | `GET /api/v1/loans/applications/{application_id}` |
| Description | Mengambil detail satu pengajuan |
| Authentication | Bearer JWT dan resource authorization |
| Path Parameter | `application_id` |
| Success | `200 OK` |
| Error | `401`, `403`, `404`, `500`, `503` |

## 3. Get Loan Application List

| Item | Definisi |
|---|---|
| Method dan URL | `GET /api/v1/loans/applications` |
| Description | Mengambil daftar pengajuan yang dapat diakses caller |
| Authentication | Bearer JWT |
| Query | `page`, `size`, `status`, `created_from`, `created_to` |
| Success | `200 OK` |
| Error | `400`, `401`, `403`, `500`, `503` |

Response menggunakan array `data` dan objek `pagination`:

```json
{
  "success": true,
  "data": [],
  "pagination": {
    "page": 1,
    "size": 20,
    "total_items": 0,
    "total_pages": 0
  }
}
```

## 4. Submit Loan Approval

| Item | Definisi |
|---|---|
| Method dan URL | `POST /api/v1/loans/applications/{application_id}/approval` |
| Description | Mencatat keputusan approval |
| Authentication | Bearer JWT dengan approval role |
| Path Parameter | `application_id` |
| Success | `200 OK` |
| Error | `400`, `401`, `403`, `404`, `409`, `422`, `500`, `503` |

```json
{
  "decision": "APPROVED",
  "approved_amount": 25000000,
  "approved_tenor_months": 12,
  "reason": "Credit assessment passed",
  "approved_at": "2026-12-11T10:30:00+07:00"
}
```

Keputusan final tidak boleh diubah setelah pencairan dimulai. Untuk `APPROVED`,
`approved_amount` dan `approved_tenor_months` wajib; untuk `REJECTED`, reason wajib.

## 5. Submit Loan Disbursement

| Item | Definisi |
|---|---|
| Method dan URL | `POST /api/v1/core-banking/disbursements` |
| Description | Mengirim instruksi pencairan ke Core Banking |
| Authentication | Service-to-service |
| Success | `201 Created` atau `202 Accepted` bila status belum diketahui |
| Error | `400`, `401`, `403`, `404`, `409`, `422`, `500`, `502`, `503`, `504` |

Request wajib menggunakan `Idempotency-Key`, `application_id`, dan `external_reference`.

## 6. Get Loan Disbursement Status

| Item | Definisi |
|---|---|
| Method dan URL | `GET /api/v1/core-banking/disbursements/{transaction_id}` |
| Description | Mengambil status pencairan Core Banking |
| Authentication | Service-to-service |
| Path Parameter | `transaction_id` |
| Success | `200 OK` |
| Error | `401`, `403`, `404`, `500`, `502`, `503`, `504` |

## Aturan Umum

- Loan amount, tenor, account, dan Customer wajib divalidasi.
- Duplicate key yang sama dengan payload berbeda harus menghasilkan `409`.
- Timeout bukan bukti keberhasilan atau kegagalan transaksi.
- Semua error menggunakan standar pada [Error Handling](../testing/error-handling-scenarios.md).
