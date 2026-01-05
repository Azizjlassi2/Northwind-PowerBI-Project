# Northwind Traders Dashboard

Projet complet d'intelligence d'affaires sur la base de données classique Northwind.

## Aperçu du Dashboard

### Page d'accueil

![Page Accueil](images/page-acceuil.png)

### Page Customers

![Page Customers](images/page-customers.png)

### Page Orders

![Page Orders](images/page-orders.png)

## Architecture

- Schéma en étoile robuste
- Table de faits : Ventes (fusion Orders + Order Details)
- Dimensions enrichies : Products (avec Suppliers & Categories), Customers, Employees, Shippers, Territories
- Mode Import pour performances optimales

## Fonctionnalités clés

- ETL Power Query avancé (nettoyage, fusions, colonnes calculées)
- Mesures DAX optimisées (Montant Total, Délai Livraison, etc.)
- Sécurité RLS prête (filtre par employé/territoire)
- Visualisations responsives préparées

## Fichiers

- `Northwind Dashboard.pbix` : fichier Power BI principal
- Captures d'écran des dashboards
- `Suppliers.xlsx` et script MySQL inclus
