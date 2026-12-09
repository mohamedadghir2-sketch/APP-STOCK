# Stock Chaussures — application Android (Flutter + SQLite)
 
Gestion de stock de chaussures **partagée en temps réel** entre plusieurs
téléphones (Supabase), qui **continue de fonctionner hors ligne** : tout est
d'abord enregistré sur le téléphone puis synchronisé dès que le réseau revient.
 
## 1. Installation (5 minutes)
 
Prérequis : Flutter **3.22 ou plus récent** et Android Studio (SDK Android).
 
```bash
# 1. Se placer dans le dossier du projet
cd stock_chaussures
 
# 2. Générer les dossiers natifs Android (ios/, android/, etc.)
#    Le fichier android/app/src/main/AndroidManifest.xml fourni ici est
#    conservé : répondez « n » si Flutter propose de l'écraser, ou
#    recopiez-le après la commande.
flutter create . --project-name stock_chaussures --platforms android
 
# 3. Installer les dépendances
flutter pub get
 
# 4. Lancer sur un téléphone branché en USB (débogage activé)
flutter run
 
# 5. Générer l'APK d'installation
flutter build apk --release
# → build/app/outputs/flutter-apk/app-release.apk
```
 
Dans `android/app/build.gradle`, vérifiez `minSdkVersion 21` (requis par
`image_picker`). Avec Flutter récent, la valeur par défaut convient déjà.
 
## 2. Ce que fait l'application
 
| Fonctionnalité | Où |
|---|---|
| Ajouter / modifier / supprimer une chaussure | `screens/shoe_form_screen.dart`, `screens/shoe_detail_screen.dart` |
| Photo depuis l'appareil photo **ou** la galerie | `utils/photo_storage.dart` |
| Liste complète du stock | `screens/stock_view.dart` |
| Recherche libre (marque, modèle, couleur, pointure) | `data/database_helper.dart` → `fetchShoes` |
| Filtres cumulables + 6 tris | `widgets/filter_sheet.dart` |
| Quantité restante par modèle | badge `QuantityPill`, + / − sur la fiche |
| Valeur du stock et bénéfice potentiel | `widgets/summary_card.dart`, `screens/stats_view.dart` |
| Alerte stock faible / rupture | seuil `kLowStockThreshold` |
 
### Calculs
 
Pour chaque référence :
 
