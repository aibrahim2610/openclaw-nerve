# نشر OpenClaw Nerve على GitHub (دليل سريع)

## 📦 ما تم تحضيره:

- ✅ جيث ℹ️ التغييرات مُحكمة فيcommit
- ✅ الأمان مُ有效: `.gitignore` قوي، `SECURITY.md` جاهز
- ✅ README محدّث ليعكس انتماءه لـ OpenClaw
- ✅ الوثائق جاهزة

## 🚀 خطوات النشر اليدوي:

### 1️⃣ تأكد من تسجيل الدخول إلى GitHub عبر `gh`:
```bash
gh auth login
# اختر HTTPS، ثم authenticate via browser (أو استخدم token)
```

### 2️⃣ أنشئ مستودع جديد على GitHub (إن لم تكن موجوداً):
```bash
gh repo create openclaw/nerve --public --description="Control UI for OpenClaw AI system" --homepage="https://openclaw.ai"
```
أو أنشئه من الويب UI ثم أضف remote:
```bash
git remote add origin https://github.com/yourusername/openclaw-nerve.git
```

### 3️⃣ رفع التغييرات:
```bash
git push -u origin master
```

### 4️⃣ (±اختياري) Create a Release:
```bash
gh release create v1.4.9 --title "v1.4.9 – OpenClaw Integration" --notes "Improved security, added SECURITY.md, updated docs"
```

---

## 🔐 **تأكد من:**
- [ ] لا توجد مفاتيح في الـ commit (تحقق بـ `git grep -i "sk_"`, `git grep -i "token"`)
- [ ] `.env` ليس في الـ repo (في `.gitignore`)
- [ ] `SECURITY.md` موجود
- [ ] README يذكر أن المشروع جزء من OpenClaw

---

## 📢 **محتوى الدعاية:**

استخدم هذا النص للترويج:

> **🚀 Nerve – OpenClaw Control UI is now open source!**
> A modern, secure cockpit for managing your OpenClaw AI fleet.
> – Workspaces, sessions, kanban, voice, charts, and more.
> – Built with React + TypeScript + Fastify
> – MIT License
> 
> 🔗 https://github.com/daggerhashimoto/openclaw-nerve

--- 

## ✅ تم!

بعد النشر، أضف النجوم وشارك Community.
