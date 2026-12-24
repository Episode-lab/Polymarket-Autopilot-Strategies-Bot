# Polymarket Autopilot Strategies Bot: Telegram-gesteuerter Mehrbenutzer-Bot für BTC-Up-or-Down-Runden

![Status](https://img.shields.io/badge/status-in%20development-orange)
![Interface](https://img.shields.io/badge/interface-Telegram-blue)
![Language](https://img.shields.io/badge/engine-Go-00ADD8)
![Default mode](https://img.shields.io/badge/default%20mode-paper-success)
![For sale](https://img.shields.io/badge/for%20sale-not%20yet-lightgrey)

[English](README.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · **Deutsch** · [Français](README.fr.md) · [Türkçe](README.tr.md) · [Español](README.es.md)

> **Dies ist eine Demonstrationsseite.** Die Engine, der Strategiecode und die vollständige Beschreibung liegen in einem privaten Repository. **Für den Zugang zu den Originalen schreiben Sie an [epiai.lab@gmail.com](mailto:epiai.lab@gmail.com).** Wir sind zur Zusammenarbeit bereit.

**Polymarket Autopilot Strategies Bot** ist ein Telegram-Bot mit einer Trading-Engine für die Bitcoin-Runden „Up or Down" auf Polymarket (5 Minuten und 15 Minuten). Ein Server bedient viele Benutzer. Der Administrator entscheidet, wer Zugang erhält und für wie lange. Jeder Benutzer lädt seine eigenen Schlüssel, wählt fertige Strategien und legt seine eigenen Risikoregeln fest.

> **Haftungsausschluss.** Dieses Projekt befindet sich in der Entwicklung und ist keine Finanzberatung. In dieser Phase wird nichts verkauft. Ergebnisse vergangener Tests versprechen keine zukünftigen Ergebnisse. Der Handel auf Prognosemärkten und mit Kryptowährungen ist riskant und in einigen Ländern eingeschränkt: Prüfen Sie das örtliche Recht und die Bedingungen von Polymarket selbst. **Der Paper-Modus ist die Voreinstellung. Der Live-Modus ist die eigene Entscheidung und das eigene Risiko des Benutzers.** Einige Strategien sind nicht validiert und laufen nur im Paper-Modus. Dieses Projekt steht in keiner Verbindung zu Polymarket.

## Oberfläche

Die Screenshots sind Beispiele der Oberfläche, aufgenommen mit einem neuen Konto ohne Trades. Die Zahlen sind absichtlich null.

| Hauptmenü | Bot-Einstellungen | Benutzerprofil | Wallet-Statistik |
|---|---|---|---|
| ![Hauptmenü](assets/bot-main-menu.png) | ![Bot-Einstellungen](assets/bot-settings.png) | ![Benutzerprofil](assets/bot-profile.png) | ![Wallet-Statistik](assets/bot-wallet-stats.png) |

Die Meldung unter dem Hauptmenü ist der Schutz nach einem Neustart: Die Bots sind gestoppt, und der Handel wird erst fortgesetzt, wenn der Benutzer in Bot Settings auf Start drückt.

**Watchdog.** Der Zustand jedes Engine-Moduls; zum Zeitpunkt des Screenshots sind alle in Ordnung.

![Watchdog-Module](assets/bot-watchdog.png)

## Funktionsweise

| Teil | Was er tut |
|---|---|
| Zugang | Ein neuer Benutzer kann den Bot öffnen, sieht aber nichts, bis der Administrator ihn freigibt. Der Administrator legt den Zugangszeitraum fest. |
| Administrator | Verwaltet den Zugang, sieht den Dienststatus (Watchdog) und erhält Notfallmeldungen. Zugangsbedingungen und Zahlung werden über das Telegram-Konto des Administrators abgewickelt. |
| Schlüssel | Jeder Benutzer lädt seine eigenen Polymarket-Schlüssel. Positionen und Einstellungen werden pro Benutzer gespeichert. |
| Strategien | Ein Benutzer kann mehrere Strategien gleichzeitig ausführen. Die Anzahl der Slots hängt von der Rolle ab. |
| Risiko | Positionsgröße, Stop-Loss, Take-Profit, Drawdown-Stopp, Handelsplan, Benachrichtigungen. |
| Orders | Der Bot eröffnet Positionen mit **Limit-Orders** und mit **Market-Orders**. |
| Test | Ein Benutzer kann eine Strategie und den Bot vor dem Live-Handel in Telegram im Paper-Modus testen. Um einen Test zu starten, startet der Projekteigentümer die Engine. |
| Modi | **Paper**: virtuelle Trades zu Echtzeitpreisen, die Voreinstellung. **Live**: das echte Konto des Benutzers. |
| Sprachen | Russisch und Englisch. Die Oberfläche und die Systemmeldungen folgen der Sprache, die der Benutzer wählt. |
| Daten | Der Bot speichert die numerische Telegram-ID, die Rolle, den Zugangszeitraum, die Sprache und die Einstellungen. Namen und Telefonnummern werden nicht erfasst. |

## Zuverlässigkeit

- **Automatischer Neustart.** Die Engine startet einen ausgefallenen Dienst selbstständig neu. Nach 10 fehlgeschlagenen Versuchen wird der Handel pausiert.
- **Notfallmeldungen.** Der Administrator erhält eine Telegram-Nachricht, wenn ein Datenstrom ausfällt oder sich erholt.
- **Watchdog.** Ein Statusbildschirm zeigt den Zustand jedes Dienstes, die Serverlast und die Antwortzeit der Schnittstellen von Polymarket und der Börse.
- Der **Mehrbenutzer-Modus** wurde vom Projekteigentümer getestet.

## Vollständiges Paket (privates Repository)

Das private Repository enthält mehr, als diese Demonstrationsseite zeigt:

- die Engine und den Telegram-Bot (Go);
- das Dashboard: ein Preis- und Signaldiagramm mit Daten, die auf dem Server gesammelt werden;
- den Backtester: Python-Skripte, Konfigurationen und ein Replay-Werkzeug in Go;
- die Strategiemodule und Deploy-Skripte.

API-Schlüssel sind nicht enthalten. Für den Zugang schreiben Sie an epiai.lab@gmail.com.

## Technologie

| Teil | Was verwendet wird |
|---|---|
| Engine und Telegram-Bot | Go |
| Steuerungsoberfläche | Telegram-Bot (Administrator und Benutzer verwalten alles über Telegram) |
| Benutzer, Einstellungen und Trades | SQLite-Datenbank |
| Nachrichten zwischen Engine und Bot | Redis |
| Backtests und Recherchewerkzeuge | Python (privat) |
| Deploy-Skripte | Shell |

## Server

| | |
|---|---|
| Minimum | 4 CPU-Kerne und 4 GB RAM. Das reicht für etwa 4 Kunden. |
| Mehr Benutzer | Ein größerer Server ist nötig. |
| Standort | Server in den Regionen EU1 und EU2 werden empfohlen: Sie haben voraussichtlich die geringste Verzögerung zu den Schnittstellen Polymarket CLOB, Gamma und Data. |

## Strategieergebnisse (Backtests)

**Echtes Konto.** Screenshot des echten Polymarket-Kontos, auf dem verschiedene Strategien live mit echtem Geld getestet wurden. Das Gewinn-/Verlustdiagramm über die gesamte Zeit zeigt Wachstum. Die Beträge sind verborgen. Darunter: Ergebnisse einzelner Backtests mit historischen Daten.

![Echtes Polymarket-Konto: Gewinn- und Verlustdiagramm, Beträge verborgen](assets/real-account.png)

Diese Strategien wurden mit historischen Daten geprüft. Der Strategiecode ist nicht veröffentlicht, und die Namen sind kurze Codes.
**Win Rate ist der Anteil richtiger Signale. Sie ist kein Gewinn.** Vergangene Ergebnisse garantieren keine zukünftigen Ergebnisse.

| Strategie | Win Rate | Signale | Pro Tag | Wie getestet |
|---|---|---|---|---|
| AF 5m | 81.3% (base 59.8%) | 75 | ~12 | out-of-sample, 7.4 Tage |
| AF 15m | 50.0% (base 17.0%) | 26 | ~4 | out-of-sample, 7.4 Tage |
| AF v5s 5m | 76.4% | 161 | ~27 | out-of-sample, 7.4 Tage |
| AF v5s 15m | 43.6% | 55 | ~9 | out-of-sample, 7.4 Tage |
| CONS3 T1 | 76% | 134 | 5.6 | gleicher Zeitraum wie die Abstimmung, 23.8 Tage |
| CONS3 T2 | 69% | 272 | 11.4 | gleicher Zeitraum wie die Abstimmung, 23.8 Tage |
| CONS3 T3 | 62% | 403 | 16.9 | gleicher Zeitraum wie die Abstimmung, 23.8 Tage |
| CONS3 T4 | 66% | 529 | 22.2 | gleicher Zeitraum wie die Abstimmung, 23.8 Tage |
| CONS3 T5 | 62% | 864 | 36.3 | gleicher Zeitraum wie die Abstimmung, 23.8 Tage |
| CONS3+ (3 von 4 Bestätigungen) | 72% | 162 | 6.8 | gleicher Zeitraum wie die Abstimmung |
| F1 | 74% | 137 | 5.8 | gleicher Zeitraum wie die Abstimmung |
| F2 | 73% | 162 | 6.9 | gleicher Zeitraum wie die Abstimmung |
| F3 | 73% | 162 | 6.9 | gleicher Zeitraum wie die Abstimmung |
| D0 (base, Bybit/Binance) | 53.5% / 52.6% (hold-out 56.1% / 55.7%) | 3382 / 3526 | 198.9 / 207.4 | 17 Tage + 7 Tage hold-out; negatives Ergebnis |
| D0C | 63.1% | 225 | nicht angegeben | 15 Tage; Zellen aus einem Raster gewählt |
| D0_MACCI | 58.9% | 399 | nicht angegeben | 15 Tage; Zellen aus einem Raster gewählt |
| IS20 (Go replay) | 59.57% | 47 | nicht angegeben | Tick-Replay, 8 Tage |
| IS20 (Python screen) | 50.00% | 158 | nicht angegeben | Momentaufnahmen, 22 Tage; das Ergebnis wechselt zwischen den Läufen das Vorzeichen |
| IS20 (TWAP screen) | 61.6% | 242 | nicht angegeben | 38 Tage mit Lücken |
| Atlas C1 / C2 / C3 / C5 (hold-out) | 54.9% / 48.3% / 67.4% / 82.9% | 51 / 60 / 46 / 146 | nicht angegeben | hold-out; die Berichte nennen sie tot |
| Market making, static grid, trend grid, two-stage entry | nicht zutreffend | nicht zutreffend | nicht zutreffend | getestet; Geldergebnis negativ |
| SuperTrend | nicht enthalten | | | getestet, schlechtes Ergebnis, von der Veröffentlichung ausgeschlossen |

Ein Teil der Tests nutzte einen öffentlichen 7-Tage-Kursdatensatz aus einem Drittanbieter-Repository. Einige Strategien überspringen an Wochentagen die Stunden der US-Marktöffnung, in denen sich die Kurse schnell bewegen.

## Pläne

- Rollen, die von einem Tarifplan abhängen.
- Offene Zusammenarbeit mit Fachleuten, auf Einladung.

Details zu Sicherheit und Einschränkungen stehen in der privaten Beschreibung, die auf Einladung verfügbar ist.

> **Zur Übersetzung.** Diese Seite wurde von einem KI-Modell übersetzt und kann Fehler enthalten. Wenn Sie einen Fehler finden, schreiben Sie an epiai.lab@gmail.com oder [eröffnen Sie ein Issue auf GitHub](https://github.com/Episode-lab/Polymarket-Autopilot-Strategies-Bot/issues) und geben Sie die Stelle an.
