# POC Grist — Les acteurs du réemploi pour une commande publique circulaire

Proof of concept pour la **mesure 6 du SPASER de l'État** (cible 6.2.7) : permettre aux acheteurs publics d'identifier les acteurs du réemploi en mesure de répondre à leurs marchés (art. 58 loi AGEC).

Ce dépôt contient les livrables du POC :

| Fichier | Rôle |
|---|---|
| `acteurs_reemploi_poc.csv` | Jeu de données (39 structures réelles SPARE, France) prêt à importer dans Grist |
| `widget_carto.html` | Widget carte custom Grist (Leaflet) avec filtres, liste et fiche structure |
| `referencement_template.csv` | Gabarit de la table `Referencement` (formulaire « Se référencer ») |
| `robots.txt` | `Disallow: /` pour les robots, servi à la racine Pages |

## Contenu du jeu de données (39 structures)

Le jeu de données est **circonscrit à la France** (métropole + DROM-COM) et aux **produits visés par l'article 58 de la loi AGEC**. Il ne contient que des **données réelles vérifiées** :

| Source | Lignes | Nature |
|---|---|---|
| `SPARE — vérifié 12/03/2026` | 39 | **Données réelles** (SIRET, adresses), matériel informatique / EEE ciblés achats publics |

> La colonne **`Source`** est conservée pour la traçabilité interne (mais n'est plus exposée comme filtre dans le widget).

### Évolution depuis la V1 (retours DAE)

- **Domaine « Réemploi d'emballages » retiré** (503 structures, internationales, hors périmètre art. 58). Il pourra être réintroduit *dans un second temps* pour élargir à des produits non visés par AGEC.
- **Périmètre France uniquement** (DROM-COM inclus), cohérent avec la démarche du réemploi.
- **Lignes de démo (champs synthétiques) retirées** : seules les 39 structures réelles vérifiées SPARE sont conservées.
- **Colonnes hors PRD supprimées** (issues de la carto emballages) : `Pays`, `Region_source`, `Type_acteur`, `Secteur`, `Offre`, `Type_emballage`, `Materiaux`, `Cible_client`.
- **`Domaine` recalculé en domaine d'activité multi-tag** (`Informatique`, `Mobilier`, `Électroménager`) dérivé des catégories de produits ; une structure sur plusieurs domaines porte plusieurs tags.
- **`Source` conservée pour la traçabilité interne** mais **n'est plus exposée comme filtre** dans le widget.

## ⚠️ Nature des données

Jeu **illustratif** pour le POC, à fiabiliser avant tout usage officiel :

- **SIRET** : **réels** pour les 39 lignes SPARE. À recouper avec SIRENE avant usage officiel.
- **Coordonnées** : géocodées automatiquement (geonamescache + table d'appoint). À vérifier sur la Base Adresse Nationale.
- Le fichier source des 39 structures reste celui transmis par **SPARE**. Dans ce CSV, les domaines présents sont `Informatique` et `Électroménager` (aucun `Mobilier`).

## Schéma des données

Colonnes alignées sur le §7.1 du PRD :

| Colonne | Type Grist conseillé | Valeurs |
|---|---|---|
| `Nom_structure` | Texte | — |
| `Statut_structure` | Choix | Secteur de l'insertion / de l'ESS / du handicap / Entreprise conventionnelle |
| `Domaine` | Liste de choix | Informatique / Mobilier / Électroménager (multi-tag, séparés par `;`) |
| `SIRET` | Texte | 14 chiffres |
| `Categorie_produits` | Liste de choix | catégories art. 58 (séparées par `;`). Dans le CSV actuel : `Matériel informatique et téléphonie`, `Matériel de reprographie et d'impression`, `Consommables d'impression`, `Gros électroménager` |
| `Activite_structure` | Liste de choix | Réparation / Reconditionnement / Nettoyage ou Lavage / Upcycling / Point de collecte / Distribution (`;`) |
| `Position_chaine` | Choix | Je collecte / Je répare / Je vends / Je collecte et je vends |
| `Adresse`, `Ville` | Texte | — |
| `Departement` | Choix | `NN - Nom` |
| `Zone_intervention` | Choix | Nationale / Régionale - … / Départementale - … |
| `Site_internet` | Texte | URL |
| `Presentation` | Texte | présentation succincte |
| `Certifications` | Liste de choix | reconnaissances : labels, certifications, distinctions (`;`) |
| `Latitude`, `Longitude` | Numérique | WGS84 |
| `Source` | Choix | `SPARE — vérifié 12/03/2026` — *traçabilité interne, non affichée comme filtre* |

> Les champs multi-valeurs utilisent `;` comme séparateur. À l'import, typez ces colonnes en **Liste de choix** dans Grist (Grist découpe automatiquement).

> Le tableau reprend le vocabulaire du PRD. Le CSV actuel n'utilise pas toutes ces valeurs : pas de `Je répare`, pas de `Secteur de l'insertion`, pas de `Nettoyage ou Lavage` ni d'`Upcycling`. `Zone_intervention` y est du texte libre (souvent « France… »), pas encore la liste `Nationale` / `Régionale - …` / `Départementale - …`.

## Import dans Grist

1. Créer un document → **Add New → Import from file** → `acteurs_reemploi_poc.csv`.
2. Vérifier le typage des colonnes (Choix / Liste de choix / Numérique comme ci-dessus).
3. Renommer la table `Acteurs` si besoin (les colId restent ceux des en-têtes).

## Ajouter le widget carte

Le widget lit la table active via l'API Grist (`grist.ready` + `grist.onRecords`).

1. Héberger `widget_carto.html` à une URL publique (ex. GitHub Pages de ce dépôt, ou un hébergement souverain). Tant que Pages sert `main`, la carte est à `https://planification-ecologique.github.io/achats-reemploi/widget_carto.html` (le CSV doit rester à côté du HTML).
2. Dans la vue Grist : **Add New → Add Widget to Page → Custom**.
3. **Sélectionner les données** : dans le panneau de droite, régler « SELECT DATA » sur la table `Acteurs` (sinon le widget ne reçoit aucune ligne → liste à 0).
4. Coller l'URL du widget dans « Custom URL », puis **autoriser l'accès « Read table »** quand Grist le demande.
5. La carte affiche les structures ; filtres, liste et fiche agissent côté widget.

> **Liste à 0 alors que la table est remplie ?** C'est presque toujours (a) la source de données du widget non réglée sur la table, ou (b) l'accès « Read table » non accordé. Le widget affiche un message de diagnostic explicite dans ces cas. La lecture des colonnes est tolérante (casse/accents) et gère les listes de choix Grist.

### Prévisualisation locale (sans Grist)

Ouvert hors Grist (en haut niveau, hors iframe), le widget retombe automatiquement sur le CSV servi à côté de lui :

```bash
python3 -m http.server 8000   # puis http://localhost:8000/widget_carto.html
```

### Prévisualisation en ligne (GitHub Pages + previews par PR)

Trois workflows publient le widget via la branche `gh-pages` (même logique que le dépôt [`barometre`](https://github.com/planification-ecologique/barometre/)) :

- `deploy-github-pages.yml` — **`main`** → publication prévue à la racine de `gh-pages` : `https://planification-ecologique.github.io/achats-reemploi/`
- `preview-github-pages.yml` — **chaque pull request** (à l'ouverture, à chaque push, à la réouverture) → preview isolée : `…/pr/<N>/`, avec un **commentaire unique mis à jour en place** (construction → URL prête / échec). Les previews ne touchent pas le site de production (`keep_files`).
- `cleanup-preview-github-pages.yml` — **fermeture/fusion de la PR** → suppression du dossier `pr/<N>/` et mise à jour du commentaire.

La preview sert le widget + le CSV, donc elle affiche les données du POC sans document Grist. Ces URL de preview (`/pr/<N>/`) et la racine « carte » ne fonctionnent que si Pages sert la branche `gh-pages`.

> **À activer une seule fois** : *Settings → Pages → Build and deployment → Source = « Deploy from a branch » → branche `gh-pages` / dossier `/ (root)`*. Le dépôt doit aussi autoriser le token en écriture : *Settings → Actions → General → Workflow permissions = « Read and write permissions »*.
>
> Tant que Pages sert `main` (Jekyll), la racine `https://planification-ecologique.github.io/achats-reemploi/` affiche ce README, pas la carte. La carte reste joignable à `…/widget_carto.html`.
>
> Les pages publiques portent `noindex, nofollow` : meta robots dans `widget_carto.html` (donc aussi dans `index.html` publié par les workflows) et, tant que Jekyll sert `main`, dans `_includes/head-custom.html`. `robots.txt` à la racine demande `Disallow: /`.

## Fonctionnalités du widget (couverture PRD §7)

- **En-tête** : titre « Les acteurs du réemploi pour une commande publique circulaire » et emplacement de **logo** (SVG provisoire à remplacer par le logo officiel).
- **Bouton de référencement** « Vous êtes un acteur du réemploi ? Se référencer » : ouvre le formulaire Grist déjà renseigné dans `QUESTIONNAIRE_URL` (`widget_carto.html`).
- **Carte** : fond **Plan IGN v2** (Géoplateforme) — raster, en français, souverain. Clustering des marqueurs et recentrage sur le **barycentre** des résultats.
- **Liste des acteurs** dans le panneau latéral, synchronisée avec les filtres ; un clic centre la carte sur la structure et ouvre sa fiche.
- **Filtres** : Nom, Domaine, Catégorie de produits, Position dans la chaîne du réemploi, Activité, Statut, Zone d'intervention, Département. *(Les filtres « Source » et « Pays » ont été retirés pour alléger l'interface.)*
- **Filtres rapides** : réduits à un seul rang de raccourcis (chips) sur le **Domaine**, en complément des filtres ci-dessus.
- **Fiche structure** au clic sur un marqueur ou un élément de la liste : présentation, puis **site internet juste après la description**, domaine(s), SIRET, catégories, activités, position dans la chaîne du réemploi, ville, département, zone d'intervention et **« Reconnaissances (labels, certifications, distinction) »**.
- Compteur de résultats + réinitialisation.

## Questionnaire de référencement (formulaire Grist natif)

Le bouton « Se référencer » renvoie vers un **formulaire Grist**, construit sur une **seconde table** du même document — pas besoin d'outil tiers, tout reste dans Grist (et souverain).

**Principe**

1. Créer une table `Referencement` (gabarit fourni : `referencement_template.csv`).
2. Dans Grist : **Add New → Add Page → Form** (ou **Add Widget → Form**) pointant sur cette table.
3. Publier le formulaire → Grist fournit une **URL publique partageable**. Chaque soumission crée une ligne dans `Referencement`.
4. Reporter cette URL dans le widget via la constante `QUESTIONNAIRE_URL` (`widget_carto.html`). Dans la version actuelle du widget, la constante vaut déjà `https://grist.numerique.gouv.fr/o/planification-ecologique/forms/dAVHtTwUb73qL4cgfQwTiy/15`.

**Modération avant publication sur la carte** — les soumissions publiques **n'apparaissent pas directement** sur la carte :

- La table `Referencement` porte une colonne `Statut_validation` (`À vérifier` / `Validé` / `Rejeté`, *non exposée dans le formulaire*).
- Un agent vérifie la fiche (SIRET via SIRENE, périmètre art. 58, doublons), géocode (Lat/Long) puis recopie les lignes `Validé` vers la table `Acteurs` (manuellement, ou via une formule/automatisation Grist).

**Champs du formulaire** (alignés sur la fiche de présentation) : `Nom_structure`, `SIRET`, `Statut_structure`, `Domaine`, `Categorie_produits`, `Activite_structure`, `Position_chaine`, `Adresse`, `Ville`, `Departement`, `Zone_intervention`, `Site_internet`, `Presentation`, `Certifications`, plus un bloc contact (`Contact_nom`, `Contact_email`, `Contact_telephone`). Le gabarit contient aussi `Statut_validation` et `Date_soumission`. Les têtes de réseau peuvent diffuser ce lien directement aux structures.

## Vues natives Grist (complément, sans code)

En plus du widget, on peut configurer côté Grist : une vue **Carte** native (colonnes Latitude/Longitude), une vue **Fiche** (Card) pour la présentation détaillée, et des **filtres de vue** sur les champs ci-dessus — utile comme repli si l'hébergement du widget custom n'est pas possible dans un environnement ministériel restreint.

## Points ouverts à confirmer avec la DAE

- **Questionnaire de référencement** : `QUESTIONNAIRE_URL` pointe déjà vers le formulaire publié. La procédure ci-dessus reste celle à suivre pour créer ou recréer la table et le formulaire dans un document Grist.
- **Logo** : fournir l'asset officiel pour remplacer le SVG provisoire.
