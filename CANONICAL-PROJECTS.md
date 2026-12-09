# Registre canonique des projets

Dernière mise à jour : 2026-10-20

Ce fichier sert de **source de vérité** pour éviter de reprendre une ancienne version par erreur.

## Règle générale

- Un seul emplacement canonique par projet.
- Les anciens dépôts restent éventuellement conservés comme archives, mais ne doivent plus servir au développement ni au déploiement.
- Avant tout nouveau travail, vérifier ce registre.
- Sur Vercel, éviter les déploiements successifs inutiles : corriger en lot, tester, puis déployer une seule version validée.
- Ne jamais supprimer un dépôt ou un projet Vercel tant que sa dernière version utile n'a pas été identifiée et comparée à la version canonique.

## Projets canoniques principaux

### Artisan Express
- Source canonique : `Lefouzebreizh/amorce`
- Dossier : `/artisan-express`
- Projet Vercel : `artisan-express`
- Domaine public : `https://artisan-express-ashy.vercel.app`
- Ancien dépôt à ignorer : `Lefouzebreizh/artisan-express-v2`

### Audit IA / Déclic
- Source canonique : `Lefouzebreizh/amorce`
- Landing / produit : `/audit-landing`
- Radar / prospection : `/audit-radar`
- Ancien dépôt à ignorer : `Lefouzebreizh/audit-ia`
- Orientation décidée : intégrer l’offre Audit IA / Déclic dans l’écosystème commercial Artisan Express sans repartir d’un ancien repo.

### Ensemble face aux démarches
- Source canonique : `Lefouzebreizh/ensemble-face-aux-demarches`
- Projet Vercel : `ensemble-face-aux-demarches`
- Domaine public : `https://ensemble-face-aux-demarches.vercel.app`
- Le parcours Orientation / Reconversion est intégré dans ce projet.
- Ancien dépôt autonome à ignorer : `Lefouzebreizh/ensemble-pour-sorienter`
- Ancien projet Entreprendre autonome déjà archivé : `Lefouzebreizh/ensemble-pour-entreprendre`

### Mon Tiroir Secret
- Source canonique actuelle dans `Lefouzebreizh/amorce`
- Dossier applicatif : `/le-coffre`
- Projet Vercel : `mon-tiroir-secret`
- Domaines actuels : `mon-tiroir-secret-erwann.vercel.app`, `coffre-puce.vercel.app`

### Ensemble pour rénover
- Source canonique actuelle dans `Lefouzebreizh/amorce`
- Dossier applicatif : `/renov-facile`
- Projet Vercel : `ensemble-pour-renover`
- Domaine principal actuel : `renov-facile.vercel.app`

### IPTV
- Source canonique actuelle dans `Lefouzebreizh/amorce`
- Dossier applicatif : `/iptv`
- Projet Vercel : `iptv`

### Psy IA / Respire
- Source canonique actuelle dans `Lefouzebreizh/amorce`
- Dossier applicatif : `/psy-ia`
- Projet Vercel : `psy-ia`
- Attention : le dernier déploiement Vercel observé est en erreur ; ne pas supprimer les déploiements READY antérieurs avant correction.

### Chat traducteur
- Source canonique actuelle dans `Lefouzebreizh/amorce`
- Dossier : `/chat-traducteur`
- Projet Vercel : `chat-traducteur`
- Projet atypique (Python + web) : ne pas modifier sa configuration Vercel sans audit dédié.

## Projets Vercel actuellement présents

Les projets Vercel actuellement visibles dans l’équipe sont :
- `ensemble-face-aux-demarches`
- `amorce`
- `mon-tiroir-secret`
- `artisan-express`
- `iptv`
- `chat-traducteur`
- `ensemble-pour-renover`
- `psy-ia`

Aucun doublon évident d’Artisan Express ou d’Ensemble face aux démarches n’est présent dans cette liste.

## Point important : monorepo amorce

Plusieurs projets Vercel sont reliés au même dépôt GitHub `Lefouzebreizh/amorce`. Un simple commit documentaire à la racine a déjà déclenché des builds de plusieurs projets en même temps.

Les dossiers applicatifs confirmés sont :
- `artisan-express/`
- `le-coffre/` → Mon Tiroir Secret
- `iptv/`
- `chat-traducteur/`
- `renov-facile/` → Ensemble pour rénover
- `psy-ia/`

Les projets suivants possèdent déjà un `vercel.json` avec une logique d'ignore liée à leur dossier :
- `artisan-express`
- `le-coffre`
- `iptv`
- `renov-facile`
- `psy-ia`

La configuration Vercel doit être auditée avant toute modification destructive afin de s'assurer que ces règles sont réellement appliquées côté projet.

## Dépôts autonomes conservés

### life-organizer
Réconcilié le 9 décembre 2026 — voir `life-organizer/DEPOT-AUTONOME.md`.

La comparaison fichier par fichier avec `amorce/life-organizer` a établi :
- les fichiers communs divergents sont plus récents dans `amorce` (corrections de sécurité du dépôt autonome absorbées le 2 septembre 2026, puis développements propres) ;
- les modules présents uniquement dans le dépôt autonome (`calendrier`, `scan_ocr`, `noyau/documents.py`, `noyau/echeances_detectees.py`) ont été **retirés de ce projet par décision du 1er septembre 2026** : `paper-manager/` et `le-coffre/` tiennent les échéances et l'extraction. Leur absence ici est un choix documenté, pas un manque.

Conclusion : **aucun code vivant à fusionner**. Le dépôt autonome peut être archivé comme archive historique des modules retirés ; il ne doit pas être repris comme base de développement.

### Autres dépôts indépendants à conserver
- `Lefouzebreizh/lefouzebreizh.github.io`
- `Lefouzebreizh/tpchiffrage`
- `Lefouzebreizh/atelier-ia`

Ils restent indépendants tant qu’un audit dédié n’a pas conclu qu’ils sont remplacés par une version dans `amorce`.

Audit dédié du 9 décembre 2026 pour `atelier-ia` : **il n'est pas remplacé par `amorce/artisan-express`**. Ce sont deux couches complémentaires — `atelier-ia` est l'outil interne (moteur de copilote devis avec validation des réponses d'agents, pipeline de prospection local), `amorce/artisan-express` est la page de vente publique (formulaire → courriel). Le seul recouvrement est la prospection, présente des deux côtés sous des formes différentes ; à arbitrer plus tard, sans urgence.

Ménage du 9 décembre 2026 : `artisan-express-v2`, `audit-ia`, `ensemble-pour-sorienter` et `roussy_et_zephy` ont été archivés sur GitHub (lecture seule, restaurables).

## Dépôts historiques identifiés

- `Lefouzebreizh/artisan-express-v2` → remplacé par `amorce/artisan-express`
- `Lefouzebreizh/audit-ia` → remplacé par `amorce/audit-landing` + `amorce/audit-radar`
- `Lefouzebreizh/ensemble-pour-sorienter` → remplacé par le parcours Orientation dans `ensemble-face-aux-demarches`
- `Lefouzebreizh/ensemble-pour-entreprendre` → déjà archivé

Les README des trois premiers dépôts ont été marqués explicitement comme historiques pour éviter toute reprise accidentelle.

## À retenir

**Ne jamais choisir un projet parce que son nom “ressemble au bon”.**
Toujours vérifier ce registre puis le projet Vercel réellement relié avant de modifier ou déployer.
