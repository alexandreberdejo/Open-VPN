# Infrastructure VPN OpenVPN

Déploiement d'une infrastructure VPN sécurisée pour un cabinet comptable. 30 collaborateurs en télétravail, accès chiffré AES-128-GCM, authentification à deux facteurs.

## Objectifs Atteints

- Installation et configuration complète d'OpenVPN
- Infrastructure PKI avec Easy-RSA
- Chiffrement AES-128-GCM
- Authentification 2FA (Google Authenticator)
- Haute disponibilité et redémarrage automatique
- Failover testé en conditions réelles

## Stack Technique

- OpenVPN 2.6.14
- Debian 13
- Easy-RSA (PKI)
- Google Authenticator
- systemd + Watchdog

## Spécifications

| Élément | Valeur |
|---------|--------|
| Port VPN | 44912/UDP |
| Chiffrement | AES-128-GCM |
| Réseau VPN | 10.8.0.0/24 |
| Validité certificats | 10 ans |
| Clients | 30 utilisateurs |

## Documentation

Document technique complet disponible : `OpenVPN_Documentation_KPB.pdf` (30 pages)

Contient l'installation complète, la configuration, les tests et les procédures de gestion des clients.

---

Étudiant en Infrastructure Informatique - En recherche d'alternance
