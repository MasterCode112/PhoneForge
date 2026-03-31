# 📡 PhoneForge

> Valid-format phone number generator for penetration testing, QA, and security research.

![License](https://img.shields.io/badge/license-MIT-green)
![Purpose](https://img.shields.io/badge/purpose-security%20research-blue)
![Languages](https://img.shields.io/badge/stack-HTML%20%2F%20CSS%20%2F%20JS-orange)
![Countries](https://img.shields.io/badge/countries-80%2B-purple)

---

## ⚠️ Legal Disclaimer

**This tool is intended strictly for:**
- Authorized penetration testing engagements
- QA / software testing pipelines
- Security research within legal boundaries
- Developer/staging environment seeding

**Numbers generated are structurally valid but not guaranteed to be assigned.** Do not use this tool to send unsolicited communications, attempt SMS fraud, bypass authentication systems without authorization, or violate any applicable law (GDPR, TCPA, CAN-SPAM, etc.). The authors accept no liability for misuse.

---

## 🔍 What Is PhoneForge?

PhoneForge generates **realistic, format-correct phone numbers** for 80+ countries based on each country's official numbering plan. It is the equivalent of using `faker` or lorem ipsum — test data that looks real for testing systems that validate phone number format.

### Common Legitimate Use Cases

| Use Case | Example |
|---|---|
| **Pentest: SMS OTP bypass testing** | Generate numbers to test OTP rate-limiting, lockout policies, and enumeration |
| **Pentest: Form input fuzzing** | Generate valid-format numbers to test phone validation logic and injection vectors |
| **QA: Load/stress testing** | Seed a database with thousands of unique test phone numbers |
| **Dev: Staging environment** | Populate development databases without using real user data |
| **Security audit: Carrier lookup API abuse** | Test if an API leaks subscriber info via valid-format numbers |
| **Bug bounty: Account enumeration** | Verify if a registration endpoint leaks whether a phone number is registered |

---

## ✨ Features

- **80+ countries** with accurate dial codes and mobile prefixes
- **Up to 500 numbers** generated per batch
- **Zero duplicates** — uniqueness enforced per generation
- **Format options:** with/without dial code, with/without spaces, local format
- **Export:** `.txt`, `.csv`, `.json` — ready for use in Burp Suite, scripts, or databases
- **Copy all** to clipboard in one click
- **100% offline** — pure HTML/CSS/JS, no backend, no data sent anywhere
- **No dependencies** — single file, runs in any browser

---

## 🚀 Getting Started

### Option 1: Direct (No Install)

```bash
git clone https://github.com/yourusername/phoneforge
cd phoneforge
open phone-gen.html   # macOS
# or
xdg-open phone-gen.html   # Linux
# or just double-click the file
```

### Option 2: Serve Locally

```bash
python3 -m http.server 8080
# Open: http://localhost:8080/phone-gen.html
```

### Option 3: Deploy (Static Hosting)

Drop `phone-gen.html` on any static host (GitHub Pages, Netlify, Vercel). No server required.

---

## 🗺️ Supported Countries (Sample)

| Region | Countries |
|---|---|
| **North America** | 🇺🇸 USA, 🇨🇦 Canada, 🇲🇽 Mexico |
| **Europe** | 🇬🇧 UK, 🇩🇪 Germany, 🇫🇷 France, 🇮🇹 Italy, 🇪🇸 Spain, 🇷🇺 Russia, 🇵🇱 Poland, 🇸🇪 Sweden, 🇳🇱 Netherlands, and 15+ more |
| **Africa** | 🇳🇬 Nigeria, 🇰🇪 Kenya, 🇿🇦 South Africa, 🇬🇭 Ghana, 🇪🇬 Egypt, 🇲🇦 Morocco, 🇪🇹 Ethiopia, and 15+ more |
| **Asia** | 🇨🇳 China, 🇮🇳 India, 🇯🇵 Japan, 🇰🇷 South Korea, 🇵🇰 Pakistan, 🇧🇩 Bangladesh, 🇮🇩 Indonesia, and 15+ more |
| **Middle East** | 🇸🇦 Saudi Arabia, 🇦🇪 UAE, 🇮🇷 Iran, 🇮🇶 Iraq, 🇯🇴 Jordan, 🇱🇧 Lebanon, and 8+ more |
| **Oceania** | 🇦🇺 Australia, 🇳🇿 New Zealand |
| **South America** | 🇧🇷 Brazil, 🇦🇷 Argentina, 🇨🇴 Colombia, 🇨🇱 Chile, 🇵🇪 Peru |

---

## 🔧 Integration Examples

### Use with Burp Suite (Intruder)

1. Generate 500 numbers → Export `.txt`
2. In Burp Intruder, set the phone field as the payload position
3. Load the `.txt` file as a Simple List payload
4. Use for OTP endpoint rate-limit testing, enumeration, or fuzzing

### Use with Python / requests

```python
import json

with open('phoneforge_numbers.json') as f:
    numbers = json.load(f)

for entry in numbers:
    print(entry['number'])   # e.g. +1 415 234 5678
    print(entry['raw'])      # e.g. +14152345678
```

### Use with ffuf / wfuzz

```bash
# Export as txt, then:
ffuf -w phoneforge_numbers.txt -u https://target.com/api/register \
  -X POST -d '{"phone":"FUZZ"}' -H "Content-Type: application/json"
```

### Use with SQLite for DB seeding

```python
import sqlite3, json

conn = sqlite3.connect('test.db')
with open('phoneforge_numbers.json') as f:
    numbers = json.load(f)

conn.executemany(
    "INSERT INTO test_users (phone) VALUES (?)",
    [(n['raw'],) for n in numbers]
)
conn.commit()
```

---

## 📐 How Numbers Are Generated

PhoneForge uses each country's official **National Numbering Plan** to construct valid-format numbers:

1. A **mobile prefix** is selected from the country's known mobile number ranges
2. **Random digits** are appended to reach the correct total local length
3. The **dial code** is prepended based on ITU-T E.164 standards
4. Formatting (spaces, grouping) matches local conventions

Numbers follow the same structural rules that real numbers do — they will pass regex and length validation — but are not looked up against any carrier database.

---

## 🛡️ Pentesting Checklist

When testing phone number fields, use PhoneForge to check for:

- [ ] **OTP rate limiting** — Can you request OTPs for 500 numbers without lockout?
- [ ] **Account enumeration** — Does the response differ for registered vs. unregistered numbers?
- [ ] **Input validation bypass** — Does the system accept numbers with/without dial codes, spaces, dashes?
- [ ] **SMS bombing / resource exhaustion** — Is there a per-IP or per-session OTP send limit?
- [ ] **International format handling** — Does the backend normalize E.164 before storing?
- [ ] **Injection vectors** — Does the phone field accept SQL, NoSQL, or SSTI payloads?
- [ ] **IDOR via phone number** — Can you access another user's account by providing their phone?

---

## 📁 Project Structure

```
phoneforge/
├── phone-gen.html     # Single-file tool (all-in-one)
├── README.md          # This file
└── LICENSE            # MIT License
```

---

## 🤝 Contributing

Contributions welcome:

- **Add countries:** PRs with new country numbering plans
- **Add features:** CLI version, Python script, Burp extension
- **Fix prefixes:** If a country's mobile prefix list is outdated, open an issue

---

## 📄 License

MIT License — free for personal and commercial use. See `LICENSE` for full terms.

---

## 🔗 Related Tools

- [Faker.js](https://fakerjs.dev/) — General fake data generation
- [libphonenumber](https://github.com/google/libphonenumber) — Google's phone number parsing library
- [Burp Suite](https://portswigger.net/burp) — Web application security testing

---

*Built for the security research community. Use responsibly.*
