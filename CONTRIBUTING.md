# Contributing Guide

## Branch Convention
Format: `<type>/<short-description>`
- `feature/` : Fitur baru (contoh: `feature/123-user-login`)
- `fix/` : Perbaikan bug (contoh: `fix/cart-total`)
- `hotfix/` : Perbaikan darurat production
- `refactor/` : Refactor kode
- `docs/` : Dokumentasi
- `test/` : Pengujian
- `chore/` : Maintenance

**Aturan:** huruf kecil semua, gunakan hyphen (`-`), sertakan nomor tiket bila ada, maksimal 50 karakter.

## Commit Convention (Conventional Commits)
Format: `<type>(<scope>): <subject>`
Type: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`

**Contoh benar:**
- `feat(auth): add JWT refresh token`
- `fix(cart): correct total when discount applied`
- `docs(readme): update installation steps`

**Contoh salah:** `wip`, `update`, `fix bug`, `asdf`

## Pull Request
- Judul PR mengikuti format commit message
- Ukuran PR idealnya < 400 baris
- Wajib 1 reviewer approval dan lolos CI
- Gunakan Squash Merge

## Code Review
Label komentar:
- `blocking:` harus diperbaiki sebelum merge
- `nit:` saran kecil, opsional
- `question:` butuh klarifikasi
- `praise:` apresiasi kode yang baik

## Workflow Harian
1. `git checkout main && git pull`
2. `git checkout -b feature/xxx`
3. Kerjakan dan commit secara atomik
4. `git push -u origin feature/xxx`
5. Buat PR di GitHub, tunggu review & CI
6. Squash merge dan hapus branch

## Yang Dilarang
- Push langsung ke branch `main`
- Commit message tidak jelas (`wip`, `test`, `asdf`)
- Commit file `.env`, `node_modules/`, atau kredensial
- Rebase branch yang sudah di-push dan dipakai orang lain
