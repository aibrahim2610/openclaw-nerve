# Security Policy – OpenClaw Nerve

## 🔒 سياستنا الأمنية

OpenClaw Nerve هو واجهة تحكم محلية لنظام OpenClaw. **لا تُخزن أي مفاتيح/api tokens في المستودع.**

### 📋 قواعد الأمان:

1. **لا تコミت `.env`** أبداً – تم استثناءه في `.gitignore`.
2. **استخدم `*.env.example`** كقالب للمفاتيح المطلوبة.
3. **توليد التوكنات** يجب أن يكون عشوائياً وم lokal فقط.
4. **لا تكشف التفاصيل الداخلية** (IP addresses, ports) فيREADME العام.
5. **إذا اكتشفت ثغرة** – راسل المالك مباشرة ولا تفتح Issue عام.

### 🔑 إدارة المفاتيح:

- **GitHub Secrets** (للـ Actions) – استخدم `Settings > Secrets`.
- **Local environment** – احفظ المفاتيح في `~/.openclaw/nerve/.env`.
- **Never commit** `OPENAI_API_KEY`, `GATEWAY_TOKEN`, أو أي سر آخر.

### 🛡️ التكوين الآمن:

```env
# .env (لا تُriott)
HOST=127.0.0.1  # لا تستخدم 0.0.0.0 بدون كلمة سر
PORT=3080
GATEWAY_TOKEN=long-random-string-here
OPENAI_API_KEY=sk-...
```

### 🔄 التدوير (Rotation):

- غير `GATEWAY_TOKEN` دورياً.
- استخدم مفاتيح منفصلة لكل بيئة (dev/staging/prod).

---

## 📞 الإبلاغ عن مشكلة أمنية

راسل: security@openclaw.ai (مثال)

**لا تعلن عن الثغرات publicly قبل معالجتها.**
