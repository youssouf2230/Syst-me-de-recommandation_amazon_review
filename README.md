## Système de Recommandation Basique (User-Based & Item-Based) L'algorithme de système de recommandation

## Description du projet

    Ce projet implémente un système de recommandation simple en Python, utilisant deux approches principales :
    Item-Based Collaborative Filtering
    User-Based Collaborative Filtering
    Le but est de recommander des produits aux utilisateurs en se basant soit sur les similarités entre produits (Item-Based), soit sur les similarités entre utilisateurs (User-Based).

## Item-Based Collaborative Filtering
    La matrice user-item est construite :
    
    Lignes = utilisateurs
    
    Colonnes = produits
    
    Valeurs = notes ou interactions (1 si l’utilisateur a aimé/liké/vu le produit, 0 sinon)
    
    On calcule la similarité entre produits à partir de cette matrice :
    
    Produits similaires = produits aimés par les mêmes utilisateurs
    
    Mesure utilisée : cosine similarity
    Recommandation : pour un utilisateur donné, on recommande les produits similaires à ceux qu’il a déjà aimés, pondérés par les notes qu’il a données.

    Visualisation :

    Heatmap de la matrice user-item (échantillon)
    
    Heatmap de la similarité produits
    
    Graphique bar des produits recommandés
## User-Based Collaborative Filtering
    On utilise la même matrice user-item, mais on calcule la similarité entre utilisateurs.
    
    Similarité entre utilisateurs :
    
    Basée sur les notes qu’ils ont données aux mêmes produits
    
    Mesure utilisée : cosine similarity
    
    Recommandation : pour un utilisateur donné, on recommande les produits aimés par les utilisateurs les plus similaires qu’il n’a pas encore notés.
    
    Visualisation :
    
    Heatmap des similarités entre utilisateurs
    
    Graphique bar des produits recommandés
##  Fonctionnalités du projet
    Implémentation en Python avec Pandas, NumPy, Scikit-Learn, Seaborn, Matplotlib
    
    Supporte à la fois Item-Based et User-Based Collaborative Filtering
    
    Visualisation de la matrice et des recommandations
    
    Facilement extensible pour ajouter des filtres ou du Content-Based Filtering
## Conclusion

    Projet pédagogique pour comprendre les principes des systèmes de recommandation.
    
    Item-Based CF = scalable et adapté aux grandes bases produits
    
    User-Based CF = très personnalisé mais moins scalable
