# Spécification fonctionnelle — Refonte de la boutique en ligne

Version 1.2 — Maison Ardoise SAS (Lyon, France), entreprise de taille intermédiaire, 850 salariés — Direction digitale

## 1. Périmètre

Refonte du site de vente en ligne de Maison Ardoise (articles de maison), pour les particuliers et les clients professionnels.

Inclus : catalogue, panier, paiement, compte client, assistant conversationnel, facturation.
Exclu : application mobile native, gestion des stocks (traitée par l'ERP).

## 2. Acteurs

- Client particulier.
- Client professionnel (compte entreprise avec numéro de TVA).
- Service client.
- Prestataire de paiement (PSP) : traite les paiements par carte.
- ERP : reçoit les commandes validées.

## 3. Règles de gestion

- **RG-01** : La livraison est offerte à partir de 80 € d'achat TTC.
- **RG-02** : Les frais de livraison sont de 5,90 € pour toute commande inférieure à 100 € TTC.
- **RG-03** : Le paiement par carte utilise l'authentification forte du client (3-D Secure) au-delà de 30 €.
- **RG-04** : Un client professionnel peut payer à 30 jours fin de mois s'il est « client privilégié ».
- **RG-05** : Une commande non payée dans les 30 minutes est annulée automatiquement.

## 4. Assistant conversationnel

- **AC-01** : Un assistant répond aux questions des clients sur les produits, les commandes et les retours. Les réponses sont générées par un modèle d'intelligence artificielle.
- **AC-02** : L'assistant se présente sous le nom « Léa, votre conseillère ».
- **AC-03** : L'assistant peut recommander des produits en fonction de l'historique d'achat du client.
- **AC-04** : Si l'assistant ne sait pas répondre, il propose de laisser un message au service client.

## 5. Facturation

- **FA-01** : Une facture est générée pour chaque commande payée.
- **FA-02** : La facture est envoyée par email en PDF au client, particulier ou professionnel.
- **FA-03** : Les factures sont archivées dans l'ERP.

## 6. Compte client

- **CC-01** : Le client crée un compte avec son email, son nom, son adresse et son numéro de téléphone.
- **CC-02** : Le client consulte l'historique de ses commandes et télécharge ses factures.
- **CC-03** : Le client peut supprimer son compte.

## 7. Exigences d'interface

- **EI-01** : Le site est responsive (ordinateur, tablette, téléphone).
- **EI-02** : Le parcours d'achat se fait en 3 étapes maximum : panier, livraison, paiement.
- **EI-03** : La charte graphique suit le guide de marque Maison Ardoise.
