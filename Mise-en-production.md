### Mise à jour et lancement du bot

```sh
cd coding_factory_bot/coding_factory_discord_bot
mv dist bot_backup

git pull

npm run build

sudo systemctl restart discord_bot
```

## Déploiement des commandes serveur

Pour déployer les commandes serveur, il faut lancer la commande:

```shell
npm run deploy__server_commands
```

Cela prendra tous les fichiers présents dans le dossier `./src/commands/` et rendra accessible les commandes mises à jour sur le bot.
Ce processus est séparé de la mise en production du bot pour pouvoir mettre à jour les commandes sans avoir de downtime au niveau du bot.