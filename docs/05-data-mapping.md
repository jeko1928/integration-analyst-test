# Data Mapping

## Konvensi

- `[CONFIRMED REQUIREMENT]`: ditetapkan oleh assessment.
- `[ASUMSI]`: rancangan yang wajib dikonfirmasi kepada pemilik Core Banking.
- API proposal menggunakan integer untuk loan amount [ASUMSI]; representation
  currency pada Core Banking belum dikonfirmasi.
- Nomor rekening disembunyikan atau dimasking pada log dan UI.

## Mapping Mobile, Backend, dan Core Banking

| Source Field | Target Field | Tipe | Required | Transformation dan Validasi | Deskripsi | Status |
|---|---|---|---|---|---|---|
| `customerId` | `customer_id` -> `cif_number` | String | Ya | Trim dan verifikasi bahwa Customer dapat diakses caller | Identifier Customer | `[ASUMSI]` untuk CIF |
| `loanAmount` | `loan_amount` -> `principal_amount` | Integer | Ya | [ASUMSI] integer API mewakili major unit; konfirmasi minor/decimal Core Banking sebelum dispatch | Nilai pokok pinjaman | `[ASUMSI]` |
| `tenor` | `tenor_months` -> `loan_period` | Integer | Ya | Konversi ke bulan dan validasi tenor yang didukung | Jangka waktu | `[ASUMSI]` |
| `accountNumber` | `destination_account` -> `destination_account` | String | Ya | Trim, validasi format/provider checksum | Rekening tujuan pencairan | `[ASUMSI]` |
| `applicationId` | `application_id` -> `external_reference` | String | Ya | Pertahankan sebagai reference unik lintas proses | Kunci korelasi | `[ASUMSI]` |
| `purpose` | `purpose` -> `purpose_code` | String/enum | Tidak | Mapping enum ke code produk provider | Tujuan pinjaman | `[ASUMSI]` |
| `channelReference` | `channel_reference` -> `channel_id` | String | Tidak | Pertahankan nilai dan tolak karakter kontrol | Referensi channel Mobile | `[ASUMSI]` |
| `Idempotency-Key` | `idempotency_key` -> `Idempotency-Key` | UUID | Ya untuk submit dan pencairan | Key stabil untuk payload identik | Perlindungan duplikasi | `[CONFIRMED REQUIREMENT]` |

## Mapping Status

| Status Provider [ASUMSI] | Status Backend | Makna |
|---|---|---|
| `COMPLETED` atau `ACCEPTED` | `DISBURSED` | Pencairan final berhasil |
| `FAILED` atau `REJECTED` | `DISBURSEMENT_FAILED` | Penolakan final provider |
| `PENDING` atau `PROCESSING` | `DISBURSEMENT_PENDING` | Hasil belum final |
| Tidak ada | `SUBMITTED` | Pengajuan diterima dan diproses |
| Tidak ada | `APPROVED` | Approval berhasil |
| Tidak ada | `REJECTED` | Credit atau approval menolak |

## Validasi dan Ketentuan

- `customer_id` wajib dan harus dapat diakses oleh caller.
- `loan_amount` wajib bernilai positif serta sesuai limit produk.
- `tenor_months` wajib berupa integer positif yang didukung.
- `destination_account` wajib lolos validasi provider.
- `application_id` bersifat unik dan tidak boleh berubah.
- `external_reference` digunakan untuk reconciliation.

## Daftar Konfirmasi kepada Core Banking

1. Endpoint, host, dan mekanisme Authentication.
2. Nama CIF, principal, loan period, account, dan external reference.
3. Representation currency dan jumlah desimal.
4. Status enum dan purpose enum.
5. Retry, timeout, idempotency, dan duplicate transaction semantics.
6. Parameter status query dan reconciliation window.
