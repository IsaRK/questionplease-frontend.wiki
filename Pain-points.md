# Pain points

## Azure Authentification avec l'authorization Code Flow.

### Il y a une multitude de doc Azure ... trop de doc ?

La très grande majorité des tutoriels utilisent l'exemple d'une API souhaitant récupérer les infos Microsoft Graph API - ce qui n'est pas exactement mon use case. 
Mon use case : mon API doit juste vérifier la validité de l'AccessToken fourni et l'identité du compte associé - pas besoin de récupérer les infos de comptes de la Graph API.
Tout est une question de config Azure (pas de code supplémentaire à faire).

### Besoin de modifier manuellement le manifeste pour avoir un AccessToken V2

Il y a une config à faire qui est très mal expliquée sur les doc Microsoft : lorsqu'on enregistre une authentification Authorization Code Flow sur Azure et qu'on utilise un endpoint Azure AD v2 : l'ID Token retourné est bien en mode V2 mais l'access Token reste en mode V1 !
Il faut manuellement changer le manifest de l'enregistrement de l'application : passer la propriété AccessTokenAcceptedVersion de null à 2.

Là encore, il faut trouver la bonne doc Microsoft (https://docs.microsoft.com/en-us/azure/active-directory/develop/reference-app-manifest) - qui date de moins d'un mois.
Ou la bonne question StackOverflow : https://stackoverflow.com/questions/54021452/azure-ad-how-to-obtain-v2-access-token

Erreur si ce paramètre n'est pas changé : Erreur d'authorization 503 lorsque l'API essaie de valider l'access Token.
Comment j'ai trouvé la rootcause : en décodant mon AccessToken retourné par Azure à l'aide de https://jwt.ms/

### Tous les choix de type de comptes supportés ne sont pas visibles

Sur la page d'enregistrement d'une application Azure, tous les choix "Supported Account Types" ne sont pas visibles !
Dans mon cas, j'avais uniquement le choix entre Single Tenant et Multi Tenant.
Le problème : mon application a également besoin d'authoriser les "Personal Microsoft Accounts" (MSA) et il me faut donc le choix "Accounts in any organizational directory (Any Azure AD directory - Multitenant) and personal Microsoft accounts (e.g. Skype, Xbox)"
Pour pouvoir authoriser ce type de comptes, il faut manuellement modifier le manifeste. Bug Azure ?

Pour rappel : 
Une application single tenant est une application dans laquelle chaque type de client aura sa version dédiée.
Une application multi-tenant est par contre capable de s’adapter à la typologie du client.

