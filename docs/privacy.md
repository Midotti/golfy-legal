# Politique de confidentialité — Golfy Maroc

**Dernière mise à jour :** 2 décembre 2026

La présente politique de confidentialité explique comment l'application mobile **Golfy Maroc** (ci-après « Golfy » ou « l'Application ») collecte, utilise, partage et protège les données personnelles de ses utilisateurs.

En utilisant Golfy, tu acceptes les pratiques décrites dans la présente politique.

---

## 1. Responsable du traitement

Le responsable du traitement des données est :

**Mehdi Brahimi** — éditeur de l'application Golfy Maroc, basé à Marrakech, Royaume du Maroc.

Email de contact : **mehdientrepreneur@gmail.com**

Pour toute question concernant tes données personnelles, tu peux contacter l'éditeur à l'adresse email ci-dessus.

---

## 2. Données collectées

Golfy collecte les catégories de données suivantes :

### 2.1 Données fournies directement par l'utilisateur

- **Identifiants de compte** : adresse email, nom (ou pseudo), photo de profil (optionnelle)
- **Profil golfeur** (facultatif) : handicap (index), club d'appartenance, courte bio. Le handicap est optionnel : l'application fonctionne entièrement sans, et sans handicap aucun score net n'est calculé.
- **Données de jeu** : scores par trou, parties créées, parcours sélectionnés, formats de partie (9 ou 18 trous, Front/Back) et, si tu choisis de les saisir, les détails par trou (putts, pénalités, résultat de la mise en jeu)
- **Données sociales** : invitations d'amis, demandes d'ajout, participation à des parties partagées, messages échangés avec d'autres golfeurs, tournois (participations et scores), annonces de parties publiées
- **Modération** : signalements que tu envoies et liste des utilisateurs que tu bloques
- **Préférences** : parcours favoris, paramètres de l'application
- **Réinitialisation du mot de passe** : si tu oublies ton mot de passe, un code temporaire est envoyé à ton adresse email pour vérifier que c'est bien toi. Ce code expire rapidement et ne sert qu'à cette vérification.

### 2.2 Données collectées automatiquement

- **Position géographique** :
  * À l'ouverture de l'app, pour afficher les parcours de golf proches, la distance jusqu'au club house et la météo locale (voir Section 4 : prestataire météo)
  * Pendant une partie de golf active, **uniquement lorsque l'application est au premier plan**, pour mesurer la distance parcourue et la durée de la partie. Seuls les totaux (distance, durée, estimation de calories) sont enregistrés — pas ton trajet. L'estimation de calories est calculée à partir de la seule durée de la partie : aucune donnée corporelle (ni poids, ni âge) n'est utilisée ni demandée.
  * Quand tu appuies sur le bouton **« Marquer mon coup »** pendant une partie : la position GPS précise du coup est relevée à l'instant où tu appuies, conservée sur ton appareil pendant la partie, puis envoyée sur nos serveurs au moment où tu enregistres la partie. Elle est alors liée à ton compte et sert uniquement à t'afficher la carte de ta partie dans **« Revoir ma partie »**. Si tu n'appuies pas sur le bouton, aucune position de coup n'est enregistrée.

  Golfy demande uniquement l'autorisation de localisation « Lors de l'utilisation de l'app » (*When In Use*). **Aucune donnée de position n'est collectée lorsque l'application est en arrière-plan.** Les positions de tes coups ne sont **jamais partagées avec des tiers**, ne servent **jamais à de la publicité** et n'apparaissent jamais dans les journaux d'erreurs.
- **Fonds de carte** : quand une carte s'affiche dans l'app (carte des parcours, carte de jeu, « Revoir ma partie »), les coordonnées de la zone affichée sont transmises au fournisseur de cartes pour charger les images satellite — Apple (Plans) sur iPhone, Google (Google Maps) sur Android. Les positions de tes coups sont dessinées localement par l'application : elles ne sont pas envoyées au fournisseur de cartes.
- **Données techniques et de diagnostic** : modèle d'appareil, système d'exploitation, version de l'app, identifiants de session, adresse IP (transitoire), journaux d'erreurs en cas de crash. Dans les versions antérieures à la 1.2, notre outil de diagnostic (Sentry) pouvait également enregistrer une reproduction visuelle de l'écran (textes et images masqués) ; cette collecte est désactivée depuis la version 1.2. Tes coordonnées GPS ne figurent jamais dans les rapports d'erreur.

