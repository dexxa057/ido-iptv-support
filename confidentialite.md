---
layout: default
title: Confidentialité — IDO IPTV
---

# Politique de confidentialité — IDO IPTV

Éditeur : IDODEV (France). Contact : <idoiptvapp@gmail.com>. Dernière mise à jour : 27 novembre 2026.

IDO IPTV est un lecteur pour les sources ajoutées par l’utilisateur. L’application ne fournit pas de chaînes ni de catalogue IPTV.

## Données sur l’appareil

L’application conserve les sources configurées, les préférences, les favoris, les listes et l’historique de progression et les films/épisodes marqués comme vus sur l’appareil. Les mots de passe des sources et le vérificateur du code parental sont conservés dans le trousseau iOS. Certaines URL de lecture peuvent contenir des identifiants et être conservées dans les données locales de lecture ou de téléchargement : ne partagez pas une sauvegarde de ces données avec un tiers.

L’activation des téléchargements et enregistrements et la date de confirmation de propriété ou d’autorisation sont conservées avec chaque source sur l’appareil. La déclaration n’est pas une preuve automatique de droits.

Les téléchargements et enregistrements autorisés occupent le stockage de l’appareil et peuvent être supprimés dans Réglages → Bibliothèque hors connexion → Téléchargements ou Vidéos enregistrées. Ils ne sont pas ajoutés à la sauvegarde iCloud par l’application. Les enregistrements s’arrêtent lorsque l’application passe en arrière-plan. Ils nécessitent une connexion supplémentaire à la source, soumise aux limites de votre fournisseur.

## Services contactés

- **Vos fournisseurs vidéo** reçoivent les requêtes nécessaires au chargement des sources, guides et vidéos, ainsi que votre adresse IP et les identifiants requis par leur service. Un fournisseur utilisant HTTP sans chiffrement n’offre pas les protections d’une connexion HTTPS.
- **Métadonnées via le serveur IDO IPTV** : la version App Store récupère les fiches, les épisodes et les illustrations auprès de `db.idoiptv.com`. Le serveur reçoit l’adresse IP de connexion pour traiter et limiter les requêtes, ainsi que les titres ou identifiants des œuvres et les paramètres utiles à la recherche. Les journaux d’accès HTTP de ce service sont désactivés. Les journaux techniques et de sécurité du VPS sont conservés séparément. Le cache partagé enregistre des réponses de catalogue avec leurs dates d’expiration, sans associer ces entrées à un compte ni à une adresse IP. Les requêtes de métadonnées ne transmettent ni votre playlist complète, ni vos URL de lecture, ni les identifiants de votre fournisseur IPTV.
- **TheTVDB** fournit les métadonnées et les illustrations. En cas de recherche ou d’image manquante, notre serveur transmet à TheTVDB les paramètres nécessaires, avec l’adresse réseau du serveur. Les requêtes de métadonnées de la version App Store ne transmettent pas directement l’adresse IP de l’appareil à TheTVDB. Le lien de crédit permet d’ouvrir le site de TheTVDB. Consultez la [politique de confidentialité de TheTVDB](https://thetvdb.com/privacy-policy).
- **Conservation du cache de métadonnées** : les recherches restent fraîches 12 heures et les fiches et pages d’épisodes 7 jours. Des résultats positifs peuvent être conservés jusqu’à 7 jours supplémentaires. Les sauvegardes quotidiennes du cache du serveur sont conservées environ 14 jours. L’application conserve aussi des réponses et des images sur l’appareil pour accélérer leur affichage.
- **RevenueCat**, lorsque les achats sont configurés, traite les informations de transactions, de produits et de droits d’accès, avec un identifiant aléatoire de l’installation et les informations techniques nécessaires à son service et à ses tableaux de bord d’analyse des achats. Apple gère le paiement ; IDO IPTV ne reçoit pas votre numéro de carte bancaire. Consultez la [politique de confidentialité de RevenueCat](https://www.revenuecat.com/privacy).
- **Apple iCloud / CloudKit** : si vous activez la synchronisation parentale, les noms des bouquets protégés et un vérificateur du code parental sont enregistrés dans iCloud. Un partage familial peut transmettre ces restrictions aux comptes que vous invitez. Le code n’est pas enregistré en clair dans ces enregistrements. Les participants autorisés au partage ont accès aux restrictions partagées.
- **AirPlay et Chromecast** (SDK officiel Google Cast 4.8.6, collecte optionnelle de diagnostics désactivée) : la découverte et la diffusion utilisent le réseau local. Le récepteur choisi peut recevoir l’URL du média, éventuellement accompagnée des identifiants qu’elle contient. N’utilisez que des récepteurs de confiance. Le SDK Google Cast déclare des traitements d’identifiants d’appareil, d’interactions avec le produit et de diagnostics pour ses fonctionnalités et leur analyse. La désactivation de la collecte optionnelle ne supprime pas nécessairement les échanges techniques requis. Consultez la [politique de confidentialité Google](https://policies.google.com/privacy).

L’application n’intègre actuellement ni publicité ciblée ni collecte volontaire d’identifiant publicitaire. Cela ne dispense pas les services contactés de traiter les requêtes nécessaires à leur fonctionnement.

## Conservation et contrôle

Vous pouvez supprimer une source et supprimer les téléchargements dans les réglages. La suppression d’une source retire son historique de lecture dans l’application. Les fichiers déjà téléchargés ou enregistrés nécessitent une suppression séparée dans leur bibliothèque. La désinstallation supprime le conteneur de données local, mais n’est pas une garantie d’effacement du trousseau iOS, des sauvegardes système, des données iCloud ou des transactions conservées par Apple et RevenueCat.

Vous pouvez désactiver la synchronisation iCloud et gérer les participants depuis le partage parental. Désactiver la synchronisation ne supprime pas les enregistrements iCloud existants. Pour une demande d’accès, de rectification ou de suppression des données traitées par l’éditeur, écrivez à <idoiptvapp@gmail.com>. Les transactions peuvent être conservées pour les obligations applicables et la restauration des droits.

## Enfants

La sécurité enfant permet de masquer des bouquets sélectionnés. Elle ne constitue pas une certification de tous les contenus d’une source. L’adulte configure les sources et les restrictions appropriées. L’application n’est pas présentée comme une application de la catégorie Enfants de l’App Store.

## Contact et droits applicables

Écrivez à <idoiptvapp@gmail.com> pour les questions de confidentialité ou l’exercice des droits applicables.
