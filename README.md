---

# Phishing Email Analysis – practice\_phish.eml

## 📌 Objective

Analyze a suspected phishing email to extract **Indicators of Compromise (IOCs)**, investigate sender infrastructure, detect malicious URLs, and verify threat characteristics using both manual tools and **MXToolbox**.

---

## 🗂 Files in This Repository

* **`practice_phish.eml`** – The raw phishing email file.
* **`headers.txt`** – Extracted email headers.
* **`ioc_list.txt`** – Final list of IOCs identified from the phishing email.
* **`README.md`** – Documentation of methodology, steps, and outcomes.

---

## 🛠 Tools Used

* **Thunderbird** – Viewing raw email and headers.
* **grep** – Extracting specific patterns from `.eml`.
* **curl** – Testing phishing URLs (resolve & connection).
* **MXToolbox SuperTool** – DNS, SMTP, DMARC, SPF lookups, blacklists, and health reports.
* **Linux terminal** – For header parsing and IOC extraction.

---

## 📍 Steps & Outcomes

### 1. **Extract Email Headers**

```bash
cat practice_phish.eml | grep -i "From:"
cat practice_phish.eml | grep -i "Received:"
```

**Outcome:**

```
From: PayPal Alert <support@paypalsecurity.com>
Received: from mail.fakebanking.com (mail.fakebanking.com. [203.0.113.5])
```

* **Sender Email**: `support@paypalsecurity.com`
* **Mail Server**: `mail.fakebanking.com` (IP: `203.0.113.5`)

---

### 2. **Identify Phishing URLs**

```bash
grep -Eo '(http|https)://[^"]+' practice_phish.eml
```

**Outcome:**

```
http://paypal.verify-now-secure.com/login
```

---

### 3. **Check URL Accessibility**

```bash
curl -I http://paypal.verify-now-secure.com/login
```

**Outcome:**

```
curl: (6) Could not resolve host: paypal.verify-now-secure.com
```

* Domain is **offline or taken down**.

---

### 4. **Search for Urgent/Suspicious Keywords**

```bash
grep -iE "urgent|immediately|suspend|verify|24 hours" practice_phish.eml
```

**Outcome:**

```
Subject: Urgent Action Required: Unusual Activity Detected
<p>To protect your account, we've temporarily suspended your access. Please verify your information within <b>24 hours</b> to avoid permanent suspension.</p>
<p><a href="http://paypal.verify-now-secure.com/login">Click here to restore your account</a></p>
<p>Failure to act immediately may result in account termination.</p>
```

* Keywords detected: **Urgent**, **Suspend**, **Verify**, **24 hours**, **Immediately**.

---

## 🔍 MXToolbox Investigation

### 5. **Header Analyzer**

* Confirmed **spoofed sender**: `support@paypalsecurity.com` does not match legitimate PayPal sending domains.
* Received chain shows origin server: `mail.fakebanking.com (203.0.113.5)`.

---

### 6. **Blacklist Check**

* `203.0.113.5` **is listed** in multiple spam blocklists (suspected phishing activity).

---

### 7. **MX Lookup**

* No valid MX records found for `paypal.verify-now-secure.com` (likely taken down).

---

### 8. **DMARC Record Lookup**

* No DMARC record for subdomain.
* Parent domain (`fakebanking.com`) DMARC:

  ```
  v=DMARC1; p=reject; adkim=r; aspf=r; rua=mailto:dmarc_rua@onsecureserver.net;
  ```
* **Policy:** Reject
* **Alignment:** Relaxed

---

### 9. **SMTP Diagnostics**

* Mail server IP resolves to `203.0.113.5`.
* Fails **Reverse DNS** and **SPF check**.

---

### 10. **Email Health Report**

* Multiple DNS and SMTP configuration failures:

  * No valid **SPF record** for spoofed sender domain.
  * Fails **Reverse DNS Lookup**.
  * Listed on known **blacklists**.

---

## 📄 Final IOCs

**ioc\_list.txt**:

```
Sender Email: support@paypalsecurity.com
Origin Mail Server: mail.fakebanking.com
IP Address: 203.0.113.5
Phishing URL: http://paypal.verify-now-secure.com/login
Suspicious Keywords: Urgent, Suspend, Verify, 24 hours, Immediately
Blacklisted IP: Yes
```

---

## ✅ Conclusion

* The email is a **phishing attempt** pretending to be PayPal.
* Uses **urgency & fear tactics** to lure victims.
* Sent from a **blacklisted IP** with spoofed headers.
* Malicious domain is **offline**, likely taken down.
* Multiple **email security checks failed**.

---

## 📌 Submission Checklist

* [x] `practice_phish.eml` – Raw phishing email
* [x] `headers.txt` – Extracted headers
* [x] `ioc_list.txt` – IOCs from analysis
* [x] `README.md` – Step-by-step report

---

