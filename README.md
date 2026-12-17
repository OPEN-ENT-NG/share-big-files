# À propos de l'application Poste-fichiers

* Licence : [AGPL v3](http://www.gnu.org/licenses/agpl.txt) - Copyright Région Hauts-de-France (ex Picardie)
* Développeur(s) : ATOS, Edifice
* Financeur(s) : Région Hauts-de-France (ex Picardie)
* Description : Service d'échange de fichiers volumineux.

# Documentation technique

## Prérequis

L'application stocke les fichiers déposés dans un des trois stockages gérés par Ent-core, à déclarer dans la configuration (`ShareBigFiles.java`, au démarrage) : `file-system` (utilisé par le template), `s3` ou `swift`.

## Construction

<pre>
		./build.sh init clean install
</pre>

Le build tourne dans Docker (front npm + gulp, puis backend Maven). `init` génère le `.env` et le `build.compose.yaml` utilisés par les commandes suivantes.

## Déployer dans ent-core


## Configuration

Dans le fichier `/share-big-files/deployment/sharebigfiles/conf.json.template` :

Configurer l'application de la manière suivante :
<pre>
{
      "name": "fr.openent~share-big-files~${shareBigFilesVersion}",
      "config": {
        "main" : "fr.openent.sharebigfiles.ShareBigFiles",
        "port" : 8052,
        "app-name" : "ShareBigFiles",
    	"app-address" : "/sharebigfiles",
    	"app-icon" : "sharebigfiles-large",
        "app-type" : "END_USER",
        "host": "${host}",
        "ssl" : $ssl,
        "auto-redeploy": false,
        "userbook-host": "${host}",
        "integration-mode" : "HTTP",
        "app-registry.port" : 8012,
        "mode" : "${mode}",
        "entcore.port" : 8009,
        "file-system" : {
          "path" : "/srv/sharebigfiles",
          "flat" : false
        },
        "expirationDateList" : [1,5,10,30],
        "maxQuota" : 2147483648,
        "purgeFilesCron" : "0 0 23 * * ?",
        "enableCheckFileCron": true,
        "enableCleanFileCron": false
     }
}
</pre>
Le bloc `file-system` peut être remplacé par un bloc `s3` ou `swift` (stockage objet) ; un des trois est obligatoire.

Les paramètres de configurations suivant peuvent être omis et comportent les valeurs par défaut spécifiées ci-dessus (Extrait de configuration) :
 - "expirationDateList": Liste d'entier (ordre croissant) qui représente la gamme de jours d'expiration disponibles dans l'IHM

 - "maxQuota" (défaut 1073741824) et "maxRepositoryQuota" (défaut 1099511627776, absent du template) : valeurs en octets, respectivement le quota alloué à chaque usager et la taille maximale du stockage.

 - "purgeFilesCron" : Expression Quartz. Tâche planifiée gérée par le "verticle" qui permet de nettoyer les fichiers qui ont atteint la date d'expiration au passage de celle-ci.

 - "enableCheckFileCron" (défaut true) et "enableCleanFileCron" (défaut false) : après la purge, le cron vérifie si les fichiers expirés sont encore présents sur le stockage et marque ceux à supprimer ; avec `enableCleanFileCron` à true, il les supprime ensuite du disque. À false, la vérification ne fait que marquer et journaliser.

Il n'y a plus de route à déclarer : dans le springboard, Traefik envoie `/sharebigfiles` au module, que vertx-service-launcher enregistre automatiquement (préfixe tiré de `path-prefix`, ou à défaut du nom de la classe `main` en minuscules).



# Présentation du module

## Fonctionnalités

Poste-Fichiers est un outil de partage de fichiers volumineux.
Il vous permet de partager du contenu de type fichier avec vos groupes ou un utilisateur particulier.

Des permissions sur les différentes actions possibles sur les fichiers, dont la contribution et la gestion, sont configurées dans Poste-Fichiers (via des partages Ent-core) :

 - Le droit de lecture, correspondant à qui peut consulter et télécharger le fichier
 - Le droit de contribution permet quant-à-lui, en sus, de permettre à l'usager de consulter le journal de téléchargement
 - Enfin le droit de gestionnaire permet de partager à l'usager toutes les actions disponibles dans l'application pour ce fichier.

Poste-Fichiers met en œuvre un comportement de recherche sur le nom et la description des fichiers.

## Modèle serveur

Le module serveur utilise un contrôleur et une tâche planifiée (cron).

Le contrôleur`ShareBigFilesController`, correspond au point d'entrée de l'application, permet notamment l'établissement de :
 * L'exposition des micro-services REST,
 * La sécurité globale

Le service `ShareBigFilesService` offre une interface de comportement particulier en dehors de mécanisme CRUD comme l'établissement des traitements avec le système de stockage objet et certaines opérations sur la collection Mongo.

Le contrôleur et le service étendent les classes du framework Ent-core exploitant ainsi l'API Swift et le client Mongo.

Le module serveur met en œuvre un évènement issu du framework Ent-core :

* `ShareBigFilesSearchingEvents` : Logique de recherche

Deux jsonschema permettent de vérifier les données reçues par le serveur, il se trouve dans le dossier "src/main/resources/jsonschema" :

 - deletes.json utilisé par le service de destruction de masse de fichier.
 - update.json utilisé par le service de mise à jour des métadonnées associées au fichier (label, description et date d'expiration)

## Modèle front-end

Le modèle Front-end manipule un objet model `Upload` et fournit une collection (liste) d'objet `uploads`.

Le contrôleur `SharebigfilesController` assure le routage des URLs de type (#)  et l'exposition de fonctions du model aux vues.
