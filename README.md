# Montoni ERP

Plateforme Montoni, reprise de la démo « Montoni Platform Demo » : seul le module **Opportunités** a été conservé (les comptes, pistes, propositions, projets, équipement, coûts, SEAO, tâches, temps, rapports et administration ont été retirés), puis les modules **Estimation** et **Configuration** ont été ajoutés.

## Module Opportunités

- **Pipeline** : tableau kanban par type d'affaire (appels d'offres / négociés), filtre par division et « les miennes », glisser-déposer d'une étape à l'autre.
- **Liste des opportunités** : recherche, tri, filtre « les miens ».
- **Fiche d'opportunité** : aperçu, liste de contrôle par étape, décision (Go/No-Go ou soumissionner), addendas (appels d'offres), estimations (versions), fichiers, historique.
- **Actions** : nouvelle opportunité, passage à l'étape suivante (liste de contrôle complète requise), consigner le résultat (gagné/perdu), démarrer le projet, marquer perdue.
- Visibilité par division selon l'utilisateur courant (menu utilisateur en bas à gauche), interface FR/EN.
- **Données** : deux opportunités seulement, celles des deux exports 5D du module Estimation (PRJ 25-0190 · Bâtiment et CCLV Phase 2 · Bâtiment 2A), toutes deux à l'étape Estimation du parcours négocié ; l'export correspondant apparaît dans l'onglet Estimation de chaque fiche. Pas de valeur ni de client saisis (tirets).

## Module Estimation

Visionneuse **BIM 5D fédérée** produite par l'outil pyRevit « Export 5D fédéré » (voir le guide du 11 décembre 2026) : maquette 3D, quantités par modèle / catégorie / type, sous-projets QA, exclusions, coupes, mesures, isolation, arêtes, scénarios partageables et extraction CSV.

- La vue Estimation occupe toute la page : le menu de gauche se replie et réapparaît quand la souris touche le bord gauche ; un sélecteur en haut change d'export ; le bouton « Ouvrir dans un onglet » ouvre la visionneuse seule.
- Dans la visionneuse, la flèche au bord droit de la vue 3D replie ou rouvre le panneau des quantités (choix mémorisé dans le navigateur).
- Chaque export est un fichier autonome dans `estimation/` (three.js et les données compressées sont embarqués) :
  - `estimation/PRJ_25-0190_BAT_R24.html` — Revit 2024, exporté le 2026-12-08, 2 modèles (MO, SITE), 1 188 éléments.
  - `estimation/CCLV_PH2_GP_FED_BAT_2A_R25.html` — Revit 2025, exporté le 2026-11-25, 7 modèles (AR, EL, PI, SITE, VE, ST, PL), 29 604 éléments.
