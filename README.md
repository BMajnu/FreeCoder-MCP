<div align="center">
  <img src="docs/assets/favicon-192.png" alt="FreeCoder MCP Logo" width="92" />
  <h1>FreeCoder MCP</h1>
  <p><strong>Free Zero-Credit AI Coding, Persistent Memory &amp; Master AI Video MCP Host for Windows</strong></p>
  <p><em>Desktop App <code>v2.4.3</code> &bull; 43 Native MCP Tools &bull; Browser Bridge Extension <code>v3.0.0</code> &bull; Powered by TechZone IT</em></p>

  <p>
    <a href="https://bmajnu.github.io/FreeCoder-MCP/"><img src="https://img.shields.io/badge/Website-EN%20%7C%20%E0%A6%AC%E0%A6%BE%E0%A6%82%E0%A6%B2%E0%A6%BE-0284c7?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Official Website" /></a>
    <a href="https://github.com/BMajnu/FreeCoder-MCP/releases/latest/download/FreeCoderMCP-Setup-2.4.3.exe"><img src="https://img.shields.io/badge/Download-FreeCoderMCP--Setup--2.4.3.exe-16a34a?style=for-the-badge&logo=windows&logoColor=white" alt="Download Windows Installer" /></a>
    <a href="https://github.com/BMajnu/FreeCoder-MCP/releases"><img src="https://img.shields.io/badge/Release-v2.4.3-4f46e5?style=for-the-badge" alt="Release v2.4.3" /></a>
    <a href="https://github.com/BMajnu"><img src="https://img.shields.io/badge/Developer-BMajnu-0f172a?style=for-the-badge&logo=github&logoColor=white" alt="Developer BMajnu" /></a>
  </p>

  <br />
  <img src="docs/screenshots/01-mission-control.png" alt="FreeCoder MCP Mission Control Dashboard" width="920" />
</div>

---

## What's New in `v2.4.3`

- **Gemini Auto-Allow (`Always allow`) & Zero-Race Stop Guard (Extension `v3.0.0`):** Automatically clicks `Always allow` (with fallback to `Allow once` and CDP `TRUSTED_CLICK` retry across Shadow DOM) on Gemini's native MCP permission cards when Auto/Full-Auto is enabled, while strictly blacklisting `Don't allow` / `Review permissions`. Hardened Auto-Continue with a zero-race Stop-button guard so submitted follow-up prompts are never accidentally cancelled.
- **Anti-Amnesia Recall & Cloud Sandbox vs. Local PC Target Routing:** Enforces full conversation-history, `plan.md`, and `manage_memory` review on every turn, and preserves the user's explicit execution/render target (Cloud Sandbox vs. Local Windows PC) with clean bidirectional file sync.
- **On-Demand Modular AI Video Production Skill (`video-production` v11):** Moved the full Studio Deterministic Kinetic Video Engine (zero-box `#FACC15` GPU subtitles, procedural inline SVG + deterministic Lottie, 3-track studio sound design with `-14 dB` to `-13 dB` active RMS SFX, `480p` -> `1080p` QA gate, and 4-mode Cloud/Local routing) into an on-demand `load_skill({ skillId: "video-production" })` module so base coding prompts stay lean.
- **Zero-Dialog Native CDP File Upload (`browser_control` `upload_file`):** Uploads local images, videos, PDFs, or archives straight into Gemini/ChatGPT/AI Studio chat inputs via CDP `DOM.setFileInputFiles` + `Page.setInterceptFileChooserDialog` (zero Windows File Explorer popup) with automatic upload-preview completion verification.
- **Global Two-Tier Persistent Memory System (`manage_memory` / `mem`):** Agents scan compact 1-line summaries via `action:"list"` (minimal token cost), selectively expand full Markdown docs via `action:"get"`, and proactively save reusable discoveries via `action:"save"`.
- **43 Native Windows MCP Tools & Built-in Media Sniffer:** Full suite including `manage_memory`, `screen_record`, `media_download`, `media_stock_search`, `export_chat_media`, `media_workflow`, signed zero-bloat `mediaTransferUrls`, and `browser_control` (`media_list`, `fetch_media`, `download_media`, `upload_file`).

---

## Why FreeCoder MCP?

