# GuardSMS — Intelligent SMS Threat Detection

A professional Android app that analyzes incoming SMS messages for phishing, fraud, malware, and scam threats in real-time using community-powered threat intelligence.

---

## Features

- **Real-time SMS analysis** — Incoming messages are intercepted, analyzed, and classified instantly
- **Threat detection engine** — Keyword matching, pattern detection, domain reputation, URL shortener detection
- **Community threat database** — Flagged domains/URLs shared as hashes across all users
- **Red Flag button** — Users can manually flag messages; domains are auto-reported to the community list
- **Message preview** — Full message detail with threat breakdown
- **Contact sync** — Identifies senders not in your contacts ("Not in your contacts" warning)
- **Automatic deletion** — Messages deleted from Supabase after 24 hours
- **Report system** — Submit domains, URLs, or raw messages to the community
- **Privacy-first** — Messages/contacts stored raw; only URLs/domains/links are hashed
- **Sign in / Sign up** — Supabase Auth with email and password
- **Clean professional UI** — Tab navigation, status chips, stat cards, bottom sheets

---

## Setup

### 1. Supabase

1. Open your Supabase project at https://lrnvnbnnxuynaalggdtr.supabase.co
2. Go to **SQL Editor** → paste and run `supabase_schema.sql`
3. Enable **Email Auth** under Authentication → Providers
4. Copy your **anon/public key** from Settings → API

### 2. Environment Variables

In **Codemagic** → App Settings → Environment Variables → Group: `guardsms_env`, add:

| Variable | Value |
|---|---|
| `SUPABASE_URL` | `https://lrnvnbnnxuynaalggdtr.supabase.co` |
| `SUPABASE_ANON_KEY` | Your Supabase anon/public key |

### 3. Build with Codemagic

1. Connect this repo to Codemagic
2. Use the provided `codemagic.yaml`
3. Trigger a build — APK will be generated automatically

### 4. Local build

```bash
export SUPABASE_URL="https://lrnvnbnnxuynaalggdtr.supabase.co"
export SUPABASE_ANON_KEY="your_anon_key_here"
./gradlew assembleDebug
```

---

## Architecture

```
GuardSMS/
├── data/
│   ├── remote/         Supabase client
│   └── repository/     GuardRepository (all DB operations)
├── domain/
│   └── model/          Data classes (SmsMessage, FlaggedDomain, Contact…)
├── presentation/
│   ├── auth/           Login / SignUp / AuthViewModel
│   ├── dashboard/      Home stats + recent activity
│   ├── messages/       Message list with tabs (All/Flagged/Safe)
│   ├── reports/        Community flagged domains + user reports
│   ├── contacts/       Contact sync and list
│   ├── settings/       Account, privacy policy, version
│   └── common/         Shared adapters and dialogs
├── service/
│   ├── SmsReceiver     Broadcasts interceptor
│   ├── SmsAnalysisService  Foreground analysis + notifications
│   └── CleanupWorker   WorkManager 24h cleanup job
└── utils/
    ├── HashUtils        SHA-256 hashing + domain extraction
    ├── LinkExtractor    URL/domain extraction from SMS text
    └── SmsAnalyzer      Core threat detection engine
```

---

## Database Storage Policy

| Data | Storage | Retention |
|---|---|---|
| SMS message body | Raw text | **24 hours**, then auto-deleted |
| Sender phone number | Raw | 24 hours |
| Contact name + phone | Raw | Permanent (until account deletion) |
| URLs extracted from SMS | **SHA-256 hash only** | Permanent |
| Domains extracted from SMS | **SHA-256 hash only** | Permanent |
| Flagged domain | Raw domain + hash | Permanent |
| Report content | Raw text | Permanent |

---

## Privacy Policy

See `strings.xml` → `privacy_content` for the full in-app privacy policy text.

---

## Permissions Required

| Permission | Purpose |
|---|---|
| `RECEIVE_SMS` | Intercept incoming SMS for analysis |
| `READ_SMS` | Read SMS content |
| `READ_CONTACTS` | Identify if sender is in contacts |
| `INTERNET` | Sync with Supabase |
| `POST_NOTIFICATIONS` | Show threat alerts |
| `FOREGROUND_SERVICE` | Background analysis |
