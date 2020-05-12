# Propriétés de l'initializer
### ⚠️ ces propriétés ont une conséquence sur le comportement de votre Addon

Souvenez-vous dans le tuto n°1 nous avons évoqué d'initialiser l'Addon, mais sans préciser les propriétés.

Je vous fais donc une liste de ces propriétés:
* `<#>.requireVersion("2.0")` exigera que le Core soit au minimum à la version 2.0. Indispensable pour prévenir l'incompatibilité et empêcher l'Addon de se charger pouvant provoquer des erreurs parfois irréversibles.
* `<#>.reloadLang()` si l'Addon est dépendant d'un module linguistique, même monolinguistique, UlityCore en a une toute prête. cette propriété charge les fichiers de langue .yml situés dans le package **.languages**. Elle recharge si elle est ré-exécutée.
* `<#>.ok` n'est pas une méthode mais un field étant un booléen indiquant le status de l'Initializer. une valeur mise à **false** devrait empêcher l'Addon de se charger, et le désactive, dans le tuto n°1 vous devez avoir fait la condition qui test la valeur avant de register les commands et events.