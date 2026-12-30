# 🛡️ Sécurité · Security

[Français](#français) · [English](#english)

## Français

### Analyses VirusTotal

Résultats des installeurs analysés sur VirusTotal, par environ 70 antivirus.


| Version | Résultat | Empreinte SHA-256 de `Glass-Dock-Setup.exe` |
|---|---|---|
| 2.1.2 | ✅ [0 détection](https://www.virustotal.com/gui/file/0f3ff61aaf7322345629ce3528f9fd2c1d365d1fcd2d25f9dacf503158c7785f/detection) | `0F3FF61AAF7322345629CE3528F9FD2C1D365D1FCD2D25F9DACF503158C7785F` |
| 2.1.1 | ✅ [0 détection](https://www.virustotal.com/gui/file/c169231140d3d8291b4bd6cd4fd0778eed18d6571ddaaf705c29dcb63e48bd7e/detection) | `C169231140D3D8291B4BD6CD4FD0778EED18D6571DDAAF705C29DCB63E48BD7E` |
| 2.1.0 | ✅ [0 détection](https://www.virustotal.com/gui/file/b02a16f2fd38f749d0559c13095842f4d6113a768decd99ca31d03435c5a694f/detection) | `B02A16F2FD38F749D0559C13095842F4D6113A768DECD99CA31D03435C5A694F` |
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
- Il écoute la touche Windows **seule**, pour ouvrir le dock. Pour ses raccourcis, il réagit aussi à Windows + 1 à 9, aux touches de volume, à Alt + Tab (si tu utilises celui du dock) et à Alt + Espace (recherche rapide, si elle est allumée). Pour reconnaître ces touches, il voit passer les appuis du clavier, mais il n'enregistre et n'envoie **aucune touche**.
- Il lit, **sur ton PC seulement** : la liste de tes apps et fenêtres ouvertes, les icônes de la zone de notification, les fichiers récents d'une app (menu du clic droit), les infos de ton téléphone données par Phone Link, et le mix de SteelSeries Sonar si tu l'as. Il règle ce mix seulement quand tu changes le volume ou le son coupé dans le dock.
- **Verre liquide** (depuis la 1.3.0) : pour dessiner ce qu'on voit à travers le verre, il capture l'image de l'écran et des fenêtres qui sont derrière lui. Quand une fenêtre s'ouvre ou se réduit, il capture aussi son image le temps de l'animation. Pour les aperçus (survol du dock et Alt + Tab), il garde un court moment la dernière image des fenêtres réduites. Ces images restent dans la mémoire de ton PC : elles ne sont **jamais enregistrées ni envoyées**.
- Il garde dans son dossier de réglages (`%APPDATA%\glass-dock`), sur ton PC seulement : tes réglages, des images d'icônes, ton agenda, tes chansons récentes et playlists, et un petit journal de ses 30 derniers lancements (heure et durée). Un journal technique plus complet existe pour trouver les bugs, mais il est éteint : il s'écrit, dans le dossier temporaire de Windows, seulement si tu crées un fichier nommé `rapport` dans le dossier de réglages. Le dock n'envoie aucun de ces fichiers.
- **Compteur anonyme** (depuis la 1.3.1) : pour savoir combien de PC utilisent le dock, s'ils reviennent et quoi améliorer. Depuis la 2.1.2, il envoie à notre propre serveur, hébergé chez Cloudflare (glass-dock-bot.glass-dock-discord-bot.workers.dev), en général un seul message par jour : « ce PC est actif » (une fois par jour, par semaine et par mois), « nouveau PC », « PC revenu » (2e jour), « PC fidèle » (7e jour), « mise à jour installée » (avec l'ancienne version), si le dock vient du site ou du Microsoft Store, et quelles parties du dock ont été ouvertes dans la semaine (menu des apps, contrôle, musique, calendrier, réglages, minuteur, appel, scène musicale). Le jour où tu passes à la 2.1.2, il dit aussi si ce PC avait déjà été compté. Une fois par semaine, il ajoute un résumé de la configuration en grosses catégories : les réglages choisis dans le dock (langue, couleur, verre, taille des icônes, etc.), le nombre d'apps épinglées en tranches (0-3, 4-7, 8-12, 13 et plus), jamais leurs noms, et le nombre de jours d'utilisation en tranches (1, 2-6, 7-29, 30 et plus). Quand tu quittes le dock ou que tu le désinstalles, il le dit, avec cette même tranche de jours. Chaque message contient aussi la version du dock, et rien d'autre : ni la version de Windows, ni les pièces de ton PC, ni aucun numéro. Le pays est déduit par Cloudflare. Comme pour tout site, ton adresse IP sert à recevoir le message, mais notre compteur ne la lit pas et ne la garde pas : il ne garde que des totaux (par jour et par heure, version, pays et réglage). Il n'y a **aucun numéro** qui te suit, et aucune donnée personnelle : pas de compte, pas de nom, pas de liste d'apps, pas de fichiers, aucune frappe clavier. Si tu votes (soutiens et membres du Glass Club), seuls le vote et ton choix partent, sans le numéro de ton code. Les versions jusqu'à la 2.1.1 envoient encore leur compteur au service Aptabase, avec en plus la langue, la version de Windows et un identifiant tiré au hasard à chaque lancement ; pour un vote, elles envoient aussi le numéro du code Soutien, ou un numéro propre au vote. Pour que le compteur n'envoie rien du tout, vote compris : crée un fichier vide nommé `pas-de-stats.txt` dans le dossier `%APPDATA%\glass-dock`.

Depuis la 2.0.0, pour la musique :

- **Paroles** (allumées au départ) : quand tu ouvres la scène musicale, le titre, l'artiste et la durée du morceau sont envoyés à lrclib.net pour trouver les paroles. Si l'artiste manque, le dock cherche avec le titre seul, envoyé lui aussi à lrclib.net. Le dock télécharge aussi sur GitHub une liste publique de paroles (projet AMLL TTML DB), la garde sur ton PC et y cherche ta chanson ; s'il la trouve, il demande à GitHub le fichier de cette chanson. Tu peux les éteindre dans l'Atelier ou avec le bouton de la scène.
- **Clips vidéo** (allumés au départ) : quand tu ouvres la scène musicale, le titre et l'artiste sont envoyés à YouTube pour chercher le clip officiel, qui joue ensuite dans le lecteur intégré de YouTube. Comme sur n'importe quel site avec une vidéo YouTube, Google voit alors ton adresse IP et garde ses données de lecture dans le dossier de réglages du dock. Aucune vidéo n'est enregistrée par le dock. Si tu as mis dans `Vidéos\Glass Dock` une vidéo qui porte le nom de la chanson, le dock la joue à la place, sans la modifier. Tu peux les éteindre au même endroit que les paroles.
- **Playlists** : quand tu cliques « + », le dock lit le lien que tu as copié et demande à Spotify (open.spotify.com) le nom et l'image publics de cette playlist. Depuis la 2.1, si tu écoutes Spotify, le dock lit aussi, à l'ouverture de la scène musicale, des fichiers que Spotify garde sur ton PC, pour trouver tes playlists et les chansons à suivre. Il demande ensuite leur nom et leur image à open.spotify.com, avec seulement l'adresse de la playlist ou de la chanson. Il ne modifie pas ces fichiers. Aucun compte, aucun mot de passe. Tes playlists et tes chansons récentes restent dans le dossier de réglages du dock.
- **Son** : pour les barres qui bougent, le clip et les paroles, le dock mesure le son de ton app de musique, ou celui qui sort de ton PC si Windows ne permet pas d'écouter l'app seule. Rien n'est enregistré ni envoyé, jamais le micro.
- **Calage** : il retient le décalage trouvé pour chaque morceau, sur ton PC seulement. Pour les paroles, le morceau est noté par un code calculé (une empreinte), pas par son titre ; pour les clips, par l'identifiant de la vidéo YouTube.

Depuis la 2.1 :

- **Dynamic Glass, fichiers** : quand tu y glisses des fichiers, il retient seulement leur emplacement, jusqu'au redémarrage du PC. Tes fichiers ne sont ni copiés ni déplacés.
- **Dynamic Glass, copies** (allumé au départ, si tu utilises Dynamic Glass) : il garde tes 10 dernières copies (Ctrl + C), en mémoire seulement, et les oublie après une heure. Celles qu'un gestionnaire de mots de passe marque comme secrètes ne sont pas gardées. Si tu glisses une image copiée vers une autre app, il crée un fichier temporaire dans son dossier de réglages, effacé après environ une heure ou au prochain lancement du dock. Quand tu glisses une copie dans une autre app, il peut lire le champ de texte visé pour savoir si le texte est arrivé, jamais un champ de mot de passe, et n'en garde rien. Tu peux éteindre les fichiers et les copies dans l'Atelier.
- **Notifications** : le dock peut afficher tes notifications Windows dans ses bulles. C'est allumé au départ seulement si tu installes Glass Dock pour la première fois ; si tu l'avais déjà, c'est éteint. Windows te demande d'abord l'autorisation. Le texte reste en mémoire : il n'est ni enregistré ni envoyé. Seul le logo de l'app est gardé sur ton PC. Si tu effaces une notification dans le dock, elle est aussi effacée du centre de notifications de Windows.
- **Bannières de Windows** : pour ne pas voir chaque notification en double, il éteint alors le réglage « bannières » de Windows, app par app, sauf pour les alarmes et les appels. Il note ce qu'il a changé et le remet quand tu éteins l'option, quand tu quittes le dock et quand tu le désinstalles.
- **Menus des apps en arrière-plan** (seulement si « Apps en arrière-plan » est allumé) : pour ouvrir le vrai menu d'une app, le dock reçoit ce que les apps envoient à la zone de notification de Windows (leur icône et son texte), puis le transmet à Windows. Quand tu cliques, il prévient l'app et place son menu contre le dock. Pour le montrer en verre, il capture l'image de ce menu pendant qu'il est ouvert. Ces images restent en mémoire : elles ne sont ni enregistrées ni envoyées. Tu peux éteindre les vrais menus et le verre dans l'Atelier.
- **Tri des apps** : pour ranger tes apps, il lit sur ton PC le temps passé dans chacune, déjà noté par Windows (UserAssist), et la liste de tes jeux Steam et Epic. Pour distinguer les profils d'un navigateur ou d'une app, il regarde aussi comment le programme a été lancé et ne retient que son dossier de profil (`--user-data-dir`), en mémoire. Rien n'est envoyé.
- **Agenda** : tes rendez-vous, tâches et rappels sont dans un fichier du dossier de réglages. Ils ne sont pas envoyés et ne sont liés à aucun compte.
- **Recherche rapide** : elle cherche tes apps, les réglages de Windows et tes noms de fichiers sur ton PC. Ce que tu tapes n'est pas enregistré. Si tu choisis la ligne « web », et seulement là, ta recherche s'ouvre sur Google dans ton navigateur.
- **Météo** : quand tu ouvres le calendrier, la météo ou un centre de contrôle qui montre la météo, le dock envoie ta position arrondie (à environ 1 km) à open-meteo.com, sans compte ni nom. Si la localisation est éteinte dans Windows, il ne demande rien.
- **Écouteurs** : si tu as l'app MagicPods, il lit son journal sur ton PC pour afficher la batterie de tes écouteurs.
- **Micro** : il regarde quelle app utilise le micro, pour afficher un appel en cours. Il n'écoute jamais le micro. Le bouton micro du dock appuie sur le bouton de Discord quand il le trouve ; sinon, il coupe le micro du PC.
- **Dunes** (fond animé gratuit) : quand tu le choisis pour la première fois, le dock télécharge sa vidéo depuis la page GitHub de la version. Il contrôle son empreinte SHA-256 avant de la montrer, puis une fois par lancement. Un fichier différent est effacé. Rien n'est demandé tant que tu ne le choisis pas. La vidéo est gardée dans `%LOCALAPPDATA%\glass-dock\mondes` ; tu peux l'effacer dans l'Atelier.
- **Glass Club** (facultatif) : trois autres fonds animés. On peut le rejoindre depuis l'Atelier. Son serveur est hébergé chez Cloudflare :
  - **Pour tout le monde**, membre ou non : une fois par jour, et quand tu ouvres la page du Club, le dock demande au serveur du Club (https://glass-club.glass-dock-discord-bot.workers.dev) la liste des mondes gratuits et si la vente est ouverte. Cette demande ne contient ni clé ni identifiant. Comme n'importe quel site, le serveur voit ton adresse IP.
  - **La clé de ton PC** : la première fois que tu rejoins le Club, utilises un cadeau, retrouves un achat ou prends un monde, même gratuit, Windows crée une clé pour ce PC (dans la puce de sécurité si c'est possible). La partie secrète ne sort jamais de ton PC. La partie publique part avec les demandes signées et permet au serveur de reconnaître ce PC.
  - **Quand tu rejoins** : le dock envoie cette clé publique et un nom neutre (« Mon PC »), jamais le nom de ton PC dans Windows. Tu paies sur Patreon, dans ton navigateur : tu ne tapes jamais ta carte dans le dock. Quand tu relies ton compte Patreon, le serveur garde le numéro de ton adhésion, son état et ses dates de paiement, jamais ton nom ni ta carte.
  - **Ensuite** : si tu es membre, si tu l'as été ou si un achat est en cours, le dock contacte le serveur à son lancement et au moins une fois par jour pour vérifier ton accès. Il le contacte aussi pour prendre un monde, et voir ou retirer tes PC. Pour arrêter l'abonnement, c'est sur Patreon.
  - **Ton courriel** : le dock l'envoie seulement si tu le tapes dans « Retrouver mon achat ». Il ne l'enregistre pas sur ton PC.
  - **Les liens cadeau** (`glassdock://`) : l'installeur associe ces liens au dock. En ouvrir un affiche seulement une question ; le code du cadeau part au serveur si tu cliques « Utiliser ».
  - **Le cadeau des soutiens** : si tu as un code Soutien, deux semaines de Club te sont offertes, une fois. Le code part au serveur seulement si tu cliques pour les prendre. Le serveur garde une empreinte secrète de son numéro, pour ne pas donner le cadeau deux fois.
  - **Ce qui reste sur ton PC** : ton accès, qui marche sans Internet jusqu'à sa date de fin, l'état de ton abonnement et les mondes téléchargés, qui sont chiffrés. Tout est dans `%LOCALAPPDATA%\glass-dock`.

Et aussi :

- Il se lance avec Windows. Tu peux l'enlever dans les réglages du dock. Pour arriver plus vite, il retire aussi l'attente que Windows impose aux apps du démarrage, sauf si tu l'as déjà réglée toi-même. Ce réglage vaut pour toutes tes apps ; il est remis quand tu enlèves le lancement avec Windows ou quand tu désinstalles le dock.
- Il vérifie les mises à jour sur GitHub peu après son lancement, puis chaque heure. Il peut télécharger l'installeur et contrôle son empreinte, mais rien ne s'installe sans ton clic.

### Ce que Glass Dock ne fait pas

- **Le compteur n'envoie rien de personnel** : pas de nom, pas de fichiers, pas de ce que tu tapes. Et il n'y a pas de pub dans le dock.
- **Ses seules connexions Internet**, toutes décrites ci-dessus :
  - le compteur anonyme (glass-dock-bot.glass-dock-discord-bot.workers.dev ; us.aptabase.com jusqu'à la 2.1.1) ;
  - les mises à jour et la vidéo de Dunes (github.com, api.github.com et les serveurs de fichiers de GitHub, en githubusercontent.com) ;
  - les paroles (lrclib.net et raw.githubusercontent.com) ;
  - les clips (youtube.com et youtube-nocookie.com, dont le lecteur peut contacter d'autres serveurs de Google) ;
  - les playlists (open.spotify.com et les serveurs d'images de Spotify, scdn.co et spotifycdn.com) ;
  - la météo (api.open-meteo.com) ;
  - le vote, seulement pour les soutiens et les membres du Glass Club (le vote en cours est lu sur raw.githubusercontent.com) ;
  - le Glass Club (glass-club.glass-dock-discord-bot.workers.dev).
- La recherche web, Discord, Patreon et les liens de soutien (Ko-fi, Boosty) s'ouvrent dans ton navigateur, seulement quand tu les choisis.
- **Pas besoin d'administrateur** : il s'installe seulement pour ton utilisateur.
- Il ne modifie, ne déplace et n'efface aucun de tes fichiers personnels.

### Désinstaller

Paramètres → Applications → Glass Dock → Désinstaller. Ta barre des tâches revient comme avant, le démarrage automatique est retiré, les bannières de Windows sont remises et le dossier de réglages est effacé, agenda et playlists compris. Si tu as pris Dunes ou utilisé le Glass Club, le désinstalleur laisse le dossier `%LOCALAPPDATA%\glass-dock` : les fonds téléchargés et ton accès au Club. Tu peux l'effacer à la main. La clé du Club créée par Windows reste aussi sur ton PC.

### Pourquoi Windows affiche un avertissement ?

Depuis la 2.1, l'installeur est signé avec mon propre certificat, au nom de `nixouuu`. Il montre que le fichier n'a pas changé depuis que je l'ai signé, mais Windows ne le reconnaît pas : un certificat reconnu coûte cher. Windows SmartScreen affiche donc « Windows a protégé votre ordinateur » pour les nouvelles apps peu téléchargées. Clique sur **Informations complémentaires**, puis **Exécuter quand même**.

### Signaler un problème

Ouvre une [issue](https://github.com/Nixouuu/glass-dock/issues).

---

## English

### VirusTotal scans

Results for the installers scanned on VirusTotal, by about 70 antivirus engines.


| Version | Result | SHA-256 of `Glass-Dock-Setup.exe` |
|---|---|---|
| 2.1.2 | ✅ [0 detections](https://www.virustotal.com/gui/file/0f3ff61aaf7322345629ce3528f9fd2c1d365d1fcd2d25f9dacf503158c7785f/detection) | `0F3FF61AAF7322345629CE3528F9FD2C1D365D1FCD2D25F9DACF503158C7785F` |
| 2.1.1 | ✅ [0 detections](https://www.virustotal.com/gui/file/c169231140d3d8291b4bd6cd4fd0778eed18d6571ddaaf705c29dcb63e48bd7e/detection) | `C169231140D3D8291B4BD6CD4FD0778EED18D6571DDAAF705C29DCB63E48BD7E` |
| 2.1.0 | ✅ [0 detections](https://www.virustotal.com/gui/file/b02a16f2fd38f749d0559c13095842f4d6113a768decd99ca31d03435c5a694f/detection) | `B02A16F2FD38F749D0559C13095842F4D6113A768DECD99CA31D03435C5A694F` |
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
- It listens for the Windows key **on its own**, to open the dock. For its shortcuts, it also reacts to Windows + 1 to 9, the volume keys, Alt + Tab (if you use the dock's one) and Alt + Space (quick search, if it is on). To recognize these keys, it sees key presses go by, but it **never records or sends any key**.
- It reads, **on your PC only**: your apps and open windows, the notification area icons, an app's recent files (right-click menu), your phone info provided by Phone Link, and the SteelSeries Sonar mix if you have it. It changes that mix only when you change the volume or mute in the dock.
- **Liquid glass** (since 1.3.0): to draw what you see through the glass, it captures the image of the screen and of the windows behind it. When a window opens or is minimized, it also captures that window's image while the animation plays. For previews (hovering the dock and Alt + Tab), it briefly keeps the last image of minimized windows. These images stay in your PC's memory: they are **never saved or sent**.
- It keeps in its settings folder (`%APPDATA%\glass-dock`), on your PC only: your settings, icon images, your agenda, your recent songs and playlists, and a small log of its last 30 launches (time and duration). A fuller technical log exists for finding bugs, but it is off: it is only written, in Windows' temporary folder, if you create a file named `rapport` in the settings folder. The dock doesn't send any of these files.
- **Anonymous counter** (since 1.3.1): to know how many PCs use the dock, whether they come back and what to improve. Since 2.1.2, it sends to our own server, hosted by Cloudflare (glass-dock-bot.glass-dock-discord-bot.workers.dev), usually a single message a day: "this PC is active" (once a day, a week and a month), "new PC", "PC came back" (2nd day), "regular PC" (7th day), "update installed" (with the previous version), whether the dock comes from the website or the Microsoft Store, and which parts of the dock were opened during the week (app menu, control center, music, calendar, settings, timer, call, music scene). On the day you move to 2.1.2, it also says whether this PC had already been counted. Once a week it adds a summary of the configuration in broad categories: the settings chosen in the dock (language, color, glass, icon size, etc.), the number of pinned apps in ranges (0-3, 4-7, 8-12, 13 and more), never their names, and the number of days of use in ranges (1, 2-6, 7-29, 30 and more). When you quit or uninstall the dock, it says so, with that same range of days. Each message also contains the dock version, and nothing else: no Windows version, nothing about your PC's hardware, no ID. Cloudflare derives the country. As with any website, your IP address is used to receive the message, but our counter doesn't read or keep it: it only keeps totals (per day and hour, version, country and setting). There is **no ID** following you, and no personal data: no account, no name, no app list, no files, no keystrokes. If you vote (supporters and Glass Club members), only the vote and your choice are sent, without your code's number. Versions up to 2.1.1 still send their counter to the Aptabase service, with the language, the Windows version and a random ID drawn at each launch; for a vote, they also send the Supporter code's number, or a number specific to that vote. To make the counter send nothing at all, votes included: create an empty file named `pas-de-stats.txt` in the `%APPDATA%\glass-dock` folder.

Since 2.0.0, for music:

- **Lyrics** (on by default): when you open the music scene, the song's title, artist and length are sent to lrclib.net to find the lyrics. If the artist is missing, the dock searches with the title alone, also sent to lrclib.net. The dock also downloads a public lyrics list from GitHub (the AMLL TTML DB project), keeps it on your PC and looks for your song in it; if it's there, it asks GitHub for that song's file. You can turn lyrics off in the Studio or with the button in the scene.
- **Music videos** (on by default): when you open the music scene, the title and artist are sent to YouTube to look for the official video, which then plays in YouTube's embedded player. As on any site with a YouTube video, Google then sees your IP address and keeps its playback data in the dock's settings folder. The dock doesn't save any video. If you put a video named after the song in `Videos\Glass Dock`, the dock plays it instead, without changing it. You can turn them off in the same place as lyrics.
- **Playlists**: when you click "+", the dock reads the link you copied and asks Spotify (open.spotify.com) for that playlist's public name and picture. Since 2.1, if you listen to Spotify, the dock also reads, when the music scene opens, files that Spotify keeps on your PC, to find your playlists and the next songs. It then asks open.spotify.com for their name and picture, with only the address of the playlist or song. It doesn't change those files. No account, no password. Your playlists and recent songs stay in the dock's settings folder.
- **Sound**: for the moving bars, the video and the lyrics, the dock measures the sound of your music app, or the sound coming out of your PC if Windows can't listen to that app alone. Nothing is recorded or sent, and the microphone is never used.
- **Sync**: it remembers the offset found for each song, on your PC only. For lyrics, the song is stored as a computed code (a hash), not its title; for videos, as the YouTube video ID.

Since 2.1:

- **Dynamic Glass, files**: when you drop files on it, it only remembers where they are, until the PC restarts. Your files are neither copied nor moved.
- **Dynamic Glass, copies** (on by default, if you use Dynamic Glass): it keeps your last 10 copies (Ctrl + C), in memory only, and forgets them after an hour. Those a password manager marks as secret are not kept. If you drag a copied image into another app, it creates a temporary file in its settings folder, deleted after about an hour or the next time the dock starts. When you drag a copy into another app, it may read the target text field to know whether the text arrived, never a password field, and keeps nothing from it. You can turn off files and copies in the Studio.
- **Notifications**: the dock can show your Windows notifications in its own bubbles. This is on by default only if you are installing Glass Dock for the first time; if you already had it, it is off. Windows asks for your permission first. The text stays in memory: it is neither saved nor sent. Only the app's logo is kept on your PC. If you clear a notification in the dock, it is also cleared from Windows' notification center.
- **Windows banners**: so you don't see each notification twice, it then turns off Windows' "banners" setting, app by app, except for alarms and calls. It writes down what it changed and puts it back when you turn the option off, when you quit the dock and when you uninstall it.
- **Background app menus** (only if "Background apps" is on): to open an app's real menu, the dock receives what apps send to the Windows notification area (their icon and its text), then passes it on to Windows. When you click, it tells the app and places its menu against the dock. To show it in glass, it captures that menu's image while it is open. These images stay in memory: they are neither saved nor sent. You can turn off the real menus and the glass in the Studio.
- **App sorting**: to sort your apps, it reads on your PC the time spent in each one, already recorded by Windows (UserAssist), and the list of your Steam and Epic games. To tell apart the profiles of a browser or an app, it also looks at how the program was started and only keeps its profile folder (`--user-data-dir`), in memory. None of it is sent.
- **Agenda**: your events, tasks and reminders are in a file in the settings folder. They are not sent and not linked to any account.
- **Quick search**: it searches your apps, Windows settings and file names on your PC. What you type is not saved. If you choose the "web" line, and only then, your search opens on Google in your browser.
- **Weather**: when you open the calendar, the weather or a control center that shows the weather, the dock sends your rounded location (to about 1 km) to open-meteo.com, with no account and no name. If location is turned off in Windows, it asks for nothing.
- **Earbuds**: if you have the MagicPods app, it reads that app's log on your PC to show your earbuds' battery.
- **Microphone**: it checks which app is using the microphone, to show a call in progress. It never listens to the microphone. The dock's microphone button presses Discord's own button when it finds it; otherwise, it mutes the PC's microphone.
- **Dunes** (free animated wallpaper): the first time you pick it, the dock downloads its video from the version's GitHub page. It checks its SHA-256 hash before showing it, then once per launch. A file that doesn't match is deleted. Nothing is requested until you pick it. The video is kept in `%LOCALAPPDATA%\glass-dock\mondes`; you can delete it in the Studio.
- **Glass Club** (optional): three more animated wallpapers. You can join it from the Studio. Its server is hosted by Cloudflare:
  - **For everyone**, member or not: once a day, and when you open the Club page, the dock asks the Club server (https://glass-club.glass-dock-discord-bot.workers.dev) for the list of free worlds and whether sales are open. This request contains no key and no ID. Like any website, the server sees your IP address.
  - **Your PC's key**: the first time you join the Club, use a gift, recover a purchase or get a world, even a free one, Windows creates a key for this PC (in the security chip if possible). The secret part never leaves your PC. The public part is sent with signed requests and lets the server recognize this PC.
  - **When you join**: the dock sends this public key and a neutral name ("My PC"), never your PC's name in Windows. You pay on Patreon, in your browser: you never type your card into the dock. When you link your Patreon account, the server keeps your membership number, its status and its payment dates, never your name or your card.
  - **Afterwards**: if you are a member, used to be one or have a purchase in progress, the dock contacts the server when it starts and at least once a day to check your access. It also contacts it to get a world, and see or remove your PCs. To stop the subscription, go to Patreon.
  - **Your email**: the dock only sends it if you type it to recover a purchase. It doesn't save it on your PC.
  - **Gift links** (`glassdock://`): the installer links them to the dock. Opening one only shows a question; the gift code is sent to the server if you click "Use".
  - **The supporters' gift**: if you have a supporter code, you get two weeks of the Club, once. The code is sent to the server only if you click to take them. The server keeps a secret fingerprint of its number, so the gift isn't given twice.
  - **What stays on your PC**: your access, which works offline until its end date, your subscription status and the downloaded worlds, which are encrypted. It is all in `%LOCALAPPDATA%\glass-dock`.

And also:

- It starts with Windows. You can turn this off in the dock's settings. To start faster, it also removes the delay Windows puts on startup apps, unless you already set it yourself. This setting applies to all your apps; it is put back when you turn off starting with Windows or uninstall the dock.
- It checks for updates on GitHub shortly after it starts, then every hour. It can download the installer and checks its hash, but nothing is installed without your click.

### What Glass Dock doesn't do

- **The counter sends nothing personal**: no name, no files, no keystrokes. And there are no ads in the dock.
- **Its only internet connections**, all described above:
  - the anonymous counter (glass-dock-bot.glass-dock-discord-bot.workers.dev; us.aptabase.com up to 2.1.1);
  - updates and the Dunes video (github.com, api.github.com and GitHub's file servers, under githubusercontent.com);
  - lyrics (lrclib.net and raw.githubusercontent.com);
  - music videos (youtube.com and youtube-nocookie.com, whose player may contact other Google servers);
  - playlists (open.spotify.com and Spotify's picture servers, scdn.co and spotifycdn.com);
  - weather (api.open-meteo.com);
  - the vote, only for supporters and Glass Club members (the current vote is read from raw.githubusercontent.com);
  - the Glass Club (glass-club.glass-dock-discord-bot.workers.dev).
- Web search, Discord, Patreon, and the support links (Ko-fi, Boosty) open in your browser, only when you choose them.
- **No administrator rights needed**: it installs for your user only.
- It doesn't change, move or delete any of your personal files.

### Uninstall

Settings → Apps → Glass Dock → Uninstall. Your taskbar comes back as before, the startup entry is removed, Windows' banners are put back and the settings folder is deleted, including your agenda and playlists. If you picked Dunes or used the Glass Club, the uninstaller leaves the `%LOCALAPPDATA%\glass-dock` folder: the downloaded wallpapers and your Club access. You can delete it by hand. The Club key created by Windows also stays on your PC.

### Why does Windows show a warning?

Since 2.1, the installer is signed with my own certificate, issued to `nixouuu`. It shows that the file hasn't changed since I signed it, but Windows doesn't recognize it: a recognized certificate is expensive. That's why Windows SmartScreen shows "Windows protected your PC" for new apps with few downloads. Click **More info**, then **Run anyway**.

### Report a problem

Open an [issue](https://github.com/Nixouuu/glass-dock/issues).
