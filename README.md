# Mini Mod Manager

Un gestionnaire de mods Minecraft qui tourne entièrement dans le navigateur. Il tient dans un seul fichier HTML, sans installation ni serveur : tu connectes ton dossier `mods`, et tu peux activer, désactiver, supprimer ou installer des mods depuis Modrinth.

## Fonctionnalités

- **Gestion des mods installés** : liste, filtre par nom, tri (nom, taille, état), activation/désactivation par interrupteur (renomme le fichier en `.jar.disabled`), suppression.
- **Recherche Modrinth** : recherche filtrée par loader (Fabric, Forge, NeoForge, Quilt) et par version de Minecraft, avec installation en un clic.
- **Import de modpacks `.mrpack`** : consultation du contenu (version de Minecraft, loader, fichiers) et téléchargement des fichiers hébergés sur Modrinth, avec barre de progression. Le glisser-déposer est pris en charge.
- **Profils** : mémorisent le loader et la version de Minecraft choisis, ainsi que le profil actif.
- **Export** de la liste des mods au format `.txt`.

## Prérequis

- Un navigateur basé sur Chromium qui prend en charge l'API *File System Access* (Brave, Chrome, Edge…). Firefox et Safari ne la prennent pas en charge.
- La page doit être ouverte en **HTTPS** (ou sur `localhost`). Un double-clic sur le fichier (`file://`) ne permet pas d'accéder au dossier dans la plupart des cas.
- Une connexion Internet pour la recherche Modrinth, l'installation et la bibliothèque JSZip (chargée depuis un CDN).

## Utilisation

1. Ouvre la page hébergée (voir ci-dessous).
2. Clique sur **Connecter le dossier mods** et sélectionne ton dossier `mods` (par exemple `.minecraft/mods`). Le navigateur te demande l'autorisation de lecture et d'écriture.
3. Dans l'onglet **Mes mods**, active, désactive ou supprime tes mods.
4. Dans l'onglet **Découvrir**, choisis le loader et la version de Minecraft, cherche un mod, puis clique sur **Installer**.
5. Dans l'onglet **Modpacks**, dépose un fichier `.mrpack` pour voir son contenu et installer les fichiers disponibles sur Modrinth.

> **Conseil** : fais une sauvegarde de ton dossier `mods` avant toute modification, surtout avant d'installer un modpack.

## Héberger sur GitHub Pages

1. Crée un dépôt et ajoute `MiniModManager-Web.html`. Renomme-le en `index.html` pour qu'il s'ouvre directement.
2. Dans **Settings → Pages**, choisis la branche `main` et le dossier `/ (root)`.
3. Après quelques minutes, la page est disponible en HTTPS à l'adresse indiquée par GitHub.

Tout autre hébergeur de pages statiques en HTTPS fonctionne aussi.

## Confidentialité

- Tes fichiers ne quittent jamais ton appareil : tout se passe dans le navigateur.
- Les seules requêtes réseau vont vers l'API et le CDN de Modrinth (recherche et téléchargements) et vers jsDelivr (bibliothèque JSZip).
- Les profils sont enregistrés dans le `localStorage` du navigateur.
- L'accès au dossier est accordé par le navigateur et reste révocable à tout moment dans ses réglages.

## Limites connues

- Les profils ne créent pas d'instances Minecraft isolées : ils mémorisent seulement le loader et la version.
- Les dépendances des mods ne sont pas résolues automatiquement.
- Dans un modpack, les fichiers à téléchargement externe (hors Modrinth) sont ignorés.
- Désactiver ou activer un mod copie puis supprime le fichier, ce qui peut prendre un moment sur les gros mods.
- Le navigateur demande de nouveau l'accès au dossier à chaque nouvelle session.

## Structure du projet

```
.
├── index.html   # l'application complète (HTML, CSS et JavaScript)
└── README.md
```

## Technologies

HTML, CSS et JavaScript natifs, [JSZip](https://stuk.github.io/jszip/) pour lire les `.mrpack`, et l'[API Modrinth](https://docs.modrinth.com/api/) pour la recherche et les téléchargements.
