# Changelog

All notable changes to **Souvenir (WesApp)** are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.30] - 2026-12-26

### Fixed
- Galerie: les médias d'un WES ayant un seul élément ne s'affichaient pas (hauteur de tuile écrasée) — corrige le rendu des rangées à tuile unique

## [3.29] - 2026-12-25

### Fixed
- Galerie: corriger l'affichage des médias après filtre sur un WES (reliage des photos de démo orphelines en onOpen)

## [3.28] - 2026-12-25

### Changed
- Carte: boutons zoom + / − / focus France réintégrés

## [3.27] - 2026-12-25

### Fixed
- Purger automatiquement les anciens APK téléchargés avant une nouvelle mise à jour (un seul APK conservé en cache)

## [3.26] - 2026-12-25

### Changed
- Carte: popup condensé au tap d'un pin WES; fiche WES sans stat région ni texte région

## [3.25] - 2026-12-25

### Changed
- Onglet Carte sans titre, carte agrandie ; Souvenirs : lien carte retiré, ajout liens Stats Tricount + Quiz (inactifs)

## [3.24] - 2026-12-25

### Changed
- Onglet Carte : hero compact et plus épuré, badge numéro WES ajouté dans le rail de sélection

## [3.23] - 2026-12-25

### Changed
- Pins carte : affichent le numéro du WES (au lieu de W), ronds plus gros

## [3.22] - 2026-12-25

### Fixed
- Épingles WES agrandies sur la carte (bitmap 64px + iconSize 0.95)

## [3.21] - 2026-12-25

### Changed
- Carte refaite : fond vectoriel offline (MapLibre + Protomaps pmtiles, rendu type Google Maps), pan/zoom gestuels, retrait boutons flottants, nettoyage moteur Canvas

## [3.20] - 2026-12-25

### Changed
- Migration architecture : build mais Gradle + AndroidX, onglet Carte bascule de Canvas→MapLibre GL (fonds offline GeoJSON embarqués), tests portés sous Gradle

## [3.19] - 2026-12-25

### Changed
- Onglet Carte : retire fond routier (APK -8,3 Mo) ; fond 1 = épuré Europe+monde ; fond 2 = fond 1 + détails France (frontières nettes, villes triées>10k, anti-chevauchement) ; fix pan carte (ScrollView intercalé) ; un seul nom de WES par défaut ; bouton-fond rond sobre

## [3.18] - 2026-12-25

### Added
- Onglet Carte : moteur carto réutilisable + 3 fonds (contours, détail villes>10k + frontières, routier OSM hors-ligne), lisibilité selon zoom, bouton-fond

## [3.17] - 2026-12-25

### Fixed
- Edition date de sondage : le sélecteur se pré-remplit avec la plage existante

## [3.16] - 2026-12-24

### Changed
- Sondages : icônes cadenas/edit/suppr remplacées par de vraies icônes vectorielles Feather (ouline fin)

## [3.15] - 2026-12-24

### Changed
- Sondages : le cadenas lock/unlock bascule en place (icône + visibilité des ✕/✏ et + option) sans rebuild → plus de clignotement

## [3.14] - 2026-12-24

