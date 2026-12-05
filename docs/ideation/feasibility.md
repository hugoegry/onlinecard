# OnlineCard · Étude de faisabilité

**Projet de fin d'études Epitech, MSc 2028, Phase 1 Idéation (T7)**
Fondateurs : Hugo Egry (lead), Loïc Noro, Rewann Tannou · Version du 18/10/2026

Cette étude répond à une question : **le problème décrit dans le [Framing Dossier](framing.md) peut-il être résolu, légalement, techniquement et à un coût soutenable ?** Elle recense ce que le problème impose à toute solution future (données nécessaires, services dont elle dépend, matériel sur lequel elle tourne) et compare les options qu'il laisse ouvertes. **Elle ne choisit aucune option** : ni langage, ni framework, ni hébergeur, ni prestataire. Ce choix appartient à la Phase 2.

Chaque chiffre indique sa source ([S#]) ou est marqué **hypothèse**. Les hypothèses sont des ordres de grandeur à confirmer sur le terrain, pas des résultats.

---

## 0. En bref

| Axe | Verdict | Point d'attention principal | Fondateur référent |
|---|---|---|---|
| **Technique** | Faisable sans brique inédite. Toutes les fonctions reposent sur des services existants (paiement, SMS, e-mail, hébergement). | L'encaissement : intégrer les caisses existantes ou devenir soi-même un logiciel de caisse. | Rewann Tannou |
| **Juridique** | Faisable, à condition de **ne jamais toucher aux données de carte ni aux fonds** et de cadrer les données clients. | Statut de paiement (ACPR), loi anti-fraude à la TVA, consentement SMS, carte papier obligatoire. | Rewann Tannou, avec Hugo Egry |
| **Économique** | Coûts variables faibles. Le point mort dépend surtout de la masse salariale. | **La disposition à payer** face à des outils gratuits ou peu chers. | Loïc Noro |

**Hypothèse la plus risquée :** un gérant indépendant paiera un abonnement mensuel de l'ordre de 49 à 59 € HT pour une offre réunie, alors que des briques gratuites ou quasi gratuites existent (section 5).

---

## 1. Faisabilité technique

Ce que le problème impose, fonction par fonction, et les options qu'il laisse ouvertes.

### 1.1 Paiement en ligne et à table

**Ce que le problème impose.** Le client paie sur son propre téléphone, par carte, avec authentification forte. Le restaurant reçoit l'argent sur son compte. Aucune donnée de carte ne doit transiter par les serveurs d'OnlineCard : c'est la condition pour rester dans le niveau de conformité PCI DSS le plus léger (questionnaire SAQ A), qui suppose que la saisie de la carte se fasse dans un champ hébergé par le prestataire de paiement [S4].

| Option (prestataire de paiement, PSP) | Tarif public relevé | Ce que ça implique |
|---|---|---|
| **Stripe** [S1] | 1,5 % + 0,25 € par carte standard de l'EEE ; 2,5 % + 0,25 € carte britannique ; aucun frais fixe mensuel ; litige 20 € | Champs de paiement hébergés, éligibles au SAQ A [S4]. Offre de paiement en personne séparée (1,4 % + 0,10 €). |
| **Adyen** [S2] | 0,11 € de frais de traitement + Interchange++ + 0,60 % (acquéreur, dégressif) | Aucun frais de mise en service ni mensuel, mais un montant minimum de facturation selon le secteur, sur contact commercial. |
| **SumUp** [S3] | 1,75 % en personne ; formule à 19 €/mois avec frais réduits ; aucun frais mensuel en paiement à l'utilisation | Déjà présent chez beaucoup de petits commerçants (terminal). Tarif en ligne non affiché en clair sur la page tarifs au 18/10/2026. |

**Exemple chiffré (hypothèse : ticket moyen de 25 €).** Chez Stripe, 1,5 % × 25 + 0,25 = **0,625 € par paiement, soit 2,5 %** [S1]. Ce coût est payé par le restaurant, pas par OnlineCard.

**Point bloquant potentiel : qui encaisse ?** Une plateforme qui reçoit les fonds puis les reverse à des commerçants fait de l'encaissement pour compte de tiers. Sauf exception, elle doit être agréée par l'ACPR comme établissement de paiement, ou agir comme agent d'un prestataire agréé [S5]. Deux options restent ouvertes :

- **A.** Le restaurant ouvre son propre compte chez le PSP ; OnlineCard ne fait que déclencher le paiement. Simple juridiquement, mais l'inscription du restaurant chez le PSP ajoute une étape à l'installation.
- **B.** OnlineCard passe par l'offre « plateforme » d'un PSP agréé, qui porte l'obligation réglementaire. Plus fluide pour le restaurant, mais OnlineCard dépend d'un seul prestataire et de ses conditions.

Dans les deux cas, **OnlineCard ne détient jamais les fonds**.

### 1.2 Caisse et encaissement

**Ce que le problème impose.** Le gérant a souvent déjà une caisse. Une commande passée par QR doit y arriver, ou alors OnlineCard devient elle-même la caisse.

| Option | Avantage | Contrainte |
|---|---|---|
| **Intégrer les caisses existantes** | Le gérant garde son outil ; OnlineCard reste hors du champ « logiciel de caisse ». | Chaque éditeur a sa propre interface (ou n'en a pas). Coût d'intégration répété, à vérifier éditeur par éditeur. |
| **Devenir un logiciel de caisse** | Une seule offre, un seul écran. | Obligations de la loi anti-fraude à la TVA (section 2.6) : certificat ou attestation, et responsabilité de l'éditeur. |
| **Commande transmise sans encaissement** (ticket cuisine, paiement à la caisse habituelle) | Aucun impact « caisse ». | Le client ne paie pas depuis son téléphone : une partie de la valeur disparaît. |

### 1.3 QR code et carte

Un QR code est une simple adresse web imprimée. Il ne demande aucun matériel particulier : un autocollant ou un chevalet par table suffit, avec un identifiant de table dans l'adresse pour la commande. Le vrai sujet est ailleurs : la carte papier reste **obligatoire** (affichage extérieur et cartes identiques en salle, section 2.4), et 85 % des clients de restaurants traditionnels la préfèrent [S39]. La carte saisie une fois doit donc pouvoir **s'imprimer** autant que s'afficher.

### 1.4 Rappels de réservation : SMS et e-mail

| Canal | Coût unitaire public | Remarque |
|---|---|---|
| SMS, Twilio [S8] | 0,0798 $ par segment sortant vers la France, frais d'opérateur possibles en plus | Expéditeur alphanumérique sans surcoût. |
| SMS, OVHcloud [S9] | 0,06 € HT par SMS (pack de 100), 0,058 € (1 000), 0,054 € (10 000) | Un crédit = un SMS jusqu'à 160 caractères en France métropolitaine. |
| E-mail | Coût marginal très faible (hypothèse) | Moins lu au dernier moment qu'un SMS (hypothèse à valider avec les gérants). |

Un rappel transactionnel (« votre table demain à 20 h ») n'est pas de la prospection. Une promotion envoyée par SMS l'est, et demande un consentement préalable (section 2.2).

### 1.5 Google : fiche d'établissement et « Réserver avec Google »

La fiche Google d'un restaurant est gratuite et propose une carte, un lien de réservation et un lien de commande, via des partenaires [S12]. Deux niveaux d'intégration sont possibles :

- **Un simple lien** vers la page de réservation OnlineCard, ajouté par le gérant sur sa fiche : immédiat, sans contrat.
- **L'intégration de bout en bout** (Actions Center, verticale Réservations) : elle exige un contrat direct avec Google, des établissements rapprochés de Google Maps, des disponibilités en temps réel sur au moins 30 jours, l'annulation en ligne, des flux quotidiens et un serveur de réservation dédié [S11]. **C'est une étape d'échelle, pas de lancement.**

### 1.6 Horaires, adresse et cartographie

Les horaires et l'adresse sont saisis une fois par le gérant. Ils doivent rester cohérents avec la fiche Google, sur laquelle les clients cherchent d'abord [S42]. Afficher une carte géographique est un confort, pas une nécessité : un lien vers l'application de cartographie du téléphone suffit au lancement.

### 1.7 Réseau faible et mode dégradé

Une salle en sous-sol ou une terrasse peut avoir un mauvais réseau. Le problème impose donc :

- que la **carte reste consultable** même si le réseau tombe en plein service (carte gardée sur le téléphone après la première ouverture) ;
- qu'une commande ou une réservation **ne soit jamais perdue en silence** : soit elle part, soit le client et le personnel le savent ;
- que le restaurant puisse **continuer sans l'outil** : la carte papier et la prise de commande orale restent le plan B.

Les options (application web sans installation, application à installer pour le personnel, ou les deux) restent ouvertes. Seule contrainte côté client : aucune installation, car le QR et la fidélité doivent fonctionner « sans application » (proposition de valeur du framing).

### 1.8 Matériel

| Utilisateur | Matériel | Remarque |
|---|---|---|
| Client | Son propre smartphone | Rien à fournir. |
| Personnel | Smartphone ou tablette déjà présents, au besoin une tablette dédiée | Pas de vente de matériel envisagée. |
| Cuisine (option) | Imprimante de tickets réseau ou Bluetooth | Compatibilité à vérifier modèle par modèle. |
| Paiement en salle (option) | Terminal du PSP du restaurant | Ex. lecteur Stripe à 259 € [S1]. |

### 1.9 Multilingue

La carte doit pouvoir s'afficher dans plusieurs langues pour les touristes (persona B). Les **14 allergènes** sont une liste fermée définie par le règlement INCO [S16] : leurs libellés peuvent être traduits une fois pour toutes. Le nom et la description des plats restent à traduire par le gérant, ou automatiquement avec relecture.

### 1.10 Saisie des allergènes

La saisie des allergènes plat par plat est **le coût d'installation principal** pour le gérant : sa carte, ses recettes, sa responsabilité. L'outil peut :

- proposer la liste des 14 allergènes à cocher, plutôt qu'un texte libre ;
- historiser chaque modification (date, plat, allergènes) pour pouvoir montrer ce qui était affiché un jour donné ;
- signaler un plat sans information d'allergènes avant publication.

L'information reste **sous la responsabilité du restaurateur** ; l'outil ne déduit jamais un allergène à sa place.

### 1.11 Points bloquants techniques

| Point | Gravité | Contournement possible |
|---|---|---|
| Encaissement pour compte de tiers [S5] | Élevée | Option A ou B de la section 1.1 : ne jamais détenir les fonds. |
| Intégration aux caisses | Élevée | Commencer par la commande sans encaissement ou un seul éditeur de caisse ; mesurer la demande. |
| Réserver avec Google [S11] | Moyenne | Lien simple au lancement ; intégration complète plus tard. |
| Réseau en salle | Moyenne | Mode dégradé (1.7) ; carte papier toujours disponible. |
| Qualité des allergènes saisis | Moyenne | Saisie guidée, contrôle avant publication, historique. |

---

## 2. Faisabilité juridique

*Cette section recense les textes applicables ; elle ne remplace pas l'avis d'un juriste, prévu avant tout lancement commercial.*

### 2.1 RGPD : rôles, données, bases légales

**Deux rôles distincts.** Pour les données de **ses clients** (le restaurant), OnlineCard est responsable de traitement. Pour les données des **convives** d'un restaurant (réservations, commandes, fidélité), c'est le restaurant qui décide des finalités : il est responsable de traitement et OnlineCard est son **sous-traitant**, lié par un contrat qui fixe les obligations de chacun (article 28 du RGPD) [S13][S15].

| Donnée | Finalité | Base légale envisagée | Durée de conservation |
|---|---|---|---|
| Nom, téléphone, e-mail, nombre de couverts | Réservation et rappel | Exécution de mesures précontractuelles ou du contrat [S15] | Durée de la relation, puis archivage limité [S15] |
| Contenu et montant de la commande | Commande et paiement | Exécution du contrat ; obligation légale pour la comptabilité | Durée légale, ex. 10 ans pour les pièces comptables [S15] |
| Historique de visites, tampons | Programme de fidélité | Exécution du contrat (adhésion au programme) [S15] | Durée de la relation ; compte inactif supprimé après un délai raisonnable, 2 ans selon la CNIL [S15] |
| Téléphone ou e-mail pour des offres | Prospection électronique (SMS, e-mail) | **Consentement préalable** [S14] | Jusqu'au retrait, ou 3 ans après le dernier contact [S15] |
| Données de carte bancaire | Paiement | Traitées par le PSP uniquement | **Jamais stockées par OnlineCard** ; le cryptogramme ne doit jamais être conservé [S15] |

**Deux zones à éviter.**

- **Les allergies du convive** sont des données de santé, qui demandent un consentement explicite [S15]. OnlineCard affiche les allergènes **des plats** ; il ne constitue pas de profil d'allergies des convives.
- **La liste d'exclusion des « mauvais payeurs »** (par exemple, les clients à plus de 4 no-shows exclus par TheFork [S37]) sort du cadre du référentiel CNIL [S15] et demande une analyse spécifique. Elle n'est pas prévue au lancement.

### 2.2 Prospection par SMS et e-mail (CNIL)

- **Vers les particuliers (B2C) :** consentement préalable, libre, spécifique, éclairé et univoque. Pas de case pré-cochée ; accepter les CGU ne suffit pas. Exception : un client existant, pour des produits analogues de la même entreprise, mais la simple création d'un compte ne suffit pas [S14].
- **Vers les professionnels (B2B) :** intérêt légitime avec droit d'opposition [S14]. C'est le cas de la prospection d'OnlineCard auprès des restaurants.
- **Chaque message** identifie l'expéditeur et propose un moyen simple de se désinscrire [S14].

Conséquence produit : la case « recevoir les offres de ce restaurant » est **séparée et décochée** par défaut ; le rappel de réservation n'en dépend pas.

### 2.3 Sous-traitants ultérieurs

Hébergeur, opérateur SMS, service d'e-mail et PSP sont des sous-traitants ultérieurs : ils doivent être listés, encadrés par contrat, et tout transfert hors de l'Union européenne doit reposer sur une décision d'adéquation ou des garanties appropriées (clauses types, etc.) [S15]. Ce critère pèsera dans le choix des prestataires en Phase 2, sans le trancher ici.

### 2.4 Allergènes et affichage des prix

- **Allergènes.** Le règlement (UE) n° 1169/2011, dit INCO, rend obligatoire l'information sur les 14 allergènes, y compris pour les denrées non préemballées [S16]. En France, le décret n° 2015-447 impose en restauration une information **écrite**, accessible au client sur le lieu de consommation [S17][S18]. Une carte en ligne peut porter cette information, **sans dispenser** le restaurant de la rendre accessible sur place.
- **Affichage des prix.** L'arrêté du 27 mars 1987 impose d'afficher à l'extérieur les menus et cartes pendant le service (au plus tard à 11 h 30 et 18 h), les prix d'au moins 5 vins et la mention « boisson comprise » ou « non comprise », et de mettre à disposition en salle des cartes identiques [S19][S20].

Conséquence : **le QR ne peut pas remplacer la carte papier.** C'est la même conclusion que le contre-signal du framing (85 % des clients préfèrent le papier [S39]), cette fois imposée par la loi. La carte imprimable devient une fonction, pas une option.

### 2.5 Paiement : DSP2, authentification forte, aucune carte stockée

La directive (UE) 2015/2366, dite DSP2, impose l'authentification forte du client pour les paiements électroniques qu'il initie, avec des exemptions encadrées [S7][S6]. En pratique, le PSP gère le 3D Secure (inclus dans le tarif Stripe [S1]). Pour une **empreinte bancaire** anti-no-show, l'authentification forte a lieu au moment de la réservation. Le débit éventuel en cas de non-présentation est ensuite une transaction initiée par le commerçant, qui doit garder la trace de cette authentification ; l'engagement du client précise les conditions de règlement (montant, nombre d'opérations, durée de validité) [S6]. La carte est conservée sous forme de jeton **chez le PSP**, jamais chez OnlineCard [S4].

### 2.6 Logiciel de caisse : loi anti-fraude à la TVA

Un commerçant qui enregistre les paiements de clients particuliers dans un logiciel ou système de caisse doit utiliser un outil qui garantit l'inaltérabilité, la sécurisation, la conservation et l'archivage des données (article 286, I, 3° bis du CGI) [S23][S24]. Le cadre a changé deux fois :

- la loi de finances pour 2025 avait supprimé l'attestation individuelle de l'éditeur, ne laissant que le certificat délivré par un organisme accrédité [S21] ;
- la loi n° 2026-103 du 19 février 2026 (article 125) a **rétabli** l'attestation de l'éditeur à compter du 21 février 2026 [S22][S23].

À défaut de justificatif, l'amende est de **7 500 € par logiciel ou système** [S24]. Seules les fonctions d'encaissement d'un logiciel multifonction sont concernées [S24]. Conséquence : l'option « devenir un logiciel de caisse » (1.2) engage OnlineCard comme éditeur ; l'option « intégrer les caisses existantes » laisse cette obligation à l'éditeur de caisse.

### 2.7 Accessibilité numérique

La directive (UE) 2019/882 (« European Accessibility Act ») s'applique depuis le 28 juin 2025 et couvre notamment les services de commerce électronique. Les microentreprises prestataires de services (moins de 10 salariés et chiffre d'affaires ou bilan annuel d'au plus 2 M€) en sont exemptées [S25][S26]. OnlineCard serait exemptée au lancement, comme la plupart de ses clients (82 % des entreprises HCR ont moins de 10 salariés [S41]). Elle cesserait de l'être en grandissant, et les restaurants accueillent des convives malvoyants ou âgés. **Concevoir accessible dès le départ coûte moins cher que corriger après** (hypothèse de méthode).

### 2.8 Documents contractuels

| Document | Entre qui | Contenu clé |
|---|---|---|
| CGV d'abonnement (B2B) | OnlineCard et le restaurant | Prix, durée, résiliation, niveau de service, responsabilités (dont allergènes saisis par le restaurant). |
| Accord de sous-traitance (article 28 RGPD) | OnlineCard et le restaurant | Instructions, sécurité, sous-traitants ultérieurs, sort des données en fin de contrat [S13][S15]. |
| CGU convives | OnlineCard et le convive | Usage de la carte, de la réservation, de la fidélité. |
| Conditions de réservation du restaurant | Le restaurant et le convive | Garantie éventuelle (arrhes, acompte, empreinte), annulation. |
| Politique de confidentialité, mentions légales | Tous | Informations RGPD, identité de l'éditeur. |

### 2.9 Droit de la consommation : réservation, arrhes, empreinte

- **Pas de droit de rétractation** pour une prestation de restauration fournie à une date déterminée (article L221-28, 12°, du Code de la consommation) [S29].
- **Arrhes ou acompte ?** Avec des arrhes, le client peut renoncer en les perdant et le professionnel qui annule rembourse le double. Un acompte engage fermement les deux parties. Sans précision, la somme versée est présumée être des arrhes ; la qualification doit figurer dans les conditions [S27][S28].
- **Empreinte bancaire :** les conditions (montant, délai d'annulation, cas de débit) doivent être présentées **avant** la réservation. Leur rédaction exacte sera validée par un juriste.

Conséquence produit : l'outil laisse le restaurant choisir sa garantie (aucune, empreinte, arrhes, acompte) et affiche la bonne mention au convive avant validation.

---

## 3. Faisabilité économique

*Les tarifs publics sont sourcés. Tout le reste est marqué **hypothèse** : ce sont des ordres de grandeur à vérifier, pas des prévisions.*

### 3.1 Ce que paient déjà les restaurants (benchmark)

| Outil | Prix public relevé (HT) | Ce qui est couvert |
|---|---|---|
| ScanQur [S34] | Gratuit ; Pro 9,90 €/mois | Carte QR ; réservations et fidélité en Pro |
| Sunday [S32] | 29 à 199 €/mois | Paiement et commande |
| Stamp Me [S35] | 29 à 169 €/mois | Fidélité seule |
| Obypay [S33] | 79 à 199 €/mois, plus installation | Carte, commande, paiement, fidélité |
| Zenchef [S31] | 129 à 249 €/mois ; SMS en option 49 €/mois | Réservation |
| TheFork Manager [S36] | Commission par client apporté ; 400 € de mise en service (offre Visibility) | Réservation et visibilité |

Un restaurant qui voudrait couvrir la carte, la réservation, la commande et la fidélité avec ces outils séparés paierait **plusieurs abonnements de 29 à 249 € chacun**. À l'autre bout, la carte QR seule est **gratuite** [S34].

### 3.2 Modèle d'abonnement envisagé (hypothèse à tester)

| Formule | Prix testé (hypothèse) | Contenu | Repère concurrent |
|---|---|---|---|
| **Carte** | 19 € HT/mois | Carte QR et imprimable, allergènes, traductions | ScanQur 0 à 9,90 € [S34] |
| **Service** | 49 € HT/mois | Carte + réservations, rappels (e-mail illimités, 100 SMS inclus), fidélité | Zenchef dès 129 € [S31] ; Stamp Me dès 29 € [S35] |
| **Complet** | 89 € HT/mois | Service + commande et paiement à table, tableau de bord | Obypay 79 à 199 € [S33] ; Sunday 29 à 199 € [S32] |

**Frais de transaction optionnels (hypothèse).** Deux pistes à tester, sans en retenir une : (a) aucun frais OnlineCard sur les paiements, le restaurant ne paie que son PSP ; (b) une formule sans abonnement avec environ 1 % par paiement en plus des frais du PSP, pour les établissements qui hésitent à s'engager. Toute commission doit rester compatible avec la promesse « sans commission par couvert » du framing : elle ne porterait que sur les paiements, jamais sur les réservations.

**Revenu moyen par établissement retenu pour les calculs : 59 € HT/mois** (hypothèse de répartition entre les trois formules).

### 3.3 Coûts, poste par poste

| Poste | Ordre de grandeur | Hypothèse et source |
|---|---|---|
| **Hébergement** | 3,81 à 10,40 € HT/mois par serveur virtuel d'entrée de gamme [S10] | Hypothèse : 3 serveurs (production, secours, préproduction) et outils annexes ≈ **50 €/mois** au total au lancement. Négligeable par établissement. |
| **SMS** | 0,054 à 0,06 € HT par SMS [S9] ; 0,0798 $ chez Twilio [S8] | Hypothèse : 100 SMS inclus par établissement « Service » ≈ **6 €/mois**. 250 rappels par mois coûteraient ≈ 15 € : d'où le quota et les packs. |
| **Paiement** | 1,5 % + 0,25 € par carte EEE [S1] ; 1,75 % en personne [S3] | Payé par le restaurant ; neutre pour OnlineCard dans la piste (a). |
| **Support et installation** | 1 h d'installation (saisie de la carte et des allergènes) puis 0,5 h par mois | Hypothèse : coût horaire chargé de 25 € ≈ **12,50 €/mois** par établissement en régime courant. |
| **Acquisition** | Démarchage terrain des gérants | Hypothèse : 4 visites par signature, coût d'acquisition ≈ **150 €** par établissement, à mesurer dès les premiers tests. |
| **Conformité** | Juriste (CGV, accord de sous-traitance, conditions de garantie) ; certification de caisse seulement si l'option « caisse » est retenue | Montants **sur devis, non chiffrés ici**. Hypothèse de travail : 3 000 € la première année pour les documents juridiques. |
| **Équipe** | Smic brut mensuel : 1 867,02 € (35 h) [S30] | Pendant le cursus, aucun salaire. Ensuite, hypothèse : coût employeur ≈ 1,3 × le brut, soit ≈ 2 427 €/mois par personne au Smic. |

**Marge par établissement (hypothèse) :** 59 € de revenu − 6 € de SMS − 12,50 € de support − ≈ 0,50 € d'hébergement ≈ **40 € HT/mois**.

**Retour sur le coût d'acquisition :** 150 € ÷ 40 € ≈ **4 mois** (hypothèse).

### 3.4 Point mort : trois scénarios

| Scénario | Coûts fixes mensuels (hypothèse) | Établissements abonnés nécessaires | Part des 117 000 indépendants [S40] |
|---|---|---|---|
| **A. Pendant le cursus** (aucun salaire) | ≈ 300 € (hébergement, outils, documents juridiques amortis) | ≈ **8** | < 0,01 % |
| **B. Trois fondateurs payés au Smic** | 3 × 2 427 € + 500 € ≈ 7 781 € | ≈ **195** | ≈ 0,17 % |
| **C. Équipe de 7 au Smic** | 7 × 2 427 € + 1 500 € ≈ 18 490 € | ≈ **463** | ≈ 0,40 % |

**Lecture.** Les coûts techniques ne sont pas le problème : même le scénario C se joue à quelques centaines d'établissements. Le vrai levier est le **nombre d'établissements qui paient**, donc la disposition à payer et le taux de désabonnement (non mesurés à ce stade). Le Smic sert ici de plancher volontairement bas : des salaires de marché pour des profils techniques augmenteraient fortement les scénarios B et C.

---

## 4. Comment les trois axes tiennent ensemble

Aucun axe ne se lit seul : chaque choix technique crée une obligation juridique et un coût.

| Fonction | Technique | Juridique | Économique |
|---|---|---|---|
| **Paiement à table** | Champs de paiement hébergés par le PSP [S4] | SAQ A, authentification forte [S6], aucun encaissement pour compte de tiers [S5] | Frais PSP à la charge du restaurant ; frais OnlineCard optionnels |
| **Encaissement** | Intégrer les caisses, ou devenir caisse | Loi anti-fraude : certificat ou attestation, 7 500 € d'amende [S22][S24] | Coût d'intégration répété, ou coût de conformité et responsabilité d'éditeur |
| **Rappels** | SMS et e-mail | Rappel transactionnel libre ; promotion soumise à consentement [S14] | 0,06 € par SMS [S9] : quota inclus, e-mail par défaut |
| **Carte** | QR + version imprimable | Carte papier obligatoire [S19] ; allergènes écrits [S17] | Le QR n'économise pas l'impression : le prix ne peut pas s'appuyer sur cet argument |
| **Allergènes** | Saisie guidée, historique | INCO [S16], décret 2015-447 [S17] ; responsabilité du restaurateur | Principal coût d'installation (temps de support) |
| **Anti-no-show** | Empreinte via le PSP | Conditions affichées avant réservation ; arrhes ou acompte [S27] ; pas de rétractation [S29] | Argument de valeur : 1,11 % de no-shows avec empreinte, contre 4,36 % sans [S38] |
| **Visibilité Google** | Lien, puis intégration complète [S11] | Contrat direct avec Google à terme | Pourrait réduire le coût d'acquisition à terme ; inutile au lancement |

---

## 5. Hypothèse la plus risquée et comment la tester

### 5.1 L'hypothèse

> **Un gérant de restaurant ou de bar indépendant paiera environ 49 à 59 € HT par mois pour une offre réunie (carte, réservations avec rappels, fidélité, puis commande et paiement), alors que des briques gratuites ou quasi gratuites existent.**

Pourquoi c'est la plus risquée :

- **La concurrence gratuite est réelle :** carte QR gratuite et Pro à 9,90 € chez ScanQur [S34], fiche Google gratuite avec liens de réservation [S12], TheFork sans abonnement mais à la commission [S36].
- **Le marché est sous tension :** environ 2 % de marge nette [S42] et des clients qui arbitrent leurs dépenses [S39].
- **Les autres risques se contournent :** les risques techniques et juridiques ont des options connues (sections 1 et 2). Une faible disposition à payer, elle, invaliderait tout le modèle (section 3.4).

Deuxième risque, à suivre en parallèle : **l'adoption par les convives**, 85 % préférant la carte papier [S39].

### 5.2 Les tests, du moins cher au plus engageant

| Test | Comment | Seuil de succès fixé à l'avance (hypothèse) |
|---|---|---|
| **1. Questions de prix en entretien** | Pendant les 12 entretiens gérants du plan (8 restaurants, 4 bars) : outils payés aujourd'hui et leur prix, puis quatre questions de prix (trop cher, cher, bonne affaire, trop bon marché pour être sérieux) | Au moins la moitié des gérants situent un prix acceptable à 49 € ou plus |
| **2. Page de présentation avec prix** | Les trois formules affichées, un bouton « être recontacté » par formule ; mesurer les clics et les demandes | Des demandes sur « Service » ou « Complet », pas seulement sur « Carte » |
| **3. Lettres d'intention** | Engagement écrit, non contractuel, à tester l'outil au prix indiqué dès qu'il existe | Au moins 3 lettres sur 12 gérants rencontrés |
| **4. Prévente « fondateur »** | Quelques mois prépayés à prix réduit, remboursables si l'outil n'est pas livré (conditions validées par un juriste) | Au moins 1 prévente : le seul signal qui engage vraiment |

**Si les seuils ne sont pas atteints :** revoir le segment (par exemple, viser des établissements déjà équipés d'une solution de réservation payante, qui paient déjà Zenchef ou TheFork), revoir le découpage des formules (une formule « Carte » quasi gratuite comme porte d'entrée), ou revoir la proposition de valeur. Le framing et cette étude seront mis à jour selon les résultats.

---

## 6. Qui porte quoi : les trois fondateurs

L'étude a été menée à trois ; chaque axe a un fondateur référent, et chaque section a été relue par un autre fondateur avant fusion.

| Fondateur | Rôle | Axe porté | Prochaine action (début de Phase 2) |
|---|---|---|---|
| **Hugo Egry** | Lead · Product Owner · Work Package Leader | Cohérence des trois axes (section 4), hypothèse la plus risquée (section 5) ; co-référent juridique | Arbitrer, avec l'équipe, les options laissées ouvertes (caisse, prestataire de paiement) |
| **Loïc Noro** | Terrain et business | Faisabilité économique (section 3) ; tests de disposition à payer (5.2) | Mener les questions de prix pendant les 12 entretiens gérants et recueillir les premières lettres d'intention |
| **Rewann Tannou** | Technique et conformité | Faisabilité technique (section 1) et juridique (section 2) | Faire valider par un juriste les CGV, l'accord de sous-traitance et les conditions de garantie |

---

## Sources

Toutes les pages ont été consultées le 18/10/2026.

- **[S1]** Stripe, tarifs France. https://stripe.com/fr/pricing
- **[S2]** Adyen, tarifs. https://www.adyen.com/fr_FR/tarifs
- **[S3]** SumUp, tarifs France. https://www.sumup.com/fr-fr/tarifs/
- **[S4]** Stripe, guide de conformité PCI DSS (types d'intégration et SAQ). https://stripe.com/fr/guides/pci-compliance
- **[S5]** ACPR, « J'encaisse des fonds et les reverse à une tierce personne ? ». https://acpr.banque-france.fr/fr/professionnels/lacpr-vous-accompagne/parcours-fintech/contenus-pedagogiques/de-quel-statut-releve-mon-activite/jencaisse-des-fonds-et-les-reverse-une-tierce-personne
- **[S6]** Banque de France, Observatoire de la sécurité des moyens de paiement, *Conditions de mise en œuvre de l'authentification forte du porteur pour les transactions par carte du commerce en ligne*, 16/04/2021. https://www.banque-france.fr/system/files/2023-10/Banque%20de%20Frnace%20-%20Osmp_-_dsp2-sca_-_note_sur_les_cas_dusage.pdf
- **[S7]** Directive (UE) 2015/2366 concernant les services de paiement (DSP2), EUR-Lex. https://eur-lex.europa.eu/eli/dir/2015/2366/oj?locale=fr
- **[S8]** Twilio, tarifs SMS France. https://www.twilio.com/fr-fr/sms/pricing/fr
- **[S9]** OVHcloud, SMS Pro, tarifs. https://www.ovhcloud.com/fr/sms/
- **[S10]** OVHcloud, serveurs privés virtuels (VPS), tarifs. https://www.ovhcloud.com/fr/vps/
- **[S11]** Google, Actions Center, Reservations End-to-End, présentation de l'intégration. https://developers.google.com/actions-center/verticals/reservations/e2e/overview
- **[S12]** Aide Google, « Fiche d'établissement pour votre restaurant ». https://support.google.com/business/answer/14189260?hl=fr
- **[S13]** Règlement (UE) 2016/679 (RGPD), EUR-Lex. https://eur-lex.europa.eu/eli/reg/2016/679/oj?locale=fr
- **[S14]** CNIL, « La prospection commerciale par SMS/MMS ». https://www.cnil.fr/fr/la-prospection-commerciale-par-sms-mms
- **[S15]** CNIL, référentiel relatif aux traitements de données mis en œuvre aux fins de gestion des activités commerciales. https://www.cnil.fr/sites/default/files/atoms/files/referentiel_traitements-donnees-caractere-personnel_gestion-activites-commerciales.pdf
- **[S16]** Règlement (UE) n° 1169/2011 concernant l'information des consommateurs sur les denrées alimentaires (INCO), EUR-Lex. https://eur-lex.europa.eu/eli/reg/2011/1169/oj?locale=fr
- **[S17]** Décret n° 2015-447 du 17/04/2015 relatif à l'information des consommateurs sur les allergènes, Légifrance. https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000030491684/
- **[S18]** Service-Public.fr, « Quels allergènes doivent être mentionnés sur un produit alimentaire ? » (fiche F32192). https://www.service-public.gouv.fr/particuliers/vosdroits/F32192
- **[S19]** Arrêté du 27 mars 1987 relatif à l'affichage des prix dans les établissements servant des repas, Légifrance. https://www.legifrance.gouv.fr/loda/id/LEGITEXT000006074983
- **[S20]** DGCCRF, fiche pratique « Restaurants ». https://www.economie.gouv.fr/dgccrf/Publications/Vie-pratique/Fiches-pratiques/restaurants
- **[S21]** BOFiP, actualité ACTU-2025-00075 (loi de finances pour 2025, suppression de l'attestation individuelle). https://bofip.impots.gouv.fr/bofip/14667-PGP.html/ACTU-2025-00075
- **[S22]** BOFiP, actualité ACTU-2026-00073 (loi n° 2026-103, rétablissement de l'attestation). https://bofip.impots.gouv.fr/bofip/15035-PGP.html/ACTU-2026-00073
- **[S23]** Service-Public Entreprendre, actualité A18087 sur les logiciels de caisse. https://entreprendre.service-public.gouv.fr/actualites/A18087
- **[S24]** Ministère de l'Économie, « Ce qu'il faut savoir sur la certification des logiciels et systèmes de caisse ». https://www.economie.gouv.fr/entreprises/gerer-sa-comptabilite-et-ses-demarches/ce-quil-faut-savoir-sur-la-certification-des
- **[S25]** DGCCRF, « Professionnels : vos produits et services doivent être conformes à la directive accessibilité ». https://www.economie.gouv.fr/dgccrf/les-fiches-pratiques/professionnels-vos-produits-et-services-doivent-etre-conformes-la-directive-accessibilite
- **[S26]** Directive (UE) 2019/882 relative aux exigences en matière d'accessibilité, EUR-Lex. https://eur-lex.europa.eu/eli/dir/2019/882/oj?locale=fr
- **[S27]** Service-Public.fr, « Acompte, avance, arrhes et avoir : quelles différences ? » (fiche F31187). https://www.service-public.gouv.fr/particuliers/vosdroits/F31187
- **[S28]** DGCCRF, fiche « Acompte, arrhes, avoir ». https://www.economie.gouv.fr/dgccrf/les-fiches-pratiques/acompte-arrhes-avoir
- **[S29]** Code de la consommation, article L221-28, Légifrance. https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000032226820
- **[S30]** Service-Public.fr, « Smic » (fiche F2300, vérifiée le 18/10/2026). https://www.service-public.gouv.fr/particuliers/vosdroits/F2300
- **[S31]** Zenchef, formules. https://www.zenchef.com/fr/formules
- **[S32]** Sunday, tarifs. https://sundayapp.com/fr/tarifs/
- **[S33]** Obypay, tarifs. https://www.obypay.com/tarifs
- **[S34]** ScanQur, tarifs. https://scanqur.com/fr/pricing
- **[S35]** Stamp Me, tarifs. https://www.stampme.com/pricing
- **[S36]** TheFork Manager, tarifs. https://www.theforkmanager.com/fr/logiciel-restauration-prix
- **[S37]** *Les Echos Entrepreneurs*, « No-show : résister au fléau des réservations… », 25/11/2024 (chiffres TheFork). https://entrepreneurs.lesechos.fr/gestion-entreprise/numerique/no-show-resister-au-fleau-des-reservations-et-rendez-vous-non-honores-2133559
- **[S38]** Zenchef, communiqué de presse sur l'empreinte bancaire, 22/09/2026. https://www.resto-today.com/www.resto-today.com/w/pdf/cp-zenchef-x-empreinte-bancaire.pdf?VersionId=1790086110.696162
- **[S39]** Étude Lightspeed sur les habitudes des clients de restaurants, *Au cœur du CHR*, 03/07/2024. https://aucoeurduchr.fr/article/national/etude-lightspeed-francais-restaurant/
- **[S40]** Food Service Vision, citée par *L'Hôtellerie Restauration*, 21/06/2024. https://www.lhotellerie-restauration.fr/actualite/les-independants-representent-68-du-chiffre-d-affaires-de-la-restauration-commerciale-francaise
- **[S41]** AKTO / DARES, *Panorama statistique HCR, exercice 2024*, synthèse, 2026. https://observatoire.akto.fr/content/uploads/sites/3/2026/03/Hotels-Cafes-Restaurants-Panorama-Statistique-Exercice-2024-Synthese.pdf
- **[S42]** Roland Berger, *Restauration française : la révolution digitale*, 2022. https://www.rolandberger.com/fr/Media/A-l-heure-o%C3%B9-90-des-amateurs-de-restaurants-d%C3%A9butent-leurs-recherches-sur.html

*Chiffres non retenus faute de source publique : tarif public d'intégration aux API des éditeurs de caisse, coût d'une certification NF525 (sur devis), tarif en ligne SumUp (non affiché en clair).*
