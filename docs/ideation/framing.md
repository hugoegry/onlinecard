# OnlineCard · Framing Dossier

**Projet de fin d'études Epitech, MSc 2028, Phase 1 Idéation (T7)**
Fondateurs : Hugo Egry (lead), Loïc Noro, Rewann Tannou · Version du 18/10/2026

Ce dossier présente le problème, les personas, la proposition de valeur et le paysage concurrentiel d'OnlineCard. Les énoncés du problème s'appuient sur des sources de marché ([S#]) et sur les entretiens terrain de la section 5 ([FE-01](field-evidence/FE-01-2026-11-17-gerant-resto-traditionnel.md) à [FE-06](field-evidence/FE-06-2026-11-28-gerant-resto-rapide.md)). Conformément à la règle T7, le dossier ne contient ni code, ni stack, ni architecture.

---

## 1. Problème central

### L'hypothèse principale

Dans un restaurant ou un bar indépendant à petite équipe, le gérant fait tourner seul quatre « outils » qui ne se parlent pas :

- une carte papier et une ardoise ;
- un téléphone et un cahier de réservation ;
- une prise de commande à l'oral ;
- une carte de fidélité en carton.

Cela lui fait perdre des couverts et du temps de service. Son information sur les allergènes est difficile à tenir à jour, et il ne sait pas faire revenir ses habitués.

### Chiffres clés

| Chiffre | Ce qu'il mesure | Source |
|---|---|---|
| **~4 %** | des réservations non honorées en France, soit ≈ 12 000 €/an pour un restaurant à 300 000 € de CA | [S4] |
| **1,11 %** | de no-shows avec empreinte bancaire, contre 4,36 % sans | [S5] |
| **42,2 %** | des recrutements de serveurs jugés difficiles en 2026 (93 843 projets) | [S3] |
| **~2 %** | de marge nette moyenne d'un restaurant | [S10] |

### Quatre hypothèses

**H1 · Réservations non honorées.** *Nuancée (FE-01) ; volume à élargir.*
Les no-shows et les appels pendant la mise en place coûtent du chiffre d'affaires. Selon TheFork, environ 4 % des réservations ne sont pas honorées en France, dans un secteur où 60 % des coûts sont fixes [S4]. Seuls 41 % des indépendants proposent la réservation en ligne [S1].

**H2 · Service sous tension.** *Confirmée (FE-02, FE-03) ; volume à élargir.*
Prendre les commandes et encaisser mobilise un personnel rare. 42,2 % des recrutements de serveurs sont jugés difficiles en 2026, et 57,6 % pour les cuisiniers [S3].

**H3 · Carte et allergènes.** *Confirmée (FE-01, FE-03, FE-05) ; volume à élargir.*
Mettre la carte à jour est pénible, et l'information sur les 14 allergènes est mal tenue. Cette information écrite est obligatoire en restauration [S7][S8]. La DGCCRF relève des manquements, et des indépendants moins informés que les chaînes [S9].

**H4 · Fidélisation.** *Nuancée (FE-02, FE-04) ; volume à élargir.*
Le gérant ne sait pas qui revient. Or 53 % des clients veulent sortir autant ou plus, mais « arbitrent leurs dépenses » et cherchent les réductions [S6]. Avec une marge d'environ 2 %, chaque visite répétée pèse [S10].

### Contre-signal

85 % des clients de restaurants traditionnels préfèrent une carte papier, et 32 % disent détester les menus QR [S6]. Le QR doit **compléter** la carte papier, pas la remplacer.

---

## 2. Personas cibles

### Pourquoi les indépendants

| Chiffre | Ce qu'il mesure | Source |
|---|---|---|
| **117 000+** | points de vente indépendants, contre 15 540 sous enseigne ; 68 % du CA de la restauration commerciale en 2023 | [S1] |
| **82 %** | des entreprises HCR ont moins de 10 salariés | [S2] |
| **361 000 €** | de CA moyen par restaurant indépendant | [S1] |

La restauration traditionnelle représente 53 % des établissements de la branche HCR, et les débits de boissons 10 % [S2]. Aujourd'hui, chaque besoin du gérant est couvert par un outil distinct, facturé séparément (section 4).

### Segment ciblé en premier

Restaurants traditionnels et bars-restaurants **indépendants** de 20 à 60 couverts, avec **au plus 3 personnes en salle**, dans une première ville pilote : **Montpellier**.

Pourquoi commencer par eux :

- **Peu outillés :** seuls 41 % proposent la réservation en ligne [S1].
- **Marges serrées :** avec ~2 % de marge nette, chaque couvert perdu pèse [S10].
- **Personnel rare :** 42,2 % des recrutements de serveurs sont jugés difficiles [S3].

### Les trois personas

Ce sont des archétypes construits pour cadrer les entretiens, pas des personnes réelles.

**A · Gérant·e-exploitant·e de restaurant indépendant** *(cible n° 1)*
- *Sa journée :* achats et mise en place le matin, interrompus par les appels de réservation. Service du midi, puis l'ardoise à réécrire. Compta l'après-midi, service du soir, caisse à la fermeture.
- *Ses contournements :* un cahier et le téléphone, une carte imprimée et un classeur allergènes, une carte de fidélité en carton, parfois une plateforme à commission.
- *Leurs limites :* aucun rappel au client, une réimpression à chaque changement, aucune donnée sur les habitués, un coût prélevé à chaque couvert.

**B · Gérant·e de bar ou de café-brasserie**
- *Sa journée :* un rush au comptoir et en terrasse aux heures de pointe, des commandes prises à l'oral, une petite carte qui change souvent.
- *Ses contournements :* les allers-retours en terrasse, l'addition refaite à la main, les happy hours écrites à la craie.
- *Leurs limites :* du temps perdu pendant le rush, et une carte non traduite pour les touristes.

**C · Client·e du restaurant** *(utilisateur gratuit)*
- *Son parcours :* il cherche un lieu en ligne (c'est le cas de 90 % des clients [S10]), consulte la carte et les allergènes, réserve, revient.
- *Ses contournements :* appeler aux heures d'ouverture, accumuler les cartes de fidélité.
- *Leurs limites :* pas d'information fiable sur les allergènes avant de venir, et pas de réservation possible le soir tard.

### Les postes de l'équipe dans l'établissement

Le gérant décide et paie, mais d'autres postes utilisent l'outil au quotidien. Deux personas sont ajoutés pour les couvrir (détail dans [personas.md](personas.md)) :

- **D · Serveur·se en salle :** prend les commandes, répond aux questions sur les allergènes, gère les réservations du jour. Il n'a pas de pouvoir de décision sur l'achat, mais son adoption conditionne l'usage.
- **E · Chef·fe de cuisine :** responsable du contenu de la carte (plats, ruptures, allergènes). Il influence le choix du gérant.

**Frein commun aux gérants : le manque de temps.** C'est ce qui motive la prise en main par photo de la carte actuelle (section 3).

---

## 3. Proposition de valeur

### Le concept, en termes fonctionnels

OnlineCard est un abonnement mensuel pour l'établissement, gratuit pour ses clients. À partir d'**une seule carte tenue à jour une fois**, le gérant peut :

1. **publier sa carte** par QR code et par lien, avec les allergènes et la traduction. La carte reste imprimable ;
2. **recevoir les réservations** 24 h/24, avec confirmation et **rappel automatique** ;
3. **recevoir les commandes et les paiements**, à table, à emporter ou en click & collect ;
4. **fidéliser** avec une carte à tampons numérique, sans application à installer ;
5. **piloter** son activité dans un tableau de bord : réservations, no-shows, ventes, retours clients.

### Prise en main : pourquoi c'est simple

> **« Photographiez votre carte actuelle : OnlineCard la recrée automatiquement, avec vos plats, vos prix et vos allergènes. Votre carte en ligne est prête en quelques minutes, sans rien ressaisir. »**

Le gérant n'a pas le temps, ou pas envie, de se lancer dans un nouvel outil. OnlineCard lui permet de passer au numérique **à partir de ce qu'il a déjà** : sa carte papier, son ardoise ou son PDF. Les allergènes proposés automatiquement sont toujours **validés par le restaurateur**. Détail des étapes : [prise-en-main.md](prise-en-main.md). *Fonction visée, à tester en Phase 2.*

### Bénéfices opérationnels visés

Ce sont des indicateurs à mesurer, pas des promesses.

- **Moins de couverts perdus :** le taux de no-show. Les rappels et les garanties le font baisser sur le marché [S4][S5].
- **Moins d'interruptions :** le nombre d'appels de réservation par jour.
- **Une carte et des allergènes conformes :** le temps passé à chaque mise à jour.
- **Plus de clients qui reviennent :** la part de clients revenus sous 60 jours.

### Énoncé

> Pour les gérants de restaurants et de bars indépendants à petite équipe, qui perdent des couverts et du temps à jongler entre le papier, le téléphone et des outils séparés, OnlineCard réunit la carte, les réservations, la commande et la fidélité dans un seul abonnement, sans commission par couvert et sans imposer le tout-QR.

---

## 4. Benchmark concurrentiel

Tarifs relevés le 18/10/2026 sur les sites des éditeurs, HT.

### Alternatives directes

| Alternative | Ce qu'elle fait | Limite pour notre segment | Pourquoi on l'utilise |
|---|---|---|---|
| **TheFork Manager** [S11] | Réservation et place de marché. Commission sur chaque client apporté, 400 € de mise en service (offre Visibility). | Réservation seulement. Coût à chaque couvert. | Visibilité. Les clients à plus de 4 no-shows sont exclus [S4]. |
| **Zenchef** [S12] | Réservation sans commission, de 129 à 249 €/mois. SMS en option (49 €/mois). | Budget élevé pour un petit établissement. Engagement d'un an. | Pas de commission, outils anti-no-show. |
| **Sunday** [S13] | Paiement et commande par QR, de 29 à 199 €/mois. Options : click & collect, commande. | Pensé d'abord pour le paiement. Le reste s'ajoute en options. | Encaissement rapide en salle. |
| **Obypay** [S14] | Carte QR, commande, paiement, fidélité, de 79 à 199 €/mois, plus frais d'installation. | Pas de réservation de table. Coût total élevé. | Commande et fidélité réunies. |
| **ScanQur** (menus QR gratuits) [S18] | Carte gratuite avec allergènes et commandes via WhatsApp. Pro à 9,90 €/mois : réservations, fidélité. | Pas de paiement intégré, pas de garantie anti-no-show. | Gratuit, instantané. **Concurrent low-cost à surveiller.** |

### Alternatives indirectes

| Alternative | Ce qu'elle fait | Limite pour notre segment | Pourquoi on l'utilise |
|---|---|---|---|
| **Innovorder** [S15] | Caisse, bornes et commande en ligne, dès 79 €/mois (matériel en plus). | Pensé pour le fast-food et les groupes. Matériel à acheter. | Encaissement complet. |
| **Lightspeed Restaurant** [S16] | Caisse de 89 à 249 €/mois. Commande QR dès l'offre Core. | Centré sur la caisse. Les modules s'empilent. | La caisse est indispensable. |
| **Uber Eats** [S17] | Livraison et vente à emporter. 30 % de frais de service en offre Standard, 15 % sur l'emporter. | Commission lourde face à ~2 % de marge [S10]. Rien pour la salle. | Demande en plus. 35 % des indépendants livrent [S1]. |
| **Google Business Profile** [S19] | Fiche gratuite, éditeur de carte. Réservation et commande via des partenaires. | Dépend d'un prestataire tiers. Pas de fidélité. | Gratuit, et c'est là que les clients cherchent [S10]. |
| **Stamp Me** [S20] | Carte de fidélité digitale, de 29 à 169 €/mois. | Fidélité seule : un outil de plus. | Simple à lancer. |
| **Statu quo** (papier, téléphone, carton) | Carte imprimée, cahier, carte à tampons. | Aucun rappel ni historique. Allergènes tenus à la main. | Coût nul, habitude. 85 % des clients préfèrent le papier [S6]. |

### Ce qu'on en retient

- **Un marché fragmenté :** un outil par besoin, de 29 à 249 €/mois chacun, ou une commission.
- **Une adoption encore faible :** seuls 15 à 18 % des restaurants utilisent une plateforme de réservation [S10].
- **Une différenciation à prouver :** une seule offre qui réunit la carte (papier et QR), les réservations avec rappels, la commande avec paiement et la fidélité. Obypay (sans réservation) et ScanQur (low-cost, sans paiement) s'en approchent.

### Pourquoi nous ?

> **OnlineCard réunit la carte, les réservations, la commande et la fidélité dans un seul abonnement fixe, sans commission par couvert, et se met en place à partir d'une simple photo de la carte actuelle du restaurant.**

- **Pas de commission sur chaque commande.** Uber Eats affiche 30 % de frais de service quand la livraison est faite par un coursier Uber (33 % pour les commandes des membres Uber One), et 15 % en retrait [P1]. Face à une marge nette d'environ 2 % [S10], c'est lourd. *La page tarifs d'Uber Eats porte une note « formules uniquement disponibles au Japon » : ces taux sont un repère, le taux réel est celui du contrat.* Deliveroo ne publie pas de taux en France [P2].
- **Un seul abonnement** au lieu de plusieurs outils de 29 à 249 €/mois chacun.
- **Une prise en main sans ressaisie** (section 3).
- **Le papier reste possible**, grâce à la version imprimable.

Développement et tableau de synthèse : [pourquoi-nous.md](pourquoi-nous.md).

---

## 5. Validation terrain : plan d'entretiens

> Preuves terrain déjà menées à Montpellier : [FE-01](field-evidence/FE-01-2026-11-17-gerant-resto-traditionnel.md) à [FE-06](field-evidence/FE-06-2026-11-28-gerant-resto-rapide.md). Les hypothèses H1–H4 sont en partie confirmées ou nuancées ; le plan ci-dessous vise à compléter le volume (objectif 8+4+5+2).

| Fiche | Segment (Montpellier) | Mené par | Statut |
|---|---|---|---|
| [FE-01](field-evidence/FE-01-2026-11-17-gerant-resto-traditionnel.md) | Gérant·e de restaurant traditionnel, centre-ville | Hugo Egry | Fait |
| [FE-02](field-evidence/FE-02-2026-11-19-gerant-bar-brasserie.md) | Gérant·e de bar-brasserie avec terrasse | Loïc Noro | Fait |
| [FE-03](field-evidence/FE-03-2026-11-21-serveur-salle.md) | Serveur·se en salle | Hugo Egry | Fait |
| [FE-04](field-evidence/FE-04-2026-11-24-client-restaurant.md) | Client·e | Rewann Tannou | Fait |
| [FE-05](field-evidence/FE-05-2026-11-26-gerant-snacking.md) | Gérant·e snacking artisanal (prise en main) | Loïc Noro | Fait |
| [FE-06](field-evidence/FE-06-2026-11-28-gerant-resto-rapide.md) | Gérant·e restauration rapide | Rewann Tannou | Fait |

### Ce qui reste à vérifier

- **H1 à H4 :** préciser la fréquence et le coût des no-shows, les frictions de service, le temps carte/allergènes, et la fidélisation, sur un volume plus large.
- **La disposition à payer :** outils déjà payés et leur prix, puis budget acceptable pour un abonnement unique.
- **Une journée observée** chez un gérant de restaurant (persona A), du matin au service du soir.
- **Le cas du bar** (persona B) : confirmer qu'il partage assez les mêmes douleurs pour rester dans le même segment.

### Objectif d'entretiens

| Segment | Format | Objectif |
|---|---|---|
| Gérants de restaurants indépendants (A) | Entretien de 20 à 30 min, hors service | 8 |
| Gérants de bars ou cafés-brasseries (B) | Entretien de 20 à 30 min | 4 |
| Clients de restaurants (C) | Entretien court | 5 |
| Service observé | Observation sur place, sans intervenir | 2 |

### Traçabilité et suivi

- **Consentement et coordonnées :** hors dépôt, dans le registre privé local `prive/registre-entretiens.

---

## 6. Faisabilité : synthèse

Résumé de l'[étude de faisabilité](feasibility.md), qui compare des options sans en choisir aucune (le choix appartient à la Phase 2).

| Axe | Verdict | Point d'attention principal | Fondateur référent |
|---|---|---|---|
| **Technique** | Faisable sans brique inédite : paiement, SMS, e-mail et hébergement reposent sur des services existants. | L'encaissement : intégrer les caisses existantes ou devenir soi-même logiciel de caisse. | Rewann Tannou |
| **Juridique** | Faisable si OnlineCard **ne touche jamais aux données de carte ni aux fonds** et cadre les données des convives. | Statut de paiement (ACPR), loi anti-fraude à la TVA, consentement SMS, carte papier obligatoire. | Rewann Tannou, avec Hugo Egry |
| **Économique** | Coûts variables faibles (≈ 40 € HT de marge par établissement et par mois, hypothèse). | La disposition à payer face à des outils gratuits ou peu chers. | Loïc Noro |

**Hypothèse la plus risquée :** un gérant indépendant paiera environ 49 à 59 € HT par mois pour une offre réunie. Elle est testée du moins cher au plus engageant : questions de prix en entretien, page avec prix, lettres d'intention, prévente « fondateur » ([étude de faisabilité, section 5](feasibility.md#5-hypothèse-la-plus-risquée-et-comment-la-tester)).

---

## 7. L'équipe fondatrice

Trois étudiants d'Epitech Montpellier (MSc 2028) portent le projet. Hugo Egry, qui porte la vision, est le Work Package Leader.

| Fondateur | Rôle | Ce qu'il apporte | Ce qu'il porte en T7 |
|---|---|---|---|
| **Hugo Egry** | Lead · Product Owner · Work Package Leader | Trois saisons de serveur en brasserie sur le littoral héraultais ; alternance de chef de projet digital en agence web. | Framing, personas, animation de l'équipe, pitch. Entretiens FE-01 et FE-03. |
| **Loïc Noro** | Terrain et business | A grandi dans le café-restaurant familial de l'arrière-pays héraultais ; alternance de business developer dans une start-up SaaS B2B. | Preuves terrain, registre et consentements, tests de prix, faisabilité économique. Entretiens FE-02 et FE-05. |
| **Rewann Tannou** | Technique et conformité | Alternance de développeur backend dans une fintech de paiement ; habitué des prestataires de paiement, de la DSP2 et du RGPD. | Faisabilité technique et juridique ; futur référent Backend, API et intégrations. Entretiens FE-04 et FE-06. |

Contact : egry.hugo@epitech.eu · noro.loic@epitech.eu · tannou.rewann@epitech.eu

---

## Sources

Toutes les pages ont été consultées le 18/10/2026.

- **[S1]** Food Service Vision, enquête auprès de 600 restaurateurs indépendants (mars 2024), citée par *L'Hôtellerie Restauration*, 21/06/2024. https://www.lhotellerie-restauration.fr/actualite/les-independants-representent-68-du-chiffre-d-affaires-de-la-restauration-commerciale-francaise
- **[S2]** AKTO / DARES, *Panorama statistique HCR, exercice 2024* (données au 31/12/2023), synthèse, 2026. https://observatoire.akto.fr/content/uploads/sites/3/2026/03/Hotels-Cafes-Restaurants-Panorama-Statistique-Exercice-2024-Synthese.pdf
- **[S3]** France Travail, *Besoins en main-d'œuvre 2026*, résultats nationaux, 2026. https://images.pr-rooms.com/Handlers/HTFile.ashx?FZD=zsW2JY14nmpQaCvICk3%2Bdw%3D%3D&SITEKEY=620c8132-d522-44fa-8efa-27a62c26702c · portail : https://statistiques.francetravail.org/bmo/
- **[S4]** *Les Echos Entrepreneurs*, « No-show : résister au fléau des réservations… », 25/11/2024 (chiffres TheFork). https://entrepreneurs.lesechos.fr/gestion-entreprise/numerique/no-show-resister-au-fleau-des-reservations-et-rendez-vous-non-honores-2133559
- **[S5]** Zenchef, communiqué de presse sur l'empreinte bancaire, 22/09/2026. https://www.resto-today.com/www.resto-today.com/w/pdf/cp-zenchef-x-empreinte-bancaire.pdf?VersionId=1790086110.696162
- **[S6]** Étude Lightspeed sur les habitudes des clients de restaurants, *Au cœur du CHR*, 03/07/2024. https://aucoeurduchr.fr/article/national/etude-lightspeed-francais-restaurant/
- **[S7]** Décret n° 2015-447 du 17/04/2015 (information sur les allergènes), Légifrance. https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000030491684/
- **[S8]** Service-Public.fr, « Quels allergènes doivent être mentionnés sur un produit alimentaire ? » (fiche F32192, section restauration). https://www.service-public.gouv.fr/particuliers/vosdroits/F32192
- **[S9]** DGCCRF, enquête sur l'étiquetage et l'information sur les denrées alimentaires. https://www.economie.gouv.fr/dgccrf/laction-de-la-dgccrf/les-enquetes/etiquetage-des-denrees-alimentaires-controle-de
- **[S10]** Roland Berger, *Restauration française : la révolution digitale*, 2022 (sondage 2021). Communiqué : https://www.rolandberger.com/fr/Media/A-l-heure-o%C3%B9-90-des-amateurs-de-restaurants-d%C3%A9butent-leurs-recherches-sur.html · rapport : https://www.rolandberger.com/publications/publication_pdf/8_004_FR_REP_Restauration_francaise_Revolution_digitale.pdf
- **[S11]** TheFork Manager, tarifs, 2026. https://www.theforkmanager.com/fr/logiciel-restauration-prix
- **[S12]** Zenchef, formules, 2026. https://www.zenchef.com/fr/formules
- **[S13]** Sunday, tarifs, 2026. https://sundayapp.com/fr/tarifs/
- **[S14]** Obypay, tarifs, 2026. https://www.obypay.com/tarifs
- **[S15]** Innovorder, prix, 2026. https://www.innovorder.com/prix
- **[S16]** Lightspeed Restaurant, tarifs, 2026. https://www.lightspeedhq.fr/caisse/restaurant/pricing/
- **[S17]** Uber Eats Marchands, page tarifs France, 2026. https://merchants.ubereats.com/fr/fr/pricing/
- **[S18]** ScanQur, tarifs, 2026. https://scanqur.com/fr/pricing
- **[S19]** Aide Google, « Fiche d'établissement pour votre restaurant », 2026. https://support.google.com/business/answer/14189260?hl=fr
- **[S20]** Stamp Me, tarifs, 2026. https://www.stampme.com/pricing
- **[P1]** Uber Eats Marchands, « Une tarification adaptée à votre entreprise », page tarifs France, consultée le 18/10/2026. https://merchants.ubereats.com/fr/fr/pricing/
- **[P2]** Deliveroo, FAQ partenaires France, consultée le 18/10/2026. https://merchants.deliveroo.com/fr-FR/faqs

*Chiffres non retenus faute de source fiable et publique : commission Deliveroo, grille tarifaire officielle de Zelty (sur devis).*
