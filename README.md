# drupal-autoupdate

Mises à jour Composer **automatiques** d'un Drupal 11+ : chaque nuit, le core et les modules
passent à leurs dernières versions **mineures et patchs** (jamais de majeure), avec sauvegarde,
tests et **retour arrière automatique** en cas d'échec. Le résultat est envoyé sur Discord.

Aucune action humaine n'est nécessaire dans le cas courant. Le serveur prend de l'avance sur le
`composer.lock` du dépôt, et c'est voulu (voir [Déploiement](#déploiement)).

## Ce qui se passe chaque nuit

1. Calcul du nouveau `composer.lock`, sans rien installer. Sur une installation `--no-dev`, les
   paquets de `require-dev` sont ignorés : leur mise à jour seule ne coupe pas le site.
2. **Garde-fous**, qui annulent avant toute modification :
   - aucune majeure sur les paquets de `composer.json` ni sur un paquet Drupal (core, module,
     thème). Une bibliothèque transitive peut changer de majeure si un paquet autorisé l'exige
     (`drupal/core-recommended` le fait entre deux mineures du core) ;
   - aucune version publiée depuis moins de *N* jours (réglage « âge minimal »), sauf si une faille
     de sécurité touche une version installée ;
   - aucun nouveau plugin Composer non autorisé dans `allow-plugins`.
