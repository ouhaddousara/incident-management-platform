# Runbook d'exploitation : Incident Management Platform

## 1. Vue d'ensemble
| Élément | Service | Adresse |
|---|---|---|
| Interface (front) | Netlify | https://incident-management-platform.netlify.app |
| API | Render | https://helpdesk-api-vozq.onrender.com |
| Base de données | Neon (PostgreSQL) | accès par `DATABASE_URL` (secret, jamais dans le dépôt) |
| Code | GitHub | branche `dev` (travail), `main` (livraison), tags v0.1 à v1.0 |

Le front appelle l'API via le domaine Netlify (`/api/...`), jamais directement `onrender.com`.

## 2. Vérifier que tout fonctionne
1. Ouvrir `https://helpdesk-api-vozq.onrender.com/health`.
2. Résultat attendu : `{"status":"ok","db":"ok"}`.
3. Si la page met du temps : l'API était en veille, attendre jusqu'à 1 minute puis recharger.

## 3. Points d'attention connus
- **Mise en veille** : l'API (après 15 minutes d'inactivité) et la base peuvent s'endormir. Ouvrir `/health` 5 minutes avant toute démonstration.
- **Photos jointes** : le disque de l'API n'est pas persistant, les photos sont perdues à chaque redémarrage. Envoi et lecture à tester dans une même session.

## 4. Comptes de démonstration
| Rôle | Adresse |
|---|---|
| Superviseur (invité) | client.invite@helpdesk.local |
| Technicien | technicien.demo@helpdesk.local |
| Étudiant | etudiant.demo@helpdesk.local |
| Administrateur | admin@helpdesk.local |

Les mots de passe ne sont pas dans le dépôt : ils sont transmis par l'équipe de manière privée.

## 5. Sauvegarde et restauration de la base

**Sauvegarde** (avant chaque redéploiement qui touche la base) :
1. Charger l'URL propriétaire dans la variable `DATABASE_URL` (jamais écrite dans un fichier du dépôt).
2. Exporter avec `pg_dump -Fc --no-owner --no-privileges`.
3. Chiffrer le fichier avec `gpg --symmetric --cipher-algo AES256`, puis supprimer la version en clair.
4. Ranger le `.gpg` dans le dossier privé de l'équipe. La phrase secrète est conservée séparément.

**Test de restauration** : restaurer dans une base PostgreSQL jetable (conteneur Docker), une seule fois. Résultat attendu : 11 tables et 4 comptes.

## 6. Réinitialiser un mot de passe
[à vérifier : procédure de l'équipe avec génération d'un mot de passe aléatoire, hachage bcrypt puis mise à jour de `utilisateur.mot_de_passe_hash`]. Nécessite l'accès propriétaire à la base.

## 7. Déploiement
- **Front** : Netlify déploie automatiquement la branche `main`.
- **API** : Render [à vérifier : déploiement automatique ou manuel, branche utilisée].
- Variables d'environnement : définies dans les tableaux de bord Netlify et Render [à vérifier : liste des noms].

## 8. Développement local
[à vérifier : commandes de lancement]. La base locale utilise `docker compose up -d` (service `db`).

## 9. Dépannage
| Symptôme | Cause probable | Action |
|---|---|---|
| Le site charge mais les données ne s'affichent pas | API en veille | Ouvrir `/health`, attendre `ok` |
| `/health` répond `db` différent de `ok` | Base en veille ou inaccessible | Recharger après 1 minute, vérifier l'état dans Neon |
| Photo introuvable | API redémarrée | Renvoyer la photo (limite connue, voir section 3) |
| Erreur 401 sur `/api` | Session expirée | Se reconnecter |
| Accès refusé à une page | Rôle insuffisant | Comportement normal (contrôle des permissions) |

