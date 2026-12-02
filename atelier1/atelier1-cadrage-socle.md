# Atelier 1 : Cadrage et socle de sécurité

Échelles de gravité et de vraisemblance : voir [`00-cadrage/fiche-cas-modaline.md`](../00-cadrage/fiche-cas-modaline.md), section 10.

## 1. Périmètre et missions

- **Périmètre** : SI de ModaLine (site, application mobile, ERP, CRM, entrepôt de données, postes, réseau) et écosystème direct (hébergeur, PSP, 3PL, prestataire mobile, prestataires ERP).
- **Hors périmètre** : boutiques éphémères.
- **Missions de l'organisation** : vendre en ligne des vêtements de façon fiable, expédier les commandes, protéger les données des clients, préparer la certification ISO 27001.
- **Participants fictifs de l'étude** : DG, DSI, DAF, DRH, directeur e-commerce, administrateur système, DPO externe.

## 2. Valeurs métier et biens supports

| ID | Valeur métier | Description | Biens supports | Responsable |
|---|---|---|---|---|
| VM1 | Vente en ligne | Prise de commande, paiement, suivi | Site e-commerce, application mobile, PSP, hébergeur IaaS | Directeur e-commerce |
| VM2 | Stocks et logistique | Gestion des stocks, préparation et expédition | ERP, WMS du 3PL, flux SFTP | DSI / directeur des opérations |
| VM3 | Relation client et marketing | Base clients, campagnes, fidélisation | CRM SaaS, outil d'emailing, base clients | Directeur commercial |
| VM4 | Pilotage financier | Comptabilité, marges, reporting | ERP, entrepôt de données, BI | DAF |
| VM5 | Gestion RH et paie | Dossiers salariés, paie | SIRH SaaS, prestataire de paie | DRH |
| VM6 | Création et collections | Designs et collections non publiés | Postes design, serveur de fichiers, messagerie | Directeur de la création |

## 3. Événements redoutés

| ID | Valeur métier | Événement redouté | Critère | Impacts | Gravité | Justification |
|---|---|---|---|---|---|---|
| ER1 | VM1 | Site indisponible pendant 48 h au Black Friday | D | Perte de CA, image, pénalités partenaires | **4** | 50 % du CA sur 2 mois, soit environ 200 k€ par jour en période de pointe : plus de 500 k€ en 48 h |
| ER2 | VM3 | Fuite de la base clients (600 000 personnes) | C | Notification CNIL et clients, sanction, perte de confiance | **4** | Volume élevé, obligation de notification, risque de sanction et d'exclusion de certains partenaires |
| ER3 | VM1, VM2 | Modification frauduleuse de prix ou de commandes | I | Ventes à perte, expéditions erronées, litiges | **3** | Perte estimée de 100 à 500 k€ selon la durée avant détection (pas de journalisation centralisée) |
| ER4 | VM2, VM4 | ERP bloqué par un rançongiciel | D | Arrêt des expéditions, facturation et comptabilité bloquées | **4** | Plusieurs jours d'arrêt, sauvegardes jamais testées, risque jugé existentiel par la direction |
| ER5 | VM5 | Fuite de données RH (paie, arrêts maladie) | C | Atteinte à la vie privée de 180 salariés, notification CNIL | **3** | Données sensibles, mais volume limité |
| ER6 | VM6 | Divulgation des collections avant lancement | C | Perte d'avantage concurrentiel | **2** | Perte comprise entre 20 et 100 k€, effet limité dans le temps |

## 4. Socle de sécurité

| Référentiel | Exigence | État | Écart | Remarque |
|---|---|---|---|---|
| ISO 27001 A.5.1 | Politique de sécurité (PSSI) | Non conforme | Aucune PSSI, charte de 2019 | Gouvernance à créer |
| ISO 27001 A.8.5 | Authentification sécurisée (MFA) | Partiel | MFA uniquement sur la messagerie | ERP, back-office et VPN exposés |
| ISO 27001 A.8.2 | Droits d'accès privilégiés | Non conforme | Comptes admin partagés | Pas de traçabilité individuelle |
| ISO 27001 A.8.15 / A.8.16 | Journalisation et surveillance | Non conforme | Pas de SIEM, logs conservés 7 jours | Détection impossible au-delà d'une semaine |
| ISO 27001 A.8.13 | Sauvegarde | Partiel | Jamais testée, même hébergeur que la production | Risque en cas de rançongiciel ou de panne de l'hébergeur |
| ISO 27001 A.5.29 / A.5.30 | Continuité d'activité | Non conforme | Pas de PCA/PRA | Panne de 9 h en 2024 |
| ISO 27001 A.5.19 à A.5.22 | Sécurité des fournisseurs | Non conforme | Pas de clauses de sécurité (mobile, 3PL), comptes VPN génériques | Revue des accès jamais faite |
| ISO 27001 A.8.8 | Gestion des vulnérabilités | Partiel | Correctifs irréguliers sur l'ERP, aucun test d'intrusion | |
| ISO 27001 A.6.5 / A.5.18 | Départs et révocation des accès | Partiel | Comptes parfois désactivés avec plusieurs semaines de retard | |
| ISO 27001 A.6.3 | Sensibilisation | Partiel | Une seule campagne en 2022 | Phishing de 2023 |
| RGPD art. 30, 33, 35 | Registre, violation, AIPD | Partiel | Registre incomplet, pas de procédure de violation, aucune AIPD | Incident de mars 2025 non notifié |
| PCI DSS | Périmètre SAQ A | Conforme (à vérifier) | Revalidation annuelle à planifier | Paiement redirigé vers le PSP |