- **Valeur du stock** = prix d'achat × quantité
- **Vente potentielle** = prix de vente × quantité
- **Bénéfice potentiel** = (prix de vente − prix d'achat) × quantité
- **Taux de marge** = bénéfice ÷ prix d'achat × 100
 
Les totaux sont calculés directement en SQL (`SUM(quantity * purchase_price)`…),
donc instantanés même avec plusieurs milliers de références.
 
## 3. Structure du code
 
```
lib/
├─ main.dart                     Démarrage, thème, localisation fr_FR
├─ data/
│  └─ database_helper.dart       SQLite : schéma, CRUD, recherche, agrégats
├─ models/
│  ├─ shoe.dart                  Une référence + calculs financiers
│  ├─ shoe_filter.dart           Recherche, filtres, tri
│  └─ stock_summary.dart         Totaux du stock, stats par marque
├─ providers/
│  └─ shoe_provider.dart         État de l'écran (Provider / ChangeNotifier)
├─ screens/
│  ├─ root_screen.dart           Onglets Stock / Statistiques + bouton Ajouter
│  ├─ stock_view.dart            Liste, recherche, filtres actifs
│  ├─ stats_view.dart            Indicateurs, marques, réapprovisionnement
│  ├─ shoe_detail_screen.dart    Fiche produit, ajustement rapide, suppression
│  └─ shoe_form_screen.dart      Création / modification, aperçu des marges
├─ widgets/                      Carte produit, synthèse, filtres, photo, vide
├─ theme/app_theme.dart          Material 3, clair + sombre
└─ utils/                        Formats, constantes, stockage des photos
```
 
### Base de données
 
Table `shoes` (SQLite, fichier `stock_chaussures.db`) :
 
| Colonne | Type | Rôle |
|---|---|---|
| `id` | INTEGER PK | identifiant |
| `brand`, `model`, `color` | TEXT | marque, modèle, couleur |
| `size` | REAL | pointure (42 ou 42.5) |
| `quantity` | INTEGER | quantité restante |
| `purchase_price`, `sale_price` | REAL | prix d'achat / de vente |
| `photo` | TEXT | nom du fichier image |
| `note` | TEXT | note libre (facultatif) |
| `created_at`, `updated_at` | TEXT | dates ISO 8601 |
 
Index sur `brand`, `model`, `color` et `size` pour des filtres rapides.
 
Les photos ne sont pas stockées en base : le fichier est copié dans le dossier
privé de l'application (`.../app_flutter/photos/`) et seul son **nom** est
enregistré, ce qui évite les images cassées après une mise à jour.
 
Pour faire évoluer le schéma plus tard : incrémentez `_dbVersion` et complétez
`_onUpgrade` dans `database_helper.dart`.
 
## 4. Personnalisation rapide
 
| Envie | Fichier | Ligne |
|---|---|---|
| Changer la devise (DH, CHF, $…) | `utils/constants.dart` | `kCurrencySymbol` |
| Changer le seuil « stock faible » | `utils/constants.dart` | `kLowStockThreshold` |
| Changer la couleur de l'app | `theme/app_theme.dart` | `AppTheme.seed` |
| Ajouter des noms de couleurs reconnus (pastilles) | `utils/constants.dart` | `colorFromName` |
| Renommer l'application | `android/app/src/main/AndroidManifest.xml` | `android:label` |
 
## 5. Permissions Android
 
Le manifeste fourni déclare `CAMERA` et `READ_EXTERNAL_STORAGE`
(≤ Android 12). Sur Android 13+, la galerie passe par le sélecteur système :
aucune permission de stockage n'est demandée à l'utilisateur.
 
## 6. Traçabilité des mouvements (v2)
 
La quantité d'une référence **ne peut plus être saisie librement**. Elle est le
reflet du journal `movements` et ne bouge que par une entrée ou une sortie
déclarée :
 
- `shoes.quantity` n'est jamais écrite directement. `updateShoe` retire même la
  colonne de la requête de mise à jour.
- `recordMovement()` insère le mouvement **et** met à jour le stock dans une
  seule transaction SQLite. Une sortie supérieure au stock lève
  `InsufficientStockException` : aucune quantité négative n'est possible.
- Chaque mouvement conserve son motif, sa quantité, son prix unitaire, sa note,
  sa date et le **stock résultant** (`quantity_after`) : la piste d'audit est
  complète et un mouvement ne se modifie jamais, on en ajoute un.
- À la création d'une référence, la quantité de départ génère une entrée
  « stock initial ». Les fiches créées avec la v1 sont converties
  automatiquement lors de la migration v1 → v2.
 
Motifs disponibles :
 
| Entrées | Sorties |
|---|---|
| Achat, réassort, retour client, stock initial, correction d'inventaire (+) | Vente, retour fournisseur, perte ou vol, casse, correction d'inventaire (−) |
 
L'onglet **Mouvements** affiche le journal complet groupé par journée, filtrable
entrées / sorties, avec les ventes enregistrées (paires vendues, CA réalisé,
bénéfice réalisé, calculés depuis les mouvements de motif « vente »). La fiche
produit affiche les 12 derniers mouvements de la référence.
 
Réglages → « Vérifier les quantités » recalcule chaque stock depuis le journal
et signale les écarts (filet de sécurité).
 
## 7. Langues (FR / ES)
 
Réglages → Langue : Français ou Espagnol, appliqué immédiatement et mémorisé
dans la table `settings` de la base. Les montants et les dates suivent la langue
choisie.
 
Tout le texte vit dans `lib/l10n/strings.dart` (deux tables de 157 clés).
Pour ajouter une langue : dupliquez la table, ajoutez son code dans
`L.supportedLocales` et `SettingsProvider.supportedLanguages`.
 
## 8. Pistes d'évolution
 
- Export CSV du stock et sauvegarde du fichier `.db`
- Export CSV du journal des mouvements
- Scan de code-barres pour retrouver une référence
- Étiquettes de pointures multiples pour un même modèle (regroupement)
 
 
## 9. Synchronisation en ligne (v3 — Supabase)
 
Backend : projet Supabase `stock-chaussures` (plan gratuit). Le schéma est dans
`../supabase/schema.sql` (déjà appliqué).
 
- **Connexion** : e-mail + mot de passe, comptes créés par l'administrateur
  (Supabase → Authentication → Users). Un compte doit aussi figurer dans la
  table `members`, sinon il ne voit rien (l'app affiche « compte non autorisé »).
- **Hors ligne d'abord** : l'app lit/écrit toujours dans SQLite. `SyncService`
  envoie (fiches, photos, mouvements), reçoit, et réagit au temps réel.
- **Idempotence** : chaque fiche et chaque mouvement a un UUID créé sur le
  téléphone. Un envoi répété après une coupure n'est jamais compté deux fois.
- **Quantité** : jamais envoyée par l'app. Le serveur la calcule depuis les
  mouvements ; chaque téléphone affiche « quantité serveur + mouvements pas
  encore envoyés ».
- **Conflit** : deux sorties hors ligne de la dernière paire sont acceptées ;
  le stock passe en négatif et s'affiche « À régulariser ».
- **Suppression** : logique (`deleted_at`), l'historique est conservé.
- **Photos** : bucket privé `shoe-photos`, téléchargées sur les autres téléphones.
- **Pastille ☁** (barre du haut) : état de la synchro, un appui la relance.
- Le plan gratuit met le projet en pause après 7 jours sans activité.
 
Config : `lib/config/supabase_config.dart` (URL + clé publique « anon »).
 
