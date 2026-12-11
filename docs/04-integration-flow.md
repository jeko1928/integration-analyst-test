# System Integration Design

## Integration Architecture

Mobile Application mengirim Request melalui HTTPS ke Backend. Backend memvalidasi,
memanggil credit assessment dan approval, lalu mengirim instruksi pencairan melalui
Integration/Service Layer ke Core Banking.

```mermaid
sequenceDiagram
  autonumber
  participant M as Mobile Application
  participant B as Backend Service
  participant C as Credit Assessment
  participant A as Approval Service
  participant I as Integration Service
  participant K as Core Banking
  participant R as Reconciliation Worker

  M->>B: POST loan application
  B->>B: Validasi dan idempotency
  B->>C: Kirim credit assessment
  C-->>B: Score dan keputusan
  B->>A: Kirim aplikasi untuk approval
  A-->>B: APPROVED
  B->>I: Kirim instruksi pencairan
  I->>I: Transformasi dan Authentication
  I->>K: POST disbursement
  alt Core Banking sukses
    K-->>I: 201 dan transaction_id
    I-->>B: COMPLETED
    B-->>M: Status DISBURSED
  else Core Banking gagal final
    K-->>I: 422 dan rejection code
    I-->>B: FAILED
    B-->>M: Status DISBURSEMENT_FAILED
  else Timeout atau hasil unknown
    I--xK: Tidak ada Response sebelum timeout
    I-->>B: DISBURSEMENT_PENDING
    B-->>M: 202 dan reconciliation pending
    R->>I: Query berdasarkan external_reference
    I->>K: GET disbursement status
    K-->>I: COMPLETED, FAILED, atau PENDING
  end
```

## Request dan Response Flow

1. Mobile mengirim JSON dan Bearer JWT.
2. Backend memvalidasi schema, authorization, dan business rule.
3. Backend melakukan credit assessment dan approval.
4. Integration Service melakukan mapping ke Core Banking contract.
5. Core Banking mengembalikan hasil final atau status pending.
6. Backend memperbarui application status dan mengembalikan Response.

## Synchronous dan Asynchronous

| Interaksi | Pola | Dasar |
|---|---|---|
| Mobile ke Backend | Synchronous REST | Respons validasi dan submit dapat langsung diberikan |
| Backend ke Credit Assessment | [ASUMSI] Synchronous atau asynchronous | Kontrak aktual belum dikonfirmasi |
| Backend ke Approval | [ASUMSI] Synchronous atau workflow callback | Approval dapat melibatkan manusia |
| Integration ke Core Banking | Synchronous dengan reconciliation | Hasil dapat belum diketahui setelah timeout |
| Reconciliation Worker | Asynchronous | Memeriksa transaksi pending secara terjadwal |

## API Contract

- OpenAPI 3.1 merupakan kontrak untuk Customer-facing API.
- Core Banking contract terpisah harus dikonfirmasi dan diwajibkan pada implementasi.
- Contract test wajib mencakup schema, Authentication, HTTP status, dan mapping.
- Perubahan backward-incompatible memerlukan versi API baru.

## Data Transformation

Integration Service memetakan nama backend ke Core Banking, mengonversi currency unit,
menormalisasi account identifier, memformat timestamp, dan menolak field yang tidak dapat
dipetakan. Detail tersedia pada [Data Mapping](05-data-mapping.md).

## Authentication dan Authorization

- Customer API menggunakan Bearer JWT.
- Approval endpoint memerlukan approval role.
- Core Banking [ASUMSI] menggunakan OAuth2 client credentials atau mutual TLS.
- Secret dan credential disimpan pada secret manager, bukan source repository.
- Account atau application milik Customer lain tidak boleh diakses.

## Timeout Handling

| Operasi | Proposed Timeout |
|---|---:|
| Credit assessment | 5 detik [ASUMSI] |
| Core Banking disbursement | 8 detik [ASUMSI] |
| Core Banking status query | 5 detik [ASUMSI] |

Nilai timeout harus dikonfirmasi melalui load test dan kontrak provider.

## Retry Mechanism

- Retry hanya untuk kegagalan transient yang aman diulang.
- Gunakan exponential backoff dan jitter.
- Batasi jumlah retry serta total waktu operasi.
- Tidak melakukan retry blind terhadap pencairan yang hasilnya belum diketahui.
- Gunakan status query atau reconciliation sebagai mekanisme pemulihan.

## Circuit Breaker

- Buka circuit breaker setelah sustained failure threshold terlampaui.
- Kembalikan `503` atau `502` tanpa menambah beban ke provider.
- Masuk half-open setelah recovery interval dan batasi probe request.

## Idempotency

- Wajibkan `Idempotency-Key` untuk submit aplikasi, approval, dan pencairan.
- Simpan key, request digest, hasil, dan expiry.
- Key yang sama dengan payload sama mengembalikan hasil semula.
- Key yang sama dengan payload berbeda menghasilkan `409`.

## Transaction Logging

Log memuat trace ID, application ID, transaction ID, external reference, source/target,
timestamp, status, dan masked account. Jangan mencatat password, JWT, access token,
atau informasi pribadi yang tidak diperlukan.

## Reconciliation Process

1. Simpan `DISBURSEMENT_PENDING`, trace ID, dan external reference.
2. Jadwalkan status query dalam periode dan jumlah retry terbatas.
3. Bandingkan status provider dan status internal.
4. Perbarui status hanya berdasarkan bukti final dari provider.
5. Setelah reconciliation window, eskalasi record unresolved.
6. Kontradiksi atau mismatch memerlukan manual review.
