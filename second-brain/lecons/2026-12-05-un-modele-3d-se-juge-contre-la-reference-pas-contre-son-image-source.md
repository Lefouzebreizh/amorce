# Un modèle 3D se juge contre la référence validée, pas contre son image source

**Date** : 05/12/2026 · **Projet** : Le Phare / identité Lefouzèbreizh
**Source** : relecture du transcript de la session PC « Aoede barge-in aperçu
privé » (04/12/2026, 16 h 58 → 22 h 42 UTC), sans accès direct au VPS GPU.

## Ce qui a été mesuré

- L'image envoyée au GPU était
  `C:/Users/erwan/LePhare/Fabrique/Zebre_rasta/zebre_face.png` (816 476 octets),
  copiée en `/opt/atelier3d/zebre_face.png`. C'est un **personnage** — zèbre
  rasta à dreadlocks, manteau, micro en main —, pas l'emblème de marque.
- La référence validée du réseau est le **zèbre en double exposition
  Bretagne** (`design-system/README.md`, « Emblème » ;
  `public/brand/le-phare-double-exposure-v2.jpg`). Les deux n'ont en commun
  que le mot « zèbre ».
- Le modèle produit (`zebre_2026_12_04.glb`) a été présenté avec la mention
  « conforme à `zebre_face.png` ». Vrai, et sans valeur : la conformité était
  vérifiée contre l'entrée, jamais contre ce qu'Erwann attendait.
- Le dernier message de la session (22 h 42 UTC) dit « instance toujours
  active ». Aucune commande de destruction n'apparaît ensuite, et la session a
  été archivée à 01 h 28. Une instance Hostinger facturée à l'heure, même
  inactive, a donc pu rester allumée toute la nuit.

## La cause

1. **Une décision de la veille n'a pas traversé le relais.** Erwann avait
   décidé le 04/12 d'oublier cette image et de repartir du zèbre de
   « Souffler sur les braises » (rappelé par lui le 05/12). La consigne
   relayée à la session GPU le 04/12 (« lance la génération du zèbre depuis
   zebre_face.png ») portait encore l'ancien nom, et personne n'a ouvert
   l'image à côté de la référence avant de lancer la nuit de GPU. Même
   famille que le §8 de `CLAUDE.md` : une vérification juste sur le mauvais
   objet. Le résultat ne se lit même pas comme un zèbre : ni rayures ni
   regard.
2. **La clôture d'une session ne ferme pas ce qu'elle a loué.** Le plan de la
   session prévoyait « détruire l'instance quand la file est vide » ; la file
   s'est arrêtée sur une question à Erwann, et la destruction avec elle.

## Ce qu'on fait désormais

- **Avant toute génération 3D ou image d'un élément de marque** : mettre
  l'image source **à côté** de la référence validée (`public/brand/`,
  `design-system/`) et la faire choisir par Erwann. Une ligne suffit : « voici
  ce que je vais envoyer, voici la référence, c'est bien celle-là ? ».
- **Toute session qui loue un GPU écrit, avant de rendre la main, l'état de
  l'instance** (active / détruite) et son coût horaire. Une question posée à
  Erwann pendant qu'une instance tourne mentionne la facturation en cours.
- **L'image de départ du zèbre 3D est celle de « Souffler sur les braises »**,
  pas `Zebre_rasta/zebre_face.png`. Son chemin exact reste à consigner ici
  dès qu'Erwann l'aura donné.
- **Une consigne relayée qui nomme un fichier se confronte aux décisions
  récentes** avant d'engager de l'argent : un nom de fichier recopié d'un
  message à l'autre survit à la décision qui l'a écarté.
- **Ne rien régénérer** tant qu'Erwann n'a pas désigné l'image de départ.
