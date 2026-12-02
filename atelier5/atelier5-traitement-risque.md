# Atelier 5 : Traitement du risque

Niveau de risque = gravité × vraisemblance. Seuils : ≥ 12 critique, de 6 à 11 élevé, de 3 à 5 moyen, ≤ 2 faible.

## 1. Synthèse des risques (avant traitement)

| ID | Scénario | Gravité | Vraisemblance | Niveau |
|---|---|---|---|---|
| R1 | SS1 / SO1 : rançongiciel via prestataire ERP | 4 | 3 | **12 (critique)** |
| R2 | SS2 / SO2 : fuite de la base clients via l'API mobile | 4 | 3 | **12 (critique)** |
| R3 | SS3 / SO3 : phishing, fraude sur les commandes | 3 | 4 | **12 (critique)** |
| R4 | SS4 / SO4 : initié malveillant, données RH et finance | 3 | 3 | **9 (élevé)** |
| R5 | SS5 / SO5 : vol des collections | 2 | 2 | **4 (moyen)** |

## 2. Matrice gravité × vraisemblance

Avant traitement :

| Gravité \ Vraisemblance | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| **4** | | | R1, R2 | |
| **3** | | | R4 | R3 |
| **2** | | R5 | | |
| **1** | | | | |

Après traitement (voir section 3) :

| Gravité \ Vraisemblance | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| **4** | | R1, R2 | | |
| **3** | R4 | R3 | | |
| **2** | | R5 | | |
| **1** | | | | |

## 3. Plan de traitement

| Risque | Stratégie | Mesure | Contrôle ISO 27001 | Responsable | Échéance | Coût estimé | Résiduel |
|---|---|---|---|---|---|---|---|
| R1, R3 | Réduire | MFA sur VPN, ERP, back-office et messagerie | A.8.5 | DSI | M+2 | 8 k€ | |
| R1, R4 | Réduire | Comptes nominatifs et gestion des comptes à privilèges (PAM) | A.8.2, A.5.16, A.5.18 | DSI | M+4 | 20 k€ | |
| R1, R3, R4 | Réduire | Centralisation des logs et surveillance (SOC managé), rétention de 12 mois | A.8.15, A.8.16 | DSI | M+6 | 45 k€/an | |
| R1 | Réduire | Sauvegardes hors site et immuables, test de restauration semestriel, PCA/PRA | A.8.13, A.5.29, A.5.30 | DSI | M+4 | 15 k€ | |
| R1, R2 | Réduire | Clauses de sécurité, audit des prestataires, revue trimestrielle des accès | A.5.19 à A.5.22 | DSI, achats | M+3 | 10 k€ | |
| R1, R2 | Réduire | Correctifs réguliers, test d'intrusion annuel (ERP, site, API) | A.8.8, A.8.29 | DSI | M+5 | 18 k€ | |
| R2 | Réduire | Sécurisation de l'API (authentification, limitation de débit, retrait des clés du code) | A.8.25, A.8.28 | Développement | M+3 | 12 k€ | |
| R3 | Réduire | Campagne de sensibilisation et simulations de phishing (2 par an) | A.6.3 | DSI, RH | M+2 | 6 k€ | |
| R4 | Réduire | Procédure de départ : désactivation des comptes sous 24 h | A.6.5, A.5.18 | DRH, DSI | M+1 | 3 k€ | |
| R2, R4 | Réduire | Procédure de gestion des incidents et notification RGPD | A.5.24, A.5.26 | DPO, DSI | M+2 | 5 k€ | |
| R5 | Accepter, suivre | Mesures générales (cloisonnement, confidentialité) | A.5.12, A.8.12 | Directeur création | M+6 | inclus | |

**Total estimé : environ 142 k€ la première année, contre 150 k€ de budget.**

**Risque résiduel** : R1 passe à 4×2 = 8 (élevé), R2 à 4×2 = 8 (élevé), R3 à 3×2 = 6 (élevé), R4 à 3×1 = 3 (moyen), R5 reste à 4 (moyen, accepté par la direction).

## 4. Suivi

Les risques résiduels élevés (R1, R2, R3) font l'objet d'une revue trimestrielle au comité de pilotage sécurité à créer.
