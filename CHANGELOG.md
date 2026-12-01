# Historique des versions

Les versions les plus récentes sont en haut.

## 0.6.0

- **Zoom** séparé sur la requête SQL et sur les résultats (100 à 300 %), avec
  possibilité d’afficher une seule des deux zones.
- **Mode présentation** (`F8`) pour la vidéoprojection : interface allégée,
  texte agrandi, tables et thème clair à la demande.
- Autocomplétion : `INNER`, `LEFT`, `RIGHT` et `CROSS JOIN` proposés partout,
  y compris après une première jointure ; la condition de la table jointe est
  suggérée en premier.
- Coloration SQL complétée (`RIGHT`, `OUTER`, `CROSS`, `DISTINCT`, `UNION`,
  `BETWEEN`, `AVG`, `MIN`, `MAX`…) et formatage des jointures sur des lignes
  séparées.

## 0.5.0

- **Onglets de requêtes SQL** dans MonolithStack Data : exécution en parallèle,
  annulation, base propre à chaque onglet, mode côte à côte et rechargement des
  onglets au redémarrage (sans les résultats).
- **Type de colonne** : liste complète groupée par famille, champ taille ou
  valeurs adapté, options UNSIGNED et AUTO_INCREMENT.
- Avertissement avant un changement de type risqué pour les données, et type
  verrouillé pour les colonnes liées par une clé étrangère.

## 0.4.1

- **Dossier de données : `C:\MonolithStack`**. Un dossier `C:\LocalStack` d'une
  version précédente est renommé au premier lancement, avec ses bases, sites et
  réglages. Si le renommage échoue, il reste utilisé et un message l'indique
  dans le journal.
- La variable `MONOLITHSTACK_HOME` permet de choisir un autre dossier.

## 0.4.0

- **Nouveau nom : MonolithStack Studio**, avec un nouveau logo et une couleur
  d'accent orange.
- Le gestionnaire de bases s'appelle désormais **MonolithStack Data**.
- Les favoris et l'historique SQL d'une version précédente sont repris au
  premier lancement (fermez l'ancienne application avant).
- Une ancienne version installée avec un installateur est à désinstaller : les
  deux ne se remplacent pas.

## 0.3.1

- **Listes de choix sur les clés étrangères** : à l'insertion et à la
  modification, choisissez une ligne existante avec son libellé, avec recherche
  dans la liste.

## 0.3.0

- **Gestionnaire de bases intégré** : parcours et modification des lignes,
  structure, index et clés étrangères, SQL avec autocomplétion, favoris et
  historique, concepteur, routines, déclencheurs, événements, comptes, import et
  export.

## 0.2.0

- **Nouvelle interface** en tableau de bord, plus épurée.
- Témoins d'état pour Apache et MariaDB : en marche, arrêté, en démarrage.

## 0.1.0

- Première version : Apache, PHP, MariaDB et phpMyAdmin, sites locaux, bases de
  données, diagnostic et réglages.
