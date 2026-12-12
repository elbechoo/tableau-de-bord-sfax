# Tableau de bord marketing gratuit pour les commerces de Sfax

**[Page d'inscription en ligne](https://elbechoo.github.io/tableau-de-bord-sfax/)** · [Modèle Google Sheets](https://docs.google.com/spreadsheets/d/1fGlrH0-0hAk_14tUq0aa229KUuBUskSr2eZpnggi5tU/copy) · [English below](#english)

![Page d'inscription](docs/page-inscription.jpg)

## Le projet

Après avoir audité 50 commerces de Sfax ([projet d'audit](https://github.com/elbechoo/audit-marketing-digital-sfax)), un constat revenait : les commerçants publient, mais ne mesurent rien. Ils ne savent pas si Instagram ou Google leur amène des clients.

J'ai donc construit un **funnel complet** pour leur offrir un outil de mesure, et ouvrir une conversation commerciale :

```
Carrousel Instagram  →  Page d'inscription  →  Modèle Google Sheets  →  3 e-mails sur 7 jours  →  Diagnostic gratuit
```

## Les quatre pièces

| Pièce | Ce qu'elle fait | Dans ce dépôt |
|---|---|---|
| **Page d'inscription** | Présente l'outil et les chiffres de l'audit, recueille prénom, e-mail et type de commerce | `index.html`, `porte-sfax.webp` |
| **Modèle Google Sheets** | Saisie hebdomadaire des chiffres Google, Instagram, Facebook, WhatsApp ; calcul automatique des indicateurs, objectifs, plan d'action en 30 jours, repères de l'audit | `modele/` (copie .xlsx), [version Google Sheets](https://docs.google.com/spreadsheets/d/1fGlrH0-0hAk_14tUq0aa229KUuBUskSr2eZpnggi5tU/copy) |
| **Séquence d'e-mails** | Automatisation Brevo : le lien du modèle, où trouver ses chiffres, l'offre de diagnostic | `emails/sequence-emails.md` |
| **Mesure du funnel** | Visites, inscriptions, clics, ouvertures, diagnostics demandés | `emails/sequence-emails.md` |

## Le modèle

![Tableau de bord du modèle](docs/modele-tableau-de-bord.jpg)

Six onglets : **Mode d'emploi**, **Saisie hebdo** (une ligne par semaine, chaque en-tête indique où trouver le chiffre), **Tableau de bord** (cette semaine, semaine d'avant, évolution, moyenne sur 4 semaines, objectif atteint ou non, parcours client de « ils vous voient » à « ils deviennent clients », courbe contacts et clients), **Objectifs**, **Plan 30 jours** et **Repères Sfax** (les résultats de l'audit pour se comparer).

Toutes les formules sont automatiques (ARRAYFORMULA, INDEX, mise en forme conditionnelle) : le commerçant ne remplit que les cases beiges.

![Saisie hebdomadaire](docs/modele-saisie-hebdo.jpg)

## La page

- Page statique, sans framework : HTML, CSS et JavaScript, hébergée sur GitHub Pages.
- Identité visuelle propre à Sfax : bleu et ocre des portes de la médina, typographie Sofia Sans.
- Formulaire relié à Brevo, envoi sans quitter la page, message de confirmation, champ anti-robot.
- Sections : chiffres clés de l'audit, les 50 commerces représentés par des portes colorées selon leur score (filtre par secteur), aperçu des onglets du modèle, présentation de l'auteur.
- Adaptée au mobile, navigation au clavier, mouvement réduit respecté.

## Compétences mobilisées

Stratégie de lead magnet et de funnel, conception de tableau de bord (Google Sheets, formules avancées), e-mail marketing et automatisation (Brevo), rédaction persuasive, conception de page d'atterrissage (HTML, CSS, JavaScript), choix des indicateurs de suivi.

---

<a id="english"></a>
## English

**A free marketing dashboard for local businesses in Sfax, Tunisia, delivered through a full lead-generation funnel.**

After auditing 50 local businesses, I found they post online but measure nothing. This project gives them a measurement tool and opens a sales conversation:

Instagram carousel → landing page (this repo, hosted on GitHub Pages) → Google Sheets template (weekly data entry, automatic KPIs, goals, 30-day action plan, benchmarks from the audit) → three-email Brevo automation over seven days → free personal audit offer.

The repository contains the landing page, an .xlsx copy of the template, the full email sequence with its funnel metrics, and screenshots.

## Auteur

**Hachem Zenati**, licence en informatique de gestion (business intelligence), master de marketing digital, Sfax.
hechem.znetti2004@gmail.com · WhatsApp +216 92 607 261
