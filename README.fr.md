# Kacher — téléchargeur de vidéo, audio et directs pour Windows

[English](README.md) · [Русский](README.ru.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Français** · [日本語](README.ja.md) · [中文](README.zh.md)

**Kacher** est une application Windows 10/11 pour enregistrer des vidéos, de l’audio et des directs, collecter des liens depuis les pages et traiter les médias localement. Une file d’attente claire, des réglages de qualité visibles et un résultat vérifié au lieu de substitutions silencieuses.

[Télécharger l’installateur](https://github.com/slauka888/kacher-releases/releases/latest) · [Extension Chrome](https://github.com/slauka888/kacher-releases/releases/latest/download/KacherExtension.zip) · [Site](https://kacher.vercel.app) · [Empreintes](https://github.com/slauka888/kacher-releases/releases/latest/download/SHA256SUMS.txt)

![Kacher — téléchargeur vidéo et audio pour Windows](https://kacher.vercel.app/static/brand/kacher-app-icon.png)

## Nouveautés de la 2.7.3

- Chat P2P : les liens dans les messages sont cliquables et s’ouvrent dans le navigateur ; les fichiers se publient directement depuis le chat avec envoi automatique du lien.
- Fichiers : liens partagés avec titre, description, expiration et visibilité ; état de téléchargement plus clair ; fichiers, catalogue et voix ne passent pas par le relais serveur.
- Groupes et amis : les membres du groupe s’affichent à côté de la conversation et les lignes d’amis sont plus compactes.
- Accès depuis la Russie : le site et la page de téléchargement de Kacher sont disponibles sur kacher.dpdns.org.
- Éditeur et Cinéma : chronologie adaptée au zoom, déplacement des clips V1 et actions au clic droit, sélection directe des épisodes et fenêtre de téléchargement corrigée.
- Catalogue de jeux, reconnexion plus stable et améliorations d’interface.


## En bref

- Vidéo, audio et directs sous Windows.
- Section « Musique » : catalogue ouvert, radio internet, bibliothèque locale et favoris — écoute uniquement.
- Téléchargements par lots : plusieurs liens dans une file.
- Collecte de liens de page avec l’extension Chrome.
- Transcodage par lots, extraction audio et sous-titres.
- Traitement local : les fichiers restent sur votre ordinateur.
- Une offre gratuite et trois niveaux payants sans plafond quotidien.

## Pour qui

Kacher s’adresse à ceux qui enregistrent et traitent régulièrement des médias sur PC : créateurs, monteurs, chercheurs, archivistes et utilisateurs qui veulent un résultat prévisible plutôt que des dizaines d’onglets et des fichiers aux noms aléatoires.

Kacher n’est pas conçu pour contourner les DRM, l’accès payant ou les restrictions techniques des services. N’enregistrez que les contenus que vous êtes autorisé à utiliser et respectez les conditions des sites visités.

## Fonctions principales

### Un lien, un résultat prévisible

Collez un lien, consultez les variantes disponibles et choisissez qualité, format et dossier. Kacher montre ce qui sera enregistré avant le départ et vérifie le fichier réel ensuite. Si une variante est indisponible, vous voyez la raison, sans remplacement silencieux.

### Téléchargements par lots et collecte de liens

Ajoutez beaucoup de liens à la fois et contrôlez chaque tâche : pause, réessai, annulation, reprise. L’extension Chrome collecte les liens média d’une page et envoie la sélection à l’application — pratique quand il y a des dizaines de liens.

### Transcodage par lots

Kacher ne fait pas que télécharger. Le transcodage par lots permet de choisir conteneur, codec, résolution, débit et dossier de sortie à l’avance, puis vérifie le fichier réel après export. Extraction audio, pistes, sous-titres et normalisation du volume sont également disponibles.

### Formats et qualité

MP4, MKV, MOV, WebM, MP3 et autres conteneurs courants ; choix de la résolution et du codec ; dossier séparé pour chaque résultat. HDR et codecs professionnels sont disponibles pour les workflows avancés, ainsi que des formats caméra comme RAW/BRAW. Ce sont des extras facultatifs, pas une obligation pour les téléchargements quotidiens.

### Directs

Kacher enregistre les directs pris en charge et affiche durée, progression et limites de l’offre à l’avance, pour ne pas découvrir une limite après coup.

### Extension navigateur

L’extension Chrome facultative collecte les liens vidéo, audio et flux d’une page et les transmet à Kacher. L’extension ne télécharge pas les fichiers : les décisions et le traitement restent dans l’application de bureau.

### Traitement local et confidentialité

Les liens et fichiers sont traités sur votre ordinateur. Kacher n’envoie pas le contenu des fichiers téléchargés au serveur de licences. Les rapports de plantage restent locaux et ne sont pas envoyés automatiquement. Le compte et l’offre ne demandent que des données minimales.

## Caméras et formats professionnels

Cette partie vise le montage, l’étalonnage et l’archivage. Elle est facultative et ne gêne pas les téléchargements simples.

**Blackmagic RAW (BRAW)** — décodeur natif avec modes CUDA, OpenCL et CPU et repli automatique. Échelle de résolution : complète, 1/2, 1/4, 1/8. LUTs Blackmagic Film-to-Rec.709 fournies pour Gen 5, Gen 4, Gen 4 6K, Gen 3 et Gen 2 ; sélection automatique, manuelle ou par caméra. L’audio est conservé.

**RED R3D** — décodage via REDline (installé avec REDCINE-X PRO). La plateforme GPU est choisie automatiquement ou forcée sur CUDA, OpenCL ou CPU. Sans REDline, Kacher affiche une erreur claire au lieu d’échouer silencieusement.

**Sources MXF** — le MXF est accepté en entrée et décodé localement ; les sources ProRes, DNxHD et DNxHR sont aussi prises en charge.

**Sortie professionnelle** — Apple ProRes (Proxy, LT, 422, HQ), Avid DNxHD et DNxHR, FFV1 sans perte, généralement en MOV ou MKV. Le remux / stream copy change le conteneur sans réencodage.

**HDR** — les métadonnées HDR10 (PQ / SMPTE ST 2084) et HLG (ARIB STD-B67) sont transmises avec les primaires BT.2020 lorsque la source les fournit. Les sources SDR restent en BT.709.

**LUTs** — les `.cube` peuvent être importées depuis DaVinci Resolve ou ajoutées manuellement. Profils caméra : ARRI LogC3, Sony S-Log3, Canon C-Log2, RED Log3G10, Panasonic V-Log, DJI D-Log et Olympus OM-Log400.

**Encodage matériel** — NVIDIA NVENC, AMD AMF, Intel Quick Sync et Media Foundation lorsqu’ils sont disponibles ; encodage CPU H.264, H.265 et AV1. La vitesse dépend du GPU, des pilotes et du codec.

**Audio** — AAC, Opus, FLAC, PCM et MP3 selon le conteneur ; la conservation multicanal est disponible sur les offres Pro et Max.

## Également inclus

Ces fonctions existent, mais ne sont pas nécessaires aux téléchargements ordinaires :

- éditeur intégré : découpe, effets, incrustation d’image, recadrage ;
- coupe des silences avec aperçu et export EDL ;
- reconnaissance vocale et génération de sous-titres ;
- chat P2P expérimental avec transfert de fichiers et voix ;
- collecte et vérification de proxies pour les réseaux instables.

## Comment ça marche

1. **Installez Kacher.** L’installateur Windows 10/11 (64 bits) est dans Releases.
2. **Ajoutez des liens.** Collez-en un ou plusieurs. L’extension Chrome aide à les collecter.
3. **Choisissez le résultat.** Qualité, format, codec et dossier sont visibles avant le départ.
4. **Gardez le fichier.** Suivez la file et ouvrez le résultat vérifié.

## Pour commencer

![Assistant de configuration au premier lancement](screenshots/first-launch.jpg)

![Fenêtre principale de Kacher](screenshots/main-window.jpg)

Au premier lancement, un assistant de configuration vérifie les composants nécessaires (FFmpeg, yt-dlp et utilitaires associés) et propose de les télécharger depuis des sources officielles avec vérification de l’empreinte. Vous pouvez refuser : les fonctions qui ont besoin d’un composant manquant expliqueront honnêtement ce qui est indisponible au lieu d’échouer en silence.

- **Invite du pare-feu Windows :** au premier lancement, Windows peut demander l’accès réseau pour `yggstack.exe` (assistant de transport P2P). Autorisez-le, au moins pour les réseaux privés, pour que le chat P2P et le transfert de fichiers fonctionnent ; si vous refusez, les fonctions locales continuent de marcher, mais les pairs peuvent être injoignables.
- **Extension du navigateur :** téléchargez `KacherExtension.zip` depuis cette version, dézippez-le, ouvrez `chrome://extensions`, activez le mode développeur et choisissez « Charger l’extension non empaquetée ». L’extension collecte uniquement les liens de la page et les envoie à l’application ; elle ne télécharge rien elle-même. Après l’installation de Kacher, la même extension se trouve aussi dans le dossier du programme (`extension\` à côté de Kacher.exe).
- **Musique :** écoute uniquement — rien ne se télécharge depuis cette section. Choisissez votre dossier de bibliothèque locale dans Musique → Réglages de ma musique ; les favoris sont marqués d’une étoile. La radio et le catalogue ouvert nécessitent une connexion internet.
- **Jeux :** Kacher ne fournit aucun jeu et n’inclut pas d’émulateur. Appuyez une fois sur « Télécharger l’émulateur » (Mesen, ~34 Mo, empreinte SHA256 vérifiée) ou indiquez votre propre émulateur, puis ajoutez vos propres fichiers ROM avec « Ajouter un jeu » — utilisez uniquement des fichiers pour lesquels vous avez les droits. Certaines ROM et régions peuvent ne pas fonctionner ; la PS2 nécessite en plus votre propre fichier BIOS, que Kacher ne télécharge jamais.
- **Cinéma :** la section peut lancer un serveur multimédia sur votre propre PC. Kacher propose de télécharger le serveur (Lampac, AGPL-3.0) depuis sa source officielle uniquement après votre confirmation (empreinte vérifiée), ou de connecter votre serveur existant par adresse dans les réglages. Le serveur intégré n’écoute que sur votre ordinateur, et les modules pour adultes sont désactivés par défaut.
- **Récepteur Android TV :** l’APK se trouve dans cette version (`kacher-receiver.apk`) et, après l’installation de Kacher, dans `<dossier d’installation>\resources\android-receiver\`. Copiez-le sur votre téléviseur ou téléphone (clé USB ou partage réseau), autorisez les installations de sources inconnues, installez-le et ouvrez-le une fois. Les deux appareils doivent être sur le même réseau domestique : choisissez votre téléviseur dans Kacher (section Cast/TV) et confirmez l’appairage sur l’écran du téléviseur. Les mises à jour suivantes peuvent être envoyées directement par Kacher — sans câble.
- **Éditeur et Batch :** nécessitent FFmpeg (l’assistant propose la version officielle). L’accélération GPU est optionnelle : sans GPU ni pilote pris en charge, l’encodage utilise le processeur.

## Offres

| Offre | Téléchargements | Qualité | Directs | En parallèle |
|---|---|---|---|---|
| Free | 20 par jour | jusqu’à 480p | 10 min par jour | 1 téléchargement |
| Starter | sans plafond quotidien* | jusqu’à 720p | 2 h par jour | 2 téléchargements |
| Pro | sans plafond quotidien* | jusqu’à 1080p | 8 h par jour | 3 téléchargements |
| Max | sans plafond quotidien* | sans limite de qualité | 24 h par jour | 5 téléchargements |

\* Fair use : offres destinées à un usage personnel sans abus.

Conditions et paiement à jour sur le [site Kacher](https://kacher.vercel.app/#pricing).

## Configuration requise

- Windows 10 ou Windows 11, 64 bits.
- Espace disque libre pour les fichiers et le traitement temporaire.
- Internet pour les téléchargements et le premier lancement.
- L’accélération matérielle dépend du GPU et des pilotes.

## Installation

1. Téléchargez `KacherSetup-<version>.exe` depuis la [dernière version](https://github.com/slauka888/kacher-releases/releases/latest).
2. Lancez l’installateur et suivez l’assistant.
3. Au premier lancement, Kacher vérifie et prépare les composants nécessaires.
4. Connectez-vous ou commencez avec l’offre Free.

L’installateur n’est pas encore signé, Windows peut donc afficher SmartScreen. C’est attendu ; vérifiez le SHA256 pour confirmer l’intégrité.

<details>
<summary>Vérifier le SHA256</summary>

1. Téléchargez `SHA256SUMS.txt` de la même version.
2. Dans PowerShell, exécutez :

```powershell
Get-FileHash .\KacherSetup-<version>.exe -Algorithm SHA256
```

3. Comparez la valeur avec la ligne de ce fichier dans `SHA256SUMS.txt`.

</details>

## Mises à jour

Kacher signale une nouvelle version et propose l’installateur. Aucune mise à jour n’est installée silencieusement. Les notes sont publiées avec chaque version.

## Questions fréquentes

**Kacher est-il gratuit ?**
Oui, il existe une offre Free avec limite quotidienne. Les offres payantes suppriment le plafond et ajoutent qualité, directs plus longs et tâches parallèles.

**Quels sites sont pris en charge ?**
Les pages publiques et liens directs vers des médias, lorsque vous êtes autorisé à enregistrer ce contenu et que cela ne viole pas les conditions du site. Kacher ne contourne pas les DRM, l’accès payant ou les restrictions. La prise en charge évolue : testez le lien concret dans l’application.

**Où sont enregistrés les fichiers ?**
Dans le dossier choisi. Kacher affiche le chemin avant le départ et vérifie le fichier réel ensuite.

**Puis-je ajouter beaucoup de liens à la fois ?**
Oui. La file est prévue pour les lots et l’extension Chrome aide à collecter les liens.

**Y a-t-il un convertisseur vidéo ?**
Oui, transcodage par lots et extraction audio. Les paramètres sont choisis avant et vérifiés après export.

**Peut-il enregistrer des directs ?**
Oui, pour les directs pris en charge. Durée et limites de l’offre sont affichées à l’avance.

**Pourquoi Windows affiche-t-il SmartScreen ?**
L’installateur n’est pas encore signé. Vérifiez le SHA256 et continuez si l’empreinte correspond.

**Comment déplacer la licence vers un autre PC ?**
Depuis la page compte : choisissez l’appareil et demandez le transfert.

## Droits et conditions

N’enregistrez et ne traitez que les contenus dont vous êtes propriétaire ou que vous êtes autorisé à utiliser. Respectez les conditions des sites et la loi applicable. Kacher n’est pas destiné à contourner les DRM, l’accès payant ou les restrictions de service. L’utilisateur est responsable de son usage.

Le contrat de licence est affiché avant l’installation.

## Assistance

Questions d’installation, de paiement, de licence et de transfert d’appareil : [compte et assistance](https://kacher.vercel.app). Les demandes des ayants droit y sont également traitées.
