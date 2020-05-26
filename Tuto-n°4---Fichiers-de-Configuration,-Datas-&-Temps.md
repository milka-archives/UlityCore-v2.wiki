# Configurer, traiter & Stocker
#### Sah quel plaisir

### Préambule:
noms des class concernées:
* ``fr.ulity.core.api.Config`` : cette class gère les fichiers de configuration.
* ``fr.ulity.core.api.Data`` : cette class gère le stockage des données.
* ``fr.ulity.core.api.Temp`` : cette class gère les données temporaires, supprimées après le redémarrage du serveur.

## Constructeurs:
Le premier argument sera toujours le nom du fichier.

Le second argument est optionnel, il indique le répertoire du fichier relatif au répertoire de configuration d'UlityCore.

ℹ️ pour Temp, il n'y a aucun arguments, le fichier est mutualisé


## Exemples:
* ``Config kits = new Config("kits", "kits")`` : location du fichier: /plugins/UlityCore/kits/kits.yml
* ``Data playersData2 = new Data("playersData", "kits")`` : location du fichier: /plugins/UlityCore/kits/playersData.json

* ``Config kits = new Config( new File() | File )`` : location du fichier: chemin du fichier File
* ``Data playersData2 = new Data( new File() | File )`` : location du fichier: chemin du fichier File



* ``Temp kits = new Temp()`` : location du fichier: /plugins/UlityCore/data/temps.json

⚠️ ce fichier se reset à chaque redémarrage du serveur

'

'


Pour ces trois class, les méthodes sont les même.
UlityCore utilise la librairie [LightningStorage](https://github.com/JavaFactoryDev/LightningStorage) pour l'api du stockage, data et temp.

Je vous invite donc à vous référer à leur documentation, déjà existante.