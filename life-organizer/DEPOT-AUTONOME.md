# Dépôt autonome life-organizer — réconciliation du 9 décembre 2026

Ce fichier trace la comparaison entre ce dossier (`amorce/life-organizer`) et le
dépôt autonome `Lefouzebreizh/life-organizer`, réalisée le 9 décembre 2026
pendant le ménage GitHub.

## Ce que la comparaison a établi

- **34 fichiers communs ont divergé, 17 sont identiques.** Pour les fichiers
  divergents échantillonnés (organizer.py, SECURITY.md, interface_web/index.html,
  modules/upscale/traitement.py), la version d'ici est la plus récente : elle a
  absorbé les corrections de sécurité du dépôt autonome du 2 septembre 2026
  (21 h 24) dès le 2 septembre 23 h 51, puis continué (dédoublonnage du coffre
  le 3 septembre, chemins Windows vérifiés le 13 septembre).
- **Les fichiers présents uniquement dans le dépôt autonome ne sont pas des
  oublis.** Les modules `calendrier` et `scan_ocr` (commande, règles,
  traitement, tests) ont été **retirés de ce projet par décision du
  1er septembre 2026**, documentée dans leurs `__init__.py` conservés ici :
  « Life-Organizer range, il ne renomme pas et ne suit pas d'échéances. »
  `paper-manager/` tient les échéances, les abonnements, les résiliations et
  l'extraction de champs ; `le-coffre/` détecte aussi des échéances depuis la
  PR #685. Réimporter ces modules ici fabriquerait un second extracteur et un
  second suivi d'échéances dans le même dépôt.
- `noyau/documents.py` et `noyau/echeances_detectees.py` appartiennent au même
  périmètre retiré (pont scan_ocr → classement, détection d'échéance) et ne
  sont référencés nulle part dans ce dossier.
- Les fichiers propres à amorce (noyau/rapport.py, modules/nettoyage/variantes.py,
  tests de frontière réseau, permissions et plafond OpenCV) sont des ajouts
  postérieurs au portage.

## Conclusion

Il n'y a **aucun code vivant à fusionner** du dépôt autonome vers ici : la
fusion utile a déjà eu lieu début septembre 2026, et le reste relève d'une
décision d'architecture documentée. Le dépôt autonome peut être **archivé**
(lecture seule, restaurable) : il conserve, comme archive historique, les
modules retirés et leurs leçons — notamment celle du module calendrier :
« la date qui compte n'est pas l'échéance, c'est le dernier jour pour agir »,
à relire avant toute évolution de `paper-manager/core/calendrier.py`.

Le registre `CANONICAL-PROJECTS.md` a été corrigé en conséquence : son
ancienne conclusion (« une fusion de code est nécessaire avant toute
suppression ») décrivait les modules absents comme un manque, alors qu'ils
sont absents par décision.
