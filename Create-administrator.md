Si vous avez perdu tout accès à PmaControl, (LDAP, compte SuperAdmin, etc...), vous avez la possibilité de créer un nouvel utilisateur avec les droits SuperAdmin avec la commande suivante. 

```
cd /srv/www/pmacontrol && ./glial install createAdmin
```

> Ce compte ne passe pas par le LDAP si ce dernier est activé.