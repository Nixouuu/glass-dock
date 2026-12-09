# 🛡️ Sécurité · Security

[Français](#français) · [English](#english)

## Français

### Analyses VirusTotal

Chaque version de l'installeur est analysée par environ 70 antivirus sur VirusTotal.

| Version | Résultat | Empreinte SHA-256 de `Glass-Dock-Setup.exe` |
|---|---|---|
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
- **Compteur anonyme** (depuis la 1.3.1) : pour savoir combien de PC utilisent le dock, s'ils reviennent et quoi améliorer, il envoie au service Aptabase : « ce PC est actif » (une fois par jour, par semaine et par mois), « nouveau PC », « PC revenu » (2e jour), « PC fidèle » (7e jour) et « mise à jour installée », et quelles parties du dock ont été ouvertes dans la semaine (menu des apps, contrôle, musique, calendrier, réglages, minuteur, appel). Une fois par jour, il ajoute un résumé de la configuration en grosses catégories : les réglages choisis dans le dock (couleur, verre, taille des icônes, etc.) et le nombre d'apps épinglées, jamais leurs noms. Rien sur les pièces de ton PC. Avec chaque envoi : version du dock, langue, version de Windows et un identifiant tiré au hasard à chaque lancement, jamais enregistré. Aptabase en déduit le pays et la région. Il n'y a **aucun numéro permanent** qui te suit d'un jour à l'autre, et aucune donnée personnelle : pas de compte, pas de nom, pas de liste d'apps, pas de fichiers, aucune frappe clavier. Pour ne rien envoyer du tout : crée un fichier vide nommé `pas-de-stats.txt` dans le dossier `%APPDATA%\glass-dock`.
- Il se lance avec Windows. Tu peux l'enlever dans les réglages du dock.

### Ce que Glass Dock ne fait pas

- **Rien de personnel n'est envoyé** : pas de nom, pas de fichiers, pas de ce que tu tapes, pas de pub. Ses seules connexions Internet sont le compteur anonyme ci-dessus et la vérification des mises à jour sur cette page GitHub.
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
- **Anonymous counter** (since 1.3.1): to know how many PCs use the dock, whether they come back and what to improve, it sends to the Aptabase service: "this PC is active" (once a day, a week and a month), "new PC", "PC came back" (2nd day), "regular PC" (7th day) and "update installed", and which parts of the dock were opened during the week (app menu, control center, music, calendar, settings, timer, call). Once a day it adds a summary of the configuration in broad categories: the settings chosen in the dock (color, glass, icon size, etc.) and the number of pinned apps, never their names. Nothing about your PC's hardware. With each message: dock version, language, Windows version and a random ID drawn at each launch, never saved. Aptabase derives the country and region from it. There is **no permanent number** following you from one day to the next, and no personal data: no account, no name, no app list, no files, no keystrokes. To send nothing at all: create an empty file named `pas-de-stats.txt` in the `%APPDATA%\glass-dock` folder.
- It starts with Windows. You can turn this off in the dock's settings.

### What Glass Dock doesn't do

- **No personal data sent**: no name, no files, no keystrokes, no ads. Its only internet connections are the anonymous counter above and the update check on this GitHub page.
- **No administrator rights needed**: it installs for your user only.
- It doesn't touch any personal files.

### Uninstall

Settings → Apps → Glass Dock → Uninstall. Your taskbar comes back as before, the startup entry is removed and the settings are deleted.

### Why does Windows show a warning?

Glass Dock doesn't have a code-signing certificate yet, since they're expensive. Windows SmartScreen shows "Windows protected your PC" for new apps with few downloads. Click **More info**, then **Run anyway**.

### Report a problem

Open an [issue](https://github.com/Nixouuu/glass-dock/issues).
