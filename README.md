# BirthVerify BD — Web Application

মোবাইল অ্যাপ **BirthVerify BD 1.0** এর ওয়েব ভার্সন।

## Features (অ্যাপের মতো)

- **Verify** ট্যাব: ১৭-ডিজিট UBRN + জন্ম তারিখ + ক্যাপচা দিয়ে যাচাই
- **Office Type**: Bangladesh / Embassy
- **Result Preview**: Details / PDF / QR Code ট্যাব
- **PDF Extract** জেনারেশন (jsPDF) — disclaimer সহ
- **QR Code** (everify.bdris.gov.bd লিংকসহ)
- **Saved History** — localStorage এ সেভ
- **Settings** — PDF ভাষা, হিস্ট্রি ক্লিয়ার
- **বাংলা / English** ভাষা সাপোর্ট
- অ্যাপের লোগো, ব্যানার ও ফন্ট ব্যবহার করা হয়েছে

## গুরুত্বপূর্ণ নোট

এটি একটি **স্বাধীন যাচাই টুল**।  
জেনারেটেড PDF গুলো **ডিজিটাল ভেরিফিকেশন এক্সট্রাক্ট** — সরকারি অফিসিয়াল জন্ম সনদ নয়।

অফিসিয়াল পোর্টাল: https://everify.bdris.gov.bd/

> বর্তমানে ওয়েব ভার্সনে ডেমো/নমুনা ডেটা দেখানো হয় (সরকারি API-তে ক্যাপচা ও CORS সীমাবদ্ধতার কারণে)।  
> রিয়েল ভেরিফিকেশনের জন্য অফিসিয়াল সাইট ব্যবহার করুন।

## কিভাবে চালাবেন

1. `index.html` ফাইলটি ব্রাউজারে খুলুন  
   অথবা
2. লোকাল সার্ভার চালান:
   ```bash
   cd birthverify-web
   python3 -m http.server 8080
   ```
   তারপর http://localhost:8080 খুলুন

## ফাইল স্ট্রাকচার

```
birthverify-web/
├── index.html          # মূল অ্যাপ
├── logo.jpg            # অ্যাপ আইকন
├── banner.jpg          # গিলোচে ব্যানার
├── hind_siliguri.ttf   # বাংলা ফন্ট
├── plus_jakarta_sans.ttf
├── jetbrains_mono.ttf
└── README.md
```
