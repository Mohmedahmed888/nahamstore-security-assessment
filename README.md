# NahamStore — Web Application Security Assessment

<p align="center">
  <img src="img/logo.png" alt="ECU" width="160"/>
</p>

<p align="center">
  <b>Software Security Course Project — Egyptian Chinese University (ECU)</b><br/>
  Hands-on web application security assessment of the
  <a href="https://tryhackme.com/room/nahamstore"><b>NahamStore</b></a> room on TryHackMe.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-TryHackMe-red?style=flat-square" />
  <img src="https://img.shields.io/badge/target-NahamStore-black?style=flat-square" />
  <img src="https://img.shields.io/badge/pages-37-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/status-complete-success?style=flat-square" />
</p>

---

## 📄 Full Report

👉 **[NahamStore_Report.pdf](./NahamStore_Report.pdf)** — the complete 37-page technical
report: vulnerability description, steps/tools/payloads, screenshots, security impact and
mitigation for every task below, plus an Introduction, Methodology and Conclusion.

## 🎯 Scope

| Task | Area | Status |
|:---:|---|:---:|
| 1 | NahamStore (intro) | ✅ |
| 2 | Setup | ✅ |
| 3 | Recon | ✅ |
| 4 | XSS | ✅ |
| 7 | IDOR | ✅ |
| 12 | SQL Injection | ✅ |
| 8 | LFI | ✅ *(extra)* |

<p align="center">
  <img src="img/room_progress_final.png" alt="Final room progress" width="650"/>
  <br/><sub>Final TryHackMe room progress — all in-scope tasks completed, plus the extra LFI task.</sub>
</p>

---

## 🔍 Task 3 — Reconnaissance

Active/passive subdomain enumeration and content discovery uncovered a forgotten development
subdomain exposing an internal staff/stock API.

| | |
|---|---|
| ![ffuf](img/ffuf_subs.png) | ![sublist3r](img/sublist3r.png) |
| `ffuf` vhost fuzzing | `Sublist3r` passive enumeration |
| ![nmap](img/nmap.png) | ![staff leak](img/recon_staff.png) |
| `nmap` service scan | Exposed staff/stock data on the dev subdomain |

**Tools:** ffuf · Sublist3r · nmap · dirsearch

---

## 💉 Task 4 — Cross-Site Scripting (XSS)

Reflected, stored, and DOM/JS-context injection points discovered across search, product and
discount-code parameters — including a hidden parameter surfaced with `Arjun`.

| | |
|---|---|
| ![reflected](img/xss_search_alert.png) | ![stored](img/xss_q4_injected.png) |
| Reflected XSS — search parameter | Stored XSS — persists across requests |
| ![arjun](img/xss_arjun.png) | ![discount](img/xss_discount.png) |
| `Arjun` hidden-parameter discovery | JS-context injection via discount code |

**Tools:** Burp Suite · Arjun · manual payload crafting

---

## 🔑 Task 7 — Insecure Direct Object Reference (IDOR)

Manipulating `address_id` and `id`/`user_id` parameters disclosed other customers' saved
addresses and order details without any authorisation check.

| | |
|---|---|
| ![address leak](img/idor_addr_leak_raw.png) | ![bypass](img/idor_bypass.png) |
| Raw request/response leaking another user's address | Parameter-based authorisation bypass |

**Tools:** Burp Suite (Proxy & Repeater)

---

## 🗄️ Task 12 — SQL Injection

In-band (error-based/UNION) injection on the product `id` parameter, and blind
(boolean/time-based) injection on `order_number` in the `/returns` endpoint — both fully
automated with `sqlmap`.

| | |
|---|---|
| ![error](img/sqli_error.png) | ![dump](img/sqli_dump1_table.png) |
| In-band SQL error triggered | `sqlmap` dumping the database table + flag |
| ![blind](img/sqli_blind_confirm.png) | ![flag2](img/sqli_flag2_correct.png) |
| Blind injection confirmed on `/returns` | Flag 2 recovered and verified |

**Tools:** sqlmap · Burp Suite

---

## 📁 Extra — Task 8: Local File Inclusion (LFI)

Path traversal in the `/product/picture/?file=` parameter allowed arbitrary file read outside
the web root.

| | |
|---|---|
| ![param](img/lfi_find_param.png) | ![exploit](img/lfi_exploit.png) |
| Discovering the vulnerable parameter | Path-traversal exploit reading `/lfi/flag.txt` |

---

## 🛠️ Tools Used

`OpenVPN` · `ffuf` · `Sublist3r` · `Nmap` · `dirsearch` · `Arjun` · `Burp Suite` · `sqlmap` · `Firefox`

## 📂 Repository Contents

```
.
├── NahamStore_Report.pdf   # Full 37-page technical report
├── report.html             # Report source (HTML)
├── img/                    # All screenshots referenced in the report
└── README.md
```

## ⚠️ Disclaimer

All testing was performed exclusively against the authorised TryHackMe lab environment
(NahamStore room). No systems outside the provided scope were touched. This repository is for
academic/educational purposes only, as part of a Software Security course project at the
Egyptian Chinese University.


---

<p align="center"><sub>Made as part of the Software Security course project — ECU.</sub>sub></p>p>
</sub>