3. Tests HTTP de référence, [barrière](#barrière) et mode maintenance, dump de chaque base
   (caches, sessions, verrous et journal `watchdog` sans leurs données), vérifié complet.
4. `composer install`, `drush updatedb` et `drush cache:rebuild` sur chaque site, sortie du mode
   maintenance, tests internes, levée de la barrière, tests des URLs externes. Un test en échec est
   rejoué trois fois à cinq secondes d'intervalle avant de conclure.
5. **En cas d'échec** : barrière, ancien lock réinstallé, bases restaurées sans être vidées au
   préalable (import rejoué jusqu'à trois fois), tables comparées une à une à la sauvegarde,
   maintenance rétablie. Si ce retour arrière échoue, les exécutions suivantes sont refusées
   jusqu'à un [acquittement](#ce-qui-demande-une-action-humaine).
6. **En cas de succès** : relevé de la config modifiée par les update hooks, pour la préserver aux
   déploiements suivants (voir [Déploiement](#déploiement)).
7. Notification Discord (rien n'est envoyé quand tout est déjà à jour), historique visible dans
   Drupal et dans le rapport d'état.

## Compatibilité : à vérifier avant d'installer

Inspecter le projet sur ces points. Un seul « non » sur les quatre premiers rend le module
inutilisable en l'état.

| Point | Pourquoi | Comment vérifier |
| ----- | -------- | ---------------- |
| Le code vit sur un disque **persistant** du serveur (classique, ou bind mount Docker type `./drupal:/opt/drupal`) | une mise à jour faite dans un code **intégré à l'image** (`COPY` + `composer install` au build) ou dans un `vendor/` **reconstruit par la CI** puis copié est perdue au déploiement ou à la recréation du conteneur suivants | `Dockerfile`, `compose*.yml`, workflow de CI |
| `proc_open` est autorisé pour le PHP en ligne de commande | l'outil lance composer et drush | `php -r 'var_dump(function_exists("proc_open"));'` |
| Composer est disponible là où tourne l'outil | il calcule et installe les mises à jour | `composer --version` (sinon option `--composer`) |
| Base MySQL/MariaDB | seule base que sait restaurer le retour arrière | `drush status --field=db-driver` |
| Drupal 11.2+, Composer 2.4+, drush dans `vendor/bin` | API utilisées | `check` |
| Sortie Internet, ou proxy déclaré dans l'environnement (`http_proxy`, `https_proxy`) **du conteneur ou du shell du cron** | Packagist, drupal.org et Discord | `env \| grep -i proxy` à l'endroit où tournera la commande |
| `memory_limit` PHP **sous cron** de 512 Mo ou plus | `updatedb` dépasse souvent 128 Mo, alors que `check` et `--dry-run` passent | `php -r 'echo ini_get("memory_limit");'` dans l'environnement du cron, pas dans un shell interactif |
| Comment le code arrive sur le serveur (script après `git reset --hard`, `git pull` manuel…) | il faut y insérer `reconcile` | script de déploiement, workflow de CI |
| Multisite : liste des sites et leurs URIs drush | `updatedb` doit être joué sur chacun | `web/sites/*/settings.php`, `sites.php` |

## Installation

Compter dix minutes par projet. Les chemins sont relatifs à la **racine Composer**, celle qui
contient `composer.json` (parfois un sous-dossier `drupal/`).

1. **Paquet**

   ```
   composer require netcom/drupal-autoupdate
   ```

2. **Module** : `drush en netcom_autoupdate`, puis `drush config:export` pour le versionner. Sur un
   projet dont la base locale est partagée avec un serveur, ajouter plutôt
   `netcom_autoupdate: 0` à `core.extension.yml` à la main et déployer.

3. **Réglages**, sur **chaque environnement** : *Configuration › Système › Mises à jour
   automatiques* (`/admin/config/system/autoupdate`). Ils sont stockés en State : ils ne partent pas
   dans la config exportée, et le webhook reste hors de git.
   - cocher **Activer** ;
   - renseigner l'**environnement** (`ppd`, `prod`) et le **webhook Discord** ;
   - **âge minimal** : `0` en préproduction, `3` en production. La préproduction reçoit ainsi
     chaque version trois jours avant la production ;
   - **multisite** : une URI drush par site dans « Sites », site par défaut compris (`check` échoue
     s'il en manque un) ;
   - **chemins testés** : une page réellement rendue en anonyme sur chaque site, `/user/login` par
     défaut. Éviter `/` et les routes d'API : une redirection ou un 401/403 ne prouve pas que Drupal
     rend une page.

   ⚠️ Les réglages sont **dans la base** : après une copie de base entre environnements (prod →
   ppd), ils sont ceux de l'environnement d'origine (environnement, âge minimal, sites, webhook).
   Les revérifier.

4. **Barrière** : ajouter le bloc de la section [Barrière](#barrière) en tête de chaque
   `settings.php`, le commiter et le déployer.

5. **Prérequis** :

   ```
   vendor/bin/drupal-autoupdate check
   ```

   Corriger chaque `[ÉCHEC]`. Les `[ATTENTION]` sont informatifs.

6. **Tâche cron** du serveur, lancée avec l'utilisateur **propriétaire du code** (pas `www-data`) :

   ```
   # Sans Docker
   0 23 * * * cd /var/www/projet && vendor/bin/drupal-autoupdate >/dev/null 2>&1

   # Avec Docker (le dossier de travail de l'image drupal est la racine Composer)
   0 23 * * * docker exec projet-drupal-1 vendor/bin/drupal-autoupdate >/dev/null 2>&1
   ```

   ⚠️ `-T` n'existe que pour `docker compose exec` : `docker exec -T` échoue, et en silence avec la
   redirection vers `/dev/null`.

   Sans `crontab` sur le serveur, un timer systemd fait l'affaire : un service `Type=oneshot` avec
   `User=` un membre du groupe `docker` et la commande ci-dessus en `ExecStart` (chemin absolu de
   `docker`), plus un timer `OnCalendar=*-*-* 23:00` et `Persistent=false`, pour qu'un redémarrage
   ne lance pas la maintenance en pleine journée.

   **Plesk** : sous cron, `/opt/plesk/php/<version>/bin/php` charge le `php.ini` global de Plesk
   (128 Mo), pas celui du vhost que phpenv applique en shell. `PHPRC`, hérité par composer et
   drush, rétablit celui du vhost. PHP va en tête du `PATH`, car composer et drush passent par
   `env php` et `/usr/bin/php` peut être une autre version :

   ```
   # /etc/cron.d/projet-autoupdate
   PATH=/opt/plesk/php/8.4/bin:/usr/local/bin:/usr/bin:/bin
   0 2 * * * utilisateur_du_vhost cd /var/www/vhosts/domaine/httpdocs && PHPRC=/var/www/vhosts/system/domaine/etc/php.ini php vendor/bin/drupal-autoupdate 2>&1 | logger -t projet-autoupdate
   ```

   L'heure est libre. Si le rapport d'état ne voit passer aucune exécution pendant deux jours, il le
   signale.

7. **Déploiement** : adapter la procédure (section suivante).

8. **Vérifier** : `vendor/bin/drupal-autoupdate notify-test`, puis
   `vendor/bin/drupal-autoupdate run --dry-run`, qui affiche ce qui serait mis à jour sans rien
   modifier.

## Déploiement

Les mises à jour nocturnes ne sont **jamais commitées**. `vendor/` porte les versions réelles et la
base la config modifiée par les update hooks, alors que le `composer.lock` et la config du dépôt
sont en retard. Sans précaution, un déploiement réinstallerait les anciennes versions, puis
`config:import` annulerait ce que les mises à jour ont modifié dans la config.

`vendor/bin/drupal-autoupdate reconcile` règle ces deux problèmes. On le lance **après** la
récupération du code et **avant** `composer install` et `config:import` :

| Situation | Effet de `reconcile` |
| --------- | -------------------- |
| Le commit ne touche pas aux dépendances (cas courant) | le lock du serveur est restauré, `composer install` n'a rien à faire |
| Le commit ajoute ou modifie des dépendances | le lock du dépôt est gardé, et chaque paquet qu'il ferait reculer est remonté à la version du serveur |
| Une contrainte du dépôt impose une version plus ancienne | le recul est appliqué (le dépôt l'emporte) et signalé sur Discord |
| Config modifiée par une mise à jour, inchangée dans le dépôt | le fichier du dossier de config sync est réécrit avec la valeur de la mise à jour : `config:import` n'y touche pas |
| Le dépôt contient désormais cette même valeur (export en dev) | protection levée, plus rien à réécrire |
| Le dépôt contient une autre valeur pour cet élément | la version du dépôt l'emporte, protection levée, signalé sur Discord |

La comparaison porte sur le contenu, pas sur la mise en forme du YAML. Les fichiers réécrits ne
sont pas commités : ils le sont de nouveau à chaque déploiement, jusqu'à l'export en dev.
⚠️ Un `drush config:import` lancé à la main **sans** `reconcile` juste avant annule ces
modifications.

**Déploiement automatique** (script lancé après `git reset --hard`) : ajouter avant `composer install`

```bash
if [ -x vendor/bin/drupal-autoupdate ]; then
  vendor/bin/drupal-autoupdate reconcile
fi
```

**Déploiement manuel** : `git pull` refuse de s'exécuter tant que `composer.lock` est modifié
localement. Une mise à jour du core modifie aussi les fichiers de scaffold versionnés
(`web/.htaccess`, `web/sites/example.settings.local.php`, `web/robots.txt`…) : `git status` les
liste. Les remettre à l'état du dépôt ne perd rien, `composer install` les réécrit. La séquence
devient :

```
git checkout -- composer.json composer.lock <dossier(s) de config sync>
git checkout -- patches.lock.json 2>/dev/null   # si le projet en a un
git checkout -- <fichiers de scaffold listés par git status>
git pull
vendor/bin/drupal-autoupdate reconcile
composer install --no-dev
# … suite habituelle (drush updatedb, config:import, cache:rebuild)
```

## Ce qui demande une action humaine

Chaque cas est notifié sur Discord et enregistré dans l'historique.

| Notification | Cause | Action |
| ------------ | ----- | ------ |
| ⚠️ Config modifiée par les update hooks | une mise à jour a modifié la config active | rien d'urgent : `reconcile` la préserve aux déploiements. La versionner quand c'est possible : en dev, mettre à jour puis `drush config:export` |
| ⚠️ La version du dépôt remplace celle posée par les mises à jour | le dépôt porte une autre valeur pour un élément modifié par une mise à jour | vérifier que la valeur du dépôt est voulue |
| 🛑 Nouveau plugin Composer à autoriser | un paquet apporte un plugin absent de `allow-plugins` | l'ajouter au `composer.json` du dépôt et déployer |
| 🛑 Bloquée par le garde-fou | une contrainte de `composer.json` laisse passer une majeure (`*`, `>=`) | resserrer la contrainte (`^`) |
| ↩️ Échec, retour arrière effectué | `composer install`, `updatedb` ou un test HTTP a échoué, souvent un patch qui ne s'applique plus | corriger en dev, déployer ; la nuit suivante retentera |
| 🚨 Échec du retour arrière | rarissime : le site est peut-être cassé. Si la base n'a pas pu être restaurée, la barrière reste en place (503) | vérifier le site, [restauration manuelle](#restauration-manuelle) si besoin, puis `vendor/bin/drupal-autoupdate ack` |
| 🚨 Exécutions suspendues (chaque nuit) | retour arrière en échec non acquitté, ou barrière restée en place après une exécution tuée (mémoire, redémarrage) | idem |
| ❌ Prérequis non remplis | voir `check` | corriger |

`ack` rétablit le mode maintenance Drupal d'avant la mise à jour, lève la suspension et retire la
barrière. Il refuse tant que Drupal ne démarre pas (la barrière empêche alors l'installeur d'être
servi), sauf avec `--force`.

## Barrière

Le mode maintenance de Drupal est stocké en base : pendant une restauration, il disparaît avec les
tables, et une requête web peut écrire dans une table entre sa recréation et son import (doublon de
clé, import interrompu) ou se voir servir l'installeur. La barrière coupe le trafic web **avant**
tout accès à la base : tant que `.autoupdate/maintenance` existe, `settings.php` répond 503 à toutes
les URL (`index.php`, `core/install.php`, `update.php`), administrateurs compris. drush n'est pas
concerné. Le test est en PHP, il vaut quel que soit le serveur web (Apache, nginx, Plesk, Docker).

En tête de chaque `settings.php` (en multisite, celui de chaque site), juste après `<?php` :

```php
// drupal-autoupdate : coupe le trafic web pendant une mise à jour ou une restauration (README § Barrière).
if (PHP_SAPI !== 'cli' && is_file(dirname($app_root) . '/.autoupdate/maintenance')) {
  http_response_code(503);
  header('Retry-After: 300');
  exit('Site en maintenance, merci de revenir dans quelques minutes.');
}
```

`dirname($app_root)` est la racine Composer quand Drupal est dans un sous-dossier (`web/`). Si la
racine Composer est aussi la racine web, écrire `$app_root . '/.autoupdate/maintenance'` : `check`
indique le chemin attendu et échoue tant que le bloc manque. `.autoupdate/` est en `0711`, pour que
l'utilisateur du serveur web (`www-data` en Docker) puisse tester le fichier sans lister le dossier.

La barrière est posée pendant toute la mise à jour si « Mode maintenance » est coché, et toujours
pendant une restauration. Pour la poser ou la retirer à la main : `touch .autoupdate/maintenance`,
`vendor/bin/drupal-autoupdate ack`.

## Prérequis

Ils sont vérifiés par `check`, et à chaque exécution.

- Drupal **11.2+** (ou 12), PHP 8.3+, Composer **2.4+**, drush dans `vendor/bin`.
- Base **MySQL/MariaDB**, seule gérée par le retour arrière, et `mysqldump` ou `mariadb-dump` dans
  le `PATH`. L'image Docker officielle `drupal` n'en contient pas : ajouter `mariadb-client` au
  `Dockerfile`.
- [Barrière](#barrière) dans chaque `settings.php`.
- Aucune suspension en cours (voir `ack`).
- Droit d'écriture sur la racine Composer, `composer.lock` et `vendor/`.
- `composer.lock` cohérent avec `vendor/` (sinon, lancer `composer install` d'abord).
- `cweagans/composer-patches` : en 1.x, `"composer-exit-on-patch-failure": true` dans `extra` ; en
  2.x, `git` installé.

## Commandes

```
vendor/bin/drupal-autoupdate [run|check|reconcile|ack|notify-test] [options]
```

| Option | Rôle |
| ------ | ---- |
| `--dry-run` | `run` : affiche les mises à jour sans les appliquer (possible pendant une suspension) |
| `--force` | `run` : passe outre la case « Activer » (test manuel) ; `ack` : retire la barrière même si Drupal ne démarre pas |
| `--uri=URI` | site drush qui porte les réglages (multisite, si ce n'est pas le site par défaut) |
| `--root=DIR` | racine Composer, si la détection échoue |
| `--composer=CMD` | commande Composer, si elle n'est pas dans le `PATH` |

Journaux, sauvegardes (lock + dump de chaque base), dernier lock appliqué, barrière
(`maintenance`) et suspension (`critical.json`) : dossier `.autoupdate/` de la racine Composer. Il
s'exclut lui-même de git et bloque l'accès web par un `.htaccess`.

## Suspendre ou désinstaller

- **Suspendre** : décocher « Activer » dans les réglages. La tâche cron tourne toujours mais ne fait
  rien.
- **Désinstaller** : retirer **d'abord** la ligne de crontab, puis `drush pm:uninstall
  netcom_autoupdate` (ou la retirer de `core.extension.yml`), `composer remove
  netcom/drupal-autoupdate`, et l'appel à `reconcile` du script de déploiement. Le lock installé
  sur le serveur étant en avance sur celui du dépôt, commiter ce lock du serveur avant le
  déploiement suivant, sinon les paquets reculeront.

## Restauration manuelle

```
cd <racine Composer>
touch .autoupdate/maintenance   # barrière : plus aucune requête web n'atteint la base
cp .autoupdate/backups/<date>/composer.json .autoupdate/backups/<date>/composer.lock .
cp .autoupdate/backups/<date>/patches.lock.json . 2>/dev/null
composer install --no-dev
(umask 077 && cp .autoupdate/backups/<date>/db-0.sql.gz .autoupdate/restore.sql.gz)   # db-1, db-2… pour les autres sites
drush sql:query --file="$PWD/.autoupdate/restore.sql.gz" --file-delete
drush cache:rebuild && drush state:set system.maintenance_mode 0 --input-format=integer
vendor/bin/drupal-autoupdate ack   # vérifie que Drupal démarre, puis retire la barrière
```

- Travailler sur une **copie privée** du dump : `drush sql:query` le décompresse sur place.
  `--file-delete` supprime la version décompressée après un import réussi ; sinon,
  `rm .autoupdate/restore.sql`.
- Pas de `drush sql:drop` : le dump supprime et recrée chacune de ses tables, et un import
  interrompu se relance tel quel. Les tables créées par la mise à jour restent, sans effet en
  général (le retour arrière automatique, lui, les supprime).

## Limites

- Une majeure (core 12, module 3.x → 4.x) n'est **jamais** appliquée : elle reste un chantier
  manuel.
- Les tests HTTP détectent les erreurs fatales (réponse 500 ou plus), pas les régressions
  fonctionnelles. La préproduction, avec un âge minimal plus court, sert de canari.
- Le site est coupé (503) pendant le dump, `composer install` et `updatedb`, soit une à trois
  minutes. Un retour arrière y ajoute l'import de la base : plusieurs minutes selon sa taille
  (2 min 30 pour 32 Mo de SQL sur la préproduction CH Niort).
- Après un retour arrière, caches et journal `watchdog` sont vides et les utilisateurs déconnectés :
  ces tables sont sauvegardées sans leurs données.
