# OnlineCard · Pourquoi c'est simple : la prise en main

**Projet de fin d'études Epitech, MSc 2028, Phase 1 Idéation (T7)**
Fondateurs : Hugo Egry (lead), Loïc Noro, Rewann Tannou · Version du 18/10/2026
Complète la section 3 (proposition de valeur) du [Framing Dossier](framing.md).

> Réponse au retour de l'évaluateur : *« Dire pourquoi notre solution est facile (phrase de prise en main). »* Les fonctions décrites ici sont des **fonctions visées**, pas un produit développé : la Phase 1 est sans code.

---

## La phrase de prise en main

> **« Photographiez votre carte actuelle : OnlineCard la recrée automatiquement, avec vos plats, vos prix et vos allergènes. Votre carte en ligne est prête en quelques minutes, sans rien ressaisir. »**

### Variantes

- **Courte (accroche) :** « Votre carte actuelle, en photo. Votre carte OnlineCard, automatiquement. »
- **Pour les gérants pressés :** « Pas le temps, pas envie de vous prendre la tête ? Une photo de votre carte suffit : on s'occupe du reste. »
- **Transition douce :** « Vous gardez votre carte papier. OnlineCard lui ajoute une version en ligne, sans rien changer à vos habitudes. »

---

## Pourquoi c'est simple, en quatre étapes

| Étape | Ce que fait le gérant | Ce que fait OnlineCard |
|---|---|---|
| **1. Photographier** | Il prend en photo sa carte papier, son ardoise ou son PDF | Lit le texte : catégories, plats, descriptions, prix |
| **2. Vérifier** | Il relit la carte proposée et corrige si besoin | Propose les 14 allergènes par plat, **à valider par le restaurateur** (la responsabilité de l'information reste la sienne [S7][S8]) |
| **3. Publier** | Il valide | Génère le QR code, le lien en ligne et une version imprimable |
| **4. Compléter** | Il active, s'il le souhaite, les réservations, la commande et la fidélité | Réutilise la même carte pour toutes ces fonctions |

**Une seule carte, tenue à jour une fois :** un changement de prix ou une rupture se fait à un seul endroit et se répercute sur le QR, le lien et la version imprimable.

## Pour qui c'est pensé

- **Les gérants qui n'ont pas le temps** ou pas envie de se lancer dans un nouvel outil (persona A, voir [personas.md](personas.md)).
- **Ceux qui ont déjà essayé** un outil et l'ont abandonné faute de temps pour le configurer.
- **Les petites équipes** : aucune compétence technique n'est demandée, tout se fait depuis un téléphone.

## Ce qu'il faudra vérifier

- **La qualité de la lecture** d'une carte manuscrite (ardoise) ou très chargée : à tester en Phase 2.
- **La fiabilité des allergènes proposés** : ils doivent toujours être validés par le restaurateur.
- **Le temps réel de prise en main**, à mesurer lors des premiers tests avec des gérants.
- **Le coût** : l'étude de faisabilité prévoit 1 h d'installation par établissement, dont la saisie de la carte et des allergènes ([feasibility.md, section 3.3](feasibility.md)). Une création automatique de la carte réduirait ce poste ; c'est une hypothèse à vérifier.
