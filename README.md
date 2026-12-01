<p align="center"><img src="banner.svg" alt="MonolithStack Studio : votre serveur local Apache, PHP et MariaDB" width="100%"></p>

# MonolithStack Studio

Serveur local **gratuit** pour apprendre, enseigner et développer : Apache, PHP,
MariaDB et phpMyAdmin, pilotés depuis un tableau de bord clair, avec un
gestionnaire de bases de données intégré.

> Version **0.6.0** · Windows 64 bits (installateur ou archive ZIP)
> Gratuit pour l'apprentissage, l'enseignement et le développement local —
> voir [LICENCE.md](LICENCE.md)

Présentation : <https://lab-de-la-forge.github.io/monolithstack-studio/>

## Télécharger

Récupérez le fichier **`MonolithStack-Studio-Setup-<version>.exe`** dans la
section **Releases** de ce dépôt, en choisissant la dernière version publiée.

Les nouveautés de chaque version sont listées dans le [CHANGELOG](CHANGELOG.md).

## Démarrer

1. Lancez l'installateur et suivez l'assistant (droits administrateur requis).
2. Ouvrez **MonolithStack Studio**.
3. Cliquez sur **Tout démarrer**.
4. Ouvrez **Sites locaux**, puis **Nouveau site** : il sera accessible sur
   `nom.localhost`.

Le redistribuable **Microsoft Visual C++ x64** récent doit être installé.

### Avertissement Windows au premier lancement

L'application n'est pas signée numériquement. Windows peut afficher
*« Windows a protégé votre ordinateur »* :

1. cliquez sur **Informations complémentaires** ;
2. puis sur **Exécuter quand même**.

Sur un poste d'entreprise ou d'établissement, un antivirus ou une politique de
sécurité peut bloquer ce type de fichier : contactez alors votre
administrateur.

## Fonctionnalités

- **Tableau de bord** : démarrer, arrêter et redémarrer Apache et MariaDB, état
  visible, journal filtrable.
- **Sites locaux** : un dossier et une adresse `.localhost` par site.
- **MonolithStack Data**, le gestionnaire de bases intégré :
  - parcours et modification des lignes, tri, filtres, pagination ;
  - structure, index et clés étrangères ;
  - **listes de choix sur les clés étrangères** à la saisie ;
  - éditeur SQL avec **autocomplétion**, favoris et historique ;
  - **onglets de requêtes** exécutées en parallèle, avec mode côte à côte ;
  - **zoom** et **mode présentation** pour la vidéoprojection ;
  - concepteur, générateur de requêtes, recherche ;
  - routines, déclencheurs, événements et comptes ;
  - import SQL et CSV ; export SQL, CSV, JSON et Markdown.
- **phpMyAdmin** reste disponible.
- **Diagnostic** : fichiers, ports, Visual C++, chemins.
- Ports modifiables, démarrage automatique des services, thèmes clair et sombre.

## Composants inclus

| Composant | Branche | Site officiel |
|---|---|---|
| Apache HTTP Server | 2.4 (distribution Apache Lounge) | <https://httpd.apache.org/> |
| PHP | 8.3 | <https://www.php.net/> |
| MariaDB Server | 11.4 LTS | <https://mariadb.org/> |
| phpMyAdmin | 5.2 | <https://www.phpmyadmin.net/> |

Chacun reste soumis à sa propre licence.

## Vos données

- Les serveurs n'écoutent que sur votre poste (`127.0.0.1`).
- Aucun compte à créer.
- Tout est rangé dans `C:\MonolithStack` : `htdocs` (sites), `data` (bases),
  `conf` (configuration), `logs` (journaux).
- Réglages personnels : `conf/apache-perso.conf` et `conf/mariadb-perso.ini`.
- **Sauvegardez vos bases** (bouton *Sauvegarder*) et copiez le dossier
  `htdocs` avant un changement de poste.

## Limites connues

- **Développement et apprentissage uniquement** : le compte `root` n'a pas de mot
  de passe. N'utilisez pas l'outil pour un site en production.
- Si vous définissez un mot de passe `root`, l'écran Bases, phpMyAdmin et
  l'arrêt propre ne fonctionnent plus. MonolithStack Data demande alors le mot
  de passe, sans l'enregistrer.
- MonolithStack Data ne couvre pas le partitionnement, la réplication, le suivi
  des versions, les données géographiques ni l'export XML ou PDF.
- Renommer ou copier une base ne transfère pas les droits des comptes.
- Une seule version de PHP.
- Après une fermeture forcée, des processus `httpd.exe` ou `mariadbd.exe`
  peuvent rester actifs.

## Questions fréquentes

**Un serveur ne démarre pas.**
Ouvrez la page **Diagnostic** et le journal. Les causes courantes sont un port
déjà utilisé (autre serveur local, par exemple) ou Visual C++ absent.

**Un dossier ajouté à la main dans `htdocs` n'apparaît pas dans les sites.**
Seuls les sites créés depuis l'application y sont listés. Le dossier reste
accessible sur `localhost/nom-du-dossier`.

**Puis-je en donner une copie à un collègue ou à un camarade ?**
Non pour MonolithStack Studio : indiquez plutôt l'adresse de téléchargement.
Les composants tiers gardent les droits prévus par leurs licences. Voir
[LICENCE.md](LICENCE.md).

## Licence

© 2026 Mickaël MURMANN. Tous droits réservés sur MonolithStack Studio. Les
composants tiers sont soumis à leurs propres licences. Détails dans
[LICENCE.md](LICENCE.md).

L'application est fournie sans garantie : sauvegardez vos données.

## Contact

Mickaël MURMANN
