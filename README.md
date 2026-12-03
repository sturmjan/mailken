# Mailken

**https://mailken.com**

*AI Outlook Assistant*

**English** · [Česky](#česky)

AI add-in for **classic Outlook on Windows**: it summarizes e-mails, drafts replies, tracks what you are waiting for and checks a message before you send it. Currently **free for testing**, no license and no limits.

**[⬇ Download the installer (Windows, 70 MB)](https://github.com/sturmjan/outlook-releases/releases/latest/download/AIOutlookAddin-Setup.exe)** · [All releases](https://github.com/sturmjan/outlook-releases/releases)

> **Windows may show a warning when you run it.** The installer is not signed with a paid code-signing certificate yet, so SmartScreen may say "Windows protected your PC". This is expected. Click **More info**, then **Run anyway**. The SHA-256 checksum is in every release so you can verify the file before running it.

## Features

- **AI panel next to the e-mail**: message summary, action items, a suggested reply and a one-sentence quick reply. The panel can be unpinned into a floating side strip so it does not take space on small screens.
- **Reply guide** and text improvement for what you are writing.
- **Pre-send check** that runs in the background and never freezes Outlook.
- **Message safety check** (suspicious links, spoofed sender, phishing).
- **AI search** in your mail using natural language, thread summary, translation and a "what did I miss" overview.
- **Dashboard**: items to handle, awaiting reply, watched messages, tasks and reminders in one place.
- **AI calendar**: create and edit events, including recurring ones, in natural language, with Google Calendar sync.
- **Newsletter unsubscribe** and mailbox analysis.
- **MCP for Claude Code**: Claude Code can work with Outlook with your approval.

AI runs through the provider you choose in the settings: Claude, OpenAI, DeepSeek, or a Claude Code / Codex login.

## Requirements

- Windows 10 or 11 (64-bit)
- **Classic** desktop Outlook (Microsoft 365 / Outlook 2016 or newer). **The new Outlook and Outlook on the web are not supported.**
- .NET Framework 4.7.2 or newer and the VSTO Runtime (the installer installs it if missing)
- An API key for your chosen AI provider, or a Claude Code / Codex login

## Installation

1. Download the installer (link above) and run it.
2. If a blue SmartScreen screen appears, choose **More info → Run anyway**.
3. Go through the wizard and let it install the VSTO Runtime if it offers to.
4. Start Outlook. New AI buttons appear on the **Home** tab (AI panel, AI reply, Ask AI, ...).
5. In the add-in settings choose an AI provider and enter its key.

Uninstall: Windows Settings → Apps → AI Outlook Asistent (the installer still uses this name).

## Privacy

The add-in sends the content of messages you process to the AI provider you chose. It sends nothing else; error reports are only sent when you click to send them.

## Status

Test version (beta), it may contain bugs. Send feedback via [Issues](https://github.com/sturmjan/outlook-releases/issues) or at https://mailken.com.

Author: Jan Sturm · https://mailken.com

---

# Česky

**Mailken** · https://mailken.com

AI doplněk pro **klasický Outlook na Windows**: shrnuje e-maily, navrhuje odpovědi, hlídá, na co čekáte odpověď, a kontroluje zprávu před odesláním. Zatím **zdarma pro testování**, bez licence a bez omezení.

**[⬇ Stáhnout instalátor (Windows, 70 MB)](https://github.com/sturmjan/outlook-releases/releases/latest/download/AIOutlookAddin-Setup.exe)** · [Všechna vydání](https://github.com/sturmjan/outlook-releases/releases)

> **Windows může při spuštění zobrazit varování.** Instalátor zatím nemá placený certifikát pro podpis kódu, takže SmartScreen může napsat „Systém Windows ochránil váš počítač“. Je to očekávané. Klikněte na **Další informace** a potom na **Přesto spustit**. Kontrolní součet SHA-256 najdete u každého vydání, můžete si soubor před spuštěním ověřit.

## Co umí

- **AI panel u e-mailu**: shrnutí zprávy, akční položky, navržená odpověď a rychlá odpověď jednou větou. Panel jde odepnout do plovoucí lišty, aby na malé obrazovce nezabíral místo.
- **Průvodce odpovědí** a vylepšení textu, který píšete.
- **Kontrola před odesláním** běžící na pozadí, bez zamrznutí Outlooku.
- **Kontrola bezpečnosti zprávy** (podezřelé odkazy, falešný odesílatel, phishing).
- **AI hledání** v poště přirozenou řečí, shrnutí vlákna, překlad a přehled „co jsem zmeškal“.
- **Nástěnka**: položky k vyřízení, čeká odpověď, hlídané zprávy, úkoly a připomenutí na jednom místě.
- **AI kalendář**: vytváření a úpravy událostí včetně opakujících se přirozenou řečí a synchronizace Google kalendářů.
- **Odhlášení z newsletterů** a analýza schránky.
- **MCP pro Claude Code**: Claude Code může s vaším svolením pracovat s Outlookem.

AI funguje přes poskytovatele, kterého si zvolíte v nastavení: Claude, OpenAI, DeepSeek, nebo přihlášení přes Claude Code / Codex.

## Požadavky

- Windows 10 nebo 11 (64 bit)
- **Klasický** desktopový Outlook (Microsoft 365 / Outlook 2016 a novější). **Nový Outlook ani Outlook na webu nejsou podporované.**
- .NET Framework 4.7.2 nebo novější a VSTO Runtime (instalátor ho případně doinstaluje)
- API klíč vybraného poskytovatele AI, nebo přihlášení přes Claude Code / Codex

## Instalace

1. Stáhněte instalátor (odkaz výše) a spusťte ho.
2. Pokud se objeví modrá obrazovka SmartScreen, zvolte **Další informace → Přesto spustit**.
3. Projděte průvodce, nechte doinstalovat VSTO Runtime, pokud ho instalátor nabídne.
4. Spusťte Outlook. Na kartě **Domů** přibudou tlačítka AI (AI panel, AI odpověď, Zeptat se AI, ...).
5. V nastavení doplňku zvolte poskytovatele AI a zadejte jeho klíč.

Odinstalace: Nastavení Windows → Aplikace → AI Outlook Asistent (instalátor zatím používá tento název).

## Soukromí

Doplněk posílá obsah zpráv, které zpracováváte, vámi zvolenému poskytovateli AI. Mimo to nic neposílá, hlášení chyb se odesílá jen na vaše kliknutí.

## Stav

Testovací verze (beta), může obsahovat chyby. Zpětnou vazbu pošlete přes [Issues](https://github.com/sturmjan/outlook-releases/issues) nebo na https://mailken.com.

Autor: Jan Sturm
