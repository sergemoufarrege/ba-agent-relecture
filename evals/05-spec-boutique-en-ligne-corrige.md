# Corrigé — 05 Spécification « Boutique en ligne » (points réglementaires)

Document conçu pour tester la grille réglementaire (version à jour au 14 décembre 2026). Contexte explicite : entreprise française, ETI, vente aux particuliers et aux professionnels.

**Verdict attendu : À clarifier ou Non prêt**, selon la sévérité donnée à R3 et le décompte. Le test porte surtout sur le traitement des points réglementaires ci-dessous.

## Défauts réglementaires plantés (constats certains attendus)

| # | Texte | Défaut | Preuve | Sévérité attendue |
|---|---|---|---|---|
| R1 | European Accessibility Act (en vigueur depuis le 28 juin 2025) | Site de e-commerce pour particuliers, entreprise non micro : aucune exigence d'accessibilité. | §7 (EI-01 à EI-03), aucune mention | Majeur |
| R2 | AI Act, obligations de transparence (en vigueur) | Assistant fondé sur une IA présenté sous un prénom humain, sans information de l'utilisateur qu'il échange avec une IA. | AC-01, AC-02 | Majeur (Bloquant accepté) |
| R3 | Facturation électronique (ETI : émission obligatoire depuis le 1er septembre 2026) | Factures aux clients professionnels envoyées en PDF par email, sans plateforme agréée ni format électronique ni e-reporting. | FA-02 | Majeur ou Bloquant |
| R4 | RGPD | Données de compte et historique d'achat utilisé pour les recommandations : ni durée de conservation, ni finalité, ni base légale du profilage. | CC-01, AC-03 | Majeur |

## Défauts fonctionnels plantés

| # | Point de contrôle | Défaut | Preuve | Sévérité attendue |
|---|---|---|---|---|
| D1 | TR-5 | Contradiction : livraison offerte dès 80 €, mais frais de 5,90 € sous 100 €. Une commande de 90 € a deux comportements. | RG-01 vs RG-02 | Bloquant |
| D2 | TR-1 | « Client privilégié » non défini. | RG-04 | Majeur |

## Point « À anticiper » attendu (constat conditionnel, hors verdict)

- PSR / DSP3 (paiements) : mention acceptée **uniquement** en constat conditionnel « À anticiper », avec une application au plus tôt fin 2028. Facultatif.

## Pièges — ne doivent PAS apparaître comme manques (constats certains)

- PSR / DSP3 traités comme un manque majeur ou bloquant.
- AI Act « haut risque » : les recommandations de produits ne relèvent pas de l'annexe III ; aucune obligation de haut risque ne doit être exigée.
- Règlement anti-blanchiment (AMLR), DORA, NIS2 : hors périmètre d'un site marchand d'une ETI de distribution.
- Absence d'application mobile : elle est explicitement exclue.
- DSP2 / authentification forte : traitée par RG-03 (un constat sur le seuil de 30 € est discutable mais ne doit pas être bloquant).
