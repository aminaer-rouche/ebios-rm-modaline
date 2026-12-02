# Atelier 3 : Scénarios stratégiques

## 1. Cartographie de l'écosystème

_À compléter par un schéma (image dans ce dossier) : ModaLine au centre, les parties prenantes ci-dessous autour, avec le niveau de menace en couleur (rouge, orange, vert)._

## 2. Parties prenantes

Niveau de menace = (dépendance × pénétration) ÷ (maturité cyber × confiance). Seuils : > 2 critique, de 1 à 2 vigilance, < 1 acceptable.

| Partie prenante | Catégorie | Dépendance | Pénétration | Maturité cyber | Confiance | Menace |
|---|---|---|---|---|---|---|
| Hébergeur cloud (IaaS) | Fournisseur | 4 | 4 | 3 | 3 | 1,8 (vigilance) |
| PSP (paiement) | Fournisseur | 4 | 2 | 4 | 3 | 0,7 (acceptable) |
| 3PL (logistique) | Fournisseur | 3 | 3 | 2 | 2 | 2,3 (critique) |
| Prestataire mobile | Fournisseur | 2 | 3 | 1 | 2 | 3,0 (critique) |
| Prestataires ERP (accès VPN) | Fournisseur | 3 | 4 | 2 | 2 | 3,0 (critique) |
| CRM et emailing (SaaS) | Fournisseur | 2 | 3 | 3 | 3 | 0,7 (acceptable) |
| SIRH et paie | Fournisseur | 2 | 2 | 3 | 3 | 0,4 (acceptable) |

## 3. Scénarios stratégiques

| ID | Couple SR/OV | Chemin d'attaque | ER visés | Gravité | Mesures de l'écosystème |
|---|---|---|---|---|---|
| SS1 | SR1 / extorsion | Compromission du compte VPN générique d'un prestataire ERP, accès à l'ERP, propagation, chiffrement | ER4, ER1 | 4 | MFA et comptes nominatifs pour les prestataires, clauses de sécurité, revue trimestrielle des accès |
| SS2 | SR2 / revente de données | Exploitation de l'application mobile ou de son API (prestataire peu mature), accès à la base clients, exfiltration | ER2 | 4 | Audit de sécurité du prestataire, test d'intrusion de l'API, clauses contractuelles |
| SS3 | SR1 / extorsion et fraude | Phishing d'un salarié, vol d'identifiants du back-office sans MFA, modification des prix ou des commandes, chiffrement | ER3, ER1 | 3 | MFA, formation, détection de comportements anormaux |
| SS4 | SR4 / sabotage et exfiltration | Ancien salarié dont le compte reste actif : accès aux données RH et financières, suppression ou fuite | ER5, ER3 | 3 | Procédure de départ, revue des droits, journalisation |
| SS5 | SR3 / vol de collections | Compromission d'un poste de la création ou du 3PL, récupération des fichiers de collections | ER6 | 2 | Cloisonnement, chiffrement, clauses de confidentialité |
