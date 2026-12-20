# Fichiers du projet de classification
Travail universitaire en binôme (L2 MIASHS, Université Paul-Valéry Montpellier 3).

- Rapport_classification_public.pdf : rapport original, version publique. Numéros étudiants et identité de la collaboratrice retirés; captures de données individuelles retirées par précaution.
- clustering_avis.ows : pipeline Orange Data Mining / Orange Text Mining. Ouvrir puis sélectionner avis_lits.csv dans File et stopwords.txt dans Preprocess Text. Reconstruire les regroupements et graphiques en exécutant les widgets.
- classification_services.ows : pipeline supervisé à rouvrir dans Orange. Dans File, sélectionner effectifs_pathologie_service.csv, sélectionner service comme variable cible et pathologie comme variable explicative. Le jeu public de démonstration conserve 95 lignes et les deux colonnes nécessaires à cette tâche, sans âge, sexe ou région. Il n'est pas le jeu à cinq variables exact du rapport; les scores peuvent différer.
- avis_lits.csv : corpus de 90 avis sans identifiant d'auteur, constitué pour le projet; provenance détaillée dans le rapport.
- stopwords.txt : liste personnalisée de mots vides.

Source déclarée pour les données médicales : https://www.data.gouv.fr/ (référence exacte non conservée dans le rapport). Les archives originales ne sont pas incluses. Les workflows ont été nettoyés de leurs chemins locaux et de certains paramètres mis en cache; ils n'ont pas été réexécutés dans Orange après nettoyage. Les résultats rapportés restent ceux de l'étude originale. Projet pédagogique, non destiné à une utilisation clinique.
