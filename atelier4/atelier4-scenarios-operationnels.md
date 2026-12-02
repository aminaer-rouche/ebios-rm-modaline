# Atelier 4 : Scénarios opérationnels

Étapes de la kill chain EBIOS RM : **Connaître** (reconnaissance), **Rentrer** (intrusion), **Trouver** (découverte et déplacement), **Exploiter** (impact). Techniques MITRE ATT&CK indiquées avec leur identifiant.

| ID | Scénario | Connaître | Rentrer | Trouver | Exploiter | Techniques ATT&CK | V |
|---|---|---|---|---|---|---|---|
| SO1 | SS1 | Repérage du prestataire ERP via LinkedIn et sites publics | Réutilisation d'identifiants du compte VPN générique | Cartographie du réseau, recherche des serveurs ERP et des sauvegardes | Suppression des sauvegardes, chiffrement de l'ERP | T1589, T1133, T1078, T1018, T1021, T1490, T1486 | 3 |
| SO2 | SS2 | Analyse de l'application mobile publique, recherche d'API exposées | Clé d'API trouvée dans l'application, exploitation d'une API sans contrôle d'accès | Énumération des points d'accès et des comptes | Extraction massive de comptes clients | T1595, T1552, T1190, T1087, T1530, T1567 | 3 |
| SO3 | SS3 | Collecte d'emails de salariés, rédaction d'un message ciblé | Email de phishing avec lien frauduleux, vol d'identifiants | Connexion au back-office (sans MFA), repérage des fonctions de prix et de commandes | Modification de prix ou de commandes, puis éventuel chiffrement | T1589, T1566.002, T1078, T1083, T1565, T1486 | 4 |
| SO4 | SS4 | Connaissance interne des systèmes | Compte non désactivé, accès direct | Recherche de fichiers RH et financiers | Copie de données, suppression de fichiers | T1078, T1074, T1041, T1485 | 3 |
| SO5 | SS5 | Identification des designers et de leurs outils | Phishing ciblé sur la création | Accès aux dossiers partagés de collections | Copie des fichiers et envoi vers l'extérieur | T1566, T1114, T1039, T1567 | 2 |

**Justification des vraisemblances** : SO3 est jugé quasi certain, car le phishing de 2023 a déjà réussi. SO1, SO2 et SO4 sont « très vraisemblables » en raison de faiblesses simples à exploiter (comptes génériques, API non auditée, désactivation tardive). SO5 est « vraisemblable » car l'attaquant doit être motivé et ciblé.