### Changed
- Sondages : vote en mise à jour LOCALE (plus de rebuild complet → plus de clignotement de l'écran) ; seuls les compteurs/boutons de la proposition votée sont mis à jour

## [3.13] - 2026-12-24

### Fixed
- Sondages : la position de scroll est préservée après un vote (le refresh ne fait plus remonter tout seul)

## [3.12] - 2026-12-24

### Fixed
- FAB sondages : remonté au-dessus de la bottom nav (marge bas 126dp) pour être visible aussi sur Fold 8 (était masqué sous la nav)

## [3.11] - 2026-12-24

### Changed
- Sondages : les boutons d'édition ✕/✏ se placent à gauche du cadenas — le cadenas ne bouge plus quand on bascule le mode édition

## [3.10] - 2026-12-24

### Added
- Sondages : + flottant pour créer (retiré des réglages), cadenas 🔓🔒 par sondage qui bascule le mode édition (icônes ✕ supprimer et ✏ éditer sur le sondage et chaque proposition), suppression confirmée par modal Oui/Non

## [3.9] - 2026-12-24

### Changed
- Date picker plage : la pastille du jour de fin devient indigo pleine comme le début (elle était invisible en blanc) — extrémités identiques

## [3.8] - 2026-12-24

### Changed
- Date picker : smiley sur la ligne des dates choisies selon la durée (1😞 2🙁 3🫤 4🙂 5😃 6+😱)

## [3.7] - 2026-12-24

### Changed
- Date picker : calendrier carrousel à 3 mois avec peek (vues voisines grisées) + coulissement au swipe + snap ; corrige ligne en trop et plage en bandeau continu

## [3.6] - 2026-12-24

### Changed
- Date picker : desserre l'espacement vertical entre titre, sélecteurs mois/année, calendrier, champs, boutons

## [3.5] - 2026-12-24

### Changed
- Calendrier plage : jour de FIN = rond blanc + texte indigo gras lisible (corrige la taille de police du 25), symétrique du début

## [3.4] - 2026-12-24

### Changed
- Calendrier de plage : style Minimal — plage pastel indigo, début rond indigo plein (chiffre blanc), fin anneau, reste sobre

## [3.3] - 2026-12-24

### Changed
- Sondages : '+ Proposer une autre date' ouvre direct le calendrier (suppression écran intermédiaire) + corrige StackOverflow (anti-réentrance calendrier↔champs) + spinner mois/année sur le mois courant

## [3.2] - 2026-12-24

### Changed
- Sondages : date picker calendrier (plage début-fin) à la place du range slider / texte libre

## [3.1] - 2026-12-24

### Changed
- Sondages : date picker range slider (2 poignets) remplace la saisie texte libre des options de dates

## [3.0] - 2026-12-24

### Changed
- Refonte complete en UI 100 % native Android Java (suppression du WebShell WebView) en conservant exactement toutes les fonctionnalites et le design visuel v2.73 (Sondages, En cours, Preparer, Carte vectorielle offline, Souvenirs, Musiques B+D + lecteur audio integre, Galerie + visionneuse zoom, Tricount familial, Menu, Guide, Reglages, Themes Clair/Sombre, SAF & partage ACTION_SEND).

## [2.73] - 2026-12-24

### Fixed
- Harmonisation globale des marges, paddings et alignements (en-tetes hero arrondis, titres de jours, boutons en pointilles, prerequis en carte, depenses de preparation, Tricount detaille, fiche Carte, modales et Reglages/Groupe d'amis).

## [2.72] - 2026-12-24

### Fixed
- QA audit fixes (P0–P3): fixed Light Mode contrast across all cards/modals/Settings and Dark Mode status bar; added Android 15/16 predictive Back handling, WebChromeClient (file picker + alerts), and dialog scrim dismiss; fixed Add Expense NaN shares & added cache-wipe confirmations; wired Menu Sync/Updates/New WES, fixed Carte overlapping labels & WES cover photos; upgraded Music to switchable WES-grouped list (B) & 2-column album grid (D) with search, filter modal, docked seekbar player, metadata fetch & ACTION_SEND sharing; upgraded Gallery (newest-first, WES filter, Photo/Video import); cleaned demo agenda/names & favicon/boot noise.

## [2.71] - 2026-12-23

### Changed
- Préparer Dépenses : libellé 'budget/personne' (total ÷ nb utilisateurs) au lieu de 'Budget dépensé'

## [2.70] - 2026-12-23

### Changed
- 1 Tricount par WES : showTricountDetail reçoit le WES (id/numéro) des appels En cours/Préparer/fiche Carte au lieu de forcer le WES courant

## [2.69] - 2026-12-23

### Changed
- Tricount détaillé accessible depuis En cours, Préparer et la fiche Carte (retiré de Souvenirs) ; espace bas réduit (plus de double safe-area, compatible pliables type Fold 8)

## [2.68] - 2026-12-23

### Changed
- Nettoyage espace bas : padding bas du contenu réduit (110→84px) pour supprimer la place perdue avant la barre de nav

## [2.67] - 2026-12-23

### Changed
- Nav bas : surlignage marqué de la fenêtre active (pilule + point d'accent) + transition de swipe directionnelle (glissement horizontal fluide)

## [2.66] - 2026-12-23

### Changed
- Fix superposition barre système : application des WindowInsets (top/bottom) au layout racine → le contenu démarre sous les notifs (edge-to-edge Android 15+, feedback Tom)

## [2.65] - 2026-12-23

### Changed
- Scission DbBridge (884→353 l.) en façade + 5 helpers par domaine (Expense/Planning/Poll/Content/BridgeCommon), tous ≤500 l. Signatures @JavascriptInterface conservées à l'identique

## [2.64] - 2026-12-23

### Changed
- Répartition par famille dans le tricount (montants € par famille, défaut moitié du total), réglages: identité via groupe d'amis coloré, sondages génériques, safe-area top, migration v23 renomme les noms users sur bases existantes

## [2.63] - 2026-12-23

### Added
- Démo alignée sur familles + sondages génériques + fond réglages opaque + swipes + dépenses façon tricount (niveau famille) réutilisables En cours/Préparer + import tricount JSON dans Réglages + tricount détaillé dans Souvenirs

## [2.62] - 2026-12-23

### Changed
- Fenêtre Préparer : compte à rebours J-X en haut, 'Dépenses' + coût/jour/personne, boutons '→ Rendre visible', créateurs du WES (choisir par famille, persistés), menu '+ Créer un WES' (réservé)

## [2.61] - 2026-12-23

### Added
- Lier les familles aux WES : identité choisie parmi les familles (Pineau/Obriot) dans les Réglages (radios + liste cliquable), dépense répartie sur les membres sélectionnés (addExpenseTo), tricount montre la famille

## [2.60] - 2026-12-23

### Changed
- Nettoyage : retrait des mentions à l'ancienne UI native dans le code (commentaires 'parité') et la doc (réécrite en bilan d'état final)

## [2.59] - 2026-12-23

### Changed
- Purge UI native : le webshell est l'unique front (24 vues ui/* + MainActivity/Settings/Guide supprimées, rollback natif retiré) — APK = socle (SQLite/sync/notifs/pont/update). MapProjectionHelper conservé (testé)

## [2.58] - 2026-12-23

### Changed
- Fiabilité : asset embarqué = seule source (plus d'auto-install de web-current au boot), groupe d'amis = familles Pineau/Obriot (profils enfants), bouton 'Mettre à jour l'application (APK)' dans les Réglages du webshell

## [2.57] - 2026-12-23

### Changed
- Webshell devient le front+launcher (archi Tom) : Réglages complets migrés (serveur/notifs/amis/cache) + bascule WebShellActivity LAUNCHER + fix loader asset-embarqué prime (bundle obsolète ne casse plus le rendu)

## [2.56] - 2026-12-23

### Changed
- Webshell : chargement via origine HTTPS fictive (WesAssetLoader maison, équivalent WebViewAssetLoader) — ES modules/CORS/SPA natifs, suppression des flags file:// arbitraires, repli offline préservé

## [2.55] - 2026-12-23

### Changed
- Archi Tom : pont routeur générique wes.* (contrat requestId/method/payload), table hybride web_records (payload_json), gate minNativeBridgeVersion, rollback auto + operation_id (migration DB v22)

## [2.54] - 2026-12-23

### Changed
- Webshell : refonte en modules ES natifs (13 fichiers js/, sans build) — index.html allégé de 92 Ko à 3 Ko, maintenable, comportement identique

## [2.53] - 2026-12-23

### Added
- Webshell : sélecteur hiérarchique « Familles → Membres » pour la dépense (choisir une famille coche le foyer d'un geste ; profils enfants marqués mais inclus pour le budget)

## [2.52] - 2026-12-23

### Removed
- Webshell : suppression du bandeau sticky (sous-titre + point de couleur + titre WES) au scroll

## [2.51] - 2026-12-23

### Changed
- Webshell : retour à l'ancien design (validé) avec les fonds photo floutés par WES — nouvelle archi skin.css interchangeable conservée

## [2.50] - 2026-12-23

### Changed
- Refonte design webshell — concept B « Selfie immersif » (album vivant) : skin.css séparé et interchangeable, neutres chauds, accent dynamique par WES, hero photo compact défilant + barre sticky, fond photo floutée, cartes verre lisibles par-dessus

## [2.49] - 2026-12-23

### Changed
- Webshell : hero compact 150px collage au sommet (fini l'espace perdu), barre sticky titre seule au scroll (fluide natif), fond photo flou lumineux, titres sections allégés

## [2.48] - 2026-12-23

### Changed
- Webshell : bandeau de titre compressé garde la photo floutée (fini le noir) + fond d'ambiance photo très flouée (effet avant) + titres réduits (24px)

## [2.47] - 2026-12-23

### Fixed
- Webshell : affichage de la vraie version de l'asset (web 38.35) au lieu d'un bundle obsolète (fake 38.9)

## [2.46] - 2026-12-23

### Changed
- Webshell : fond coloré selon la photo principale + header collapsing (titre compact sticky au scroll) + pastilles pleines En cours/En préparation + activités aérées + fenêtres qui commencent plus haut

## [2.45] - 2026-12-23

### Changed
- Webshell : refonte globale style Apple — fond dégradé bleu-nuit, hero 220px équilibré, cartes aérées 20px, sections grandes, phase transparente

## [2.44] - 2026-12-23

### Changed
- Webshell : redesign hero style Apple — grande photo pleine largeur 290px, titre 32px respiré, numéro en pillule en haut, ombre portée, badge discret au point coloré doux (validé au pixel par modèle multimodal)

## [2.43] - 2026-12-23

### Fixed
- Webshell : herkos COMPACTS (118px, titre 16.5px, numéro en haut 9.5px), fonds NEUTRES (fini le bleu indigo des heros), badges discrets (pastille neutre + petit point coloré)

## [2.42] - 2026-12-23

### Fixed
- Webshell : numéro du WES remonté EN HAUT du hero + fonds colorés (fini le fond noir Sondages/Carte) + accent par fenêtre — revue de design pixel-accurate

## [2.41] - 2026-12-23

### Changed
- Webshell : fond d'écran statique (fini le blur 30px lent + fond noir des fenêtres de dates/cartes), hero plus petits (N° au-dessus du titre), badge En préparation au lieu de À préparer, sous-titre Préparer épuré

## [2.40] - 2026-12-23

### Changed
- Webshell : bouton menu ☰ déplacé dans la barre du bas (en bas à droite) + héros Sondages/Carte sobres (grande icône emoji sur dégradé au lieu d'images)

## [2.39] - 2026-12-23

### Changed
- Webshell : menu ☰ en position fixe (toujours visible, fusionné avec le titre) + chaque fenêtre a son hero (image + titre) avec badge distinct En cours (vert) / À préparer (orange)

## [2.38] - 2026-12-23

### Changed
- Webshell : menu ☰ fusionné avec la ligne du titre (plus isolé) + fenêtres Sondages & Carte avec titre et image d'ambiance dédiés

## [2.37] - 2026-12-23

### Changed
- Webshell : bouton menu ☰ réduit et discret + titre cohérent « Sondages de dates » (parité avec les autres fenêtres)

## [2.36] - 2026-12-23

### Changed
- Webshell : menu ☰ à la place de la ligne du haut (brand + sync + ? + ⚙), titre dans la photo avec hiérarchie validée (N° discret + lieu en grand + dates)

## [2.35] - 2026-12-22

### Fixed
- Titre héro = photo du WES (img réelle) + agenda affiche les vraies dates (retour Tom titres/dates)

Deux vrais correctifs, vérifiés dans le DOM émulateur :
1. TITLE : le CSS .hero posait un gradient d'accent qui remplaçait la photo (background:url dans
   un div), donc le grand titre affichait une couleur unie. Fix : heroWithPhoto utilise un <img>
   object-fit:cover réel + h.style.background=none → la photo du WES s'affiche enfin.
2. DATES AGENDA : le WES est bien re-daté cette semaine (startEpochDay), mais dayHeader affichait
   « Jour 1 · N activités » sans date → Tom ne voyait pas que c'était cette semaine. Fix :
   dayHeader affiche fmtDateLong(startEpochDay+(d-1)) dans En cours ET Préparer.
Bundle → bump APK (asset embarqué).

## [2.34] - 2026-12-22

### Fixed
- Titre héro porte la vraie photo du WES (plus de selfie figé)

Retour Tom : « le grand titre en haut doit porter la photo du WES » + collapse au scroll.
Le hero char géait TOUJOURS skill_amb_selfie.jpg figé (data-fixed) — jamais la photo du WES.
Fix : applyAmbientWes charge désormais la photo du WES courant depuis AMBIENT_DEMO
(skill_amb_verdon.jpg pour #20…) avec fondu doux. Le sticky+mini collapse (déjà en place) garde
la photo repliable en bandeau fin au scroll. Bundle-only mais embarqué → bump APK.

## [2.33] - 2026-12-22

### Fixed
- Vraie cause « vieux bouton WES / titres inchangés » : resolveIndex chargeait web-current obsolète

Tom voit (v2.31-32) les dépenses prep (onOpen ok) MAIS le vieux bouton « WES » et titres anciens
→ preuve que le shell servait l'ANCIEN bundle téléchargé (files/web-current) au lieu de l'asset
embarqué. Cause : resolveIndex basculait sur web-current quand son numéro de version dépassait
l'asset — or le bundle téléchargé persiste entre réinstallations et peut porter un numéro plus
élevé sans être plus récent. DÉCISION DÉFINITIVE : resolveIndex sert TOUJOURS l'asset embarqué
(buildé avec l'APK, donc toujours le bon). L'auto-update écrit toujours web-current (releases
futures) mais ne remplace plus le rendu shell sans validation.

## [2.32] - 2026-12-22

### Fixed
- onOpen garantit tout le contenu du WES actif à chaque ouverture (bouton Rendre visible enfin visible)

Feedback Tom : « je vois le 2.31 (repère top bar) mais pas les changements, dont le bouton Rendre
visible ». Le repère top bar prouve que le bundle à jour est chargé. DONC le souci = la BASE : les
dépenses de préparation (bouton) / activités re-datées n'existaient pas, car backfillDemoPreparation
ne tournait que sur onCreate (base neuve) ou onUpgrade — un téléphone réinstallé par-dessus garde
la base et ne les avait jamais reçues.
Fix : SouvenirDbHelper.onOpen exécute DÉSORMAIS backfillDemoPreparation + backfillDemoAgenda +
backfillDemoActiveTest à CHAQUE ouverture (replay-safe / idempotent). Le WES actif a toujours : 5
prérequis, 2 dépenses prep (→ bouton « Rendre visible »), agenda daté this-week.

## [2.31] - 2026-12-22

### Fixed
- WebShell : cache WebView forcé à NO_CACHE + repère de version visible en top bar

Tom confirme « aucun changement » même en 2.29/2.30 en ouvrant Réglages → Tester le shell.
- La WebView pouvait servir l'ancienne page depuis son cache (même URL file://) malgré APK à jour.
  Fix : setCacheMode(LOAD_NO_CACHE) + web.clearCache(true)/clearHistory() au démarrage.
- Repère de diagnostic : top bar affiche « APK x · web asset|ver » (pont bil.getWebBundleVersion)
  pour savoir à l'œil quelle version du bundle est réellement chargée.
Bundle : affichage version. Natif : WebShellActivity + AndroidBridge → bump APK.

## [2.30] - 2026-12-22

### Fixed
- L'asset embarqué prime sur le vieux bundle téléchargé (fix « aucun changement en v2.29 »)

Feedback Tom : « aucun changement alors que je suis en 2.29 ». Cause racine :
resolveIndex privilégiait fichiers/web-current (bundle téléchargé par un update JS antérieur)
DÈS qu'il existait — mais réinstaller l'APK ne vide pas ce dossier → le shell continuait de servir
l'ANCIEN bundle, invisible malgré l'APK mis à jour.
Fix natif : web-current n'est chargé QUE si sa version installée est strictement supérieure à
l'asset embarqué (EMBEDDED_WEB_VERSION synchro au bundle). Sinon on charge l'asset embarqué
(toujours à jour car bumpé avec l'APK). Fini le décalage APK↔bundle après réinstallation.

## [2.29] - 2026-12-22

### Changed
- Nouvelle version complète : héro collapsing, compte à rebours, bouton Rendre visible, filtres cloisonnés (v2.29)

Regroupe TOUS les correctifs bundle+natif des retours Tom dans UNE version sur laquelle publier
proprement (les précédents étaient éparpillés sur v2.28 non-bumpée → pas de signal d'update).
- Bundle : héro sticky collapse au scroll, compte à rebours sous le titre (#heroCd), bouton
  « → Rendre visible » (au lieu de « → WES »), filtres disjoints En cours/Préparer.
- Natif : onOpen re-date le WES actif sur cette semaine (today-1→today+3) à chaque ouverture.

## [2.28] - 2026-12-22

### Fixed
- Re-date dynamique du WES actif à chaque ouverture + libellé bouton dépense

Retour Tom : les activités restaient à Mai 2026 (seed statique) → ça plantait / doublons.
Cause : le jeu de test daté par migration ponctuelle seulement ; un téléphone déjà migré gardait
les dates seed. Fix :
- SouvenirDbHelper.onOpen : re-backfill backfillDemoActiveTest à CHAQUE ouverture → le WES
  actif est tjs centré sur today-1..today+3, activités re-datées/révélées (passées→En cours).
- Filtres disjoints déjà en place (En cours = révélée OU passée; Préparer = non-révélée ET pas
  passée) → plus de doublon dès que les dates sont bonnes.
- Bouton dépense « → WES » → « → Rendre visible » (retour Tom).

## [2.27] - 2026-12-22

### Changed
- Jeu de test corrigé : WES actif centré sur aujourd'hui (v20)

v19 avait daté le WES samedi→mardi (tout futur, aucun test possible). La correction a été
extraite dans backfillDemoActiveTest et replacée en migration v19->v20 (DB_VERSION 20) pour que
les bases déjà à 19 soient re-migrées + seed carte blanche. WES actif = today-1 → today+3 avec
activités aux jours réels : passées → révélées d'office (En cours), à venir → à planifier.

## [2.26] - 2026-12-22

### Changed
- Header WES actif / compte à rebours / rien + jeu de test cette semaine

Retour Tom :
- Header en haut : soit le WES actif, soit un compte à rebours vers le prochain WES, soit rien
  (rien de prévu). applyAmbientWes : isCurrent → En cours ; WES planifié futur → « Prochain WES
  #N · Départ dans X jours ».
- Auto-révélation : une activité dont la date est dépassée se révèle automatiquement ET disparaît
  de la fenêtre Préparer (filtres disjoints : En cours = transférée OU passée ; Préparer = non
  transférée ET pas encore passée). Aucun doublon.
- Jeu de test : migration DB v18->v19 date le WES actif sur CETTE SEMAINE (samedi→mardi) et
  s'assure d'un agenda de 5 jours d'activités réalistes pendant ce WES (passées → En cours,
  à venir → Préparer). Replay-safe.

## [2.25] - 2026-12-22

### Changed
- Cloisonnement strict Préparer/En cours + dépenses & activités de préparation

Retour Tom : activités en double sur les 2 onglets + aucune action sur la fenêtre à planifier
+ aucune dépense de préparation.
Cause : les 2 onglets pointent le même WES actif ; le filtre En cours par « date passée »
affichait tout partout, et le backfill de préparation ciblait le futur WES supprimé (→ rien).
Fix (cloisonnement strict par statut, pas par date) :
- En cours (renderCurrent) : ne montre QUE activités TRANSFÉRÉES (isRevealed=1). Plus de doublon.
- Préparer (renderPrepare) : ne montre QUE activités « à planifier » (isRevealed=0), bouton
  « → Transférer » (revealActivity) qui la déplace (refreshActive → disparaît de Préparer).
- addActivity démarre isRevealed=false (« à planifier ») — un organisateur la transfère ensuite.
- Dépenses : getTricount exclut les prep=1 (En cours ne compte que les transférées) ; celles
  prep=1 vivent en Préparer (getPrepExpenses) avec « → WES » (mergePrepExpense).
- backfillDemoPreparation réorienté vers le WES ACTIF + relancé en migration v17->v18 : la
  fenêtre Préparer du WES actif a enfin des prérequis, dépenses prep et activités à planifier.

## [2.24] - 2026-12-22

### Changed
- Statut « à planifier / transférée » sur l'agenda du WES actif

Retour Tom : sur le WES actif, quelques éléments doivent rester au statut « à planifier »
(non encore transférés dans En cours).
- natif: db.revealActivity(id, revealed) -> flip is_revealed (masque/affiche l'activité en En cours).
- bundle: renderPrepare affiche chaque activité avec un badge statut + bouton « → Transférer /
  ✓ Transférée » (reveal). En En cours, le dévoilement progressif garde masquées les activités
  non révélées à date non passée (déjà en place). Semantique : Transfert = organiser les révèle.

## [2.23] - 2026-12-22

### Changed
- Un seul WES actif partagé entre « En cours » et « Préparer » + dévoilement progressif

Retour Tom (important) :
- Avant : « En cours » montrait le WES #20 et « Préparer » un WES #21 fabriqué séparément — alors
  que ça doit être LE MÊME WES.
- Désormais un seul WES actif (is_current). upcomingWesId() retourne le WES actif au lieu d'un
  futur séparé ; la migration DB v16->v17 supprime l'édition « Week-end cocooning d'automne »
  fabriquée et ses dépendances (activities/prereqs/expenses/photos/stories).
- « En cours » = dévoilement progressif (ne jamais gâcher la surprise) : une activité n'est montrée
  que si sa DATE EST DÉJÀ PASSÉE (plus de spoil) ou si elle est marquée « révélée/voulue »
  (isRevealed). getActivities expose isSurprise/isRevealed en JSON. Les organisateurs voient tout
  via « Préparer ».

## [2.22] - 2026-12-22

### Fixed
- Agenda enfin rempli même sur install existante (retour Tom « c'est encore vide »)

Cause : l'agenda ne se seedait que dans onCreate (base neuve). Une réinstallation par-dessus ne
retouche pas la base SQLite persistante → les blocs d'agenda des v2.20/v2.21 n'y arrivaient jamais.
Fix (natif) : DB_VERSION 15->16 + backfillDemoAgenda exécuté dans onUpgrade (replay-safe, remplit
5 activités au WES courant et 3 aux autres s'ils sont vides). Ainsi une simple réinstallation APK
déclenche l'upgrade de schéma et régénère l'agenda.

## [2.21] - 2026-12-22

### Changed
- Agenda généré pour tous les WES + nettoyage carte & réglages

Retours Tom :
- Carte : boutons zoom/reset (+/−/⟳, 2 blocs doublonnés) supprimés — inutiles, zoom via gestes
  tactiles + contrôle natif Leaflet.
- Réglages/Guide : overlay passait SOUS la top bar (z:12 vs 15, top:56px vs top bar v3 plus haute)
  → le header (bouton Fermer) était recouvert et difficile à presser. Fix : overlay top=+78px,
  z-index:16 (au-dessus de la top bar), border-top, ov-head padding.
- Agenda : chaque WES passé (1-19) reçoit 3 activités type générées (accueil/visite/specialite,
  rando-velo, dîner/soirée) si vide — en plus des 13 de #20 et 8 planifiées de #21.
Seed + bundle → bump APK + web.

## [2.20] - 2026-12-22

### Changed
- Contenu de démo enrichi pour le WES en cours et celui à préparer

- WES #20 en cours (Gorges du Verdon) : les 13 activités seedées étaient sans wes_id (retombaient
  sur 0) → jamais affichées en En cours. Corrigé : cv.put wes_id=wesIds[19].
- + 4 anecdotes (stories) du Verdon (Arthur/Léa/Camille/Maxime).
- WES #21 planifié (Annecy, fenêtre Préparer) : + agenda planifié de 8 activités (fondue, vélo lac,
  col de la Forclaz, dîner surprise…), en plus des prérequis + coûts déjà présents.
Seed → natif → bump APK.

## [2.19] - 2026-12-22

### Fixed
- Carte : Leaflet ne s'affichait plus — activé l'accès https depuis file:// (WebShellActivity setAllowUniversalAccessFromFileURLs) + repli canvas garanti côté bundle

Symptôme Tom « la carte ne s'affiche plus » : Leaflet initialisé mais une page file:// Android ne
charge pas les tuiles https par défaut (setAllowUniversalAccessFromFileURLs=false) → Leaflet vide,
et le canvas était masqué → plus rien.
- natif: setAllowUniversalAccessFromFileURLs(true)+setAllowFileAccessFromFileURLs(true) (WebView
  du shell sert notre bundle, pas un site tiers).
- bundle (web_v38.x): Leaflet essayé par-dessus le canvas, mais canvas RESTE la base sûre — on ne
  masque le canvas que si une tuile charge réellement (events load/tileload) ; sinon retire
  Leaflet après 3s → repli canvas offline. (Ne cache plus le canvas d'emblée.)
Le canvas reste la base ; si tuiles OSM chargent, Leaflet prend la main.

## [2.18] - 2026-12-22

### Changed
- Versioning web par incréments de 0.1 (comme l'APK) : webVersion passe de int à double partout (BundleManifest/GitHubBundleSource/BundleUpdater/WebShellActivity), zip web_v38.1.zip etc, compteur script publié en dixièmes. Affichage des titres En cours/Préparer : photo du WES en fond (heroWithPhoto, cover + voile).

## [2.17] - 2026-12-22

### Fixed
- Galerie : les 24 photos de démo (asset:// embarquées) s'affichent réellement — getMediaThumb décode les assets via getAssets().open() en plus des fichiers disque.

## [2.16] - 2026-12-22

### Fixed
- Retours Tom : suppression prérequis fiable (dialog au lieu de confirm JS), fenêtre Sondages cachée une fois tout voté (nav dynamique), création sondage depuis Réglages, carte refondue (select WES + fiche stats/photo/objet aléatoire + toggle monde), bouton Retour Android ferme les overlays Réglages/Aide, seed laisse un sondage non voté pour Arthur.

## [2.15] - 2026-12-22

### Added
- App-shell : top bar (haut d'écran), Guide d'utilisation et Réglages portés en web — thème/langue/identité pilotables depuis le shell via ponts natifs (getThemeMode/setThemeMode/getLanguage/setLanguage/setPhoneOwnerName).

## [2.14] - 2026-12-22

### Added
- App-shell : sous-fenêtres Souvenirs Musiques (lecture audio native MediaPlayer, liens, anecdotes) & Galerie (grille photos/vidéos, vignettes) — ponts getSongs/getMediaList/getMediaThumb/deleteSong/deleteMediaItem/setSongNote + AndroidBridge.playAudio/stopAudio/getAudioState.

## [2.13] - 2026-12-22

### Added
- App-shell : carte Canvas vectorielle complète (pinch, double-tap, carrousel WES, + destination) — ponts getMedia/addWesEdition.

## [2.12] - 2026-12-22

### Fixed
- App-shell : carte vectorielle Canvas interactive (parité FranceMapView native) — le pont natif getWorldMap expose les données offline de la carte ; pan/zoom/pins depuis le bundle web.

## [2.11] - 2026-12-22

### Added
- Réglages : bouton « 🔄 Forcer l'update du webshell » (vérifie/télécharge le bundle web immédiatement). Le thème sombre du webshell suit désormais les Réglages (Auto/Clair/Sombre) via le pont natif.

## [2.10] - 2026-12-22

### Fixed
- App-shell : corrige l'écran vide 'juste Connecté' — le shell n'écrase plus le bundle web par une injection JS obsolète ; l'interface (WES courant + dépenses) s'affiche enfin.

## [2.9] - 2026-12-22

### Fixed
- App-shell : l'update par bundle web fonctionne réellement (corrige le 415 HTTPS des appels GitHub → le shell télécharge et installe le bundle chiffré sans réinstaller l'APK). À partir de cette version, les futures mises à jour du webshell passent par le bundle.

## [2.8] - 2026-12-22

### Added
- (app-shell Jalon 2) **Pont DB** : le bundle web lit les données réelles (WES, activités, dépenses, participants) via le pont natif JS.
- (app-shell Jalon 2) **File de synchro offline** : les modifications faites hors-ligne sont mises en file « en attente » (`pending_actions`) puis téléversées automatiquement au retour du réseau (design lecture + synchro à la connexion). Migration v15.
- Carte de démonstration « Synchro offline » dans le shell Web.

## [2.7] - 2026-12-22

### Added
- Premier jalon « app-shell WebView » (PoC) : une `WebShellActivity` charge un bundle web HTML/JS local, mise à jour par **bundle chiffré AES-GCM** téléchargé depuis GitHub — sans réinstallation d'APK (la clé vit dans l'AndroidKeyStore, le code est illisible depuis la source publique). Accessible via **Réglages → Mises à jour (GitHub) → « 🧪 Tester le shell Web »**.
- Côté build : flag `--debug` pour produire un APK debuggable (QA émulateur, jamais publié).

### Fixed
- (poC shell) résolution du bundle : préfère la version mise à jour dans `files/web/`, sinon les assets embarqués — offline-safe.

## [2.6] - 2026-12-22

### Added
- Ajout d'activité depuis la fenêtre En cours ; suppression de sondage réservée aux créateurs ; les coûts partagent les catégories de l'agenda

## [2.5] - 2026-12-22

### Added
- Fenêtre « En cours » (option A) : tout-en-un en scroll pour le WES actif — bandeau WES + plage de dates, Calendrier du WES (activités par jour), Tricount & consommé (total + soldes individuels + ajout de dépense), Ajouter du contenu (photos en masse / anecdote / musique) qui alimentera la fenêtre Souvenirs après archivage (nouvelle table stories, migration v14)
- Prérequis : rappel programmé J-1/J-2/J-3/J-7 avant la date limite (migration v13), affiché « 🔔 J-n » — accroche des futures notifications

### Fixed
- La liste des WES de l'écran En cours/Préparer ne montre plus que les WES dont l'utilisateur actif est organisateur (les autres étaient tous affichés)
- Bouton de fin de préparation renommé « Préparation terminée — tout rendre visible »

## [2.4] - 2026-12-22

### Added
- Cycle de vie du WES : bouton « Passer en cours » (fenêtre Préparer) qui démarre le WES et pousse son contenu dans En cours, et bouton « WES terminé — archiver » (fenêtre En cours) qui archive dans les souvenirs ; correction : la fenêtre En cours s'affiche à nouveau correctement après la fenêtre Préparer

## [2.3] - 2026-12-22

### Fixed
- L'identité de vote vient désormais uniquement des Réglages (suppression du sélecteur dans les Sondages) ; le propriétaire du téléphone est considéré comme l'organisateur du WES à venir, donc la fenêtre Préparer s'affiche pour lui

## [2.2] - 2026-12-22

### Fixed
- La barre des fenêtres se recalculée immédiatement quand on change de user actif — la fenêtre Préparer apparaît/disparaît selon l'organisateur, sans redémarrer

## [2.1] - 2026-12-22

### Added
- Fenêtre Préparer (organisation d'un WES à venir) : prérequis avec date limite, agenda des activités par jour, dépenses de préparation avec fusion vers le Tricount ; bandeau date de début / compte à rebours

## [2.0] - 2026-12-22

### Added
- Refonte des fenêtres orientées usage : 5 fenêtres (Sondages, En cours, Préparer, Carte, Souvenirs), barre du bas dynamique, compte à rebours sticky pour les non-organisateurs

## [1.0] - 2026-12-22

### Added
- **Planning refactor — calendrier maître** : le Planning s'ouvre désormais sur un calendrier mensuel global (mois navigables ‹ ›) qui agrège les WES datés, les dates de sondage et les séjours en cours grâce à des points colorés (gris = passé, vert = sondage, bleu = validé/en cours, orange = date en tête).
- **Grille calendrier « vraie »** : rectangle 6×7 = 42 jours rendu avec `java.time` (bissextiles, durées de mois correctes, lundi en 1ᵉʳᵉ colonne), les jours des mois voisins étant grisés pour fermer la grille.
- **Sondages fusionnés dans le Planning** : le FAB ＋ crée un WES en planification et ouvre directement un nouveau sondage de dates (plages début → fin via sélecteur); la plage gagnante s'illustre en tête et colore le calendrier.
- **Panneau détail** : toucher un jour révèle le programme du séjour (chips Jour 1…5 + activités), la carte du sondage ou la planification en cours.
- **Navigation 5 onglets** : 📍 Souvenirs (carte) · 🎧 Musique · 🖼️ Galerie · € Budget · 📅 Planning (Galerie/Musique promues au rang d'onglets).

### Changed
- Colonnes dates structurées (`start/end_epoch_day`) sur `wes_editions`/`poll_options` et `wes_id` sur `activities` (migration v9), avec **pré-remplissage démo** du calendrier (WES courant daté, sondages posés, futur WES planifié).
- Refactors < 800 lignes : `PlanningCalendarView`, `PlanningDetailView`, `PlanningPollDialog`, `PlanningRepository`, et extraction de panneaux dans `SouvenirsView`.
- Guide d'utilisation (in-app) mis à jour pour la nav 5 onglets et le calendrier maître.

## [0.21] - 2026-12-21

### Changed
- Mark newer GitHub releases with NEW badge in version history, drop separate releases card

## [0.20] - 2026-12-21

### Changed
- Moved the Update Settings card above the release changelogs in the Updates & Changelog screen so configuration stays reachable instead of being buried under a long history.
- Rendered the embedded version history as collapsible sections: each version number + release date stays visible, with category/bullet details hidden until the header is tapped.
- Raised the minimum supported Android API level from 24 to 32.
- Fixed a startup crash on API 30+ (null WindowInsetsController) by calling `ThemeManager.configureSystemBars()` after `setContentView()` in the Updates, Settings and User Guide screens.

## [0.19] - 2026-12-21

### Added
- Added a real-time, accent-insensitive Music search bar beside the Filter button in SouvenirsView (matching title, artist, anecdote, WES location/number, and streaming platform as you type without losing focus).

## [0.18] - 2026-12-21

### Fixed
- Fixed a startup crash on some devices/emulators (API 30+) where `ThemeManager.configureSystemBars()` was called before the window content was set, so `getWindowInsetsController()` returned null. The system bar configuration now runs right after `setContentView()`.


### Added
- Added a first-launch welcome dialog (`Bienvenue / Welcome`) greeting the user on open of the app with a short tour of the offline features, fully localised in French and English and shown once via SharedPreferences.

## [0.17] - 2026-12-21

### Changed
- Refactored Add actions across Map, Music, and Photos & Videos into a Material Floating Action Button (ic_add.xml) anchored at bottom-right, with an animated Photo/Video speed-dial menu for the Gallery.

## [0.16] - 2026-12-21

### Changed
- Refactored Photos & Videos gallery filters to match Music: replaced the horizontal WES chip strip with the Filter icon button, active-filter pills, and a dedicated Gallery Filter modal (WES trip + Photos/Videos type).


### Changed
- Refactored Music tab filters: replaced the two horizontal filter strips with a Filter icon button (ic_filter.xml) and active-count badge opening a dedicated Filter modal for WES edition and music kind, plus 1-tap removable active filter pills.

## [0.15] - 2026-12-21

### Added
- Added demo YouTube streaming tracks (Bohemian Rhapsody & Dernière Danse) in SeedData and Server seed with automatic SQLite v7->v8 backfill so all 4 supported streaming platforms (Spotify, Deezer, Apple Music, YouTube) appear in demo mode.


### Changed
- Moved the + Lieu button from above the map into a compact + icon button in the top app bar beside Sync, Help, and Settings, giving the map more vertical room.


### Changed
- Removed the redundant Carte du monde checkbox above the map; the offline map now opens focused on France while seamlessly allowing free zoom-out and panning across the entire world.


### Changed
- Replaced the Add Music Link search button with a spinning Refresh icon button and added a 1-tap Clipboard Paste icon button (ic_paste.xml) that pastes copied links and triggers online metadata fetch.


### Added
- Added in-app French / English language switcher with vector country flags in Settings, English XML string resources, LocaleHelper, and full FR/EN localization across all tabs, dialogs, notifications, user guide, and auto-updater.

## [0.14] - 2026-12-21

### Changed
- Renamed the Streaming mode chip to Lien in the Add/Edit Music dialog so all three mode buttons stay on a single line.


### Changed
- Moved the Choose Audio File button inside the File mode section of the Add/Edit Music dialog so it only appears when Fichier is selected.


### Changed
- Renamed the Android application display name to Weekend Surprise across the launcher, share sheet, top app bar, settings, user guide, notifications, and update dialogs (keeping package com.wesapp for seamless upgrades).


### Added
- Added first-class YouTube & YouTube Music streaming link support (youtube.com, youtu.be, m.youtube.com, music.youtube.com, Shorts) with brand badges/red accents, cross-URL duplicate detection, Share-to-Souvenir parsing, and automatic title/artist fetching via YouTube oEmbed.

## [0.13] - 2026-12-21

### Fixed
- Fixed Spotify artist/author extraction by adding language-independent /embed/ JSON parsing, music:musician_description meta tags, French Spotify <title> support, plus YouTube Music oEmbed and global Apple Music lookup fallback.


### Fixed
- Updated UpdateActivity URL placeholder hint and added automatic SharedPreferences migration from legacy fiascototal/WesApp to WeekendSurprise/AndroidAppRelease.


### Fixed
- Replaced random Picsum placeholder gallery images with 24 authentic Wikimedia Commons / Wikipedia photographs matching every exact French WES destination (Verdon, Dune du Pilat, Lyon, Mont-Saint-Michel, Strasbourg, Honfleur, Rocamadour, Bonifacio, Fort Boyard, Chamonix, Raclette, En-Vau, Etretat, Carcassonne, Biarritz, Colmar, Annecy, etc.).


### Added
- Added 1-tap online title/artist lookup button ('Auto') for Spotify/Deezer/Apple Music links via MusicMetadataFetcher, Android Share-to-Souvenir (ACTION_SEND text/plain) pre-filling the Add Song dialog directly from music apps, and duplicate-song confirmation dialog showing existing WES number, title, and artist.

## [0.12] - 2026-12-21

### Added
- Bundled 4 free offline MP3 music samples (demo_music_01.mp3..demo_music_04.mp3, SoundHelix) in demo mode with zero-copy AssetFileDescriptor playback in MusicPlayerView, SQLite v7 backfill for existing demo installs, and MP3 header integrity test.


### Added
- Upgraded offline Map view with 176-country Natural Earth world_map.json + high-detail France, free panning & zoom (+ / - / 1x + pinch), 'Carte du monde' checkbox for international WES trips, removed dashed connecting lines between WES pins, and replaced the bottom chip strip with a full-width swipeable WES card carousel showing peeking left/right card borders.

## [0.11] - 2026-12-21

### Changed
- Moved local & synced photo, video, and music storage out of app-private storage into Android public USB-accessible MediaStore folders (<Pictures|Movies|Music>/WES_Media/wes_#<number>_<name>/<person>/<photo|video|music>/) via MediaStorageHelper, with SQLite v6 uploaded_by tracking and path sanitization unit tests.

## [0.10] - 2026-12-21

### Added
- Added 24 real bundled offline demo photographs across WES #1 to #20 in the Photo Gallery (loaded via asset:// with an 8 MB LruCache thumbnail cache, automatic SQLite v4->v5 upgrade, and JPEG asset integrity test).


### Added
- Upgraded Music tab with docked audio player (equalizer visualizer, album art, seekbar, -10s/+10s, prev/next, repeat) for local & remote audio files, auto-detected Spotify/Deezer/Apple Music streaming links, pure souvenir mentions, editable anecdotes on every track, SQLite v4 + server sync support, and unit/API tests.

## [0.9] - 2026-12-21

### Added
- Added comprehensive automated unit and integration test suites under android/tests/ (30 host-JVM cases) and server/tests/ (27 isolated API/unit cases), plus unified cross-platform scripts/run_tests.py.

## [0.8] - 2026-12-20

### Changed
- Replaced the redundant 'Dépôt' button in Settings with a quick refresh icon button that checks GitHub for updates immediately.


### Added
- Created root release/ directory storing all generated versioned APKs as wes_app_v<version>.apk (e.g., release/wes_app_v0.8.2.apk).


### Fixed
- Declared ACCESS_LOCAL_NETWORK in AndroidManifest.xml and added an explicit Network permission warning banner + 1-tap App Permissions shortcut in Settings for GrapheneOS and Android 16/17 devices.


### Changed
- Replaced Windows-only PowerShell scripts with cross-platform Python 3 scripts (build.py, deploy.py, test.py, start_server.py, backup_server.py, bump_version.py, clean.py) supporting Linux, macOS, and Windows; moved all machine-specific paths to gitignored local.ini (with local.ini.example template) and added full multi-OS build setup docs.

## [0.7] - 2026-12-20

### Changed
- Updated auto-update check frequency presets to 5 min / 60 min / 1 jour / 1 sem. (supporting up to 30 days custom) with formatted French interval labels.


### Added
- Added 'Paramètres de mise à jour' settings section at the bottom of the Update & Changelog screen to configure the GitHub project URL, auto-update toggle, and check frequency (presets + custom minutes).


### Added
- Added interactive in-app User Guide ('GuideActivity') accessible from the '?' top-bar icon and Settings, featuring real annotated screenshots, numbered legends, fullscreen image zoom, and concrete WES examples (also embedded in doc/index.html).

## [0.6] - 2026-12-20

### Added
- Added GitHub Releases auto-update system: checks GitHub releases list automatically every 10 minutes (foreground & AlarmManager), alerts with a Toast + update prompt when a newer version is found, downloads & installs APKs via Android PackageInstaller, and provides a dedicated Update & Changelog screen.

## [0.5] - 2026-12-20

### Added
- Added master Friend Group & Phone Owner management in Settings ('Groupe d'amis'), plus customizable per-WES participant lists across Souvenirs, Budget (Tricount), and FastAPI sync.

## [0.4] - 2026-12-20

### Added
- Added dedicated 'Réseau serveur' section in Settings to configure remote server protocol (HTTP/HTTPS), IP/host, TCP port, USB local preset, and connection test.


### Added
- **Python + FastAPI backend server (`server/`)** managing friend accounts, media storage (**photos, videos, and music**), multi-device WES synchronization, and consistent zip backups:
  - `server/app/routers/auth.py` ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Â account registration, login, session verification, logout, and friend directory with salted PBKDF2-SHA256 password hashing and hashed bearer tokens.
  - `server/app/routers/media.py` ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Â chunked multipart uploads for `photo`, `video`, and `music` stored in `server/storage/{photos,videos,music}/`, plus HTTP `Range` (206) streaming for video and audio seeking.
  - `server/app/routers/sync.py` ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Â `/api/health`, `/api/sync/snapshot`, and offline-first `/api/sync/push` merge endpoints covering WES editions, participants, Tricount expenses, 5-day planning, date polls, and media metadata.
  - `server/app/routers/backup.py` ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Â hot SQLite backup (`sqlite3.Connection.backup()`) + stored media `.zip` archive creation under `server/backups/`.
  - Automated FastAPI test suite (`server/tests/test_api.py`).
- **PowerShell server scripts**: `scripts/start-server.ps1` (creates `server/.venv`, installs requirements, configures `adb reverse tcp:8000 tcp:8000`, and starts Uvicorn) and `scripts/backup-server.ps1`.
- **Android offline-first sync & video gallery**:
  - `net/ApiClient.java` and `net/SyncManager.java` for bidirectional sync (uploading local photos/videos/music, merging shared friend data, caching remote photos offline).
  - Upgraded **Photos & VidÃƒÆ’Ã‚Â©os** gallery in `SouvenirsView` with `+ VidÃƒÆ’Ã‚Â©o` import and native `VideoView` playback (offline files & server streaming).
  - Top-bar `ÃƒÂ¢Ã¢â‚¬Â Ã‚Â» Sync` button in `MainActivity` and **Compte & Serveur WES** panel in `SettingsActivity` (login, registration, server URL, connection test, sync, and remote backup).

## [0.3] - 2026-12-20

### Added
- Full offline **Souvenir (WES ÃƒÂ¢Ã¢â€šÂ¬Ã‚Â¢ Weekend Surprise)** French-language Android application backed by local SQLite (`souvenir_wes.db`) and pre-seeded with 20 WES editions across France.
- **Souvenirs module**:
  - Interactive 100% offline vector **Carte de France** (+ Corsica) with pinch-to-zoom, pan, double-tap reset, numbered pins `#1..#20`, destination details, and `+ Lieu` creation.
  - **Musiques** library filtered by WES edition with anecdote notes and offline local audio file import + built-in `MediaPlayer` playback.
  - **Galerie Photos** with offline local photo import (copied to app-private storage), souvenir memory cards, WES filter strip, and fullscreen viewer.
- **Budget (Tricount) module**: track who paid what and when, split expenses among chosen participants, view per-person net balances, compute minimal settlements (*Qui doit rembourser qui*), mark debts settled, and manage participants.
- **Planning (4ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Å“5 jours) module**: day-by-day schedule (`Jour 1` to `Jour 5`), **Mode Surprise** masking & reveal toggle, and offline local reminder notifications (`AlarmManager` + `NotificationChannel` + `POST_NOTIFICATIONS` permission handling).
- **Sondages (Prochains WES) module**: create upcoming WES date polls with multiple candidate date ranges, switch active voter offline, vote `Oui / Peut-ÃƒÆ’Ã‚Âªtre / Non`, and automatically highlight the winning date.
- **ParamÃƒÆ’Ã‚Â¨tres (`SettingsActivity`)**: dynamic **Auto / Clair / Sombre** theme switching, notification toggle & lead-time settings with test notification button, active voter profile, and demo data reset / clear controls.

### Changed
- Renamed launcher and UI branding to **Souvenir** (`WES ÃƒÂ¢Ã¢â€šÂ¬Ã‚Â¢ Weekend Surprise`) in French.
- Updated `scripts/test.ps1`, `README.md`, and `doc/index.html` for the full Souvenir architecture.

## [0.2] - 2026-12-20

### Added
- Root `VERSION` file as the single source of truth for application versioning (`MAJOR.MINOR.PATCH`).
- `CHANGELOG.md` to track release and version history.
- `scripts/bump-version.ps1` helper script to bump `patch`, `minor`, or `major` versions while keeping `VERSION`, `android/AndroidManifest.xml`, `doc/index.html`, and `CHANGELOG.md` in sync.

### Changed
- `scripts/common.ps1` and `scripts/build.ps1` automatically read `VERSION` and inject `--version-name` and a monotonic `--version-code` (`MAJOR*10000 + MINOR*100 + PATCH`) during `aapt2 link`.
- `scripts/test.ps1` verifies the running app logs the exact active version from `VERSION`.

## [0.1] - 2026-12-20

### Added
- Initial WesApp Git repository structure (`android/`, `scripts/`, `doc/`, `README.md`, `.gitignore`).
- Native Android Hello World application (`com.wesapp`) with adaptive Light/Dark themes and vector launcher icons.
- Gradle-free automation scripts (`scripts/`) targeting the local Android SDK toolchain.
- Interactive offline HTML developer documentation in `doc/`.
