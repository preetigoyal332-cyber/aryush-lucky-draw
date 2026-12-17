# Aryush Foods — Clean Party Khata & Mega Lucky Draw ERP (v30.0)

Cloudflare Workers + Static Assets + D1 Database Full-Stack ERP.

## v30.0 Highlights
- **Clean, Easy-to-Understand Accounting UI:** Step-by-step navigation (`1. खाता बुक` -> `2. माल एंट्री` -> `3. कूपन` -> `4. इनाम ड्रॉ` -> `5. रिपोर्ट्स`), crisp white summary tiles, and uncluttered toolbar.
- **Custom Account / Khata Number (`acc_no`):** Assign an account number (`#1, #2, #3...`) to every party individually or in bulk (`🔢 खाता नंबर सेट करें`), and open/search the ledger in exact Account Number order. Auto-migrates existing D1 database safely without data loss.
- **Non-Stop Continuous Entry Inside Party Khata:** Add or edit dispatch entries right inside an open Party Khata (`⚡ तेज़ माल एंट्री`) — saving updates the passbook immediately and keeps the form ready for the next entry without closing or reopening forms.
- **Hardened Backend & Fast Video Streaming:** Admin PIN header verification, memory-cached video range streaming, throttled TV heartbeats, and `functions/api/[[path]].js` compatibility.
