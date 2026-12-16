---
layout: default
title: Confidentialité — IDO IPTV
---

# Politique de confidentialité — IDO IPTV

Éditeur : IDODEV (France). Contact : <idoiptvapp@gmail.com>. Dernière mise à jour : 16 décembre 2026.

IDO IPTV est un lecteur pour les sources ajoutées par l’utilisateur. L’application ne fournit pas de chaînes ni de catalogue IPTV.

## Données sur l’appareil

L’application conserve les sources configurées, les préférences, les favoris, les listes et l’historique de progression et les films/épisodes marqués comme vus sur l’appareil. Les mots de passe des sources et le vérificateur du code parental sont conservés dans le trousseau de l’appareil. Certaines URL de lecture peuvent contenir des identifiants et être conservées dans les données locales de lecture ou de téléchargement : ne partagez pas une sauvegarde de ces données avec un tiers.

L’activation des téléchargements et enregistrements et la date de confirmation de propriété ou d’autorisation sont conservées avec chaque source sur l’appareil. La déclaration n’est pas une preuve automatique de droits.

Les téléchargements et enregistrements autorisés occupent le stockage de l’appareil et peuvent être supprimés dans Réglages → Bibliothèque hors connexion → Téléchargements ou Vidéos enregistrées. Ils ne sont pas ajoutés à la sauvegarde iCloud par l’application. Les enregistrements s’arrêtent lorsque l’application passe en arrière-plan. Ils nécessitent une connexion supplémentaire à la source, soumise aux limites de votre fournisseur.

### Rappels sur iPhone et iPad

Si vous autorisez les notifications, l’application utilise les notifications locales uniquement pour les rappels de programmes que vous créez, y compris ceux synchronisés depuis un autre appareil. Le texte de la notification reste générique et ne révèle ni le titre du programme ni le nom de la chaîne. Vous pouvez annuler un rappel dans l’application ou désactiver les notifications dans les réglages de l’appareil.

### Top Shelf sur Apple TV

Pour afficher des suggestions sur l’écran d’accueil de l’Apple TV, l’application conserve localement les titres et les vignettes dans un espace partagé avec son extension Top Shelf. Lors du passage à un profil enfant ou protégé par code, l’application désactive cet affichage et vide automatiquement le cache de présentation.

## Synchronisation avec Apple iCloud

**Profils et bibliothèque.** Selon vos réglages de synchronisation, l’application enregistre dans la base CloudKit privée de votre compte iCloud les profils du foyer (nom, avatar choisi, statut enfant et protection par code), les positions de reprise de lecture, les favoris, Ma liste, les listes personnalisées, les chaînes récentes, les rappels de programmes et les favoris sportifs. Ces données permettent de retrouver les informations de chaque profil sur les appareils connectés au même compte iCloud.

Pour reconnaître une source entre vos appareils, l’application utilise une empreinte calculée sur l’appareil. Ces enregistrements ne contiennent ni URL IPTV, ni identifiant de source en clair, ni identifiants de connexion IPTV, ni code PIN. Les noms que vous choisissez pour vos profils et vos listes sont synchronisés tels que vous les enregistrez. Évitez d’y inscrire des informations confidentielles.

**Partage parental.** Si vous activez la synchronisation parentale, les noms des bouquets protégés et un vérificateur du code parental sont enregistrés séparément dans iCloud. Le vérificateur permet de contrôler le code sans enregistrer le code lui-même. Si vous partagez ces restrictions, les comptes que vous invitez peuvent y accéder.

## Services contactés

