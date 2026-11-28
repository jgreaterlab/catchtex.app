<div align="center">

<a href="https://catchtex.app">
  <img src="https://raw.githubusercontent.com/jgreaterlab/catchtex.app/main/assets/hero-catchtex.png" alt="CatchTex.app — Local-First AI-Workspace für Desktop & Mobile" width="100%" />
</a>

<br /><br />

<p>
  <a href="https://catchtex.app"><img src="https://img.shields.io/badge/CatchTex.app-Live%20Demo%20ohne%20Login-10b981?style=for-the-badge&logo=lightning&logoColor=white" alt="CatchTex.app Live Demo starten" /></a>
  <a href="https://jgreaterlab.com/firmenauftritt/"><img src="https://img.shields.io/badge/Built%20by-JGREATER%20Lab-0f172a?style=for-the-badge" alt="Built by JGREATER Lab" /></a>
  <a href="https://lokalbeat.jgreaterlab.com/"><img src="https://img.shields.io/badge/LokalBeat-Regional--Radar-06b6d4?style=for-the-badge" alt="LokalBeat" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/React-19-149eca?style=flat-square&logo=react&logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178c6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/MCP-2025--03--26-10b981?style=flat-square" alt="MCP Server" />
  <img src="https://img.shields.io/badge/Search-Hybrid%20RRF-6366f1?style=flat-square" alt="Hybrid RRF Search" />
  <img src="https://img.shields.io/badge/Mini--Apps-Sandboxed%20HTML%20%26%20Three.js-f59e0b?style=flat-square" alt="Sandboxed HTML & 3D" />
  <img src="https://img.shields.io/badge/PWA-Local--First-0ea5e9?style=flat-square" alt="Local-First PWA" />
</p>

### Sammeln. Merken. Fragen. Machen.

