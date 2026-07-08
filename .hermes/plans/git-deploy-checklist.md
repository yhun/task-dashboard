# Deploy to Cloudflare Pages via Git Integration

**Goal:** เผยแพร่ task-dashboard ไป Cloudflare Pages โดยใช้ Git integration

## Prerequisites

1. Cloudflare account
2. GitHub repository (เชื่อมกับ Cloudflare)
3. Git installed

## Steps

### 1. Create GitHub repo
```bash
# GitHub CLI method
gh repo create KingNoriSeaweed/task-dashboard --public --source=. --remote=origin
git push -u origin master
```

### 2. Connect in Cloudflare Dashboard
- เข้า https://dash.cloudflare.com → Pages → Create a Project
- เลือก GitHub repository `KingNoriSeaweed/task-dashboard`
- Build settings:
  - Framework preset: None (static HTML)
  - Build command: (leave empty)
  - Build output directory: `/` (root)
- Save and Deploy

### 3. Alternative: Wrangler CLI (if you prefer)
```bash
# ตรวจสอบ wrangler installed
npx wrangler --version

# Deploy
npx wrangler pages deploy . --project-name=task-dashboard
```

## What happens

- Cloudflare จะ build จาก branch `master`/`main`
- เมื่อ push ใหม่ จะ deploy อัตโนมัติ
- ได้ HTTPS + CDN อัตโนมัติ

---

**ต้องการให้ช่วย:**
1. สร้าง/เชื่อม GitHub repo ด้วย `gh`
2. หรือใช้ wrangler deploy แบบ manual