# 🛡️ Sécurité · Security

[Français](#français) · [English](#english)

## Français

### Analyses VirusTotal

Chaque version de l'installeur est analysée par environ 70 antivirus sur VirusTotal.

| Version | Résultat | Empreinte SHA-256 de `Glass-Dock-Setup.exe` |
|---|---|---|
| 2.0.2 | ✅ [0 détection](https://www.virustotal.com/gui/file/548e470879e64fc6d91faa967cc9b0eeb021aac94332891107a0b1fda152f4f2/detection) | `548E470879E64FC6D91FAA967CC9B0EEB021AAC94332891107A0B1FDA152F4F2` |
| 2.0.1 | ✅ [0 détection](https://www.virustotal.com/gui/file/6fa9f549aa0ffbe21711a0623de2ddcec6811507d3f723fb0dad6e4cb26ab40c/detection) | `6FA9F549AA0FFBE21711A0623DE2DDCEC6811507D3F723FB0DAD6E4CB26AB40C` |
| 2.0.0 | ✅ [0 détection](https://www.virustotal.com/gui/file/c5f022dd16bc554495eaa80351675f69e3ecf829b4a084540f62ad59eb80036c/detection) | `C5F022DD16BC554495EAA80351675F69E3ECF829B4A084540F62AD59EB80036C` |
| 1.3.1 | ✅ [0 détection](https://www.virustotal.com/gui/file/7d28f87ffe22426219d1eb47f90669e3555dab94a47428dd1f98b489da5a9af7/detection) | `7D28F87FFE22426219D1EB47F90669E3555DAB94A47428DD1F98B489DA5A9AF7` |
| 1.3.0 | ✅ [0 détection](https://www.virustotal.com/gui/file/223fb2f0134c5b150056c14a856c136eb1d892b3e824ad552f5904f1949b783f/detection) | `223FB2F0134C5B150056C14A856C136EB1D892B3E824AD552F5904F1949B783F` |
| 1.2.7 | ✅ [0 détection](https://www.virustotal.com/gui/file/b65328bebc6bd0cca0517ddeb9c9d836ea7a590fffba8c54227763c0c3b3dec6/detection) | `B65328BEBC6BD0CCA0517DDEB9C9D836EA7A590FFFBA8C54227763C0C3B3DEC6` |
| 1.2.6 | ✅ [0 détection](https://www.virustotal.com/gui/file/8741c18d6b25a98962c7cb2fc69226c4fdb256936887de0876fc5889f2e80338/detection) | `8741C18D6B25A98962C7CB2FC69226C4FDB256936887DE0876FC5889F2E80338` |
| 1.2.5 | ✅ [0 détection](https://www.virustotal.com/gui/file/686324eb4a8c87490cb3ca7204a77d77431bb1a5f80f357e0f8ead7b2f44ae9d/detection) | `686324EB4A8C87490CB3CA7204A77D77431BB1A5F80F357E0F8EAD7B2F44AE9D` |
| 1.2.4 | ✅ [0 détection](https://www.virustotal.com/gui/file/490328f6a1a14d0d5b93b05a6ee3ff0a9659e643e11398d15d86ab40a5a070fe/detection) | `490328F6A1A14D0D5B93B05A6EE3FF0A9659E643E11398D15D86AB40A5A070FE` |
| 1.2.3 | ✅ [0 détection](https://www.virustotal.com/gui/file/9a733be65dcb3c28bd1ed9f6bb983a7a553a202c7146e81124431f602b118d54/detection) | `9A733BE65DCB3C28BD1ED9F6BB983A7A553A202C7146E81124431F602B118D54` |

**Vérifier ton fichier** : dans PowerShell, tape `Get-FileHash .\Glass-Dock-Setup.exe`. Le résultat doit être exactement l'empreinte ci-dessus. Télécharge Glass Dock seulement depuis la page [Releases](https://github.com/Nixouuu/glass-dock/releases) de ce dépôt.

### Ce que Glass Dock fait

- Il remplace la barre des tâches : il la cache et affiche le dock à la place.
- Il écoute la touche Windows **seule**, pour ouvrir le dock. Il ne lit ni n'enregistre aucune autre touche.
- Il lit, **sur ton PC seulement** : la liste de tes apps et fenêtres ouvertes, les infos de ton téléphone données par Phone Link, et le son de SteelSeries Sonar si tu l'as.
- **Verre liquide** (depuis la 1.3.0) : pour dessiner ce qu'on voit à travers le verre, il capture l'image de l'écran et des fenêtres qui sont derrière lui. Ces images restent dans la mémoire de ton PC, le temps de l'affichage : elles ne sont **jamais enregistrées ni envoyées**.
- Il garde dans son dossier de réglages, sur ton PC seulement : tes réglages, une copie réduite de ton fond d'écran, et un petit journal technique des clics sur le dock, pour trouver les bugs. Rien de tout ça n'est envoyé.
- **Code Soutien et vote** (depuis la 2.0.2) : le code Soutien est vérifié sur ton PC, rien n'est envoyé pour ça. Si tu as un code et qu'un vote est ouvert, le dock lit la question dans un petit fichier du dépôt GitHub (`vote.json`). Quand tu votes, il envoie au même compteur Aptabase : le vote, ton choix et le numéro de ton code Soutien (pour compter une voix par soutien). Version du Microsoft Store : à la place du numéro de code, un numéro tiré au hasard et gardé sur ton PC. Rien d'autre.
- **Compteur anonyme** (depuis la 1.3.1) : pour savoir combien de PC utilisent le dock, s'ils reviennent et quoi améliorer, il envoie au service Aptabase : « ce PC est actif » (une fois par jour, par semaine et par mois), « nouveau PC », « PC revenu » (2e jour), « PC fidèle » (7e jour) et « mise à jour installée », et quelles parties du dock ont été ouvertes dans la semaine (menu des apps, contrôle, musique, calendrier, réglages, minuteur, appel, scène musicale). Depuis la 2.0.0, il dit aussi quand tu quittes le dock et quand tu le désinstalles, avec seulement le nombre de jours d'utilisation en tranches (1, 2-6, 7-29, 30 et plus). Une fois par jour, il ajoute un résumé de la configuration en grosses catégories : les réglages choisis dans le dock (couleur, verre, taille des icônes, etc.) et le nombre d'apps épinglées, jamais leurs noms. Rien sur les pièces de ton PC. Avec chaque envoi : version du dock, langue, version de Windows et un identifiant tiré au hasard à chaque lancement, jamais enregistré. Aptabase en déduit le pays et la région. Il n'y a **aucun numéro permanent** qui te suit d'un jour à l'autre, et aucune donnée personnelle : pas de compte, pas de nom, pas de liste d'apps, pas de fichiers, aucune frappe clavier. Pour ne rien envoyer du tout : crée un fichier vide nommé `pas-de-stats.txt` dans le dossier `%APPDATA%\glass-dock`.

Depuis la 2.0.0, pour la musique :

- **Paroles** (allumées au départ depuis la 2.0.1, utilisées seulement quand tu ouvres la scène musicale ; tu peux les éteindre dans les réglages) : le titre, l'artiste et la durée du morceau sont envoyés à lrclib.net pour trouver les paroles. Depuis la 2.0.1, pour avoir l'heure exacte de chaque mot, le dock télécharge aussi une fois par semaine la liste publique de chansons [AMLL TTML DB](https://github.com/amll-dev/amll-ttml-db) sur GitHub. Il cherche dedans sur ton PC ; si ta chanson y est, il demande son fichier à GitHub.
- **Clips vidéo** (allumés au départ depuis la 2.0.1, utilisés seulement quand tu ouvres la scène musicale ; tu peux les éteindre dans les réglages) : le titre et l'artiste sont envoyés à YouTube pour chercher le clip officiel, qui joue ensuite dans le lecteur intégré de YouTube. Comme sur n'importe quel site avec une vidéo YouTube, Google voit alors ton adresse IP et garde ses données de lecture dans le dossier de réglages du dock. Aucune vidéo n'est enregistrée par le dock.
- **Playlists** : quand tu cliques « + », le dock lit le lien que tu as copié (jamais à un autre moment) et demande à Spotify (open.spotify.com) le nom et l'image publics de cette playlist. Aucun compte, aucun mot de passe. Tes playlists et tes chansons récentes restent dans le dossier de réglages du dock.
- **Son** : pour caler le clip et la lumière, le dock mesure le son qui sort de ton PC. Rien n'est enregistré ni envoyé, jamais le micro.

Et aussi :

- Il se lance avec Windows. Tu peux l'enlever dans les réglages du dock.

### Ce que Glass Dock ne fait pas

- **Rien de personnel n'est envoyé** : pas de nom, pas de fichiers, pas de ce que tu tapes, pas de pub. Ses seules connexions Internet sont le compteur anonyme, la vérification des mises à jour sur cette page GitHub et, seulement si tu les utilises, les paroles, les clips et les playlists décrits ci-dessus.
- **Pas besoin d'administrateur** : il s'installe seulement pour ton utilisateur.
- Il ne touche à aucun fichier personnel.

### Désinstaller

Paramètres → Applications → Glass Dock → Désinstaller. Ta barre des tâches revient comme avant, le démarrage automatique est retiré et les réglages sont effacés.

### Pourquoi Windows affiche un avertissement ?

Glass Dock n'a pas encore de certificat de signature, qui coûte cher. Windows SmartScreen affiche donc « Windows a protégé votre ordinateur » pour les nouvelles apps peu téléchargées. Clique sur **Informations complémentaires**, puis **Exécuter quand même**.

### Signaler un problème

Ouvre une [issue](https://github.com/Nixouuu/glass-dock/issues).

---

## English

### VirusTotal scans

Every installer release is scanned by about 70 antivirus engines on VirusTotal.

| Version | Result | SHA-256 of `Glass-Dock-Setup.exe` |
|---|---|---|
| 2.0.2 | ✅ [0 detections](https://www.virustotal.com/gui/file/548e470879e64fc6d91faa967cc9b0eeb021aac94332891107a0b1fda152f4f2/detection) | `548E470879E64FC6D91FAA967CC9B0EEB021AAC94332891107A0B1FDA152F4F2` |
| 2.0.1 | ✅ [0 detections](https://www.virustotal.com/gui/file/6fa9f549aa0ffbe21711a0623de2ddcec6811507d3f723fb0dad6e4cb26ab40c/detection) | `6FA9F549AA0FFBE21711A0623DE2DDCEC6811507D3F723FB0DAD6E4CB26AB40C` |
| 2.0.0 | ✅ [0 detections](https://www.virustotal.com/gui/file/c5f022dd16bc554495eaa80351675f69e3ecf829b4a084540f62ad59eb80036c/detection) | `C5F022DD16BC554495EAA80351675F69E3ECF829B4A084540F62AD59EB80036C` |
| 1.3.1 | ✅ [0 detections](https://www.virustotal.com/gui/file/7d28f87ffe22426219d1eb47f90669e3555dab94a47428dd1f98b489da5a9af7/detection) | `7D28F87FFE22426219D1EB47F90669E3555DAB94A47428DD1F98B489DA5A9AF7` |
| 1.3.0 | ✅ [0 detections](https://www.virustotal.com/gui/file/223fb2f0134c5b150056c14a856c136eb1d892b3e824ad552f5904f1949b783f/detection) | `223FB2F0134C5B150056C14A856C136EB1D892B3E824AD552F5904F1949B783F` |
| 1.2.7 | ✅ [0 detections](https://www.virustotal.com/gui/file/b65328bebc6bd0cca0517ddeb9c9d836ea7a590fffba8c54227763c0c3b3dec6/detection) | `B65328BEBC6BD0CCA0517DDEB9C9D836EA7A590FFFBA8C54227763C0C3B3DEC6` |
| 1.2.6 | ✅ [0 detections](https://www.virustotal.com/gui/file/8741c18d6b25a98962c7cb2fc69226c4fdb256936887de0876fc5889f2e80338/detection) | `8741C18D6B25A98962C7CB2FC69226C4FDB256936887DE0876FC5889F2E80338` |
| 1.2.5 | ✅ [0 detections](https://www.virustotal.com/gui/file/686324eb4a8c87490cb3ca7204a77d77431bb1a5f80f357e0f8ead7b2f44ae9d/detection) | `686324EB4A8C87490CB3CA7204A77D77431BB1A5F80F357E0F8EAD7B2F44AE9D` |
| 1.2.4 | ✅ [0 detections](https://www.virustotal.com/gui/file/490328f6a1a14d0d5b93b05a6ee3ff0a9659e643e11398d15d86ab40a5a070fe/detection) | `490328F6A1A14D0D5B93B05A6EE3FF0A9659E643E11398D15D86AB40A5A070FE` |
| 1.2.3 | ✅ [0 detections](https://www.virustotal.com/gui/file/9a733be65dcb3c28bd1ed9f6bb983a7a553a202c7146e81124431f602b118d54/detection) | `9A733BE65DCB3C28BD1ED9F6BB983A7A553A202C7146E81124431F602B118D54` |

**Check your file**: in PowerShell, run `Get-FileHash .\Glass-Dock-Setup.exe`. The result must match the hash above exactly. Only download Glass Dock from this repository's [Releases](https://github.com/Nixouuu/glass-dock/releases) page.

### What Glass Dock does

- It replaces the taskbar: it hides it and shows the dock instead.
- It listens for the Windows key **on its own**, to open the dock. It doesn't read or record any other key.
- It reads, **on your PC only**: your apps and open windows, your phone info provided by Phone Link, and SteelSeries Sonar audio if you have it.
- **Liquid glass** (since 1.3.0): to draw what you see through the glass, it captures the image of the screen and of the windows behind it. These images stay in your PC's memory while they are displayed: they are **never saved or sent**.
- It keeps in its settings folder, on your PC only: your settings, a reduced copy of your wallpaper, and a small technical log of clicks on the dock, used to find bugs. None of it is sent.
- **Supporter code and vote** (since 2.0.2): the Supporter code is checked on your PC, nothing is sent for that. If you have a code and a vote is open, the dock reads the question from a small file in the GitHub repository (`vote.json`). When you vote, it sends to the same Aptabase counter: the vote, your choice and your Supporter code number (to count one vote per supporter). Microsoft Store version: instead of the code number, a random number kept on your PC. Nothing else.
- **Anonymous counter** (since 1.3.1): to know how many PCs use the dock, whether they come back and what to improve, it sends to the Aptabase service: "this PC is active" (once a day, a week and a month), "new PC", "PC came back" (2nd day), "regular PC" (7th day) and "update installed", and which parts of the dock were opened during the week (app menu, control center, music, calendar, settings, timer, call, music scene). Since 2.0.0, it also says when you quit the dock and when you uninstall it, with only the number of days of use in ranges (1, 2-6, 7-29, 30 and more). Once a day it adds a summary of the configuration in broad categories: the settings chosen in the dock (color, glass, icon size, etc.) and the number of pinned apps, never their names. Nothing about your PC's hardware. With each message: dock version, language, Windows version and a random ID drawn at each launch, never saved. Aptabase derives the country and region from it. There is **no permanent number** following you from one day to the next, and no personal data: no account, no name, no app list, no files, no keystrokes. To send nothing at all: create an empty file named `pas-de-stats.txt` in the `%APPDATA%\glass-dock` folder.

Since 2.0.0, for music:

- **Lyrics** (on by default since 2.0.1, used only when you open the music scene; you can turn them off in the settings): the song's title, artist and length are sent to lrclib.net to find the lyrics. Since 2.0.1, to know the exact time of each word, the dock also downloads the public song list [AMLL TTML DB](https://github.com/amll-dev/amll-ttml-db) from GitHub once a week. It searches that list on your PC; if your song is in it, it asks GitHub for its file.
- **Music videos** (on by default since 2.0.1, used only when you open the music scene; you can turn them off in the settings): the title and artist are sent to YouTube to look for the official video, which then plays in YouTube's embedded player. As on any site with a YouTube video, Google then sees your IP address and keeps its playback data in the dock's settings folder. The dock doesn't save any video.
- **Playlists**: when you click "+", the dock reads the link you copied (never at any other time) and asks Spotify (open.spotify.com) for that playlist's public name and picture. No account, no password. Your playlists and recent songs stay in the dock's settings folder.
- **Sound**: to sync the video and the light, the dock measures the sound coming out of your PC. Nothing is recorded or sent, and the microphone is never used.

And also:

- It starts with Windows. You can turn this off in the dock's settings.

### What Glass Dock doesn't do

- **No personal data sent**: no name, no files, no keystrokes, no ads. Its only internet connections are the anonymous counter, the update check on this GitHub page and, only if you use them, the lyrics, videos and playlists described above.
- **No administrator rights needed**: it installs for your user only.
- It doesn't touch any personal files.

### Uninstall

Settings → Apps → Glass Dock → Uninstall. Your taskbar comes back as before, the startup entry is removed and the settings are deleted.

### Why does Windows show a warning?

Glass Dock doesn't have a code-signing certificate yet, since they're expensive. Windows SmartScreen shows "Windows protected your PC" for new apps with few downloads. Click **More info**, then **Run anyway**.

### Report a problem

Open an [issue](https://github.com/Nixouuu/glass-dock/issues).
