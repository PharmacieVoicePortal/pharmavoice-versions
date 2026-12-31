# PharmaVoice — versions publiées

Ce dépôt est **public** et ne contient **aucun code source** : seulement les versions de PharmaVoice prêtes à installer
(dans l'onglet « Releases ») et la fiche qui annonce la dernière version.

## Pour la pharmacie
Rien à installer : ni git, ni compte GitHub. Sur le PC serveur de la pharmacie :

```
pharmavoice --version          version installée
pharmavoice --update           installe la dernière version (à partir de 20 h 00)
pharmavoice --update --ce-soir planifie l'installation à 20 h 00
```

Le titulaire peut aussi cliquer « Mettre à jour » dans l'application après 20 h 00. Seul le PC serveur télécharge ;
les postes et les téléphones se mettent à jour depuis lui, par le réseau local, à leur prochaine ouverture.

## Ce que contient une version
Chaque version `vMAJEUR.MINEUR.CORRECTIF` (même numéro pour le serveur, le poste de bureau et le téléphone) contient :

- `pharmavoice-serveur-X.Y.Z-windows.exe` : installateur du PC serveur (base de données et serveur) ;
- `pharmavoice-poste-X.Y.Z-windows.exe` et `latest.json` : poste de bureau et sa mise à jour automatique ;
- `pharmavoice-X.Y.Z.apk` : application Android ;
- `derniere-version.json` : la fiche lue par `pharmavoice --update` (format : `format/derniere-version.schema.json`).

La version marquée « Latest » est celle du canal **stable**. La version du canal **test**, installée d'abord dans une
pharmacie pilote, est annoncée par la fiche de la release fixe `canal-test` ; ses fichiers sont dans sa release
`vX.Y.Z`, marquée « Pre-release » jusqu'à son passage en stable.

## Sécurité
Chaque fichier et la fiche elle-même (`derniere-version.json.minisig`) sont signés. `pharmavoice --update` vérifie l'empreinte SHA-256 et la signature avec la clé publique
intégrée au programme, et refuse tout fichier qui ne correspond pas. On ne revient jamais à une version plus ancienne :
en cas d'échec, l'ancienne version et la sauvegarde faite juste avant sont remises.
