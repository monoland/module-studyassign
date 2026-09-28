---
name: module-studyassign
description: Use when working with tugas belajar / izin belajar (study assignment, menu slug "studysign") — study submissions, recommendation and permit letters, or history
---

# Studyassign Module

## Penamaan — perhatikan
Nama modul/namespace **`studyassign`** (`Module\Studyassign`, `modules/module-studyassign`), tetapi semua yang tampil ke luar memakai **`studysign`**:
- API di-mount di **`/studysign/api`** (bukan `/studyassign/api`) — `RouteServiceProvider` meng-override prefix, menyimpang dari konvensi `/<moduleName>/api`.
- Menu & RBAC: `system_modules.slug = studysign` ("Studysign"), halaman `studysign-*`, ability `studysign-*`, permission `*-studysign-*`, nama route `studysign.*`, router frontend `/studysign`.

## Domain
Izin belajar / tugas belajar pegawai. Skema menyiapkan alur bertahap: rekomendasi (izin atasan → surat rekomendasi), kelulusan seleksi, lalu usulan izin → surat izin. Kode saat ini baru mengisi tahap awal (lihat "Status").

## Status (diverifikasi 2026-09-28)
- `studyassign_submissions`: **3 baris** — `mode = RECOMMEND`, `type = PERMIT`, `recommend_status` `DRAFTED` (1) / `SUBMITTED` (2); kolom `license_*` masih kosong.
- Hanya dua status yang di-set di kode (keduanya dari module-mystudyassign): `recommend_status = DRAFTED` (buat) dan `SUBMITTED` (kirim). Modul admin hanya CRUD — belum ada aksi proses/verifikasi/terbit surat.
- Ability: `studysign-superadmin` (3 user), `studysign-administrator` (2). Tidak ada ability `operator`.

## Key Models
| Model | Tabel | Keterangan |
|---|---|---|
| `StudyassignSubmission` | `studyassign_submissions` | Pengajuan |
| `StudyassignHistory` | `studyassign_submissions` | **Tabel yang sama** — tampilan riwayat |

Kolom utama `studyassign_submissions`: pegawai (`biodata_id`, `section_id`, `structural_id`, `workunit_id`, `positionable_*`), pendidikan (`education_level_id`, `target_edulevel_id`, `college_name`, `study_program`), `officer_id`, `mode`, `type`, lalu per tahap: `recommend_permission_*`, `recommend_letter_*`, `recommend_status`, `recommend_linear`, `recommend_files`, `selection_pass_*`, `license_proposal_*`, `license_letter_*`, `license_status`.

## Database
- Connection: `platform` (PostgreSQL)
- Table prefix: `studyassign_*`
- Migrations: 1 file (`create_studyassign_submissions_table`, 2025-10-30)

## API Routes (`/studysign/api`)
±16 route: `GET dashboard`, `GET report`, `resource history`, `resource submission` (nama `studysign.history.*` / `studysign.submission.*`).
- Halaman `report` frontend hasil salin dari presence (memanggil `presence/api/report/*`).

## Paired Module
Admin: `module-studyassign` | Self-service: `module-mystudyassign` (menu `mystudysign`) — daftar di-scope ke pemilik dan aksi dijaga policy + guard `DRAFTED` (lihat `modules/module-mystudyassign/boost/SKILL.md` → Authorization).