---

## 3. Finalités du traitement

Tes données sont utilisées pour :

| Finalité                                                                                  | Base légale                                  |
| ----------------------------------------------------------------------------------------- | --------------------------------------------- |
| Te permettre de créer et utiliser un compte Golfy                                         | Exécution du contrat                          |
| Te proposer les fonctionnalités de l'app (scoring, parties partagées, messages, tournois, annonces, classement amis) | Exécution du contrat                          |
| T'envoyer des notifications relatives à tes parties (invitations, fin de partie, etc.)    | Exécution du contrat                          |
| T'envoyer un code par email pour réinitialiser ton mot de passe                           | Exécution du contrat                          |
| Mesurer la distance parcourue et la durée de ta partie de golf                            | Consentement (autorisation de localisation)   |
| Enregistrer la position de tes coups quand tu appuies sur « Marquer mon coup » et t'afficher « Revoir ma partie » | Consentement (geste volontaire + autorisation de localisation) |
| T'afficher la météo locale et celle des parcours                                          | Consentement (autorisation de localisation)   |
| Traiter les signalements et appliquer les blocages entre utilisateurs                     | Intérêt légitime (sécurité des utilisateurs)  |
| Détecter et corriger les bugs, améliorer la stabilité de l'app                            | Intérêt légitime                              |
| Te contacter pour des questions de support                                                | Intérêt légitime                              |

---

## 4. Sous-traitants et partage de données

Golfy s'appuie sur les prestataires techniques suivants, qui peuvent traiter tes données en notre nom. Aucune donnée n'est revendue à des tiers à des fins publicitaires.

