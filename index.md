---
title: Politique de confidentialité — Hafidh
description: Politique de confidentialité de l'application Hafidh
---

# Politique de confidentialité — Hafidh

**Dernière mise à jour : 10 décembre 2026**

Hafidh est une application mobile dédiée à la mémorisation de citations coraniques, des 99 noms d'Allah et au vocabulaire arabe. Cette politique décrit quelles données l'application utilise, comment elles sont traitées et quels sont vos droits. Elle s'applique aux versions iOS et Android de l'application.

## Responsable du traitement

- **Nom** : Yassine Fathi
- **Contact** : yassine.fathi.pro@gmail.com

## Principe général

Hafidh fonctionne **entièrement en local sur votre appareil**. Aucun compte n'est requis, aucune donnée personnelle n'est transmise à un serveur géré par nous. Seules des statistiques d'utilisation anonymes sont envoyées (voir « Statistiques d'utilisation anonymes »).

## Données traitées localement

Les données suivantes sont stockées **uniquement sur votre appareil** (via `AsyncStorage`, le conteneur App Group sur iOS et le stockage privé de l'application sur Android, accessibles uniquement à Hafidh et à ses widgets) :

| Donnée | Finalité | Stockage |
|---|---|---|
| Citations marquées en favori | Afficher vos favoris dans l'onglet dédié et dans le widget | Local |
| Progression du vocabulaire arabe | Suivre les mots déjà appris, les quiz réussis, le niveau choisi | Local |
| Préférences de notifications (heure, fréquence) | Planifier les rappels quotidiens via le système d'exploitation | Local |
| Configuration des widgets (taille, fond, contenu) | Personnaliser l'affichage du widget | Local |

Ces données **ne sont jamais transmises à nos serveurs** — nous n'en exploitons aucun.

## Sauvegarde iCloud (iOS uniquement)

Sur iOS, Hafidh sauvegarde votre progression (favoris, vocabulaire appris, série de jours, préférences, widgets) dans **votre espace iCloud personnel**, via le service de stockage clé-valeur d'Apple. Cette sauvegarde sert uniquement à **restaurer votre progression** si vous changez d'appareil ou réinstallez l'application.

Ces données restent dans **votre compte iCloud**, sous le contrôle d'Apple et soumises à [la politique de confidentialité d'Apple](https://www.apple.com/legal/privacy/fr-ww/). **Nous n'y avons aucun accès** : ni nous ni aucun tiers ne pouvons les consulter. Aucune donnée nominative n'y figure.

Vous pouvez désactiver cette sauvegarde en coupant iCloud Drive pour Hafidh dans les réglages iOS, et gérer ou supprimer les données iCloud associées depuis Réglages → votre nom → iCloud.

Sur Android, aucune sauvegarde cloud n'est effectuée par Hafidh.

## Notifications

Hafidh utilise les notifications locales (`expo-notifications`) pour vous envoyer des rappels de vocabulaire et de citations. Ces notifications sont **planifiées localement sur votre appareil** ; elles ne transitent par aucun serveur. Vous pouvez les désactiver à tout moment dans les réglages de votre téléphone.

## Position approximative

Si vous choisissez d'être prévenu de vos invocations après le Fajr et le 'Asr, Hafidh demande votre position **approximative** (jamais précise, jamais en arrière-plan). Elle est lue une seule fois, arrondie à une dizaine de kilomètres, et sert uniquement à calculer sur votre appareil l'heure de ces deux prières. Elle est enregistrée sur votre appareil seulement : elle n'est transmise ni à nous, ni à PostHog, ni à aucun tiers. Si vous refusez, l'application utilise la grande ville de votre fuseau horaire, ou les heures que vous choisissez. Vous pouvez retirer cette autorisation à tout moment dans les réglages de votre téléphone.

## Accès à la galerie photo

Lorsque vous choisissez de **sauvegarder une citation en image**, Hafidh demande l'autorisation d'ajouter l'image à votre galerie photo. C'est la seule donnée que Hafidh écrit en dehors de son propre conteneur. Aucune lecture de votre galerie n'est effectuée.

## Fond d'écran verrouillé (Android uniquement)

Sur Android, si vous activez cette fonctionnalité, Hafidh définit le verset du jour comme fond d'écran de votre écran verrouillé. L'image est **générée localement sur votre appareil** et n'est transmise nulle part.

## Achats et abonnements premium

Hafidh propose un abonnement premium géré par **Apple via l'App Store / StoreKit** sur iOS, et par **Google via Google Play Billing** sur Android. Le traitement du paiement, le renouvellement et la gestion de l'abonnement sont **assurés exclusivement par Apple ou Google** conformément à leurs politiques de confidentialité respectives ([Apple](https://www.apple.com/legal/privacy/fr-ww/), [Google](https://policies.google.com/privacy)).

Pour valider votre statut d'abonné, Hafidh utilise **RevenueCat** (revenuecat.com) comme prestataire technique de validation des reçus. Dans ce cadre, un identifiant anonyme généré par RevenueCat ainsi que les informations relatives à votre abonnement (type d'offre, date d'achat, statut) sont stockés localement et transmis à RevenueCat. **Aucune donnée nominative** (nom, email, identifiant Apple ou Google) n'est transmise.

## Statistiques d'utilisation anonymes

Pour savoir quelles fonctions servent et lesquelles améliorer, Hafidh envoie des statistiques d'utilisation anonymes à **PostHog** (posthog.com), sur ses serveurs situés dans l'Union européenne. Par exemple : écran ouvert, séance d'adhkar terminée, widget créé, récitation lancée ou en échec, affichage de l'offre premium. Une fois par jour, l'application envoie aussi l'état de quelques réglages (Live Activity, rappels, récitateur, abonné ou non). Chaque envoi indique la version de l'application et du système, la langue et le type d'appareil.

Ces statistiques sont rattachées à un **identifiant aléatoire** créé par l'application et renouvelé tous les 12 mois. Il n'est relié à aucun compte, à aucun identifiant Apple ou Google ni à l'identifiant publicitaire. Il n'y a ni profil individuel, ni enregistrement de l'écran, ni suivi entre applications, et l'adresse IP n'est pas conservée. Ces données servent uniquement à mesurer l'audience de Hafidh : elles ne sont ni revendues, ni croisées avec d'autres données, et sont conservées 12 mois au plus.

## Données que nous ne collectons PAS

Hafidh **ne collecte pas** :
- Votre nom, email, numéro de téléphone, adresse
- Votre identifiant Apple ou Google, IDFA, identifiant publicitaire
- Votre position géographique (elle ne quitte jamais votre appareil, voir « Position approximative »)
- Vos contacts, vos photos (lecture), votre micro, votre caméra
- Aucune donnée de suivi publicitaire ou entre applications (pas de tracking)

L'application **n'utilise aucun service de publicité**. Le seul service de mesure d'audience est PostHog, décrit ci-dessus.

## Vos droits (RGPD)

Comme aucune donnée nominative n'est collectée ou stockée sur nos serveurs, vos droits d'accès, de rectification et d'effacement s'exercent **directement sur votre appareil** :

- **Accès** : toutes vos données sont visibles dans l'application
- **Effacement** : désinstaller Hafidh supprime l'intégralité des données de l'appareil, identifiant aléatoire des statistiques compris (les statistiques déjà envoyées ne peuvent plus vous être rattachées). Sur iOS, la sauvegarde iCloud se supprime depuis les réglages iCloud de votre appareil (voir la section « Sauvegarde iCloud »)

Pour toute question, contactez-nous : **yassine.fathi.pro@gmail.com**

## Enfants

Hafidh est adapté à tous les publics et ne collecte aucune donnée personnelle, conformément au COPPA et à l'article 8 du RGPD.

## Modifications

Cette politique peut être mise à jour. La date de dernière modification est indiquée en haut du document. Les modifications substantielles vous seront notifiées via la description de mise à jour de l'application sur l'App Store et Google Play.

## Droit applicable

La présente politique est soumise au droit français.

---

*Hafidh est développée par Yassine Fathi. Application disponible sur l'App Store et Google Play.*
