<div align="center">

# ☁️ SPLATECK

**A fast, minimal, dark-themed real-time messenger built with pure HTML/JS and powered by Supabase.**

[![Live Demo](https://shields.io)](https://github.io)
[![Supabase](https://shields.io)](https://supabase.com)
[![License](https://shields.io)](#)

*Lightweight single-file architecture — zero heavy frameworks, instant message delivery, and seamless mobile packaging.*

</div>

---

## ✨ Key Features

| Feature | Description |
| :--- | :--- |
| ⚡ **Real-Time Messaging** | Instant message delivery and live chat updates without page reloads via **Supabase Realtime**. |
| 🔐 **Multi-Provider Auth** | Quick sign-in and registration via **Google**, **GitHub**, or **Email/Password**. |
| 👤 **Custom Profiles** | Personalize your identity with unique `@usernames`, display names, and avatars. |
| 💬 **Interactive Chats** | Support for global rooms, private direct messages, reply threads, and media attachments. |
| 🌑 **Modern Dark UI** | Sleek, eye-friendly dark interface designed for both desktop browsers and mobile screens. |
| 📱 **Mobile Ready** | Built as a single `index.html` file — easily wrappable into native **Android (`.apk`)** and **iOS (`.ipa`)** apps via Capacitor. |

---

## 🛠️ Tech Stack

* **Frontend:** Vanilla HTML5, CSS3, JavaScript (ES6+)
* **Backend & Database:** [Supabase](https://supabase.com) (PostgreSQL + Realtime Subscriptions + Row Level Security)
* **Authentication:** Supabase Auth (OAuth 2.0 for Google & GitHub)
* **Hosting:** GitHub Pages

---

## 🚀 Quick Start & Local Setup

Want to run your own instance of **SPLATECK**? It takes less than 3 minutes:

### 1. Clone the repository
```bash
git clone https://github.com
cd splateck
```

### 2. Configure Supabase
1. Create a free project on [Supabase](https://supabase.com).
2. Run the SQL setup in **SQL Editor** to create the `messages` and `profiles` tables with Realtime enabled.
3. Enable **Email**, **Google**, and **GitHub** providers under **Authentication → Providers**.

### 3. Connect Your Keys
Open `index.html` and replace the Supabase credentials with your own project URL and `anon` public key:
```javascript
const SUPABASE_URL = 'YOUR_SUPABASE_PROJECT_URL';
const SUPABASE_ANON_KEY = 'YOUR_SUPABASE_ANON_KEY';
```

### 4. Launch
Simply open `index.html` in any modern browser or host it via **GitHub Pages** / **Vercel**.

---

## 🗺️ Roadmap

- [x] Real-time global & private messaging
- [x] Custom `@username` system and user profiles
- [x] Google & GitHub OAuth authentication
- [ ] Voice messages & file attachments via Supabase Storage
- [ ] Read receipts & online presence indicators
- [ ] Official `.apk` (Android) and `.ipa` (iOS) builds

---

<div align="center">
  <sub>Built with ❤️ by <a href="https://github.com">babyl0nSqwer</a></sub>
</div>
