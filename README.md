# مخزنجي AI — مساعد ذكاء اصطناعي لنظام إدارة المخازن | Makhzangy AI Backend

خدمة مستقلة (AI Backend) بتضيف مساعد ذكاء اصطناعي (Google Gemini + Function Calling) فوق نظام إدارة المخازن والمبيعات القائم، من غير أي تعديل في النظام الأساسي.

A standalone AI backend that adds a Google Gemini assistant (Function Calling) on top of an existing warehouse & sales management system, without touching the main system.

---

## المشكلة والحل بالأرقام | Problem & Solution in Numbers

**المشكلة:** صاحب المحل عشان يعرف "مبيعات النهارده؟ مين عليه فلوس؟ إيه اللي خلص من المخزن؟" كان لازم يفتح التقارير ويدور بنفسه في كل شاشة.

**الحل:** اسأل بالعربي في شات واحد، والمساعد يجاوب من بيانات النظام الحقيقية:

- **5 أدوات (Tools) شغالة:** ملخص لوحة التحكم، ملخص المبيعات، المخزون المنخفض، البحث في الأصناف، ورصيد العميل.
- **0 اتصال مباشر بقاعدة البيانات:** كل البيانات بتتجاب عبر REST API بتاع الـ Main Backend، مع **JWT Forwarding** (التوكن بيتبعت زي ما هو، فالصلاحيات وعزل الـ tenants بتفضل مركزية 100%).
- **Read-only بالكامل:** الأدوات كلها قراءة فقط (GET)؛ أي تنفيذ فعلي متأجل لمرحلة لاحقة بتأكيد صريح من المستخدم.
- **ذاكرة محادثات كاملة:** حفظ المحادثات والرسائل مع تتبع استهلاك التوكنز (token usage) لكل رد.

**Problem:** a shop owner had to open reports and dig through screens just to answer "today's sales? who owes me? what's low in stock?"

**Solution:** ask in Arabic in one chat, and the assistant answers from live system data: 5 working tools, zero direct DB access (JWT forwarding keeps authorization centralized), fully read-only, and full conversation memory with per-message token-usage tracking.

---

## التقنيات | Tech Stack

- **Node.js + Express** — خدمة مستقلة (منفذ 5100 افتراضيًا)
- **Google Gemini API** مع Function Calling
- **MongoDB** لذاكرة المحادثات (Conversation + Messages)
- **JWT Forwarding** للصلاحيات، Error Handling موحد، وLogging

## التشغيل محليًا | Run Locally

```bash
cd ai-backend
npm install
cp .env.example .env   # GEMINI_API_KEY, MONGO_URI, MAIN_BACKEND_BASE_URL, JWT_SECRET
npm run dev
```

## الاستخدام | Usage

```
POST /api/ai/chat
Headers: Authorization: Bearer <نفس توكن المستخدم في النظام الأساسي>
Body: { "conversationId": "optional", "message": "كام مبيعات النهارده؟" }
```

## الأدوات المنفذة | Implemented Tools

| Tool | Calls |
|---|---|
| `getDashboardSummary` | `GET /reports/summary` |
| `getSalesSummary` | `GET /reports/sales` |
| `getLowStock` | `GET /items/low-stock` |
| `searchItems` | `GET /items/search` |
| `getClientBalance` | `GET /clients/:id/balance` |

---

## هيكل المشروع | Structure

- `ai-backend/` — كود الخدمة كامل الوظائف (مش pseudo-code)
- `docs/` — ملفات التخطيط والتصميم الأصلية
