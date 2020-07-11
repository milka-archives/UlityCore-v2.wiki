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

* `get( Obj, String: exp)` :       Renvoie l'expression en fonction de Obj
* `get( String: exp)` :            Renvoie l'expression en fonction de la langue par défaut du serveur

* `getInt(Obj, String: exp)` :      Renvoie un entier en fonction de Obj
* `get( String: exp)` :            Renvoie un entier en fonction de la langue par défaut du serveur

* `getStringArray(Obj, String: exp)` :      Renvoie un array de type String en fonction de Obj
* `getStringArray( String: exp)` :         Renvoie un array de type String en fonction de la langue par défaut du serveur

* `getStringArrayColor(Obj, String: exp)` :      Renvoie un array de type String formaté de couleurs en fonction de Obj
* `getStringArrayColor( String: exp)` :         Renvoie un array de type String formaté de couleurs en fonction de la langue par défaut du serveur

* `getBoolean(Obj, String: exp)` :      Renvoie un booléen en fonction de Obj
* `getBoolean( String: exp)` :         Renvoie un booléen en fonction de la langue par défaut du serveur

* `prepare( String: exp)` :         Depuis v2.3, renvoie un objet Prepared. Lire ci-dessous.

## Depuis la v2.3:

#### Description:
Le but de la création de cette Class est de faciliser le développement et la lecture du code lors de l'utilisation du module linguistique.

Les variables sont plus facile à être ajoutée.

Pour les envoies multiples à plusieurs joueurs, possiblement de différentes langues, l'exp sera et les variables seront définis qu'une seule fois et chaque joueurs recevra le message dans sa langue.

#### Class Prepared:

``constructor ( exp )``

``prefix ( String ) -> this`` --> défini un préfix, comme une couleur, etc ...

``suffix ( String ) -> this`` --> défini un suffix, comme un point, etc ...

``variable (String: variableName, String: remplacement) -> this`` --> défini la variable, au lieu du replaceAll() traditionnel :) 

``sendPlayer (Player | CommandSender)`` --> envoie l'output au joueur

``getOutput ()`` --> renvoie le résultat dans la langue du serveur

``getOutput (String iso | Player | CommandSender)`` --> renvoie le résultat dans la langue selon l'object

#### Exemples:

            Lang.Prepared prepared = Lang.prepare("exemple.commands.giveall.gived")
                    .variable("amount", "50 000");

            for (Player player : Bukkit.getOnlinePlayers()) {
                // imaginons un code qui $50 000 à player.
                prepared.sendPlayer(player);
            }
