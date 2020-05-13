# Se familiariser avec le module linguistique

### le module linguistique est multilingue (ou monolingue).
### Extrêmement simple à mettre en place et à utiliser.


## 1. Mettre en place
* Appelez la méthode <#>.reloadLang() de l'instance de l'Initializer lors du démarrage du plugin.
* créez un package **languages** ⚠️ à l'interieur du package contenant votre class principale.
* ajoutez vos fichiers de langue, d'extension .yml avec comme nom l'id de la langue au format 2 lettres.


## 2. Utiliser, récupérer les données de langue
* la class concernée est fr.ulity.core.api.Lang

Les méthodes de cette class sont:
* `reloadCore()` : reload les fichiers de langue du Core.
* `reloadAddons()` : reload les fichiers de langue de tous les Addons.
* `reloadOneAddon( plugin.getClass() )` : reload les fichiers de langue d'un Addons grace à la class de l'object plugin.
* `reloadAddons()` : reload les fichiers de langue de tous les Addons.

'

'

ℹ️ Obj correspond soit à un String étant la langue en ISO, soit un object player, proxiedPlayer ou soit sender.

* `get( Obj, exp )` :       Renvoie l'expression en fonction de Obj
* `get( exp )` :            Renvoie l'expression en fonction de la langue par défaut du serveur

* `getInt(Obj, exp)` :      Renvoie un entier en fonction de Obj
* `get( exp )` :            Renvoie un entier en fonction de la langue par défaut du serveur

* `getStringArray(Obj, exp)` :      Renvoie un array de type String en fonction de Obj
* `getStringArray( exp )` :         Renvoie un array de type String en fonction de la langue par défaut du serveur

* `getStringArrayColor(Obj, exp)` :      Renvoie un array de type String formaté de couleurs en fonction de Obj
* `getStringArrayColor( exp )` :         Renvoie un array de type String formaté de couleurs en fonction de la langue par défaut du serveur

* `getBoolean(Obj, exp)` :      Renvoie un booléen en fonction de Obj
* `getBoolean( exp )` :         Renvoie un booléen en fonction de la langue par défaut du serveur