- **Hub Sport**. Le Hub interroge les caches mutualisés `db.idoiptv.com/v1/football/` et `db.idoiptv.com/v1/sports/` pour connaître les disciplines disponibles et consulter les fiches publiques des équipes, les calendriers, les scores, les fiches publiques des matchs, les classements par compétition et saison et le répertoire des diffuseurs. Le même répertoire est envoyé à tous les appareils. Le choix du pays, la prise en compte de la langue, et les rapprochements avec vos chaînes restent sur votre appareil. L’application ne transmet à ce service ni playlist, ni URL IPTV, ni profil, ni identifiant utilisateur ou fournisseur IPTV.
- **Suivi facultatif sur iPhone**. Si vous choisissez de suivre un match sur l’écran verrouillé, l’application transmet à notre serveur l’identifiant public du match, le jeton Apple propre à cette activité, l’environnement de diffusion et votre choix de masquer ou non les scores. L’adresse IP sert à limiter les requêtes à l’entrée du service. Le registre ne conserve ni adresse IP, ni compte, ni profil, ni chaîne regardée. Le jeton chiffré et son empreinte servent à acheminer les mises à jour via Apple Push Notification service. Si vous masquez les scores, ces mises à jour ne contiennent ni score ni alerte de but.
- **Durée et visibilité**. Sur un iPhone verrouillé, une autre personne peut voir les équipes et, si vous les autorisez, les scores. Vous pouvez arrêter le suivi dans la fiche du match. Un changement de profil ou un verrouillage de la session dans l’application interrompt le suivi local dès sa détection. En cas de coupure réseau, l’application conserve localement une preuve de désinscription pour la réessayer. Le serveur retire le jeton à la désinscription ou à son invalidation, au plus tard 15 minutes après la détection de la fin du match ou après 8 heures d’inscription. Les délais de mise à jour dépendent du réseau, du fournisseur sportif et d’Apple.
- **Vos fournisseurs vidéo** reçoivent les requêtes nécessaires au chargement des sources, guides et vidéos, ainsi que votre adresse IP et les identifiants requis par leur service. Un fournisseur utilisant HTTP sans chiffrement n’offre pas les protections d’une connexion HTTPS.
- **Métadonnées via le serveur IDO IPTV** : la version App Store récupère les fiches, les épisodes et les illustrations auprès de `db.idoiptv.com`. Le serveur reçoit l’adresse IP de connexion pour traiter et limiter les requêtes, ainsi que les titres ou identifiants des œuvres et les paramètres utiles à la recherche. Les journaux d’accès HTTP de ce service sont désactivés. Les journaux techniques et de sécurité du VPS sont conservés séparément. Le cache partagé enregistre des réponses de catalogue avec leurs dates d’expiration, sans associer ces entrées à un compte ni à une adresse IP. Les requêtes de métadonnées ne transmettent ni votre playlist complète, ni vos URL de lecture, ni les identifiants de votre fournisseur IPTV.
- **TheTVDB** fournit les métadonnées et les illustrations. En cas de recherche ou d’image manquante, notre serveur transmet à TheTVDB les paramètres nécessaires, avec l’adresse réseau du serveur. Les requêtes de métadonnées de la version App Store ne transmettent pas directement l’adresse IP de l’appareil à TheTVDB. Le lien de crédit permet d’ouvrir le site de TheTVDB. Consultez la [politique de confidentialité de TheTVDB](https://thetvdb.com/privacy-policy).
- **Conservation du cache de métadonnées** : les recherches restent fraîches 12 heures et les fiches et pages d’épisodes 7 jours. Des résultats positifs peuvent être conservés jusqu’à 7 jours supplémentaires. Les sauvegardes quotidiennes du cache du serveur sont conservées environ 14 jours. L’application conserve aussi des réponses et des images sur l’appareil pour accélérer leur affichage.
- **RevenueCat**, lorsque les achats sont configurés, traite les informations de transactions, de produits et de droits d’accès, avec un identifiant aléatoire de l’installation et les informations techniques nécessaires à son service et à ses tableaux de bord d’analyse des achats. Apple gère le paiement ; IDO IPTV ne reçoit pas votre numéro de carte bancaire. Consultez la [politique de confidentialité de RevenueCat](https://www.revenuecat.com/privacy).
- **Appairage OpenSubtitles par QR code (facultatif)**. Après comparaison du code et confirmation sur iPhone, le téléphone transmet un jeton chiffré à l’Apple TV sur le réseau local. Le mot de passe reste hors de cet échange. L’Apple TV valide le jeton auprès d’OpenSubtitles et le conserve dans le trousseau du profil local. La déconnexion se fait sur chaque appareil. Cet échange ne passe ni par nos serveurs ni par iCloud.
- **OpenSubtitles.com (facultatif)**. Si vous connectez votre compte personnel, l’application transmet les informations de connexion directement à OpenSubtitles.com. Elle conserve le jeton de session dans le trousseau local de cet appareil, pour le profil concerné, sans le synchroniser avec iCloud. La déconnexion supprime cette session locale. Pour rechercher des sous-titres, l’application envoie la langue demandée et les métadonnées publiques disponibles (titre, type de contenu, année, saison, épisode et identifiants IMDb ou TMDB). Pour le téléchargement, elle transmet l’identifiant du fichier sélectionné. Elle ne transmet à ce service ni l’URL de lecture ni vos identifiants IPTV.
- **AirPlay et Chromecast** (SDK officiel Google Cast 4.8.6, collecte optionnelle de diagnostics désactivée) : la découverte et la diffusion utilisent le réseau local. Le récepteur choisi peut recevoir l’URL du média, éventuellement accompagnée des identifiants qu’elle contient. N’utilisez que des récepteurs de confiance. Le SDK Google Cast déclare des traitements d’identifiants d’appareil, d’interactions avec le produit et de diagnostics pour ses fonctionnalités et leur analyse. La désactivation de la collecte optionnelle ne supprime pas nécessairement les échanges techniques requis. Consultez la [politique de confidentialité Google](https://policies.google.com/privacy).

L’application n’intègre actuellement ni publicité ciblée ni collecte volontaire d’identifiant publicitaire. Cela ne dispense pas les services contactés de traiter les requêtes nécessaires à leur fonctionnement.

## Conservation et contrôle

Vous pouvez supprimer une source et supprimer les téléchargements dans les réglages. La suppression d’une source retire son historique de lecture dans l’application. Les fichiers déjà téléchargés ou enregistrés nécessitent une suppression séparée dans leur bibliothèque. La désinstallation supprime le conteneur de données local, mais n’est pas une garantie d’effacement du trousseau de l’appareil, des sauvegardes système, des données iCloud ou des transactions conservées par Apple et RevenueCat.

Vous pouvez désactiver la synchronisation iCloud et gérer les participants depuis le partage parental. Désactiver la synchronisation ne supprime pas les enregistrements iCloud existants. Pour une demande d’accès, de rectification ou de suppression des données traitées par l’éditeur, écrivez à <idoiptvapp@gmail.com>. Les transactions peuvent être conservées pour les obligations applicables et la restauration des droits.

## Enfants

La sécurité enfant permet de masquer des bouquets sélectionnés. Elle ne constitue pas une certification de tous les contenus d’une source. L’adulte configure les sources et les restrictions appropriées. L’application n’est pas présentée comme une application de la catégorie Enfants de l’App Store.

## Contact et droits applicables

Écrivez à <idoiptvapp@gmail.com> pour les questions de confidentialité ou l’exercice des droits applicables.
