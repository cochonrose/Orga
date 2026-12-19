# Simulateur d'organisation

Outil web autonome (un seul fichier `index.html`) pour simuler l'organisation d'un service de développement logiciel :

- organigramme par projet, avec rôles personnalisables et sous-équipes ;
- scénarios à dupliquer et comparer, avec un scénario de référence ;
- viviers de successeurs par poste, et postes libérés en cascade ;
- vue Présentation avant/après pour montrer un scénario ;
- alertes (poste vacant, départ sans successeur prêt, fin de contrat de sous-traitant…).

## Utilisation

Ouvrir `index.html` dans Chrome ou Edge. Même fonctionnement que l'outil de plan de charge (Resspdl) :

- **Enregistrer** crée un fichier `.json` sur le disque ; ensuite chaque modification y est enregistrée automatiquement, et le fichier est rouvert au lancement suivant.
- **Ouvrir** et **Nouveau** chargent un autre fichier ou une organisation vide.
- Dans les navigateurs qui n'écrivent pas sur le disque, Enregistrer télécharge le fichier.
- **Créer un scénario** copie l'organisation affichée ; un bandeau violet signale qu'on est dans un scénario, avec Présenter, Renommer, Adopter et Supprimer. La référence est la première organisation de la liste.

Les données fournies au premier lancement sont des exemples (onglet « Équipe, projets, rôles » pour les recharger).
