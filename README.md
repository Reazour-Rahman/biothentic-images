# biothentic-images

https://reazour-rahman.github.io/biothentic-images/

ছবি রাখার আলাদা পাবলিক রিপো। ছবিগুলো jsDelivr CDN দিয়ে দ্রুত লোড হবে:

```
https://cdn.jsdelivr.net/gh/<ইউজার>/biothentic-images@main/images/lychee.webp
```

সাথে একটা ছোট আপলোডার পেজ (`index.html`) আছে — ব্রাউজারে ছবি drag-drop করলেই রিপোতে আপলোড হবে, চাইলে WebP-তে কনভার্ট ও ছোট করে দেবে, আর jsDelivr লিংক কপি করার বাটন দেবে।

---

## ১. রিপো বানানো (একবারই)

1. GitHub → **New repository** → নাম `biothentic-images` → **Public** → Create।
2. এই ফোল্ডারের সব ফাইল (`index.html`, `README.md`, `.nojekyll`, `images/`) রিপোতে আপলোড করুন।
   - সহজ উপায়: রিপো পেজে **Add file → Upload files** → ফাইলগুলো টেনে দিন → **Commit**।
   - অথবা টার্মিনাল থেকে:
     ```bash
     cd biothentic-images
     git init && git add . && git commit -m "init"
     git branch -M main
     git remote add origin https://github.com/<ইউজার>/biothentic-images.git
     git push -u origin main
     ```

## ২. আপলোডার পেজ চালু করা (GitHub Pages)

1. রিপো → **Settings → Pages**
2. Source: **Deploy from a branch** → Branch: `main` / `/ (root)` → **Save**
3. ১–২ মিনিট পর পেজ চালু হবে: `https://<ইউজার>.github.io/biothentic-images/`

(GitHub Pages না চাইলে `index.html` ফাইলটা কম্পিউটারে ডাবল-ক্লিক করে খুললেও কাজ করবে।)

## ৩. টোকেন বানানো (একবারই)

1. GitHub → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**
2. **Repository access:** Only select repositories → `biothentic-images`
3. **Permissions → Repository permissions → Contents:** `Read and write`
4. Generate → টোকেনটা কপি করুন।

> ⚠️ শুধু এই একটা রিপোর অনুমতি দিন — তাহলে টোকেন ফাঁস হলেও আপনার কোডের রিপো নিরাপদ থাকবে। টোকেন কখনো কোনো ফাইলে লিখে commit করবেন না।

## ৪. ব্যবহার

1. আপলোডার পেজ খুলুন → ইউজারনেম, রিপো, টোকেন বসান → **সেটিংস সেভ** (একবারই, ব্রাউজারে মনে থাকবে)।
2. ছবি টেনে আনুন / ক্লিক করে বাছুন / Ctrl+V দিয়ে পেস্ট করুন।
3. আপলোড শেষে লিংকের পাশে **কপি** চাপুন। কোডে বসিয়ে দিন:
   ```html
   <img src="https://cdn.jsdelivr.net/gh/<ইউজার>/biothentic-images@main/images/lychee.webp" alt="Lychee" loading="lazy">
   ```

### অপশনগুলো
| অপশন | কী করে |
|---|---|
| WebP এ কনভার্ট | JPG/PNG কে WebP বানায় (সাইজ অনেক কমে)। GIF/SVG বদলায় না। |
| কোয়ালিটি | 0.82 ভালো ব্যালান্স। কম দিলে ফাইল ছোট, কোয়ালিটি কম। |
| সর্বোচ্চ চওড়া | এর চেয়ে বড় ছবি ছোট করে দেয়। 0 দিলে আসল সাইজ। |
| র‍্যান্ডম কোড | `lychee-a8k2p.webp` — একই নামের ছবি ওভাররাইট হয় না। |
| লিংক টাইপ | `@main` সুন্দর লিংক; `@commit` সাথে সাথে কাজ করে ও কখনো বদলায় না। |

## ⚠️ ক্যাশ নিয়ে জরুরি কথা

- `@main` লিংক jsDelivr কিছুক্ষণ (ঘণ্টাখানেক পর্যন্ত) ক্যাশ করে রাখে। একই নামে ছবি **বদলালে** পুরনোটা দেখাতে পারে।
- সমাধান: নতুন ছবি = নতুন নাম (যেমন `lychee-v2.webp`), অথবা `@commit` লিংক ব্যবহার করুন।
- জোর করে রিফ্রেশ: `https://purge.jsdelivr.net/gh/<ইউজার>/biothentic-images@main/images/lychee.webp` ব্রাউজারে একবার খুলুন।

## ফোল্ডার গঠন
```
biothentic-images/
├── index.html    ← আপলোডার পেজ
├── .nojekyll     ← GitHub Pages এর জন্য
├── README.md
└── images/       ← ছবি এখানে যাবে
```
