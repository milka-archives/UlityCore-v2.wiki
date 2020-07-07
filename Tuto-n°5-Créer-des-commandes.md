# Définir, modeler et savourer !
#### Sah quel plaisir

#### depuis UlityCore v2.3





### Créer une Class de commande:

    public class ExempleCommand extends CommandManager.Assisted {
        public ExempleCommand(CommandMap commandMap, JavaPlugin plugin) {
            super(plugin, "exemple");
    
    
            registerCommand(commandMap);
        }
    
        @Override
        public void exec(CommandSender sender, Command command, String label, String[] args) {
    
            if (arg.isNumber(0)) {
                sender.sendMessage("Nombre: " + args[0]);
            } else {
                sender.sendMessage("le premier argument n'est pas un nombre, peut être qu'il existe pas");
            }
            /* un simple check */


            // @@  @@  @@  @@  @@


            if (arg.requiredNumber(0)) {
                sender.sendMessage("Ouf, un nombre: " + args[0]);
            } else {
                // pas besoin d'envoyer une erreur, l'executeur l'a déjà reçu.
                // la balise else n'a pas vraiment d'utilité dans ce cas-ci, sauf pour des cas complexes.
            }
            /* un check plus poussé renvoyant une erreur si falsy */


            // @@  @@  @@  @@  @@


            if (arg.requiredPlayer(1)) {
                sender.sendMessage("Ouf, nom du joueur: " + arg.getPlayer(1).getName());
            }
            /* un check plus poussé renvoyant une erreur si falsy */


            // @@  @@  @@  @@  @@

    
            /* sinon, on peut définir un status: */
            setStatus(Status.SYNTAX);
            setStatus(Status.NOPERM);
            setStatus(Status.PLAYER_ONLY);
            setStatus(Status.SUCCESS);
        }
    
    }


### Register la commande
Dans la méthode `onLoad()` de votre plugin,
Invoquez une instance de la Class de commande, dans la balise qui vérifie `Api.ok` (souvenez-vous du tuto n°1):

    new ExempleCommand(Api.Bukkit.commandMap, this);

Le premier argument est la commandMap de bukkit, une sorte de liste de commande où l'on va ajouter cette nouvelle commande.

Le second argument est juste l'instance de la class principale de votre plugin, de type Plugin.