# OnlineCard · Pourquoi nous ?

**Projet de fin d'études Epitech, MSc 2028, Phase 1 Idéation (T7)**
Fondateurs : Hugo Egry (lead), Loïc Noro, Rewann Tannou · Version du 18/10/2026
Complète la section 4 (benchmark concurrentiel) du [Framing Dossier](framing.md) et la section 3 (économique) de l'[étude de faisabilité](feasibility.md).

> Réponse au retour de l'évaluateur : *« Arguments : pourquoi nous ? Exemple : Uber Eats trop cher pour le restaurateur. »* Tous les chiffres sont sourcés ; les tarifs d'OnlineCard sont des **hypothèses à tester**.

---

## En une phrase

> **OnlineCard réunit la carte, les réservations, la commande et la fidélité dans un seul abonnement fixe, sans commission par couvert, et se met en place à partir d'une simple photo de la carte actuelle du restaurant.**

---

## Les arguments

### 1. Pas de commission prélevée sur chaque commande

| Plateforme | Ce que paie le restaurant | Source |
|---|---|---|
| **Uber Eats** | Frais de service de **30 %** quand la livraison est faite par un coursier Uber (**33 %** pour les commandes des membres Uber One) ; **15 %** en « livraison personnalisée » ou en retrait (**18 %** Uber One) ; plus un abonnement hebdomadaire de 1,99 à 5,49 € selon l'appareil | [P1] |
| **Deliveroo** | Aucun taux publié en France : la commission est fixée dans le contrat de chaque restaurant | [P2] |

*Précaution : la page tarifs d'Uber Eats porte une note indiquant que les formules présentées sont « uniquement disponibles au Japon ». Ces taux sont donc un repère ; le taux réel d'un restaurant est celui de son contrat.*

**Pourquoi c'est un problème pour un indépendant :** la marge nette moyenne d'un restaurant est d'environ **2 %** [S10]. Une commission de 30 % sur une commande est sans commune mesure avec cette marge.

**Exemple de calcul (illustration, pas une donnée de marché) :** sur une commande de 30 € livrée par Uber avec 30 % de frais de service, le restaurant verse 9 € de frais de service, hors TVA éventuelle sur ces frais. Avec OnlineCard, la commande à emporter ou en click & collect passe par l'abonnement : il n'y a **pas de commission par couvert**.

**Positionnement :** Uber Eats et Deliveroo apportent de la visibilité et de la livraison ; OnlineCard ne cherche pas à les remplacer sur la livraison, mais à **équiper la salle** (carte, réservation, commande à table, fidélité) sans commission.

### 2. Un seul outil au lieu de plusieurs abonnements

| Besoin | Outil séparé | Prix public (HT) |
|---|---|---|
| Réservation | Zenchef | 129 à 249 €/mois ; SMS en option 49 €/mois [S12] |
| Réservation et visibilité | TheFork Manager | Commission par client apporté ; 400 € de mise en service (offre Visibility) [S11] |
| Paiement et commande par QR | Sunday | 29 à 199 €/mois [S13] |
| Carte, commande, paiement, fidélité | Obypay | 79 à 199 €/mois, plus installation [S14] |
| Fidélité | Stamp Me | 29 à 169 €/mois [S20] |
| **Carte, réservations, commande, fidélité** | **OnlineCard** | **Hypothèse testée : 19 / 49 / 89 € HT/mois selon la formule** ([feasibility.md, section 3.2](feasibility.md)) |

Un restaurant qui voudrait tout couvrir avec des outils séparés paierait **plusieurs abonnements de 29 à 249 € chacun**.

### 3. Une prise en main sans ressaisie

Photographiez votre carte actuelle : OnlineCard la recrée automatiquement, avec vos plats, vos prix et vos allergènes (voir [prise-en-main.md](prise-en-main.md)). C'est la réponse au frein principal du gérant : le manque de temps.

### 4. Le papier reste possible

85 % des clients de restaurants traditionnels préfèrent une carte papier [S6]. OnlineCard génère une **version imprimable** à partir de la même carte : le QR complète le papier, il ne le remplace pas. La carte papier affichée reste d'ailleurs obligatoire [S19 de l'étude de faisabilité].

### 5. Pensé pour les indépendants à petite équipe

Plus de 117 000 points de vente indépendants en France [S1] ; 82 % des entreprises HCR ont moins de 10 salariés [S2]. OnlineCard cible en premier les restaurants et bars indépendants de 20 à 60 couverts avec au plus 3 personnes en salle.

---

## Tableau de synthèse

| Critère | Plateformes de livraison (Uber Eats, Deliveroo) | Outils spécialisés (Zenchef, Sunday, Obypay, Stamp Me) | Statu quo (papier, téléphone) | **OnlineCard** |
|---|---|---|---|---|
| Modèle de prix | Commission par commande [P1] | Un abonnement par besoin [S12][S13][S14][S20] | Gratuit | **Un abonnement fixe, hypothèse 19 à 89 € HT/mois** |
| Salle (carte, réservation, fidélité) | Non | Partiellement, selon l'outil | Oui, à la main | **Oui, réuni** |
| Prise en main | Inscription et saisie du menu | Configuration par outil | — | **Photo de la carte actuelle** |
| Carte papier | — | — | Oui | **Version imprimable conservée** |

---

## Pourquoi nous trois

Les arguments ci-dessus portent sur le produit. Le projet repose aussi sur une équipe fondatrice qui couvre le terrain, le produit et la faisabilité :

- **Hugo Egry** (lead, Product Owner) a servi trois saisons en brasserie : il a vécu le cahier de réservation raturé et les allers-retours en cuisine pour les allergènes.
- **Loïc Noro** (terrain et business) a grandi dans un café-restaurant familial et vend aujourd'hui un logiciel B2B en alternance : il sait parler à un gérant et lui demander un prix.
- **Rewann Tannou** (technique et conformité) travaille en alternance dans une fintech de paiement : la règle « ne jamais détenir les fonds ni les données de carte » de l'[étude de faisabilité](feasibility.md) est son quotidien.

Les trois fondateurs ont mené ensemble les six entretiens terrain (FE-01 à FE-06) et ont rédigé la faisabilité à trois (section 6 de l'étude).

---

## Sources

Sources [S#] : voir la liste des sources du [Framing Dossier](framing.md#sources).

- **[P1]** Uber Eats Marchands, « Une tarification adaptée à votre entreprise », page tarifs France, consultée le 18/10/2026. https://merchants.ubereats.com/fr/fr/pricing/ *(la page porte une note « formules uniquement disponibles au Japon »)*
- **[P2]** Deliveroo, FAQ partenaires France, consultée le 18/10/2026 : la commission est communiquée par le chargé de compte. https://merchants.deliveroo.com/fr-FR/faqs
