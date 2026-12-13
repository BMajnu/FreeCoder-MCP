<div align="center">
  <img src="docs/assets/favicon-192.png" alt="FreeCoder MCP Logo" width="92" />
  <h1>FreeCoder MCP</h1>
  <p><strong>Free Zero-Credit AI Coding, Persistent Memory &amp; Master AI Video MCP Host for Windows</strong></p>
  <p><em>Desktop App <code>v2.4.4</code> &bull; 43 Native MCP Tools &bull; Browser Bridge Extension <code>v3.0.0</code> &bull; Powered by TechZone IT</em></p>

  <p>
    <a href="https://bmajnu.github.io/FreeCoder-MCP/"><img src="https://img.shields.io/badge/Website-EN%20%7C%20%E0%A6%AC%E0%A6%BE%E0%A6%82%E0%A6%B2%E0%A6%BE-0284c7?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Official Website" /></a>
    <a href="https://github.com/BMajnu/FreeCoder-MCP/releases/latest/download/FreeCoderMCP-Setup-2.4.4.exe"><img src="https://img.shields.io/badge/Download-FreeCoderMCP--Setup--2.4.4.exe-16a34a?style=for-the-badge&logo=windows&logoColor=white" alt="Download Windows Installer" /></a>
    <a href="https://github.com/BMajnu/FreeCoder-MCP/releases"><img src="https://img.shields.io/badge/Release-v2.4.4-4f46e5?style=for-the-badge" alt="Release v2.4.4" /></a>
    <a href="https://github.com/BMajnu"><img src="https://img.shields.io/badge/Developer-BMajnu-0f172a?style=for-the-badge&logo=github&logoColor=white" alt="Developer BMajnu" /></a>
  </p>

  <br />
  <img src="docs/screenshots/01-mission-control.png" alt="FreeCoder MCP Mission Control Dashboard" width="920" />
</div>

---

## What's New in `v2.4.4`