- Les deux fichiers utilisent la version la plus récente du code de la visionneuse (bouton Arêtes, recadrage automatique de la profondeur) ; seules les données diffèrent.
- Habillage aux couleurs du module Opportunités (fond clair, accent bleu, police Geist) ; le thème sombre reste disponible par le bouton ☾. Le logo et l'icône Archi Aid ont été retirés.
- **Intrants 5D par opportunité** : dans la fiche d'une opportunité, onglet Estimation, le bouton « Importer 5D fédéré » rattache un export à l'opportunité ; la liste des intrants importés s'affiche au-dessus du tableau de bord, avec « Ouvrir » (dans Estimation) et « Retirer ».
- **Enregistrer ce scénario** : dans la visionneuse ouverte depuis le portail, ce bouton (à la place de « Enregistrer une copie avec ce scénario ») crée une version de relevé de quantités (material take-off) : réglages du scénario, éléments comptés, agrégats par modèle et catégorie, lignes CSV. Les versions (v1, v2…) apparaissent dans l'onglet Estimation de l'opportunité, avec « Ouvrir » (rouvre l'intrant avec le scénario appliqué), « CSV » et suppression. Ouverte seule, hors du portail, la visionneuse garde son bouton d'origine.
- **Importer un export** : le bouton « Importer 5D fédéré » de la vue Estimation ouvre un fichier `*_BIM5D.html` produit par pyRevit. Le fichier est habillé aux couleurs de l'ERP à la volée (sans mot de passe interne : le portail est déjà protégé) et conservé dans le navigateur (IndexedDB, comme les versions de relevé de quantités), donc disponible après rechargement sur le même poste, mais pas sur un autre poste ni pour un collègue. « Retirer » l'efface du navigateur.
- Pour rendre un export permanent et partagé : déposer le fichier `*_BIM5D.html` dans `estimation/` (habillé par le script de construction) et ajouter une entrée au tableau `EST_EXPORTS` d'`index.html`.

## Module Approvisionnement

Liste d'achats consolidée pour tous les projets : chaque ligne est un article (famille Revit : type) avec sa quantité principale, le nombre d'éléments et la répartition par projet.

- **Filtres** : un bouton « Projets » et un bouton « Catégories » ouvrent une liste à cocher (vide = tout). Une recherche filtre les articles ; les colonnes se trient en cliquant sur l'en-tête.
- **Source par projet** : la dernière version de relevé de quantités enregistrée depuis la visionneuse quand il y en a une (donc avec les sous-projets et exclusions du scénario), sinon l'export complet avec les réglages par défaut (sous-projets QA non comptés). Les puces sous les filtres indiquent la source utilisée pour chaque projet. Les exports importés dans le navigateur sont inclus.
- **Unité principale** : m² pour murs, planchers, plafonds, toits et panneaux de mur-rideau ; m pour tuyaux, conduits, chemins de câbles, meneaux et garde-corps ; m³ pour les fondations ; kg pour la charpente et les colonnes (sinon m ou nombre) ; nombre ailleurs. Les mêmes règles que la visionneuse.
- **Exporter CSV** : la liste filtrée (quantité, unité, nombre, longueur, surface, volume, poids, répartition par projet).
- Le décodage d'un export est fait une fois puis mis en cache dans le navigateur (IndexedDB `agg`), et refait quand l'export ou le relevé change.

## Module Configuration

Tableau kanban de suivi du développement : une colonne par module (Opportunités, Estimation, Approvisionnement), plus une colonne Bluebeam et une étiquette par fonctionnalité visible, regroupées par écran. Le cercle de chaque étiquette se coche et devient vert quand la fonctionnalité est développée dans l'outil ; les compteurs et barres de progression se mettent à jour. Les coches sont mémorisées dans le navigateur (clé `mtn-config`). La vue prend toute la page, comme Estimation : menu latéral caché, affiché au survol du bord gauche ou du bouton « Menu ». La liste des fonctionnalités est le tableau `FEATURES` d'`index.html`.

La colonne **Bluebeam** liste les fonctionnalités de Bluebeam Revu (balisage, métrés, documents, collaboration, 3D et plugiciels), toutes décochées : cocher celles que l'on veut prévoir dans l'outil. Rien n'y est développé pour l'instant et elle ne compte pas dans le total « développées ».

À l'ouverture, l'outil affiche la liste des opportunités.

## Accès et mot de passe

Le portail et les visionneuses demandent un mot de passe d'accès (communiqué séparément, jamais inscrit dans le dépôt : les pages n'en contiennent qu'une empreinte SHA-256 salée). Une fois saisi, il est mémorisé dans le navigateur ; « Verrouiller le portail » dans le menu de l'utilisateur le redemande.

Il s'agit d'un verrou côté navigateur destiné à écarter les visiteurs de passage : le dépôt étant public, ses fichiers restent téléchargeables depuis GitHub.

## Utilisation

Site : https://mayafadia20.github.io/montoni-erp/ (GitHub Pages, branche `main`).
Aucune dépendance ni serveur : ouvrir `index.html` dans un navigateur (les visionneuses se chargent aussi en `file://`).
Les données du module Opportunités sont fictives et vivent en mémoire (rechargées à chaque ouverture).
