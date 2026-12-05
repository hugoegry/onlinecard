# OnlineCard · Personas

**Projet de fin d'études Epitech, MSc 2028, Phase 1 Idéation (T7)**
Fondateurs : Hugo Egry (lead), Loïc Noro, Rewann Tannou · Version du 18/10/2026
Complète la section 2 du [Framing Dossier](framing.md).
---

## Vue d'ensemble

OnlineCard a deux types d'utilisateurs : **l'établissement** (qui paie l'abonnement) et **ses clients** (qui utilisent le service gratuitement). Dans l'établissement, plusieurs postes sont concernés, avec des rôles différents :

| Persona | Poste | Rôle vis-à-vis d'OnlineCard | Priorité |
|---|---|---|---|
| **A · Marc** | Gérant·e-exploitant·e de restaurant indépendant | Décide et paie ; configure la carte | **Cible n° 1** |
| **B · Sonia** | Gérant·e de bar ou café-brasserie | Décide et paie | Segment à confirmer |
| **D · Léa** | Serveur·se en salle | Utilise au quotidien (commandes, allergènes, réservations) | Utilisateur clé |
| **E · Karim** | Chef·fe de cuisine | Fournit et valide le contenu de la carte (plats, allergènes, ruptures) | Utilisateur clé |
| **C · Camille** | Client·e du restaurant | Utilise gratuitement (carte, réservation, commande, fidélité) | Utilisateur gratuit |

Les personas A, B et C reprennent ceux du framing (section 2). Les personas **D (salle)** et **E (cuisine)** sont ajoutés pour couvrir les postes de l'équipe, comme demandé lors du point avec l'évaluateur.

---

## A · Marc, gérant-exploitant de restaurant indépendant *(cible n° 1)*

| | |
|---|---|
| **Profil** | ~40 ans, gérant-exploitant d'un restaurant traditionnel indépendant du centre-ville de Montpellier, 20 à 60 couverts, 2 à 3 personnes en salle |
| **Objectifs** | Remplir la salle, garder ses marges (≈ 2 % de marge nette moyenne dans le secteur [S10]), passer moins de temps sur l'administratif |
| **Frustrations** | Appels de réservation pendant la mise en place ; tables réservées non honorées ; carte à réimprimer à chaque changement ; aucune donnée sur ses habitués ; commissions des plateformes |
| **Outils actuels** | Cahier de réservation et téléphone, carte papier et ardoise, classeur allergènes, carte de fidélité en carton, parfois une plateforme de livraison à commission |
| **Frein principal** | **Le manque de temps** : il ne veut pas « tout retaper » sur un nouvel outil *(formulé à partir de FE-01)* |
| **Ce qu'OnlineCard lui apporte** | Une seule carte tenue à jour une fois, des réservations avec rappel automatique, la commande et le paiement, la fidélité, un tableau de bord. **Prise en main : il photographie sa carte actuelle et OnlineCard la recrée automatiquement.** |
| **Citation fictive** | « Si je dois ressaisir ma carte, je laisse tomber. » *(FE-01)* |

**Sa journée (hypothèse)** : achats et mise en place le matin, interrompus par les appels ; service du midi ; ardoise à réécrire ; compta l'après-midi ; service du soir ; caisse à la fermeture.

---

## B · Sonia, gérante de bar ou café-brasserie

| | |
|---|---|
| **Profil** | ~35 ans, gérante d'un bar-brasserie indépendant avec terrasse, quartier étudiant de Montpellier, service continu, petite carte qui change souvent |
| **Objectifs** | Servir vite pendant le rush, garder une terrasse fluide, attirer une clientèle étudiante et touristique |
| **Frustrations** | Allers-retours entre terrasse et comptoir ; additions refaites à la main ; happy hours écrites à la craie ; carte non traduite pour les touristes |
| **Outils actuels** | Ardoise, commandes à l'oral, caisse, parfois une plateforme de livraison |
| **Frein principal** | Peu de temps et une petite équipe ; un outil de plus doit être très simple |
| **Ce qu'OnlineCard lui apporte** | Commande et paiement à table (y compris en terrasse), carte multilingue mise à jour en quelques secondes, fidélité numérique |
| **Citation fictive** | « Le soir, on court partout. Si le client pouvait commander depuis sa table en terrasse, on gagnerait des pas. » *(FE-02)* |

---

## D · Léa, serveuse en salle *(nouveau persona)*

| | |
|---|---|
| **Profil** | ~25 ans, serveuse dans un restaurant traditionnel indépendant, souvent en contrat court ou saisonnier, Montpellier |
| **Objectifs** | Un service fluide, répondre vite aux clients, éviter les erreurs de commande |
| **Frustrations** | Allers-retours en cuisine pour vérifier les allergènes ; modifications de commande oubliées ; plat du jour annoncé à l'oral à chaque table |
| **Outils actuels** | Carnet de commandes, carte papier, questions au chef |
| **Pouvoir de décision** | **Aucun sur l'achat** : c'est le gérant qui décide. Mais son adoption conditionne l'usage au quotidien |
| **Ce qu'OnlineCard lui apporte** | La carte et les allergènes consultables par le client sur son téléphone ; les commandes et réservations visibles au même endroit ; moins d'allers-retours |
| **Citation fictive** | « Quand un client demande s'il y a des fruits à coque, je préfère aller demander plutôt que de répondre au hasard. » *(FE-03)* |

---

## E · Karim, chef de cuisine *(nouveau persona)*

| | |
|---|---|
| **Profil** | ~38 ans, chef dans un restaurant indépendant, responsable de la carte et des fiches allergènes |
| **Objectifs** | Une carte juste (plats, prix, ruptures), une information allergènes fiable, pas d'interruption pendant le coup de feu |
| **Frustrations** | Signaler une rupture en salle ; tenir à jour le classeur allergènes ; répondre aux questions transmises par les serveurs |
| **Outils actuels** | Ardoise, classeur papier, communication orale avec la salle |
| **Pouvoir de décision** | Influence la décision du gérant sur le contenu de la carte |
| **Ce qu'OnlineCard lui apporte** | Une rupture signalée une fois et visible immédiatement sur la carte en ligne ; les allergènes attachés à chaque plat ; la carte papier imprimable à partir de la même source |
| **Lien avec les sources** | L'information écrite sur les allergènes est obligatoire en restauration [S7][S8] ; la DGCCRF relève des manquements [S9] |

---

## C · Camille, cliente du restaurant *(utilisateur gratuit)*

| | |
|---|---|
| **Profil** | ~28 ans, cliente régulière de restaurants et bars indépendants du centre-ville, Montpellier |
| **Objectifs** | Choisir un lieu facilement, connaître la carte et les allergènes avant de venir, réserver sans appeler, être reconnue quand elle revient |
| **Frustrations** | Devoir appeler aux heures d'ouverture ; pas d'information fiable sur les allergènes ; cartes de fidélité perdues |
| **Outils actuels** | Recherche en ligne et avis (90 % des clients commencent leur recherche en ligne [S10]), téléphone, cartes de fidélité en carton |
| **Contre-signal** | 85 % des clients de restaurants traditionnels préfèrent une carte papier [S6] : le QR doit compléter le papier, pas le remplacer |
| **Ce qu'OnlineCard lui apporte** | Carte en ligne avec allergènes et traduction, réservation 24 h/24 avec rappel, commande et paiement à table, fidélité numérique sans application |
| **Citation fictive** | « J'aime bien la carte papier, mais si je veux savoir ce qu'il y a dans un plat, le QR code c'est pratique. » *(FE-04)* |

---

## Ce que les personas impliquent

- **Qui décide :** le gérant (A ou B). C'est lui qu'il faut convaincre, et son frein principal est le **temps** : d'où la promesse de prise en main par photo de la carte existante (voir [prise-en-main.md](prise-en-main.md)).
- **Qui utilise au quotidien :** la salle (D) et la cuisine (E). L'outil doit leur faire gagner du temps, pas leur en prendre.
- **Qui en profite sans payer :** le client (C), qui doit garder le choix du papier.
