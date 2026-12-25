<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./.github/logos/marken-dunkel.svg">
    <img src="./.github/logos/marken-hell.svg" alt="neroserv × ForgeHost × LootNode × everchunk" width="560">
  </picture>
</p>

# Dokumentation für neroserv, ForgeHost, LootNode und everchunk

Willkommen in der gemeinsamen Dokumentation! 📚

**Diese Dokumentation gilt für alle unsere Marken.** Egal ob du Kunde bei neroserv, ForgeHost, LootNode oder everchunk bist: Hier findest du Anleitungen zu deinen Produkten, zur Server-Konfiguration und vielem mehr. Steht in einer Anleitung nur ein Markenname, gilt sie trotzdem auch für die anderen. Nimm dann einfach das Dashboard deiner Marke.

| Marke | Webseite | Dashboard | Discord |
| --- | --- | --- | --- |
| **neroserv** | [neroserv.de](https://neroserv.de) | [dash.neroserv.de](https://dash.neroserv.de/login) | |
| **ForgeHost** | [forgehost.de](https://forgehost.de) | [dash.forgehost.de](https://dash.forgehost.de/login) | [Beitreten](https://discord.gg/HU5EP9mdtM) |
| **LootNode** | [lootnode.de](https://lootnode.de) | [dash.lootnode.de](https://dash.lootnode.de/login) | [Beitreten](https://discord.gg/Y8BnGmyYfD) |
| **everchunk** | [everchunk.de](https://everchunk.de) | [dash.everchunk.de](https://dash.everchunk.de/login) | [Beitreten](https://discord.gg/mPPgWewKTq) |

Online lesen kannst du sie auf [docs.forgehost.de](https://docs.forgehost.de) und [everchunk.de](https://everchunk.de/dokumentation.html).

---

## 🚀 Schnellstart

Die Dokumentation ist in folgende Bereiche unterteilt:

### 📊 **Dashboard**
Verwalte dein Konto, deine Produkte und Abrechnung.
- [Login & Registrierung](./docs/dashboard/login-registrierung.md)
- [Mein Account](./docs/dashboard/mein-account.md)
- [Support & Community](./docs/dashboard/support-tickets.md)

### 🎮 **Produkte**
Konfiguriere deine Domains, Webspaces und Server.
- [Domains & DNS](./docs/dashboard/produkte/domain-kaufen.md)
- [Webspaces](./docs/dashboard/produkte/webspace-bestellen.md)
- [KVM-Server](./docs/dashboard/produkte/kvm-power.md)

### 💻 **Root Server**
Verwende Linux/Windows Server mit umfassenden Konfigurationsanleitungen.
- [Anwendungen installieren](./docs/rootserver/anwendungen/)
- [SSH & Verbindung](./docs/rootserver/linux/ssh-verbinden.md)
- [Firewall & Sicherheit](./docs/rootserver/konfiguration/)

### 🎯 **Gameserver**
Installiere und verwalte FiveM- und Minecraft-Server.
- [FiveM Installation](./docs/gameserver/fivem/installation-linux.md)
- [Minecraft](./docs/gameserver/minecraft/)
- [Pterodactyl Panel](./docs/rootserver/anwendungen/pterodactyl-installieren.md)

---

## 🛠️ Lokal entwickeln

### Voraussetzungen
- **Node.js 20.19+** oder **22.12+**
- **npm**

### Installation

```bash
# Repository klonen
git clone https://github.com/neroserv/documentation.git
cd documentation

# Dependencies installieren
npm install

# Entwicklungsserver starten
npm run docs:dev
```

Die Dokumentation läuft dann auf `http://localhost:5173/`

### Build für Production

```bash
npm run docs:build
npm run docs:preview
```

---

## 🤝 Contributer werden

Du möchtest die Dokumentation verbessern oder neue Seiten hinzufügen?

### 📝 So funktioniert's:

1. **Repository forken** auf GitHub
2. **Einen Branch erstellen** für deine Änderungen
   ```bash
   git checkout -b docs/meine-anleitung
   ```
3. **Dokumentation schreiben** (Markdown-Format)
4. **Lokal testen** mit `npm run docs:dev`
5. **Pull Request erstellen** auf GitHub

### ✅ Best Practices

- **Klar und prägnant:** Halte Erklärungen einfach
- **Code-Beispiele:** Ergänze mit praktischen Snippets
- **Auf Deutsch:** Verwende deutsche Sprache
- **Struktur:** Nutze Überschriften und Listen
- **Aktualität:** Überprüfe Links und Befehle

### 📚 Struktur einer guten Anleitung

```markdown
# Titel

Kurze Einführung (1-2 Sätze)

## Voraussetzungen

- Anforderung 1
- Anforderung 2

## Schritt-für-Schritt

### Schritt 1: ...
\`\`\`bash
befehle hier
\`\`\`

### Schritt 2: ...

## Troubleshooting

Häufige Probleme und Lösungen

## Weitere Ressourcen

Links zu verwandten Themen
```

Mehr Infos: [Contributer werden](./docs/allgemein/contributer-werden.md)

---

## 📞 Support & Community

### Kontakt

- 📊 **Support-Ticket:** im Dashboard deiner Marke
- 💬 **Discord:** Einladungen stehen oben in der Tabelle
- 📧 **E-Mail:** info@neroserv.de, für ForgeHost auch info@forgehost.de

### Links

- 🐙 **GitHub:** [neroserv](https://github.com/neroserv)
- ⚖️ **Impressum:** [neroserv](https://neroserv.de/imprint), [ForgeHost](https://forgehost.de/imprint), [LootNode](https://lootnode.de/imprint), [everchunk](https://everchunk.de/impressum.html)

---

## 📄 Lizenz

Diese Dokumentation ist Open Source. Beiträge sind willkommen!

---

**Viel Erfolg mit deinen Produkten! 🚀**