Stop burning **$20–$200/month** on paid AI IDE credits or API fees. **FreeCoder MCP** *(formerly Unified Terminal Commander)* turns your everyday **Google Gemini**, **Claude**, **ChatGPT**, **DeepSeek**, **Qwen**, and **Kimi** web chats into a full-power **Principal Software Engineer** with direct, live access to your local Windows workstation (`C:\`, `D:\`, `G:\`), stateful PowerShell, persistent memory, surgical file editing, Git, live Chrome/Brave browser automation, and **4-Mode AI Video & Remotion / FFmpeg rendering**.

| Capability | What You Get (100% Zero-Credit) |
| :--- | :--- |
| **Zero-Credit AI Coding** | Connect 23+ web AI platforms directly to **43 native Windows MCP tools** with `$0` API cost. |
| **Persistent Agent Memory (`v2.4.3`)** | Two-tier `manage_memory` store: cheap summary `list` scan -> selective full-Markdown `get` expand across all projects. |
| **Master AI Video & Motion Graphics** | 4-Mode Hybrid/Local/Sandbox pipeline, built-in Media Sniffer, `screen_record`, Remotion & FFmpeg rendering. |
| **Ultra-Fast Live Browser (`v3.0.0`)** | Cached CDP sessions, single-IPC DOM waits, `webRequest` media sniffer, and event-driven tab control over Chrome/Brave/Edge. |
| **AI & Manual `.ZIP` Plugin Hub** | Install MCP plugins and Agent Skills from `.zip` archives or local codebases in one click. |
| **Zero-Admin Windows Setup** | Single-file `FreeCoderMCP-Setup-2.4.3.exe` installer — installs cleanly in 30 seconds without admin rights. |

---

## 🇧🇩 বাংলা পরিচিতি (`v2.4.3` — Zero-Credit AI Coding, Persistent Memory ও AI ভিডিও)

**FreeCoder MCP** হলো সম্পূর্ণ ফ্রি ও ওপেন-সোর্স Windows MCP Host এবং ব্রাউজার এক্সটেনশন—যার মাধ্যমে আপনি কোনো API খরচ বা পেইড IDE ক্রেডিট ছাড়াই আপনার সাধারণ **Gemini, Claude, ChatGPT, DeepSeek বা Qwen** ব্যবহার করে সরাসরি আপনার পিসিতে কোডিং, অটোমেশন ও প্রফেশনাল AI ভিডিও প্রোডাকশন করতে পারবেন।

- **অটো-এলাও (`Always allow`) ও জিরো-রেস Stop গার্ড:** Gemini-এর MCP পারমিশন কার্ডে অটোমেটিক `Always allow` ক্লিক (Shadow DOM ও CDP ক্লিক সাপোর্টসহ) এবং অটো-কন্টিনিউ করার পর দুর্ঘটনাবশত Stop বাটনে ক্লিক পড়া সম্পূর্ণ বন্ধ করা হয়েছে।
- **Anti-Amnesia কনটেক্সট ও অন-ডিমান্ড `video-production` স্কিল:** প্রতি টার্নের আগে পূর্বের চ্যাট হিস্ট্রি, `plan.md` ও `manage_memory` রিভিউ নিশ্চিত করা হয়েছে, Cloud Sandbox বনাম Local PC টার্গেট রাউটিং যোগ হয়েছে এবং ভারী AI ভিডিও ইঞ্জিন (v11) অন-ডিমান্ড স্কিলে (`load_skill`) সরানো হয়েছে।
- **জিরো-ডায়ালগ ফাইল আপলোড (`browser_control` `upload_file`):** Windows File Explorer পপআপ ছাড়াই সরাসরি Gemini/ChatGPT চ্যাটে লোকাল ফাইল আপলোড ও প্রিভিউ কমপ্লিশন ভেরিফিকেশন।
- **নতুন Persistent Two-Tier Memory (`manage_memory`):** যেকোনো প্রোজেক্ট বা কাজের নতুন আবিষ্কার, ফিক্স ও ওয়ার্কফ্লো স্থায়ীভাবে সেভ থাকবে—এজেন্ট প্রথমে হালকা সামারি লিস্ট দেখবে এবং প্রয়োজনে নির্দিষ্ট মেমোরির ফুল Markdown ডক এক্সপ্যান্ড করে রিইউজ করবে।
- **৪৩টি নেটিভ Windows MCP টুল:** AI সরাসরি আপনার `C:\`, `D:\`, `G:\` ড্রাইভের ফাইল এডিট, PowerShell কমান্ড, Git, স্ক্রিন রেকর্ডিং ও লাইভ ব্রাউজার অটোমেশন করবে।
- **সহজ ইনস্টলেশন:** নিচের বাটন থেকে `FreeCoderMCP-Setup-2.4.3.exe` ডাউনলোড করে ইনস্টল করলেই কাজ শুরু!

👉 **পূর্ণাঙ্গ বাংলা ও ইংরেজি গাইড দেখুন:** [https://bmajnu.github.io/FreeCoder-MCP/?lang=bn](https://bmajnu.github.io/FreeCoder-MCP/?lang=bn)

---

## Quick 3-Step Setup

1. **Download & Install:** Run [FreeCoderMCP-Setup-2.4.3.exe](https://github.com/BMajnu/FreeCoder-MCP/releases/latest/download/FreeCoderMCP-Setup-2.4.3.exe) (no administrator privileges required).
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
