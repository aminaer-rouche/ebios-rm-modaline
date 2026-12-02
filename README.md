# Analyse de risques EBIOS RM : ModaLine (cas fictif)

Étude de risques complète selon la méthode **EBIOS Risk Manager** (ANSSI), menée sur une entreprise fictive de e-commerce, **ModaLine**.

> **Cas fictif à but pédagogique.** Aucune donnée réelle n'est utilisée. Toute ressemblance avec une entreprise existante est fortuite.

## Objectif

Montrer une démarche GRC de bout en bout : cadrage, identification des risques, scénarios d'attaque (reliés à MITRE ATT&CK), plan de traitement aligné sur l'Annexe A de l'ISO 27001.

## Périmètre

SI de ModaLine et son écosystème direct (hébergeur cloud, prestataire de paiement, prestataire logistique, prestataire mobile). Détails dans [`00-cadrage/fiche-cas-modaline.md`](00-cadrage/fiche-cas-modaline.md).

## Méthode

Les 5 ateliers EBIOS RM, avec les échelles de cotation (gravité et vraisemblance de 1 à 4) définies dans la fiche du cas.

| Atelier | Contenu | Statut |
|---|---|---|
| 1 | Cadrage et socle de sécurité | ✅ Terminé |
| 2 | Sources de risque | ✅ Terminé |
| 3 | Scénarios stratégiques | 🔄 Schéma de l'écosystème à ajouter |
| 4 | Scénarios opérationnels (MITRE ATT&CK) | 🔄 Identifiants ATT&CK à vérifier |
| 5 | Traitement du risque | ✅ Terminé |

## Structure du dépôt

```
00-cadrage/   fiche du cas, périmètre, échelles
atelier1/ ... atelier5/   livrables de chaque atelier
livrables/    rapport de synthèse et synthèse pour la direction
```

## Références

- ANSSI, *Guide EBIOS Risk Manager*
- ISO/IEC 27001:2022, Annexe A
- MITRE ATT&CK
- CNIL, outil PIA (pour les volets RGPD)

## Auteure

Amina Errouche, MSc Cybersécurité et Management, EFREI Paris.
