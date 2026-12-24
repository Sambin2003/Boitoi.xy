বইতই — Vercel Static Site

ডেপ্লয়:
1. ZIP ফাইলটি Extract করুন।
2. Vercel Dashboard → Add New → Project → Deploy/Import (Drag & Drop deployment) এ পুরো `boitoi-vercel` ফোল্ডারটি দিন।
3. Framework Preset: Other; Build Command ও Output Directory ফাঁকা/ডিফল্ট রাখুন। এটি একটি static HTML site।
4. Deploy হলে Vercel একটি URL দেবে। নিজের domain যুক্ত করতে Project → Settings → Domains ব্যবহার করুন।

Google Sheets:
- index.html-এ SHEET_URL ইতোমধ্যে আপনার দেওয়া Sheet ID ও gid=0 দিয়ে বসানো আছে।
- Google Sheet-এর Share → General access → Anyone with the link → Viewer করতে হবে।
- প্রথম সারির কলামগুলো ঠিক এই নামে রাখুন:
  title, price, old_price, description, image, link, category, status
- status কলামে Active থাকলেই বই দেখাবে। image-এ https:// দিয়ে শুরু হওয়া image URL দিন।
- `link` কলাম বর্তমানে অর্ডার প্রক্রিয়ায় ব্যবহার করা হয় না; অর্ডার WhatsApp form দিয়ে যায়।

গুরুত্বপূর্ণ:
- ওয়েবসাইটে ডেমো বইয়ের তালিকা fallback হিসেবে আছে। Google Sheet লোড না হলে ডেমো তালিকা দেখাবে।
- bKash/Nagad/Rocket নম্বরগুলো আপনার দেওয়া ব্যক্তিগত ওয়ালেট নম্বর হিসেবে দেখানো হয়; গ্রাহক Send Money করবে।
- Transaction ID যাচাই না করে বই পাঠাবেন না। WhatsApp মেসেজ পাঠানো পেমেন্টের প্রমাণ নয়।
- এটি frontend-only static site; admin login, secure paid download, payment gateway automation বা server-side payment verification নেই।
