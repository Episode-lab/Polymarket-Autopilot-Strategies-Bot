# Polymarket Autopilot Strategies Bot : bot multi-utilisateur piloté par Telegram pour les rounds BTC Up or Down

![Status](https://img.shields.io/badge/status-in%20development-orange)
![Interface](https://img.shields.io/badge/interface-Telegram-blue)
![Language](https://img.shields.io/badge/engine-Go-00ADD8)
![Default mode](https://img.shields.io/badge/default%20mode-paper-success)
![For sale](https://img.shields.io/badge/for%20sale-not%20yet-lightgrey)

[English](README.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · **Français** · [Türkçe](README.tr.md) · [Español](README.es.md)

> **Ceci est une page de démonstration.** Le moteur, le code des stratégies et la description complète se trouvent dans un dépôt privé. **Pour accéder aux originaux, écrivez à [epiai.lab@gmail.com](mailto:epiai.lab@gmail.com).** Nous sommes prêts à collaborer.

**Polymarket Autopilot Strategies Bot** est un bot Telegram doté d'un moteur de trading pour les rounds Bitcoin « Up or Down » de Polymarket (5 minutes et 15 minutes). Un serveur sert de nombreux utilisateurs. L'administrateur décide qui obtient l'accès et pour combien de temps. Chaque utilisateur charge ses propres clés, choisit des stratégies prêtes à l'emploi et définit ses propres règles de risque.

> **Avertissement.** Ce projet est en développement et ne constitue pas un conseil financier. Rien n'est vendu à ce stade. Les résultats des tests passés ne promettent pas de résultats futurs. Le trading sur les marchés de prédiction et en crypto-monnaies est risqué et restreint dans certains pays : vérifiez vous-même la loi locale et les conditions de Polymarket. **Le mode Paper est le mode par défaut. Le mode Live relève du choix et du risque de l'utilisateur.** Certaines stratégies ne sont pas validées et ne fonctionnent qu'en mode Paper. Ce projet n'est pas affilié à Polymarket.

## Interface

Les captures d'écran sont des exemples d'interface réalisés sur un nouveau compte sans aucune transaction. Les chiffres sont à zéro volontairement.

| Menu principal | Paramètres du bot | Profil de l'utilisateur | Statistiques du portefeuille |
|---|---|---|---|
| ![Menu principal](assets/bot-main-menu.png) | ![Paramètres du bot](assets/bot-settings.png) | ![Profil de l'utilisateur](assets/bot-profile.png) | ![Statistiques du portefeuille](assets/bot-wallet-stats.png) |

Le message sous le menu principal est la protection après un redémarrage : les bots sont arrêtés et le trading ne reprend que lorsque l'utilisateur appuie sur Start dans Bot Settings.

**Watchdog.** L'état de chaque module du moteur ; au moment de la capture d'écran, tous sont en bon état.

![Modules Watchdog](assets/bot-watchdog.png)

## Fonctionnement

| Élément | Ce qu'il fait |
|---|---|
| Accès | Un nouvel utilisateur peut ouvrir le bot, mais ne voit rien tant que l'administrateur ne l'a pas approuvé. L'administrateur définit la durée d'accès. |
| Administrateur | Gère l'accès, voit l'état du service (Watchdog) et reçoit les messages d'urgence. Les conditions d'accès et le paiement passent par le compte Telegram de l'administrateur. |
| Clés | Chaque utilisateur charge ses propres clés Polymarket. Les positions et les paramètres sont stockés par utilisateur. |
| Stratégies | Un utilisateur peut exécuter plusieurs stratégies en même temps. Le nombre d'emplacements dépend du rôle. |
| Risque | Taille de position, stop loss, take profit, arrêt sur drawdown, horaires de trading, alertes. |
| Ordres | Le bot ouvre des positions avec des **ordres à cours limité** et des **ordres au marché**. |
| Test | Un utilisateur peut tester une stratégie et le bot dans Telegram, en mode Paper, avant le trading réel. Pour démarrer un test, le propriétaire du projet démarre le moteur. |
| Modes | **Paper** : transactions virtuelles aux prix en temps réel, le mode par défaut. **Live** : le compte réel de l'utilisateur. |
| Langues | Russe et anglais. L'interface et les alertes système suivent la langue choisie par l'utilisateur. |
| Données | Le bot stocke l'ID numérique Telegram, le rôle, la durée d'accès, la langue et les paramètres. Les noms et les numéros de téléphone ne sont pas collectés. |

## Fiabilité

- **Redémarrage automatique.** Le moteur redémarre de lui-même un service défaillant. Après 10 tentatives échouées, le trading est mis en pause.
- **Messages d'urgence.** L'administrateur reçoit un message Telegram lorsqu'un flux de données tombe en panne ou est rétabli.
- **Watchdog.** Un écran d'état montre l'état de chaque service, la charge du serveur et le temps de réponse des interfaces de Polymarket et de la bourse.
- Le **mode multi-utilisateur** a été testé par le propriétaire du projet.

## Package complet (dépôt privé)

Le dépôt privé contient davantage que ce que montre cette page de démonstration :

- le moteur et le bot Telegram (Go) ;
- le tableau de bord : un graphique des prix et des signaux, avec des données collectées sur le serveur ;
- le backtester : scripts Python, configurations et un outil de rejeu en Go ;
- les modules de stratégies et les scripts de déploiement.

Les clés API ne sont pas incluses. Pour y accéder, écrivez à epiai.lab@gmail.com.

## Technologie

| Élément | Ce qui est utilisé |
|---|---|
| Moteur et bot Telegram | Go |
| Interface de contrôle | Bot Telegram (l'administrateur et les utilisateurs gèrent tout depuis Telegram) |
| Utilisateurs, paramètres et transactions | Base de données SQLite |
| Messages entre le moteur et le bot | Redis |
| Backtests et outils de recherche | Python (privé) |
| Scripts de déploiement | Shell |

## Serveur

| | |
|---|---|
| Minimum | 4 cœurs de CPU et 4 Go de RAM. C'est suffisant pour environ 4 clients. |
| Plus d'utilisateurs | Un serveur plus grand est nécessaire. |
| Emplacement | Les serveurs des régions EU1 et EU2 sont recommandés : ils devraient avoir le délai le plus faible vers les interfaces Polymarket CLOB, Gamma et Data. |

## Résultats des stratégies (backtests)

**Compte réel.** Capture d'écran du compte Polymarket réel sur lequel différentes stratégies ont été testées en réel avec de l'argent réel. Le graphique des profits et pertes sur toute la période montre une croissance. Les montants sont masqués. Ci-dessous : résultats de backtests séparés sur des données historiques.

![Compte Polymarket réel : graphique des profits et pertes, montants masqués](assets/real-account.png)

Ces stratégies ont été vérifiées sur des données historiques. Le code des stratégies n'est pas publié et les noms sont de courts codes.
**Le win rate est la part des signaux corrects. Ce n'est pas le profit.** Les résultats passés ne garantissent pas les résultats futurs.

| Stratégie | Win rate | Signaux | Par jour | Méthode de test |
|---|---|---|---|---|
| AF 5m | 81.3% (base 59.8%) | 75 | ~12 | out-of-sample, 7.4 jours |
| AF 15m | 50.0% (base 17.0%) | 26 | ~4 | out-of-sample, 7.4 jours |
| AF v5s 5m | 76.4% | 161 | ~27 | out-of-sample, 7.4 jours |
| AF v5s 15m | 43.6% | 55 | ~9 | out-of-sample, 7.4 jours |
| CONS3 T1 | 76% | 134 | 5.6 | même période que le réglage, 23.8 jours |
| CONS3 T2 | 69% | 272 | 11.4 | même période que le réglage, 23.8 jours |
| CONS3 T3 | 62% | 403 | 16.9 | même période que le réglage, 23.8 jours |
| CONS3 T4 | 66% | 529 | 22.2 | même période que le réglage, 23.8 jours |
| CONS3 T5 | 62% | 864 | 36.3 | même période que le réglage, 23.8 jours |
| CONS3+ (3 confirmations sur 4) | 72% | 162 | 6.8 | même période que le réglage |
| F1 | 74% | 137 | 5.8 | même période que le réglage |
| F2 | 73% | 162 | 6.9 | même période que le réglage |
| F3 | 73% | 162 | 6.9 | même période que le réglage |
| D0 (base, Bybit/Binance) | 53.5% / 52.6% (hold-out 56.1% / 55.7%) | 3382 / 3526 | 198.9 / 207.4 | 17 jours + 7 jours hold-out ; résultat négatif |
| D0C | 63.1% | 225 | non indiqué | 15 jours ; cellules choisies dans une grille |
| D0_MACCI | 58.9% | 399 | non indiqué | 15 jours ; cellules choisies dans une grille |
| IS20 (Go replay) | 59.57% | 47 | non indiqué | rejeu de ticks, 8 jours |
| IS20 (Python screen) | 50.00% | 158 | non indiqué | instantanés, 22 jours ; le résultat change de signe d'un passage à l'autre |
| IS20 (TWAP screen) | 61.6% | 242 | non indiqué | 38 jours avec des lacunes |
| Atlas C1 / C2 / C3 / C5 (hold-out) | 54.9% / 48.3% / 67.4% / 82.9% | 51 / 60 / 46 / 146 | non indiqué | hold-out ; les rapports les qualifient de morts |
| Market making, static grid, trend grid, two-stage entry | sans objet | sans objet | sans objet | testé ; résultat financier négatif |
| SuperTrend | non inclus | | | testé, mauvais résultat, exclu de la publication |

Une partie des tests a utilisé un jeu public de données de cotations sur 7 jours provenant d'un dépôt tiers. Certaines stratégies ignorent les heures d'ouverture du marché américain en semaine, lorsque les prix bougent vite.

## Projets

- Rôles dépendant d'une formule tarifaire.
- Collaboration ouverte avec des spécialistes, sur invitation.

Les détails sur la sécurité et les limites figurent dans la description privée, disponible sur invitation.

> **À propos de la traduction.** Cette page a été traduite par un modèle d'IA et peut contenir des erreurs. Si vous remarquez une erreur, écrivez à epiai.lab@gmail.com ou [ouvrez un ticket sur GitHub](https://github.com/Episode-lab/Polymarket-Autopilot-Strategies-Bot/issues) en indiquant l'endroit concerné.
