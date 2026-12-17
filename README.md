# Aryush Foods — Instant Digital Passbook & Clean Khata ERP (v31.0)

Cloudflare Workers + Static Assets + D1 Database Full-Stack ERP.

## v31.0 Fixes & Upgrades
1. **D1 Delete Error Fixed (`no such column: val`):** Dynamically detects whether your existing D1 `settings` table uses `val` or `value` across all PIN/delete/live-poll routes so deleting entries, parties, or coupons works cleanly.
2. **Instant Entry Save & Delete (<150ms):** Saving or deleting an entry updates the open Party Khata immediately from the API response without waiting for a full database bootstrap reload.
3. **Instant Retailer Passbook Opening (<250ms):** Deferred heavy PDF/Excel scripts, removed duplicate boot API round-trip, added instant party-name skeleton from `?k=` token, and lazy-loaded heavy base64 photos via `/api/public/media`.
4. **Executive WhatsApp Statement + 21 Dibba Nukhra Hing Highlight:** Removed duplicate company header, highlighted **"21 डिब्बा नुखरा हींग लेने पर 1 लकी कूपन पक्का!"** in both WhatsApp messages and a golden passbook banner.
5. **Draw Prize Video Ad & Zoomable Draw Pamphlet Upload:** Upload your Lucky Draw Prize MP4 video and high-resolution Draw Pamphlet image directly from **🎬 पासबुक वीडियो व पम्प्लेट**.
