# EAST — Politique de confidentialité

_Dernière mise à jour : 1er décembre 2026_

Cette politique explique comment vos données personnelles sont traitées
lorsque vous utilisez l'application EAST (Android, iOS, macOS, Windows, Linux)
et les services associés. Elle s'applique à tous les utilisateurs : les
**Aventuriers** (joueurs) et les **Sphinx** (créateurs adultes vérifiés qui
publient des énigmes).

Nous l'avons voulue courte et concrète. Si un point vous semble obscur,
écrivez-nous à **privacy@barracudapps.com**.

## 1. Responsable du traitement

**Barracud'Apps SRL**
Place de l'Université 16/404, 1348 Louvain-la-Neuve, Belgique
Numéro d'entreprise / TVA : BE0713756187
Contact vie privée : privacy@barracudapps.com — Support : support@barracudapps.com

Barracud'Apps SRL n'a pas désigné de délégué à la protection des données,
n'y étant pas tenue ; le contact vie privée ci-dessus traite toutes les
demandes.

## 2. Données collectées

| Catégorie | Données | Origine | Personnes concernées |
|---|---|---|---|
| Compte | Adresse e-mail, mot de passe (conservé uniquement sous forme de hachage par Firebase Authentication), identifiant technique, pseudonyme, avatar facultatif, langue, pays, confirmation de l'âge (et, sous l'âge du consentement numérique, confirmation de l'accord parental) | Vous | Tous |
| Compte invité | Identifiant technique uniquement, si vous jouez sans créer de compte | Généré | Invités |
| Jeu | Énigmes commencées et résolues, étape en cours, nombre et heure des tentatives, indices débloqués, mode d'accès (gratuit, publicité, pass, achat), victoires, énigmes favorites, notes que vous donnez, votre code d'invitation et les amis inscrits avec lui | Généré par votre utilisation | Aventuriers |
| Réponses | Réponses et codes que vous soumettez. L'app n'envoie qu'une empreinte (hachage) de chaque réponse, que notre base de données compare aux empreintes stockées des réponses attendues ; la réponse que vous avez saisie n'est pas conservée | Vous | Aventuriers |
| **Position précise** | Position GPS de votre appareil, **uniquement pendant que vous jouez une étape géolocalisée**, pour vérifier si vous avez atteint la zone cible | Votre appareil, avec votre autorisation | Aventuriers jouant des énigmes physiques |
| Contenus | Énigmes, étapes, images, descriptions des récompenses, zones sur la carte, messages au support, signalements | Vous | Surtout les Sphinx |
| Pièces d'identité | Photos d'une pièce d'identité (recto et, si nécessaire, verso) et un selfie. **Supprimées dès qu'un administrateur a pris sa décision** (voir section 2.2) | Vous | Personnes qui demandent à devenir Sphinx |
| Résultat de la vérification d'identité | Statut (en attente, vérifié, refusé, mineur), pays et, si vous l'indiquez, région, date de naissance, dates de la demande et de l'examen, administrateur ayant examiné la demande, note d'examen | Vous, généré | Personnes qui demandent à devenir Sphinx |
| Versements et fiscalité | Nom du titulaire et IBAN de votre compte bancaire, indication de leur vérification, solde et gains, demandes de versement et virements effectués ; ainsi que, si les règles européennes DAC7 s'appliquent, les données à déclarer (nom, adresse, date de naissance, numéro d'identification fiscale, identifiant du compte bancaire, revenus et commissions par trimestre), que nous vous demandons | Vous, généré | Sphinx recevant des versements |
| Achats | Produit acheté, prix, devise, pays de votre compte store, date, référence de transaction du store et reçu ou jeton d'achat émis par le store, statut de vérification et de remboursement. Les données de carte sont traitées par Apple ou Google et ne nous parviennent jamais. | Stores, votre appareil | Acheteurs (Android, iOS, macOS) |
| Registre des revenus | Écritures comptables pour chaque événement générant un revenu (frais de publication, vue publicitaire, pass, pack d'indices, versement, remboursement), calculées une fois par mois et liées à une énigme et à des identifiants d'utilisateurs | Généré | Toute personne générant un revenu |
| Publicité | Identifiant publicitaire (si votre appareil et vos choix le permettent), adresse IP, informations sur l'appareil et l'application, interactions avec les annonces, vos choix de consentement | Google AdMob | Utilisateurs Android et iOS qui regardent des publicités |
| Technique et sécurité | Adresse IP, modèle et système de l'appareil, version de l'application, journaux techniques conservés par notre hébergeur | Votre appareil, Google | Tous |

Nous ne **vendons pas** vos données, nous ne constituons pas d'historique de
vos déplacements et, à la date de cette mise à jour, l'application n'utilise
aucun outil d'analyse d'audience tiers. Si cela devait changer, cette
politique serait d'abord mise à jour.

### 2.1 La localisation en détail

* EAST demande l'autorisation de localisation **« pendant l'utilisation de
  l'app »** uniquement, jamais en arrière-plan.
* Votre position n'est lue que lorsqu'une étape géolocalisée est ouverte à
  l'écran, et n'est envoyée à nos serveurs que lorsque vous demandez à valider
  cette étape. Notre base de données la compare à la cible cachée et répond
  « atteint » ou « pas encore ».
* Votre position n'est enregistrée ni dans votre profil ni dans votre
  progression. Seule la position de votre **dernière** tentative de validation
  pour une énigme est conservée, dans un enregistrement technique de
  tentative servant à vérifier l'étape et à limiter le nombre de tentatives ;
  elle est remplacée par votre tentative suivante. Le résultat (étape validée,
  heure de la tentative) est conservé avec votre progression.
* Vous pouvez refuser ou retirer l'autorisation à tout moment dans les
  réglages de votre appareil. Vous pourrez toujours jouer aux énigmes en ligne
  et aux étapes textuelles.
* Les zones affichées sur la carte sont des zones floutées choisies par le
  Sphinx, et non la position d'autres joueurs.

### 2.2 Vérification d'identité des Sphinx

Pour protéger les joueurs, seuls les adultes peuvent publier des énigmes et
recevoir de l'argent. Lorsque vous choisissez *Devenir Sphinx*, l'app vous
demande votre pays (et, si vous le souhaitez, votre région), votre date de
naissance, des photos d'une pièce d'identité (recto et, si nécessaire, verso)
et un selfie.

* Les photos sont téléversées dans notre espace de stockage de fichiers
  (Google Cloud Storage, en Europe). **Seuls les administrateurs d'EAST peuvent
  les ouvrir** : l'accès est restreint par des règles de sécurité, et aucun
  autre utilisateur ne peut les voir.
* Un administrateur vérifie **manuellement** que la pièce d'identité
  correspond au selfie et aux informations que vous avez saisies, et que vous
  avez atteint l'âge de la majorité dans votre pays. Aucune reconnaissance
  faciale automatisée n'est utilisée.
* **Les photos sont supprimées dès que la décision est prise** (vérifié,
  refusé ou mineur). Nous ne conservons que le résultat : statut, pays (et
  région), date de naissance et date de l'examen, afin de pouvoir démontrer
  que le rôle de Sphinx et les éventuels versements ont été attribués à un
  adulte vérifié.
* Les pièces d'identité ne constituent pas des « catégories particulières »
  de données au sens du RGPD, mais nous les traitons comme sensibles : elles
  ne sont jamais partagées, jamais utilisées à d'autres fins, et sont
  chiffrées en transit et au repos.
* Si votre demande est refusée, le motif vous en est communiqué et vous
  pouvez en envoyer une nouvelle ou contester la décision en écrivant à
  support@barracudapps.com.

### 2.3 Récompenses

Si vous remportez une énigme, votre pseudonyme peut être affiché comme
gagnant. Pour la remise de la récompense, nous vous mettons en relation avec
le Sphinx organisateur et ne lui communiquons que ce qui est nécessaire à la
livraison et que vous acceptez de fournir (par exemple un nom et une adresse
postale ou e-mail). Le Sphinx utilise ensuite ces données en tant que
responsable de traitement indépendant, uniquement pour livrer la récompense.

## 3. Finalités et bases légales

| Finalité | Données | Base légale (RGPD) |
|---|---|---|
| Créer et gérer votre compte, vous permettre de jouer, sauvegarder votre progression, vérifier les réponses, révéler les indices | Compte, jeu, réponses | Exécution du contrat (art. 6.1.b) |
| Vérifier une étape géolocalisée | Position précise | Exécution du contrat (art. 6.1.b), avec l'autorisation de l'appareil que vous accordez et pouvez retirer à tout moment |
| Vérifier l'identité d'un Sphinx et sa majorité | Pièces d'identité, résultat de la vérification d'identité | Mesures précontractuelles prises à votre demande avant la conclusion du contrat de Sphinx, et exécution de ce contrat (art. 6.1.b) ; obligation légale d'empêcher des mineurs de publier du contenu payant et de recevoir de l'argent, et de prévenir la fraude (art. 6.1.c) |
| Publier et modérer les énigmes, traiter les signalements | Contenus, compte | Exécution du contrat ; intérêt légitime à une plateforme sûre ; obligations légales du règlement européen sur les services numériques (art. 6.1.b, f, c) |
| Vendre des pass, packs d'indices, abonnements et frais de publication | Achats | Exécution du contrat (art. 6.1.b) |
| Calculer et verser la part du Sphinx par virement bancaire, après avoir vérifié que le compte bancaire appartient au Sphinx vérifié | Registre, versements, résultat de la vérification d'identité | Exécution du contrat (art. 6.1.b) ; obligation légale de prévenir la fraude (art. 6.1.c) |
| Tenir la comptabilité, déclarer à l'administration fiscale (DAC7) | Registre, achats, versements, données fiscales | Obligation légale (art. 6.1.c) |
| Afficher des publicités récompensées | Publicité, technique | Exécution du contrat pour la publicité que vous choisissez de regarder ; **consentement** pour la publicité personnalisée et pour le stockage ou la lecture d'informations sur votre appareil lorsque c'est requis (art. 6.1.a, règles ePrivacy) |
| Contrôler les achats à l'aide des rapports de Google Play et de l'App Store avant de créditer toute part de Sphinx | Achats, registre | Intérêt légitime à prévenir la fraude (art. 6.1.f) |
| Sécuriser le service, empêcher la triche et les abus (règles de sécurité, limitation des tentatives) | Technique, jeu | Intérêt légitime (art. 6.1.f) |
| Remettre une récompense au gagnant | Coordonnées que vous fournissez | Exécution du contrat (art. 6.1.b) |
| Répondre à vos demandes | Messages au support | Intérêt légitime ; obligation légale pour les demandes relatives à vos données |
| Défendre nos droits en cas de litige | Données pertinentes | Intérêt légitime (art. 6.1.f) |

Lorsque nous nous fondons sur l'intérêt légitime, vous pouvez vous y opposer
(voir section 7).

## 4. Publicité et consentement

EAST affiche des **publicités récompensées uniquement lorsque vous choisissez**
d'en regarder une (pour débloquer gratuitement une énigme ou un indice). Elles
sont fournies par Google AdMob (Android et iOS uniquement ; aucune publicité
sur ordinateur).

* Dans l'Espace économique européen, au Royaume-Uni et en Suisse, EAST utilise
  la **User Messaging Platform (UMP)** de Google, outil de consentement
  enregistré auprès du Transparency & Consent Framework de l'IAB, avant le
  chargement de toute publicité. Vous pouvez accepter, refuser ou choisir par
  finalité et par partenaire, et changer d'avis à tout moment via
  **Réglages → Confidentialité → Choix publicitaires**.
* Si vous refusez, Google peut encore afficher des **publicités non
  personnalisées**, qui utilisent des données limitées (par exemple la
  localisation approximative déduite de l'adresse IP, le contexte de l'app) et
  peuvent nécessiter un stockage local pour limiter la répétition et prévenir
  la fraude, comme décrit par Google.
* Sur iOS, EAST ne demande pas l'autorisation App Tracking Transparency sauf
  si elle est requise ; sans elle, l'identifiant publicitaire n'est pas
  partagé.
* Les utilisateurs ayant déclaré être sous l'âge du consentement numérique de
  leur pays ne reçoivent que des publicités non personnalisées, et leurs
  requêtes publicitaires sont marquées en conséquence.

Utilisation des données par Google : [Comment Google utilise les informations
des sites ou applications qui utilisent ses services](https://policies.google.com/technologies/partner-sites?hl=fr).

## 5. Destinataires

Nous faisons appel aux prestataires suivants. Les sous-traitants agissent
uniquement sur nos instructions, dans le cadre d'un contrat de sous-traitance.

| Destinataire | Rôle | Finalité | Localisation et garanties de transfert |
|---|---|---|---|
| Google Ireland Ltd / Google LLC — Firebase (Authentication, Cloud Firestore, Cloud Storage) | Sous-traitant | Hébergement, base de données, authentification, stockage de fichiers (y compris les photos de pièces d'identité jusqu'à l'examen) | Base de données dans la région **europe-west1 (Belgique)**, fichiers dans Cloud Storage en **Europe (europe-west)**. Accès possible depuis les États-Unis : cadre de protection des données UE–États-Unis (Google LLC est certifiée) et clauses contractuelles types |
| Google — AdMob | Responsable indépendant pour la publicité personnalisée selon les conditions de Google ; sous-traitant pour certaines opérations | Publicités récompensées, gestion du consentement (UMP) | UE et États-Unis : cadre de protection des données UE–États-Unis et clauses contractuelles types |
| Apple Distribution International Ltd, Google Commerce Ltd | Responsables indépendants | Achats intégrés et abonnements, en tant que vendeurs | Leurs propres politiques de confidentialité |
| Notre banque — [banque à confirmer] | Responsable indépendant pour ses propres obligations bancaires | Exécution des versements aux Sphinx par virement SEPA (reçoit le nom du titulaire du compte, l'IBAN, le montant et la communication) | UE (SEPA) |
| Fournisseur de tuiles cartographiques (configuré dans l'app) | Sous-traitant / destinataire de données techniques | Affichage de la carte (reçoit votre adresse IP et la zone de carte demandée) | Indiqué dans l'écran « À propos » de l'app ; à mentionner ici avant le lancement |
| Le Sphinx organisateur d'une énigme que vous avez gagnée | Responsable indépendant | Remise de votre récompense | Généralement dans l'UE ; le Sphinx doit respecter le RGPD |
| SPF Finances et autres autorités compétentes | Responsables indépendants | Déclaration DAC7, réquisitions légales | Belgique / UE |
| Notre comptable et nos conseils juridiques | Tenus au secret professionnel | Comptabilité, conformité | Belgique |

Si nous faisons appel à de nouveaux sous-traitants (par exemple un
prestataire de paiement), cette politique sera mise à jour au préalable.

Informations publiques : votre pseudonyme, votre avatar et votre nombre
d'énigmes résolues, les énigmes que vous publiez en tant que Sphinx et votre
nom de gagnant d'une énigme sont visibles des autres utilisateurs.

## 6. Durées de conservation

| Données | Conservation |
|---|---|
| Compte, profil, jeu | Tant que votre compte existe. Supprimées dans les 30 jours suivant la suppression du compte |
| Comptes invités inactifs | Supprimés après 12 mois sans utilisation |
| Position précise | Uniquement la position de votre dernière tentative par énigme, remplacée à chaque nouvelle tentative |
| Résultat de la vérification d'identité (statut, pays, région, date de naissance, date de l'examen) | Tant que votre compte Sphinx existe, puis 5 ans après la fin de la relation pour justifier que les versements ont été faits à un adulte vérifié (pratique anti-blanchiment) |
| Pièces d'identité (photos du document, selfie) | Supprimées dès qu'un administrateur a pris sa décision sur votre demande |
| Coordonnées bancaires (nom du titulaire, IBAN) | Tant que vous êtes Sphinx ; les virements effectués restent dans les documents comptables ci-dessous |
| Registre des revenus, factures, historiques d'achats et de versements | **10 ans** après la clôture de l'exercice (droit comptable belge). En cas de suppression du compte, les écritures sont conservées mais anonymisées lorsque la loi le permet |
| Données DAC7 | Durée imposée par les règles DAC7 (entre 5 et 10 ans) |
| Énigmes publiées | Pendant leur publication et jusqu'à 12 mois après leur fin, puis anonymisées ; le nom des gagnants peut rester dans l'historique public d'une énigme sauf si vous nous demandez de le retirer |
| Messages au support et signalements | 3 ans après le dernier échange |
| Coordonnées du gagnant pour une récompense (transmises au Sphinx de l'énigme) | Jusqu'à 12 mois après que la récompense est marquée reçue ou envoyée |
| Journaux serveur et de sécurité | 30 jours (jusqu'à 1 an en cas d'incident de sécurité) |
| Choix de consentement publicitaire | Stockés sur votre appareil jusqu'à ce que vous les modifiiez ou réinstalliez l'app |

## 7. Vos droits

Le RGPD vous donne le droit :

* d'**accéder** à vos données et d'en obtenir une copie ;
* de **rectifier** des données inexactes (la plupart sont modifiables dans l'app) ;
* d'**effacer** vos données (« droit à l'oubli ») ;
* de **limiter** le traitement ;
* à la **portabilité** (recevoir les données que vous avez fournies dans un format lisible par machine) ;
* de vous **opposer** aux traitements fondés sur l'intérêt légitime ;
* de **retirer votre consentement** à tout moment, sans effet sur les traitements antérieurs ;
* de ne pas faire l'objet d'une décision fondée exclusivement sur un
  traitement automatisé (nous ne prenons pas de telles décisions : les
  demandes pour devenir Sphinx sont examinées par une personne, voir
  section 2.2).

Adressez votre demande à **privacy@barracudapps.com** depuis l'adresse e-mail
liée à votre compte. Nous répondons dans un délai d'un mois (prolongeable de
deux mois pour les demandes complexes). Nous pouvons vous demander des
informations pour confirmer votre identité.

### Supprimer votre compte

Vous pouvez supprimer votre compte à tout moment :

* **dans l'app** : *Profil → Réglages → Supprimer mon compte* ; ou
* **par e-mail** : écrivez à privacy@barracudapps.com depuis l'adresse de votre
  compte avec l'objet « Supprimer mon compte ».

La suppression efface votre profil, votre progression, vos brouillons et vos
données de connexion. Nous conservons, anonymisés lorsque c'est possible, les
documents comptables et fiscaux que la loi nous impose de garder (section 6).
Si vous êtes un Sphinx avec un solde positif, nous versons d'abord le montant
disponible au-dessus du minimum ou vous demandons comment procéder ; les
énigmes en cours sont clôturées et leurs joueurs informés.

### Réclamations

Vous pouvez introduire une réclamation auprès de l'autorité belge de
protection des données :

**Autorité de protection des données (APD)**
Rue de la Presse 35, 1000 Bruxelles, Belgique
contact@apd-gba.be — www.autoriteprotectiondonnees.be

ou auprès de l'autorité du pays de l'UE où vous résidez ou travaillez. Nous
apprécierions toutefois de pouvoir d'abord répondre à vos préoccupations.

## 8. Enfants

* Les Aventuriers doivent avoir **au moins 13 ans**.
* Si vous avez moins que l'âge du consentement numérique de votre pays, vous
  avez besoin de l'accord d'un parent ou tuteur légal pour créer un compte.
  Cet âge est par exemple de 13 ans en Belgique et au Portugal, 14 ans en
  Italie et en Espagne, 15 ans en France et 16 ans en Allemagne, aux Pays-Bas,
  au Luxembourg et en Irlande. L'app vous demande votre âge à l'inscription et,
  si nécessaire, la confirmation de l'accord parental.
* Les utilisateurs sous cet âge ne reçoivent que des publicités non
  personnalisées.
* **Les Sphinx doivent être majeurs** selon la loi de leur pays (vérification
  par notre équipe à partir d'une pièce d'identité). Les mineurs ne peuvent jamais publier d'énigmes ni
  recevoir de versements.
* Si vous pensez qu'un enfant de moins de 13 ans nous a communiqué des données
  personnelles, contactez-nous et nous les supprimerons.

## 9. Sécurité

Les données sont chiffrées en transit (TLS) et au repos par notre hébergeur.
Les réponses attendues ne sont stockées que sous forme d'empreintes
(hachages) et, comme les positions cibles, ne peuvent jamais être lues par
les joueurs. Les règles de sécurité de la base de données et du stockage de
fichiers déterminent qui peut lire chaque donnée : les photos de pièces
d'identité ne peuvent être ouvertes que par les administrateurs d'EAST et
sont supprimées après l'examen ; les coordonnées bancaires ne peuvent être
lues que par leur titulaire et par les administrateurs d'EAST. L'accès aux
données de production est limité aux personnes qui en ont besoin et protégé
par une authentification forte. En cas de violation de
données susceptible de vous exposer à un risque, nous en informerons
l'autorité et, lorsque c'est requis, vous-même.

## 10. Modifications

Nous pouvons mettre à jour cette politique, par exemple lors de l'ajout d'une
fonctionnalité. La nouvelle version sera affichée dans l'app et, pour les
changements importants, vous serez informé avant leur entrée en vigueur. La
date en haut de page indique toujours la dernière version.

## 11. Contact

Barracud'Apps SRL — Place de l'Université 16/404, 1348 Louvain-la-Neuve, Belgique
privacy@barracudapps.com
