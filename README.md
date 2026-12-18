# Montoni ERP

Plateforme Montoni, reprise de la démo « Montoni Platform Demo » : seul le module **Opportunités** a été conservé (les comptes, pistes, propositions, projets, équipement, coûts, SEAO, tâches, temps, rapports et administration ont été retirés), et un module **Estimation** a été ajouté.

## Module Opportunités

- **Pipeline** : tableau kanban par type d'affaire (appels d'offres / négociés), filtre par division et « les miennes », glisser-déposer d'une étape à l'autre.
- **Liste des opportunités** : recherche, tri, filtre « les miens ».
- **Fiche d'opportunité** : aperçu, liste de contrôle par étape, décision (Go/No-Go ou soumissionner), addendas (appels d'offres), estimations (versions), fichiers, historique.
- **Actions** : nouvelle opportunité, passage à l'étape suivante (liste de contrôle complète requise), consigner le résultat (gagné/perdu), démarrer le projet, marquer perdue.
- Visibilité par division selon l'utilisateur courant (menu utilisateur en bas à gauche), interface FR/EN.

## Module Estimation

Visionneuse **BIM 5D fédérée** produite par l'outil pyRevit « Export 5D fédéré » (voir le guide du 11 décembre 2026) : maquette 3D, quantités par modèle / catégorie / type, sous-projets QA, exclusions, coupes, mesures, isolation, arêtes, scénarios partageables et extraction CSV.

- La page `index.html` liste les exports disponibles et affiche la visionneuse choisie dans un cadre ; le bouton « Ouvrir dans un onglet » l'ouvre plein écran.
- Chaque export est un fichier autonome dans `estimation/` (three.js et les données compressées sont embarqués) :
  - `estimation/PRJ_25-0190_BAT_R24.html` — Revit 2024, exporté le 2026-12-08, 2 modèles (MO, SITE), 1 188 éléments.
  - `estimation/CCLV_PH2_GP_FED_BAT_2A_R25.html` — Revit 2025, exporté le 2026-11-25, 7 modèles (AR, EL, PI, SITE, VE, ST, PL), 29 604 éléments.
- Les deux fichiers utilisent la version la plus récente du code de la visionneuse (bouton Arêtes, recadrage automatique de la profondeur) ; seules les données diffèrent.
- Habillage aux couleurs du module Opportunités (fond clair, accent bleu, police Geist) ; le thème sombre reste disponible par le bouton ☾. Le logo et l'icône Archi Aid ont été retirés.
- Pour ajouter un export : déposer le fichier `*_BIM5D.html` dans `estimation/` et ajouter une entrée au tableau `EST_EXPORTS` d'`index.html`.

## Utilisation

Aucune dépendance ni serveur : ouvrir `index.html` dans un navigateur (les visionneuses se chargent aussi en `file://`).
Les données du module Opportunités sont fictives et vivent en mémoire (rechargées à chaque ouverture).
