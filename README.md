# Veille technique SEO pour Claude

Plugin Claude : rédige l'e-mail de veille technique d'un client à partir de son
Google Sheet « Veille technique », et le livre dans Slack, prêt à copier.

Le Google Sheet est rempli par un programme à part. Le plugin lit, choisit et
rédige : il ne calcule rien et n'envoie aucun e-mail.

## Installer

1. Ajouter la marketplace : Claude, « Plug-ins », « Ajouter », « Ajouter une
   marketplace », `nocode-factory/plugin-whitelynx-veille-technique`, « Synchro »
2. Installer `veille-technique` depuis cette marketplace
3. Activer la synchronisation automatique de la marketplace, pour recevoir les
   mises à jour
4. Connecter Slack et Google Sheets ou Google Drive : « Plug-ins », « Connecteurs »,
   avec le compte Google qui possède les fichiers

## Utiliser

```
Rédige la veille technique avec le skill veille-technique.
Google Sheet : Veille technique NOM-DU-CLIENT
Canal Slack : #nom-du-canal
Signature : Prénom
```

Le canal doit être privé : il reçoit des données de clients.

## Publier une mise à jour

1. Modifier le plugin et augmenter `version` dans
   `plugins/veille-technique/.claude-plugin/plugin.json`
2. Vérifier : `claude plugin validate .`
3. Tester, puis fusionner sur `main` : la version part chez tous les utilisateurs

Aucune clé, aucun mot de passe, aucune donnée de client dans ce dépôt.
