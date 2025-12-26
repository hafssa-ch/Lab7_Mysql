# Lab 7 – Transactions, Verrouillage et Sécurité (MySQL)

## Objectif
Mettre en œuvre la gestion des transactions, comprendre les niveaux d’isolation,
observer les verrous (locks) et sécuriser l’accès à la base de données.

## Prérequis
- MySQL Server
- MySQL Workbench ou CLI `mysql`

## Contenu du TP
- Création de la base `banque_demo`
- Table `compte (id, titulaire, solde)`
- Transactions avec `COMMIT` et `ROLLBACK`
- Niveaux d’isolation des transactions
- Verrous explicites avec `SELECT ... FOR UPDATE`
- Création d’un utilisateur limité et gestion des privilèges

## Fichier fourni
- `lab7_transactions_securite.sql`



## Conclusion
Ce TP illustre l’importance des transactions, des verrous et de la sécurité
pour assurer la cohérence et la protection des données dans MySQL.
