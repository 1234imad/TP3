TP 3:Formulaires Symfony
Auteur

Kheiri Imad – 4ème année Génie Informatique – Groupe D – EHEI 2025/2026

Objectif

Ce TP a un objectif de creer un formulaire Symfony fonctionnel pour le produit Premium Wireless Headphones, en transformant un code HTML Bootstrap existant en un formulaire Symfony structure.
L’exercice met l’accent sur l’utilisation:

FormType pour la définition des champs et des validations

Twig pour la présentation et la personnalisation du formulaire

Le composant Form de Symfony pour la gestion des soumissions et des données

Architecture du projet

    Controller : src/Controller/FormController.php

        Gestion de l’affichage du formulaire et traitement des données soumises

    FormType : src/Form/ProductType.php

        Définition des champs quantity et color et configuration du bouton de validation

Templates Twig :

    templates/form/index.html.twig : Page du formulaire reproduisant le design Bootstrap

    templates/form/success.html.twig : Page de confirmation affichant les données saisies

Configuration des routes : config/routes.yaml

Activation du routing par attributs #[Route]

Étapes réalisées

Analyse et reproduction du code HTML du produit fourni dans l’énoncé.

Création d’un FormType Symfony pour gérer les champs du formulaire.

Personnalisation des widgets pour respecter le design Bootstrap (classes CSS, taille, style).

Développement du Controller pour gérer l’affichage du formulaire et le traitement des données.

Conception des templates Twig pour l’affichage du formulaire et de la page de succès.

Configuration des routes Symfony afin que la route /form soit correctement exposée.

Test du projet dans l’environnement Docker Symfony pour vérifier la logique du formulaire et l’intégration avec Twig.

Résultat

Formulaire entièrement fonctionnel et structuré selon les standards Symfony.

Soumission et validation des champs opérationnelles, avec affichage correct des données dans la page de confirmation.

Projet prêt à être déployé et exécuté dans un environnement Symfony compatible.