- **On-Demand Studio Audio & Miking Production Skill (`audio-production` v1):** Added a built-in Lead Audio Director & Deterministic Studio Audio/Miking Engineering playbook via `load_skill({ skillId: "audio-production" })` (plus MCP prompt `audio_production_guide`) covering AI Music/Gojol lyrics & phonetic engineering, voiceover EQ + parallel damped `280ms/560ms` echo & `38ms` pre-delay hall matrix, vocal-pocket sidechain ducking, 50ms RMS valley slicing, `-14 LUFS` mastering, 4-mode Cloud Sandbox vs. Local PC routing, and mandatory 25s Direct-Listening QC.
- **Gemini Remote Computer / Network Access Auto-Allow & Zero-Race Stop Guard (Extension `v3.0.0`):** Expanded Auto-Allow to also automatically click `Allow` on Gemini's Remote Computer / Cloud Sandbox Network Access permission cards (`"run code with network access ... saved in a remote computer"`), in addition to `Always allow` / `Allow once` on MCP tool cards, while strictly blacklisting `Don't allow`, `Learn more`, and `Review permissions`.
- **Auto-CDP `attach_media_to_chat` & Truthful Upload Reporting:** In Native MCP `remoteMode`, `attach_media_to_chat` now automatically triggers `browser_control` `upload_file` via the connected Chrome/Brave Bridge so local media/ZIP files upload straight into the active Gemini chat composer (bypassing Cloud Sandbox `503` blocks on `ngrok-free.dev`) with zero Windows File Explorer dialog and truthful `uploadedToChat` / `verifiedReady` status reporting.
- **Anti-Amnesia Recall & On-Demand `video-production` v11 Skill:** Enforces full conversation-history, `plan.md`, and `manage_memory` review on every turn, preserves Cloud Sandbox vs. Local Windows PC execution routing, and keeps the Studio Kinetic Video Engine modular via `load_skill({ skillId: "video-production" })`.
- **Global Two-Tier Persistent Memory (`manage_memory` / `mem`) & 43 Native Windows MCP Tools:** Lightweight summary `action:"list"` scan, selective Markdown `action:"get"`, `screen_record`, `media_download`, `media_stock_search`, `export_chat_media`, `media_workflow`, signed `mediaTransferUrls`, and `browser_control` (`media_list`, `fetch_media`, `download_media`, `upload_file`).

---

## Why FreeCoder MCP?

Stop burning **$20–$200/month** on paid AI IDE credits or API fees. **FreeCoder MCP** *(formerly Unified Terminal Commander)* turns your everyday **Google Gemini**, **Claude**, **ChatGPT**, **DeepSeek**, **Qwen**, and **Kimi** web chats into a full-power **Principal Software Engineer** with direct, live access to your local Windows workstation (`C:\`, `D:\`, `G:\`), stateful PowerShell, persistent memory, surgical file editing, Git, live Chrome/Brave browser automation, and **4-Mode AI Video & Remotion / FFmpeg rendering**.

| Capability | What You Get (100% Zero-Credit) |
| :--- | :--- |
| **Zero-Credit AI Coding** | Connect 23+ web AI platforms directly to **43 native Windows MCP tools** with `$0` API cost. |
| **Persistent Agent Memory (`v2.4.4`)** | Two-tier `manage_memory` store: cheap summary `list` scan -> selective full-Markdown `get` expand across all projects. |
| **Master AI Video & Studio Audio** | On-demand `video-production` (v11) & `audio-production` (v1) skills, 4-Mode Hybrid/Local/Sandbox pipeline, Media Sniffer, `screen_record`, Remotion & FFmpeg rendering. |
| **Ultra-Fast Live Browser (`v3.0.0`)** | Cached CDP sessions, single-IPC DOM waits, `webRequest` media sniffer, and event-driven tab control over Chrome/Brave/Edge. |
| **AI & Manual `.ZIP` Plugin Hub** | Install MCP plugins and Agent Skills from `.zip` archives or local codebases in one click. |
| **Zero-Admin Windows Setup** | Single-file `FreeCoderMCP-Setup-2.4.4.exe` installer — installs cleanly in 30 seconds without admin rights. |

---

## 🇧🇩 বাংলা পরিচিতি (`v2.4.4` — Zero-Credit AI Coding, Persistent Memory, AI ভিডিও ও অডিও)

**FreeCoder MCP** হলো সম্পূর্ণ ফ্রি ও ওপেন-সোর্স Windows MCP Host এবং ব্রাউজার এক্সটেনশন—যার মাধ্যমে আপনি কোনো API খরচ বা পেইড IDE ক্রেডিট ছাড়াই আপনার সাধারণ **Gemini, Claude, ChatGPT, DeepSeek বা Qwen** ব্যবহার করে সরাসরি আপনার পিসিতে কোডিং, অটোমেশন ও প্রফেশনাল AI ভিডিও এবং স্টুডিও অডিও প্রোডাকশন করতে পারবেন।

- **নতুন অন-ডিমান্ড স্টুডিও অডিও ও মাইকিং স্কিল (`audio-production` v1):** `load_skill({ skillId: "audio-production" })` এর মাধ্যমে AI গজল/মিউজিক লিরিক্স, ভয়েসওভার EQ ও ড্যাম্পড ইকো ম্যাট্রিক্স, সাইডচেইন ডাকিং, `-14 LUFS` মাস্টারিং এবং বাধ্যতামূলক ডিরেক্ট-লিসেনিং QC গেট।
- **Gemini Remote Computer অটো-এলাও ও জিরো-রেস Stop গার্ড:** MCP পারমিশন কার্ডের পাশাপাশি Gemini-এর Remote Computer / Cloud Sandbox নেটওয়ার্ক অ্যাক্সেস কার্ডেও অটোমেটিক `Allow` ক্লিক (`Don't allow` / `Learn more` কঠোরভাবে ব্ল্যাকলিস্টেড) এবং Stop বাটনের দুর্ঘটনাজনিত ক্লিক সম্পূর্ণ বন্ধ।
- **অটো-CDP `attach_media_to_chat` ও জিরো-ডায়ালগ ফাইল আপলোড:** রিমোট মোডে `attach_media_to_chat` কল করলেই Chrome/Brave ব্রিজের মাধ্যমে লোকাল মিডিয়া/ZIP ফাইল সরাসরি Gemini চ্যাট কম্পোজারে আপলোড হয় (কোনো File Explorer পপআপ ছাড়াই) এবং সত্যিকারের আপলোড স্ট্যাটাস রিপোর্ট করে।
- **Anti-Amnesia কনটেক্সট ও অন-ডিমান্ড `video-production` (v11) স্কিল:** প্রতি টার্নের আগে পূর্বের চ্যাট হিস্ট্রি, `plan.md` ও `manage_memory` রিভিউ নিশ্চিত করা হয়েছে এবং Cloud Sandbox বনাম Local PC টার্গেট রাউটিং যুক্ত আছে।
- **Persistent Two-Tier Memory (`manage_memory`) ও ৪৩টি নেটিভ Windows MCP টুল:** স্থায়ী মেমোরি, `C:\`, `D:\`, `G:\` ফাইল এডিট, PowerShell, Git, স্ক্রিন রেকর্ডিং ও লাইভ ব্রাউজার অটোমেশন।
- **সহজ ইনস্টলেশন:** নিচের বাটন থেকে `FreeCoderMCP-Setup-2.4.4.exe` ডাউনলোড করে ইনস্টল করলেই কাজ শুরু!

👉 **পূর্ণাঙ্গ বাংলা ও ইংরেজি গাইড দেখুন:** [https://bmajnu.github.io/FreeCoder-MCP/?lang=bn](https://bmajnu.github.io/FreeCoder-MCP/?lang=bn)

---

## Quick 3-Step Setup

1. **Download & Install:** Run [FreeCoderMCP-Setup-2.4.4.exe](https://github.com/BMajnu/FreeCoder-MCP/releases/latest/download/FreeCoderMCP-Setup-2.4.4.exe) (no administrator privileges required).
2. **Connect Your AI:** Open **MCP Setup** in FreeCoder MCP, start a Quick Tunnel or free permanent ngrok domain, and paste your private URL into Gemini, Claude, ChatGPT, or Cursor — or load the auto-synced **FreeCoder MCP Bridge** browser extension.
3. **Start Building:** Ask your AI to inspect files, edit code, recall/save persistent memories, run builds, or render videos directly on your Windows PC.

---

## Developer & Organization

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/assets/BMajnu.jpg" alt="Badiuzzaman Majnu" width="96" /><br />
      <strong>Badiuzzaman Majnu</strong><br />
      <sub>Designer &bull; Developer &bull; Freelancer</sub><br />
      <em>“Crafting digital experiences with passion and precision”</em><br /><br />
      <a href="https://wa.me/8801796072129"><img src="https://img.shields.io/badge/WhatsApp-25D366?style=flat-square&logo=whatsapp&logoColor=white" alt="WhatsApp" /></a>
      <a href="https://t.me/+8801796072129"><img src="https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram" /></a>
      <a href="mailto:badiuzzamanmajnu786@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
      <a href="https://www.facebook.com/bmajnu786"><img src="https://img.shields.io/badge/Facebook-1877F2?style=flat-square&logo=facebook&logoColor=white" alt="Facebook" /></a>
    </td>
    <td align="center" width="50%">
      <img src="docs/assets/techzone-logo.png" alt="TechZone IT Logo" width="120" /><br />
      <strong>TechZone IT (টেকজোন আইটি)</strong><br />
      <em>“সকল প্রযুক্তি সমাধান এক জায়গায়”</em><br /><br />
      <a href="https://maps.google.com/?q=Aditmari,Lalmonirhat">Station Road, Aditmari, Lalmonirhat</a><br />
      <sub>স্টেশন রোড, আদিতমারী, লালমনিরহাট</sub><br /><br />
      <code>+8801796072129</code> &bull; <code>01717444557</code><br />
      <sub>Software &amp; AI Apps &bull; Web &amp; Automation &bull; Graphics &amp; Design &bull; IT Training</sub>
    </td>
  </tr>
</table>
