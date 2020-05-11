# Coucou les kiwis !

### Si vous lisez ce wiki c'est que vous souhaitez probablement créer un AddOn de UlityCore,

### Les tutos que je rédigerai permettront de vous apprendre à bien utiliser l'API que j'ai mis à disposition.

**-**

Au tout début, nous avons besoin d'importer UlityCore en dépendance dans votre IDE.

Une fois cela fait, créez le plugin avec sa MainClass et le plugin.yml.


Maintenant il est temps d'initializer l'API
* ajoutez dans le onEnable() : <pre><code>Initializer init = new Initializer(this);</code></pre>
* sautez deux lignes. lol.
* créez une condition: <pre><code>if (init.ok){ }</code></pre>
entre les accolades de cette condition se trouvera le code de l'Addon c'est à dire les définitions de commande, events, etc ...


⚠️ ℹ️ Si l'API rencontre une erreur, les AddOns se désactiveront par mesure de sécurité

