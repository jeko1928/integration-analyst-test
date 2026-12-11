# Diagram Disbursement Integration Sequence

```mermaid
sequenceDiagram
  autonumber
  participant B as Backend
  participant I as Integration Service
  participant CB as Core Banking
  participant W as Reconciliation Worker

  Note over B: Dipicu setelah approval dan validasi bisnis
  B->>B: Verifikasi approval dan idempotency
  B->>I: Kirim disbursement yang sudah dipetakan
  I->>CB: Submit dengan external reference
  alt Sukses dikonfirmasi
    CB-->>I: 201 dan transaction_id
    I-->>B: COMPLETED
  else Gagal final
    CB-->>I: 422 dan failure code
    I-->>B: FAILED
  else Timeout
    I--xCB: Tidak ada Response sebelum deadline
    I-->>B: DISBURSEMENT_PENDING
    W->>I: Jalankan reconciliation terjadwal
    I->>CB: GET transaction status
    CB-->>I: COMPLETED, FAILED, atau PENDING
  end
  B->>B: Perbarui status aplikasi
```