**CatchTex.app** ist ein **Local-First AI-Workspace** für Links, Notizen, Fotos, PDFs, E-Mails, Sprachmemos und gemeinsame Team-Boards.<br />
Direkt im Browser unter **[catchtex.app](https://catchtex.app)** ohne Konto testbar — als Web-App auf Desktop & Smartphone, ohne App-Store.

</div>

---

## Produkt-Demo in 33 Sekunden

https://github.com/user-attachments/assets/e57a31ed-f4a0-43ab-a205-67fa260f69b1

> Alle Screenshots auf dieser Seite stammen direkt aus der öffentlich zugänglichen **[Live-Demo ohne Login auf catchtex.app](https://catchtex.app)**.

---

## Was an CatchTex.app für Entwickler spannend & neu ist

Viele „AI Notes“-Tools sind dünne Wrapper um eine Chat-Textarea und eine externe Vector-DB. **CatchTex.app** geht architektonisch bewusst andere Wege — konsequent auf **Single-Deploy-Einfachheit, Zero-Friction-UX und sichere Agent-Interaktion** getrimmt:

### 1. Eingebauter MCP-Server (`Model Context Protocol 2025-03-26`)
CatchTex.app bringt direkt einen produktiven **MCP-Endpoint (`/api/mcp`)** mit. Entwickler können ihr CatchTex.app-Archiv nahtlos an **Claude, Cursor oder eigene lokale Agents** anbinden — statt Wissen in einer geschlossenen App einzusperren.

```json
{
  "mcpServers": {
    "catchtex.app": {
      "url": "https://catchtex.app/api/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_CATCHTEX_APP_MCP_TOKEN>"
      }
    }
  }
}
```

### 2. Hybrid-Suche mit Reciprocal Rank Fusion (RRF) — ohne externe Vector-DB
Statt Pinecone, Qdrant oder einen separaten Python-Microservice zu betreiben, vereint die Such-Engine drei Signale direkt im Node/MySQL-Stack:
- **Lexikalisches Keyword-Scoring** (exakte Treffer, Tags, Domains, Titel)
- **Embedding-Vektor-Ähnlichkeit** (semantische Suche über Inhalte & Zusammenfassungen)
- **Related-Card-Graph-Expansion** (verknüpfte Karten im Kontext)

Über **Reciprocal Rank Fusion (RRF)** werden alle Listen stabil zusammengeführt — schnell, wartungsarm und ohne zusätzliche Cloud-Infrastruktur.

### 3. Human-in-the-Loop Agentic Tool-Loop („Tex“)
**Tex** arbeitet über einen mehrstufigen Gemini Function-Calling-Loop im persönlichen Vault. Entscheidendes Designprinzip:
- **Lesen & Recherchieren** darf der Agent autonom über mehrere Schritte.
- **Schreibende Aktionen** (neue Karten, Änderungen, Erinnerungen, Aufräum-Aktionen, PDF-Reports) werden als **strukturierte, prüfbare Angebote (Offers)** zurückgegeben und erst nach expliziter Nutzer-Bestätigung ausgeführt. Kein stilles Halluzinieren in produktive Daten.

### 4. Sandboxed On-Demand HTML- & Three.js-3D-Mini-Apps direkt als Karte
Eine Karte in CatchTex.app ist nicht nur statischer Text: Tex kann voll funktionsfähige **Single-File HTML/JS-Tools oder interaktive Three.js/WebGL-3D-Szenen** (mit CDN `importmap`) erzeugen und direkt im Fokusboard rendern — vom Finanzrechner über einen Markdown-Editor bis zu kleinen 3D-Simulationen.
- **Zero-Trust Sandbox**: Jede Mini-App läuft in einem isolierten `iframe` ohne Zugriff auf Cookies, Session-Tokens oder `/api/*`.
- **Schmaler Rückkanal**: Einzige erlaubte Kommunikation mit der Host-App ist ein explizit geprüfter `postMessage`-Event (`{ type: "catchtex:open-card", id }`).

### 5. Zero-Account Collaborative Team-Boards (`/g/[token]`)
Kollaboration scheitert im Alltag oft an „Bitte erst registrieren“. CatchTex.app-Teams funktionieren über **Capability-Links (`/g/[token]`)**, die einfach per WhatsApp oder Chat geteilt werden:
- Gäste können **ohne eigenes Konto** Karten sammeln, Checklisten abhaken, Fotos teilen und im Team-Chat schreiben.
- Abgesichert über **granulare Per-Board-Quotas** (`cards`, `mediaBytes`, `commentsPerCard`, `texTokensMonth`) — gegen Spam & unkontrollierte KI-Kosten.

### 6. Local-First PWA & Omnichannel-Capture-Pipeline
- **Sofort nutzbar ohne Login**: Demo- & Offline-Zustand laufen direkt im Browser (`localStorage` + Service Worker + Web Share Target API + App Badging) und synchronisieren nach Anmeldung revisionsbasiert.
- **Omnichannel Ingest**: Neben der schnellen `Cmd+K`-Leiste verarbeitet CatchTex.app Inhalte über **E-Mail-Weiterleitung / Gmail-Sync (`.eml`)**, **WhatsApp Cloud API** (HMAC-Signaturprüfung + Opus-Sprachnotiz-Verarbeitung), **PDF-Extraktion (`pdfjs-dist`)**, **OCR/Vision** für Fotos & Screenshots sowie **YouTube-Transkripte**.

---

## Live-Einblicke (aus der Demo ohne Login)

### Fokusboard, Masonry-Karten & Sandboxed HTML/3D-Mini-Apps

<div align="center">
  <a href="https://catchtex.app">
    <img src="https://raw.githubusercontent.com/jgreaterlab/catchtex.app/main/assets/showcase-workspace.png" alt="CatchTex.app Fokusboard mit HTML- & 3D-Mini-Apps auf Desktop und Mobile" width="100%" />
  </a>
</div>

<br />

### Zero-Account Team-Boards, Dark Glass & Instant Light Mode

<div align="center">
  <a href="https://catchtex.app">
    <img src="https://raw.githubusercontent.com/jgreaterlab/catchtex.app/main/assets/showcase-teams.png" alt="CatchTex.app Zero-Account Team-Boards im Dark Glass und Light Mode" width="100%" />
  </a>
</div>

<br />

### System-Architektur für Entwickler

<div align="center">
  <img src="https://raw.githubusercontent.com/jgreaterlab/catchtex.app/main/assets/showcase-architecture.png" alt="CatchTex.app System-Architektur — Omnichannel Capture, Hybrid RRF, Sandboxed 3D Mini-Apps, MCP & Teams" width="100%" />
</div>

---

## Tech-Stack & Single-Deploy-Architektur

| Schicht | Technologie | Warum wir es so gebaut haben |
| :--- | :--- | :--- |
| **Framework & UI** | Next.js 16 App Router, React 19, TypeScript 5, Tailwind CSS v4, Radix/shadcn, Framer Motion | Maximale Render- & Entwicklungsgeschwindigkeit mit durchgängiger Typsicherheit |
| **Datenhaltung** | MySQL (`mysql2`) + revisionsbasierter Local-First-Sync | Eine einzige robuste Datenbank statt verteilter Polyglot-Infra |
| **Suche & KI** | Google Gemini Tool-Loop, Embeddings + Reciprocal Rank Fusion (RRF) | Hohe Trefferqualität & Human-in-the-Loop-Sicherheit ohne externe Vector-DB |
| **Mini-Apps & 3D** | Sandboxed `iframe`, HTML5 Canvas, Three.js / WebGL via `importmap` | Interaktive Tools direkt auf der Karte bei strikter Sicherheits-Isolation |
| **Integrationen** | MCP Server (`2025-03-26`), Web Share Target, Gmail/EML, WhatsApp Cloud API, `pdfjs-dist` | Erfassung dort, wo Infos wirklich ankommen — und offen für AI-Coding-Agents |
| **Runtime** | Single-Deploy Node.js 22 + Service Worker PWA | Minimale Betriebskosten, kein App-Store-Gatekeeping, sofortige Updates |

---

## In 30 Sekunden selbst ausprobieren

1. **[catchtex.app](https://catchtex.app)** im Browser öffnen — **keine Registrierung nötig**.
2. Im **Fokusboard** eine interaktive HTML- oder 3D-Mini-App öffnen, die **Team-Boards** ausprobieren oder oben zwischen **Dark & Light Mode** wechseln.
3. Optional per Browser-Menü als **PWA installieren** — läuft direkt wie eine native App auf Smartphone und Desktop.

> **Hinweis zum Repository:** Dies ist das offizielle Produkt- & Architektur-Showcase von **CatchTex.app**. Der produktive Quellcode wird privat von **JGREATER Lab** gepflegt. Fragen, Feedback und Ideen sind jederzeit willkommen!

---

## Entwickelt von JGREATER Lab

<div align="center">

<a href="https://jgreaterlab.com/firmenauftritt/">
  <img src="https://raw.githubusercontent.com/jgreaterlab/jgreaterlab/main/assets/company-banner-jgreater.png?v=2" alt="JGREATER Lab — AI-Native Software Engineering & Product Studio" width="100%" />
</a>

<br /><br />

**Du möchtest mit modernen KI-Coding-Tools eigene Lösungen bauen — für dich privat oder für dein kleines Unternehmen (KMU)? Hilfe zur Selbsthilfe mit gratis Erstgespräch.**

<p>
  <a href="https://jgreaterlab.com/firmenauftritt/"><img src="https://img.shields.io/badge/JGREATER%20Lab%20besuchen-jgreaterlab.com-dc2626?style=for-the-badge" alt="JGREATER Lab besuchen" /></a>
  <a href="https://jgreaterlab.com/firmenauftritt/#kontakt"><img src="https://img.shields.io/badge/Gratis%20Erstgespr%C3%A4ch-anfragen-06b6d4?style=for-the-badge" alt="Erstgespräch anfragen" /></a>
</p>

<sub>© JGREATER Lab · Ing. Johann Größbacher · Scheibbs, Österreich · <a href="https://catchtex.app">catchtex.app</a> · <a href="https://lokalbeat.jgreaterlab.com/">lokalbeat.jgreaterlab.com</a></sub>

</div>