| Prestataire                           | Rôle                                                                                    | Pays                   | Données traitées                       |
| ------------------------------------- | --------------------------------------------------------------------------------------- | ---------------------- | --------------------------------------- |
| **Supabase Inc.**                     | Hébergement base de données, authentification, stockage de fichiers, fonctions back-end | Irlande (Union européenne) | Toutes les données de compte et de jeu, y compris les positions de coups |
| **Sentry (Functional Software Inc.)** | Collecte de rapports de crash et de diagnostics techniques (reproductions d'écran masquées : versions antérieures à la 1.2 uniquement) | Allemagne / États-Unis | Données techniques, journaux d'erreurs |
| **Apple Inc.**                        | Distribution App Store, notifications push (APNs), fonds de carte Plans sur iPhone      | États-Unis             | Identifiant de notification ; coordonnées de la zone de carte affichée |
| **Google LLC**                        | Distribution Google Play, fonds de carte Google Maps sur Android, acheminement des notifications Android (Firebase Cloud Messaging) | États-Unis | Identifiant de notification ; coordonnées de la zone de carte affichée |
| **Expo (Exponent Inc.)**              | Mises à jour Over-The-Air, services push                                                | États-Unis             | Identifiant push, version d'app         |
| **OpenWeather Ltd**                   | Météo locale et météo des villes des parcours                                           | Royaume-Uni            | Ta position approximative (arrondie à environ 1 km) au moment de l'affichage de l'accueil, ou la ville d'un parcours ; adresse IP (transitoire) |

Ces prestataires sont contractuellement tenus de respecter la confidentialité de tes données et d'appliquer des mesures de sécurité appropriées.

### Transferts hors Maroc / hors Union européenne

Tes données de compte et de jeu, y compris les positions de coups, sont hébergées dans l'Union européenne (Irlande). Seuls certains prestataires techniques (diagnostic, notifications, cartes, mises à jour) traitent des données aux États-Unis ou au Royaume-Uni. Ces transferts sont encadrés par des clauses contractuelles types ou des décisions d'adéquation conformément aux exigences applicables (RGPD pour les utilisateurs européens, loi 09-08 pour les utilisateurs marocains).

---

## 5. Durée de conservation des données

| Type de données                | Durée                                  |
| ------------------------------ | --------------------------------------- |
| Compte actif et données de jeu | Tant que ton compte est actif           |
| Positions de coups (« Marquer mon coup ») | Tant que ton compte est actif ; effacées définitivement avec ton compte |
| Compte supprimé par toi        | Suppression immédiate (voir Section 7)  |
| Journaux d'erreurs Sentry      | 90 jours maximum                        |

---

## 6. Sécurité

Golfy met en œuvre des mesures techniques et organisationnelles pour protéger tes données :

- Chiffrement des communications via HTTPS / TLS
- Stockage des mots de passe sous forme hachée (non lisible en clair)
- Politiques d'accès strictes (Row-Level Security) au niveau de la base de données
- Hébergement chez des prestataires conformes aux standards de sécurité du secteur

Aucun système n'est totalement infaillible. En cas de violation de données susceptible d'affecter tes droits, tu seras informé conformément aux obligations légales applicables.

---

## 7. Tes droits

Conformément au RGPD (utilisateurs européens) et à la loi marocaine 09-08 (utilisateurs marocains), tu disposes des droits suivants :

- **Droit d'accès** : obtenir une copie de tes données

- **Droit de rectification** : corriger des données inexactes (tu peux modifier ton profil directement dans l'app)

- **Droit à l'effacement** : supprimer ton compte et toutes tes données

    → ✅ **Tu peux supprimer ton compte directement depuis l'application** : *Profil → Compte → Supprimer mon compte*

    La suppression entraîne l'effacement définitif de :

  * Ton profil : photo, bio, handicap et clubs enregistrés
  * Toutes tes parties (solo et partagées), tes scores et les positions de tes coups (« Marquer mon coup »)
  * Tes messages et conversations
  * Tes participations aux tournois et leurs scores
  * Tes annonces de parties et tes invitations
  * Tes amis et demandes d'ami
  * Tes notifications, ton jeton de notification, tes parcours favoris et tes préférences

- **Droit d'opposition** : t'opposer à certains traitements basés sur l'intérêt légitime

- **Droit à la portabilité** : recevoir tes données dans un format structuré (sur demande à mehdientrepreneur@gmail.com)

- **Droit de retirer ton consentement** : retirer à tout moment ton consentement à la localisation dans les réglages de ton téléphone (Réglages → Confidentialité sur iPhone, Paramètres → Localisation sur Android)

Pour exercer tes droits (autres que la suppression de compte, qui se fait dans l'app), envoie un email à **mehdientrepreneur@gmail.com** en justifiant ton identité. Une réponse te sera apportée dans un délai d'un mois.

### Droit de réclamation

Tu peux introduire une réclamation auprès de l'autorité de contrôle compétente :

- **Au Maroc** : Commission Nationale de contrôle de la Protection des Données à caractère Personnel (CNDP) — [www.cndp.ma](https://www.cndp.ma)
- **Dans l'Union européenne** : autorité de protection des données de ton pays de résidence

---

## 8. Données des mineurs

Golfy s'adresse à un public adulte (golfeurs). L'application n'est pas destinée aux enfants de moins de 13 ans et nous ne collectons pas sciemment leurs données. Si tu penses qu'un enfant de moins de 13 ans nous a fourni des données personnelles, contacte-nous pour que nous les supprimions.

---

## 9. Cookies et traceurs

Golfy est une application mobile et n'utilise pas de cookies au sens des sites web. Toutefois, certains identifiants techniques (identifiant d'installation, token de notification push) sont utilisés pour les fonctionnalités essentielles de l'app. Aucun traceur publicitaire ni outil de mesure d'audience n'est intégré.

---

## 10. Modification de la politique

Cette politique peut être modifiée à tout moment, notamment pour refléter des évolutions techniques, légales ou fonctionnelles de l'application. La date de la dernière mise à jour figure en haut de la page. Les modifications importantes te seront notifiées via l'application.

---

## 11. Contact

Pour toute question concernant cette politique ou tes données personnelles :

📧 **mehdientrepreneur@gmail.com**

---

*Document mis à jour le 2 décembre 2026 — Version 1.2*
