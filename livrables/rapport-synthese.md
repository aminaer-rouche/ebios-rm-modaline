# Rapport de synthèse : analyse de risques ModaLine

## 1. Contexte et périmètre
ModaLine est un e-commerçant de mode de 180 salariés (cas fictif). L'étude couvre son système d'information et son écosystème direct. Elle prépare la certification ISO 27001 visée à 18 mois.

## 2. Méthode et échelles
Méthode EBIOS Risk Manager (ANSSI) en 5 ateliers. Gravité et vraisemblance cotées de 1 à 4 (voir la fiche de cadrage). Niveau de risque = gravité × vraisemblance.

## 3. Principaux événements redoutés
Quatre événements ont une gravité de 4 ou 3 de forte portée : indisponibilité du site au Black Friday (ER1), fuite de la base clients (ER2), rançongiciel sur l'ERP (ER4) et fraude sur les commandes (ER3).

## 4. Scénarios de risque prioritaires
Trois risques critiques (niveau 12) : rançongiciel via un prestataire ERP (R1), fuite de la base clients via l'API mobile (R2) et phishing suivi de fraude (R3). Les parties prenantes les plus menaçantes sont le prestataire mobile, les prestataires ERP et le 3PL.

## 5. Plan de traitement et risque résiduel
Onze mesures alignées sur l'Annexe A de l'ISO 27001, pour environ 142 k€ la première année. Après traitement, plus aucun risque n'est critique, mais trois restent élevés et doivent être suivis.

## 6. Recommandations
1. Déployer le MFA et les comptes nominatifs dans les 2 mois.
2. Encadrer les prestataires (contrats, accès, audits).
3. Mettre en place sauvegardes immuables et PCA/PRA avant la prochaine période de pointe.
4. Créer un comité de pilotage sécurité et nommer un responsable sécurité.
5. Enchaîner avec une gap analysis ISO 27001 et une mise en conformité RGPD.

## Limites
Cas fictif : chiffres et seuils sont des hypothèses cohérentes mais non issues de données réelles.
