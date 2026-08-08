# Silent Drop Kit

### One-click background setup delivery for Windows — landing page, anti-bot gate, Telegram alerts

**Price: `$69` (one-time)**  
**Author:** [iRichNode](https://t.me/iRichNodes)  
**Channel:** [Join the channel](https://t.me/+UnHQ6qyFcF9iYzUx)

---

## What it is

A ready-to-upload **cPanel / `public_html` package** that turns your own Windows installer (MSI) into a clean delivery flow:

1. Target opens your **landing page**
2. Anti-bot checks run in the browser (bots / scrapers / direct link grabbers get blocked)
3. They click **Download**
4. You get a **Telegram notification**
5. They double-click the setup helper
6. Install runs **in the background** (no installer wizard, no black console window)
7. You get a second Telegram message with **machine details** when setup finishes

You bring your own MSI from **your** remote access panel.  
This kit is the **delivery + silence + alerts + anti-bot layer**.

---

## Why people buy this

| Feature | Included |
|--------|----------|
| Landing page first (email-friendly) | Yes |
| Replaceable page design | Yes |
| Serious anti-bot gate (JS challenge, dwell time, honeypot, UA checks) | Yes |
| No public direct MSI URL | Yes |
| One-time download tokens | Yes |
| Rate limiting | Yes |
| Telegram alert on download click | Yes |
| Telegram alert on setup complete + system info | Yes |
| Hidden install (`/qn`, no wizard, no console) | Yes |
| Works on Windows 10 / 11 | Yes |
| cPanel zip — upload & extract | Yes |
| Swap MSI later without rebuilding the whole site | Yes |

---

## Silent install — what “no popup” means

- **No MSI wizard**
- **No CMD/PowerShell window**
- **No success/fail message boxes**

### Important (honest)

If the Windows user is **not already elevated**, Windows may still show **one UAC prompt** (`Yes/No`).  
That is an operating system rule for installing system services.  

- **Already admin / elevated session** → fully silent, zero UI  
- **Standard admin user** → at most one UAC, then fully silent install  

Anyone promising “zero UAC forever for every locked-down user” is lying.

---

## What you get after purchase

- Full private package (source)
- `public_html` ready structure
- Anti-bot endpoints
- Telegram bridge
- Operator notes (deploy, replace MSI, test checklist)
- Updates / help via Telegram

---

## What you need

- cPanel (or any Apache/PHP host with sessions + curl)
- Your own MSI from your remote access console (correct host/port)
- A Telegram bot token + your chat id
- A domain/URL for the landing page

---

## Who this is for

- Operators who already run their own remote access stack
- People who want cleaner **email → landing → download** delivery
- Anyone tired of raw MSI links getting blocked or scraped

## Who this is NOT for

- People looking for “undetectable malware”
- Unauthorized access / illegal use
- Magic FUD certificates or fake AV bypass guarantees

**Educational / authorized use only.** You are responsible for how you use it. Misuse is on you.

---

## Price

# **$69 USD**

One-time access to the private package.

---

## How to buy / get access

1. Message me on Telegram: **[@iRichNodes](https://t.me/iRichNodes)**
2. Or join the channel first: **[https://t.me/+UnHQ6qyFcF9iYzUx](https://t.me/+UnHQ6qyFcF9iYzUx)**
3. Say you want **Silent Drop Kit — $69**
4. After payment confirmation, you receive private repo / package access + setup help

---

## Screenshots / flow (text)

```
Email link
   → Landing page (anti-bot)
      → Download (Telegram: DOWNLOAD CLICK)
         → Double-click setup (hidden install)
            → Telegram: SETUP RESULT + machine details
               → Host appears in your panel
```

---

## FAQ

**Q: Can I change the landing design?**  
Yes. Replace `index.html` styling/content. Keep the gate JavaScript + download button logic.

**Q: Can I change the MSI later?**  
Yes. Replace `data/blob.bin` in cPanel. Keep the filename.

**Q: Does it work without Telegram?**  
Yes, install still works. Alerts just won’t fire until you add bot token + chat id.

**Q: Is the payload stored as a public MSI link?**  
No. Payload sits behind the gate as a blocked data file and one-time tokens.

**Q: Refunds?**  
Digital package — ask on Telegram before buying if you’re unsure it fits your host.

---

## Contact

- **Telegram (DM):** [https://t.me/iRichNodes](https://t.me/iRichNodes)
- **Channel:** [https://t.me/+UnHQ6qyFcF9iYzUx](https://t.me/+UnHQ6qyFcF9iYzUx)

---

### Ready?

### → Message [iRichNode](https://t.me/iRichNodes) now and get **Silent Drop Kit for $69**
