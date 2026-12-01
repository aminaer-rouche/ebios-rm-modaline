# ModaLine : fiche du cas d'étude

> **Cas fictif créé à des fins pédagogiques.** ModaLine n'existe pas : toute ressemblance avec une entreprise réelle est fortuite. Les chiffres sont inventés mais construits pour être plausibles.

## 1. Identité

| Élément | Valeur |
|---|---|
| Nom | ModaLine SAS |
| Activité | Vente de prêt-à-porter en ligne (B2C), marque propre et marques partenaires |
| Création | 2014, siège à Lyon |
| Effectif | 180 salariés (dont 14 à la DSI) |
| Chiffre d'affaires | 25 M€ (92 % en ligne, 8 % en 2 boutiques éphémères) |
| Clients | 600 000 comptes clients, 85 000 commandes par trimestre |
| Pics d'activité | Soldes (janvier, juillet), Black Friday, Noël |
| Marchés | France (80 %), Belgique, Espagne, Italie |

## 2. Organisation

- **Direction générale** : DG, DAF, DRH, directeur commercial, directeur e-commerce, DSI.
- **DSI (14 personnes)** : 1 DSI, 4 développeurs, 3 admin systèmes/réseau, 2 support, 2 data/BI, 2 chefs de projet.
- **Sécurité** : aucun RSSI. La sécurité est assurée à temps partiel par un administrateur système (environ 20 % de son temps). Le DPO est externalisé (mutualisé avec d'autres clients, 2 jours par mois).
- **Gouvernance** : pas de comité de pilotage sécurité, pas de PSSI formalisée. Une charte informatique de 2019, jamais mise à jour.

## 3. Système d'information

| Domaine | Description |
|---|---|
| Site e-commerce | Plateforme sur mesure (PHP/Symfony), hébergée sur cloud public (IaaS), 2 environnements (prod, préprod) |
| Application mobile | App iOS/Android, développée par un prestataire externe |
| Paiement | Page de paiement hébergée par un PSP (prestataire de paiement) externe, ModaLine ne stocke pas les numéros de carte |
| ERP | ERP du marché (stocks, achats, finance), hébergé sur site, accès VPN pour les prestataires |
| CRM / marketing | SaaS (CRM + outil d'emailing), 600 000 contacts |
| Logistique | WMS d'un prestataire logistique (3PL) en Île-de-France, échange de fichiers de commandes par SFTP |
| RH / paie | SIRH SaaS + paie externalisée |
| Data / BI | Entrepôt de données (PostgreSQL) alimenté chaque nuit par des flux ELT, tableaux de bord de pilotage |
| Postes de travail | 180 postes Windows, quelques Mac (design et marketing), messagerie cloud |
| Réseau | Siège : pare-feu unique, Wi-Fi invité séparé, VPN pour le télétravail (3 jours possibles par semaine) |
| Sauvegardes | Sauvegardes quotidiennes de la base e-commerce et de l'ERP, stockées chez le même hébergeur |

## 4. Données sensibles

| Catégorie | Volume | Remarque |
|---|---|---|
| Données clients (identité, adresse, email, historique d'achats) | 600 000 personnes | RGPD, enjeu majeur |
| Données de paiement | Jetons uniquement | Périmètre PCI DSS réduit grâce au PSP |
| Données RH (paie, évaluations, arrêts maladie) | 180 salariés | Données sensibles au sens du RGPD |
| Données financières (comptabilité, marges) | n/a | Confidentialité forte |
| Propriété intellectuelle (collections à venir, designs) | n/a | Intérêt pour la concurrence |

## 5. Cadre réglementaire et normatif

- **RGPD** : applicable (clients UE). Registre des traitements partiel, aucune AIPD réalisée, procédure de violation de données inexistante.
- **PCI DSS** : périmètre réduit (SAQ A, paiement redirigé), à vérifier chaque année.
- **NIS2** : ModaLine est probablement hors périmètre direct (le commerce de détail en ligne n'est pas un secteur listé comme tel, à vérifier selon la taille et le rôle de la société). Cette question d'applicabilité fait partie de l'étude, et le sujet peut être traité via la chaîne de sous-traitance.
- **ISO 27001** : certification envisagée à 18 mois, demandée par plusieurs grands partenaires distributeurs.
- **AI Act / RGESN** : usage d'un moteur de recommandation produits (IA), éco-conception du site à considérer.

## 6. Sécurité existante

**Points positifs**
- Antivirus/EDR basique sur les postes
- HTTPS partout, WAF fourni par l'hébergeur
- Sauvegardes quotidiennes automatisées
- Messagerie cloud avec filtrage anti-spam
- Sensibilisation phishing faite une seule fois, en 2022

**Faiblesses (à exploiter dans l'étude)**
- MFA activé seulement pour la messagerie, pas sur l'ERP, le back-office du site ni le VPN
- Comptes administrateurs partagés sur l'ERP et le back-office e-commerce
- Aucune journalisation centralisée (pas de SIEM), logs conservés 7 jours
- Sauvegardes jamais testées en restauration, stockées chez l'hébergeur de production
- Pas de plan de continuité ni de plan de reprise d'activité (PCA/PRA)
- Accès des prestataires via VPN avec comptes génériques, jamais revus
- Gestion des correctifs irrégulière sur l'ERP (versions anciennes)
- Pas de test d'intrusion depuis la création du site
- Contrats avec le prestataire mobile et le 3PL sans clauses de sécurité
- Départs de salariés : désactivation des comptes parfois en retard de plusieurs semaines

## 7. Historique d'incidents (fictif)

| Date | Incident | Conséquence |
|---|---|---|
| Nov. 2023 | Vague de phishing sur la messagerie, 2 comptes compromis | Envoi de mails frauduleux aux clients, aucune déclaration CNIL |
| Juin 2024 | Panne de l'hébergeur de 9 h pendant les soldes | Environ 180 k€ de CA perdu |
| Mars 2025 | Fuite d'un export clients envoyé par erreur à un prestataire | Traitée en interne, non notifiée |

## 8. Enjeux et ambition

- Obtenir la **certification ISO 27001** pour répondre aux appels d'offres de grands partenaires.
- Se mettre en conformité RGPD avant un éventuel contrôle de la CNIL.
- Sécuriser la période de **Black Friday et Noël** (50 % du CA annuel sur 2 mois).
- Réduire le risque de **rançongiciel**, jugé existentiel par la direction.
- Budget sécurité annuel fictif : 150 k€, effort de 0,5 ETP dédié.

## 9. Pré-remplissage de l'Atelier 1 (à affiner par toi)

**Valeurs métier proposées**

| ID | Valeur métier | Biens supports principaux |
|---|---|---|
| VM1 | Vente en ligne (prise de commande et paiement) | Site e-commerce, application mobile, PSP, hébergeur |
| VM2 | Gestion des stocks et de la logistique | ERP, WMS du 3PL, flux SFTP |
| VM3 | Relation client et marketing | CRM, emailing, base clients |
| VM4 | Pilotage financier et comptable | ERP, entrepôt de données, BI |
| VM5 | Gestion RH et paie | SIRH SaaS, prestataire de paie |
| VM6 | Création et collections (propriété intellectuelle) | Postes design, serveur de fichiers, messagerie |

**Exemples d'événements redoutés à coter**

| ID | Événement redouté | Critère |
|---|---|---|
| ER1 | Site indisponible pendant 48 h au Black Friday | Disponibilité |
| ER2 | Fuite de la base clients (600 000 personnes) | Confidentialité |
| ER3 | Modification frauduleuse des prix ou des commandes | Intégrité |
| ER4 | Blocage de l'ERP par un rançongiciel | Disponibilité |
| ER5 | Fuite de données RH (paie, arrêts maladie) | Confidentialité |
| ER6 | Divulgation des collections avant lancement | Confidentialité |

## 10. Échelles de cotation (à utiliser dans tous les ateliers)

**Gravité**

| Niveau | Libellé | Repères |
|---|---|---|
| 1 | Mineure | Gêne limitée, perte < 20 k€, aucun impact client durable |
| 2 | Significative | Perte de 20 à 100 k€, quelques clients touchés, notification interne |
| 3 | Grave | Perte de 100 à 500 k€, atteinte à l'image, notification CNIL probable |
| 4 | Critique | Perte > 500 k€, arrêt prolongé, sanction ou perte de partenaires majeurs |

**Vraisemblance**

| Niveau | Libellé | Repères |
|---|---|---|
| 1 | Peu vraisemblable | Nécessite des moyens importants et des conditions rares |
| 2 | Vraisemblable | Possible pour un attaquant motivé et organisé |
| 3 | Très vraisemblable | Faisable avec des moyens courants |
| 4 | Quasi certaine | Déjà observée ou facile à réaliser |

## 11. Hypothèses et limites

- L'étude porte sur le SI de ModaLine et son écosystème direct (hébergeur, PSP, 3PL, prestataire mobile).
- Les boutiques physiques sont hors périmètre.
- Les chiffres servent à coter les risques de manière cohérente. Ils ne reposent sur aucune donnée réelle.
