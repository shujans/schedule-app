# Engagement Schedule — প্রোডাকশন ডিপ্লয় গাইড

ঢাকা ক্রিপ্টো X এনগেজমেন্ট শিডিউল — ৪টা সেশন (সকাল ১১টা, বিকেল ৩টা, সন্ধ্যা ৭টা, রাত ১১টা), লাইভ সেশন অটো-সিলেক্ট, চেকলিস্ট, Daily/Weekly প্রোগ্রেস, Up next সাইডবার।

**কোনো API key, ব্যাকএন্ড বা বিল্ড স্টেপ লাগবে না।** পুরো অ্যাপ একটাই ফাইল: `index.html` (HTML + CSS + JavaScript)। সব ডেটা ব্রাউজারের localStorage-এ থাকে, প্রতিদিন সকাল ৬টায় (ঢাকা সময়) রিসেট হয়।

## ফাইলগুলো

| ফাইল | কাজ |
|---|---|
| `index.html` | পুরো অ্যাপ (একটাই ফাইল) |
| `.gitignore` | node_modules, .env, build ফোল্ডার, .vercel/.netlify গিটে উঠবে না |
| `vercel.json` | Vercel-এ স্ট্যাটিক সাইট হিসেবে সার্ভ করার সেটিং |
| `netlify.toml` | Netlify-এ publish ডিরেক্টরি ও ক্যাশ সেটিং |
| `README.md` | এই গাইড |

## ধাপ ১ — GitHub-এ আপলোড

1. GitHub-এ নতুন রিপোজিটরি বানান (যেমন `engagement-schedule`) — Public বা Private যেকোনো একটা।
2. এই ফোল্ডারের সব ফাইল আপলোড করুন:
   - ওয়েবসাইট থেকে: **Add file → Upload files** → সব ফাইল সিলেক্ট → **Commit changes**
   - অথবা কমান্ড লাইনে:
     ```bash
     git init
     git add .
     git commit -m "Engagement Schedule production"
     git branch -M main
     git remote add origin https://github.com/<আপনার-ইউজারনেম>/engagement-schedule.git
     git push -u origin main
     ```

## ধাপ ২ — Vercel-এ লাইভ করুন

1. [vercel.com](https://vercel.com) → **Add New → Project** → GitHub রিপোজিটরি সিলেক্ট করুন।
2. **Framework Preset: Other** রাখুন (বিল্ড কমান্ড লাগবে না)।
3. **Deploy** চাপুন — ১ মিনিটের মধ্যে `https://engagement-schedule.vercel.app` লাইভ হবে।

> Vercel-এ নতুন কমিট পুশ করলেই অটো রি-ডিপ্লয় হবে।

## ধাপ ২ (বিকল্প) — Netlify-তে লাইভ করুন

**উপায় ক — ড্র্যাগ-ড্রপ (সবচেয়ে সহজ):**
1. [app.netlify.com/drop](https://app.netlify.com/drop) খুলুন।
2. এই ফোল্ডারটা ড্র্যাগ করে ছেড়ে দিন — সাথে সাথে লাইভ লিংক পাবেন।

**উপায় খ — GitHub দিয়ে:**
1. Netlify → **Add new site → Import an existing project** → GitHub রিপোজিটরি সিলেক্ট করুন।
2. Build command খালি রাখুন, Publish directory `.` রাখুন → **Deploy site**।

## যাচাই করুন (লাইভ হওয়ার পর)

- [ ] পেজ লোড হয়, ঢাকা ঘড়ি প্রতি সেকেন্ডে বদলায়
- [ ] এখনকার সময় অনুযায়ী সঠিক সেশন অটো-সিলেক্ট হয় (LIVE ব্যাজসহ)
- [ ] কোনো গ্রুপে **Yes** চাপলে Engaged all / Done posted খুলে যায়, **No** চাপলে গ্রুপ লাল হয়
- [ ] **No** দিলে **No time / Group closed** অপশন আসে
- [ ] সব টিক দিলে গ্রুপ সবুজ হয়
- [ ] Daily / Weekly প্রোগ্রেস বার বদলায়
- [ ] সাইডবারে Up next কাউন্টডাউন দেখায়
- [ ] পেজ রিলোড করলে টিকগুলো থেকে যায় (localStorage)

## মনে রাখবেন

- ট্র্যাকিং শুধু ওই ব্রাউজার/ডিভাইসে থাকে — ফোনে টিক দিলে ল্যাপটপে দেখাবে না। সব ডিভাইসে একই ট্র্যাক চাইলে ক্লাউড/ডাটাবেজ লাগবে।
- Google Fonts ইন্টারনেট থেকে লোড হয় — অফলাইনে ফন্ট বদলে যাবে, কিন্তু অ্যাপ ভাঙবে না।
