# Aryush Foods — Big Bilingual Party Khata & Mega Lucky Draw ERP (v36.0)

Cloudflare Workers + Static Assets + D1 Database Full-Stack ERP.

## v36.0 UI Upgrade
- **Big, Bold Bilingual Shopkeeper Name (साफ़ हिंदी + ENGLISH बड़े अक्षरों में):**
  - Every shopkeeper's name displays prominently in **large bold Hindi** on top and **crisp bold UPPERCASE ENGLISH** right below across `1. खाता बुक`, Individual Khata View, Vyapari Digital Passbook (`?k=...`), Search Dropdowns, Coupons, Winners, and Stage LED Certificate — with zero `...` name cutoff!
  - Built-in 320+ word Indian/MP/Morena commercial & personal name dictionary + phonetic transliteration automatically renders clean Hindi for all existing accounts immediately, plus an editable **`🇮🇳 व्यापारी का हिंदी नाम`** field in Add/Edit Party (`name_hi` column auto-migrated in D1).
- **Compact, Understated Area Tag (छोटे अक्षरों में एरिया):**
  - Area/Village (`📍 KAILARAS`, etc.) is styled as a small, subtle `9.5px–10px` mini-tag so visual focus stays squarely on the shopkeeper's name and balance.
