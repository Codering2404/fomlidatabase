Markdown
# 🛡️ Fomli Adult Content Blocklist Database

An optimized, pre-indexed SQLite database containing **1,000,000+ unique adult domains** for active domain-level blocking in web and mobile applications.

---

## ⚡ Features
* **SQLite B-Tree Indexing:** Queries run in `< 1ms` (`SELECT EXISTS(SELECT 1 FROM blocked_domains WHERE domain = ?)`).
* **De-duplicated & Cleaned:** Sourced from top open-source blocklists and normalized for exact matching.
* **Lightweight:** Schema designed strictly for fast domain matching without unnecessary bloat.

🔗 Direct Download URL
Download the latest pre-compiled SQLite database directly from our Release asset:

https://github.com/Codering2404/fomlidatabase/releases/download/v1.0.0/blocked_domains.db

🤝 Sources & Credits
Consolidated and cleaned from open-source community filters:

Blocklist Project (Porn)

MHXion Pornaway

ShadowWhisperer BlockLists

HaGeZi NSFW DNS Blocklist

📄 License
Open source and available under the MIT License. Feel free to use it in your projects to build a safer web environment.

---

## 📦 Database Schema

```sql
CREATE TABLE blocked_domains (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    domain TEXT UNIQUE NOT NULL
);

CREATE INDEX idx_domain ON blocked_domains(domain);
