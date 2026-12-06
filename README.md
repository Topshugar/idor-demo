# Bug Hunt - File Finder

A simple, static pentesting helper for authorized labs and CTFs.

No server. No data leaves your browser. All analysis runs locally in JavaScript.

Live demo: `https://YOUR-USERNAME.github.io/idor-demo/`

## What it does

### 1. IDOR Link Generator
Paste a base URL and a range, it generates clickable links to test.

Example:
- Base: `https://example.com/download-transcript/`
- Range: `1` to `20`
- Output: Links for `1.txt`, `2.txt`, `3.txt`...

Useful for: IDOR, predictable IDs, leaked transcripts, backups, invoices.

### 2. File Analyzer
Drop `.txt`, `.log`, `.json`, `.csv`, `.xml` files you downloaded from a lab you are authorized to test.

It searches for:
- Keywords: `password`, `passwd`, `api_key`, `secret`, `token`, `auth`, `credential`, `private_key`
- Patterns: emails, JWTs, `sk-` keys, AWS `AKIA` keys, long tokens
- **Your Custom Regex:** e.g. `flag\{.*?\}`, `CTF\{.*?\}`, `(?i)password\s*[:=]\s*\S+`

### 3. Decoder
Paste an encoded string, it tries:
- Base64
- URL decoding
- Hex decoding

## How to use

1. Clone / open the site
2. For IDOR: enter base URL, click Generate Links, open each link
3. For files: download files from the lab, drop them in, click Search Files
4. For encoded secrets: paste into Decoder

## Example workflows

**PortSwigger - IDOR Transcript:**
- Base URL: `https://<lab-id>.web-security-academy.net/download-transcript/`
- Check 1-20, look for password pattern

**CTF - Flag hunt:**
- Drop all downloaded files
- Custom Regex: `flag\{.*?\}`

**Log leak:**
- Drop log file
- Keywords: `token, secret, auth`
- Custom Regex: `(?i)token\s*[:=]\s*\S+`

## Tech

- Single `index.html` - HTML + CSS + JS
- Hosted on GitHub Pages
- No dependencies, no backend

## Legal / Ethics

Use only on systems you own or have explicit permission to test.
e.g. PortSwigger Web Security Academy, Hack The Box, TryHackMe, CTFs.

Do not use this to access private data without authorization.