# Task Dashboard Enhancements Implementation Plan

**Goal:** เพิ่มฟีเจอร์ที่สำคัญให้ task-dashboard 1 page ให้ครบฟังก์ชัน

**Architecture:** ใช้ HTML + Tailwind CDN + Vanilla JS (ไม่มี build step) เพิ่ม persistence ด้วย localStorage ป้องกันข้อมูลหายเมื่อรีเฟรช

**Tech Stack:** TailwindCSS (CDN), LocalStorage API, CSS Dark mode (prefers-color-scheme)

---

## Current State Analysis

- `index.html` - 165 บรรทัด, มี CRUD + Filter + Stats
- ข้อมูที่เพิ่มจะหายเมื่อรีเฟรช (ไม่มี persistence)
- ไม่มี dark mode
- ยังไม่ได้ deploy

---

## Proposed Tasks

### Task 1: Add localStorage persistence (Load/Save tasks)

**Objective:** ให้ระบบจำงานเมื่อรีเฟรชหน้า

**Files:**
- Modify: `index.html:77-84` (state section)
- Modify: `index.html:162-164` (initial render section)

**Step 1: เพิ่มฟังก์ชันโหลด/บันทึก**
```javascript
// State
let tasks = JSON.parse(localStorage.getItem('tasks') || '[]');
let currentFilter = localStorage.getItem('filter') || 'all';
let nextId = (tasks.length > 0 ? Math.max(...tasks.map(t => t.id)) : 0) + 1;

function saveState() {
  localStorage.setItem('tasks', JSON.stringify(tasks));
  localStorage.setItem('filter', currentFilter);
}
```

**Step 2: เรียก saveState หลังแต่ละ action**
```javascript
// ใน addTask(), toggleTask(), deleteTask(), clearCompleted()
// เพิ่มบรรทัด: saveState();
```

**Verification:** 
- เพิ่มงาน -> รีเฟรช -> งานยังอยู่
- เปลี่ยน filter -> รีเฟรช -> คงสถานะ
- Console: `localStorage.getItem('tasks')` แสดง JSON array

---

### Task 2: Add dark mode toggle

**Objective:** ให้ผู้ใช้สลับโหมดสว่าง/มืดได้

**Files:**
- Modify: `index.html` (เพิ่ม toggle button ใน header)
- Modify: `index.html:10-17` (เพิ่ม dark mode colors)

**Step 1: เพิ่ม CSS dark mode**
```css
@media (prefers-color-scheme: dark) {
  body { background: #0d1117; }
  main { background: #161b22; }
  .text-gray-800 { color: #e6edf3; }
  /* ... */
}

.dark body { background: #0d1117; }
.dark main { background: #161b22; }
```

**Step 2: เพิ่ม toggle button**
```html
<button onclick="toggleDarkMode()" class="ml-auto px-3 py-1 text-sm bg-gray-200 dark:bg-gray-700 rounded">
  🌙
</button>
```

**Step 3: เพิ่มฟังก์ชัน toggleDarkMode()**
```javascript
function toggleDarkMode() {
  document.documentElement.classList.toggle('dark');
  localStorage.setItem('dark', document.documentElement.classList.contains('dark'));
}

// ตรวจสอบอย่างตอนโหลดหน้า
if (localStorage.getItem('dark') === 'true') {
  document.documentElement.classList.add('dark');
}
```

**Verification:**
- คลิกปุ่ม 🌙 -> สีเปลี่ยนเป็นโหมดมืด
- รีเฟรช -> คง dark mode ไว้

---

### Task 3: Add edit task functionality

**Objective:** ให้แก้ไขข้อความงานได้

**Files:**
- Modify: `index.html:95-115` (task item template)
- Add: ฟังก์ชัน `editTask(id)`

**Step 1: เพิ่มปุ่มแก้ไข**
```html
<button onclick="editTask(${task.id})" class="text-gray-400 hover:text-blue-600">✏️</button>
```

**Step 2: เพิ่มฟังก์ชัน edit**
```javascript
function editTask(id) {
  const task = tasks.find(t => t.id === id);
  const newText = prompt('แก้ไขงาน:', task.text);
  if (newText !== null) {
    task.text = newText.trim() || task.text;
    render();
    saveState();
  }
}
```

---

### Task 4: Deploy to Cloudflare Pages

**Objective:** เผยแพร่ไฟล์ HTML ไป Cloudflare Pages

**Files:**
- Modify: `package.json` แก้ deploy script

**Commands:**
```bash
# Wrangler config (ถ้ายังไม่มี)
npx wrangler pages deploy index.html --project-name=task-dashboard --commit-message="deploy: initial"
```

**Requirements:**
- Cloudflare account + API token
- Wrangler CLI installed

**Verification:**
- เปิด URL ที่ได้รับมา -> แสดงหน้าเว็บ

---

## Open Questions

1. อยากให้แก้ไข task แบบ inline (click-to-edit) หรือใช้ prompt?
2. อยากให้ dark mode auto-detect (prefers-color-scheme) หรือต้องเพิ่มปุ่มสลับ?
3. อยากเพิ่ม drag-and-drop จัดลำดับงานไหม?

---

## Risks & Tradeoffs

| Feature | ข้อดี | ข้อเสีย |
|---------|------|---------|
| localStorage | ง่าย, ทำงาน offline, ไม่เปลี่ยนแปลง server | ข้อมูลอยู่ browser เท่านั้น |
| Dark mode | ประหยัดแสงจ้า, ผู้ใช้สบายตา | เพิ่มโค้ด ~50 บรรทัด |
| Edit function | UX ดีขึ้น | เพิ่ม complexity เล็กนิด