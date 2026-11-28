# aMule : patch « RejectLowIDUploads »

🇬🇧 [English version](README.md)

> **Patch non officiel, sans lien avec le projet aMule.**

Petit patch pour aMule qui permet de **refuser les demandes d'upload venant de clients en LowID**.
Les amis (liste d'amis aMule) sont toujours exemptés.

- Option **désactivée par défaut**, à activer à la main dans `amule.conf`
- Patch minimal : 3 fichiers, ~25 lignes ajoutées (`Preferences.h`, `Preferences.cpp`, `UploadQueue.cpp`)
- Sans effet sur tes propres téléchargements, uniquement sur les demandes qu'on te fait
- Écrit pour **aMule 3.2.0** (tag `3.2.0` de [amule-org/amule](https://github.com/amule-org/amule))

## Versions

| Fichier | Cible | État |
|---|---|---|
| `reject-lowid-uploads-3.2.0.patch` | tag `3.2.0` | **testé en usage** (voir ci-dessous), version recommandée |
| `reject-lowid-uploads-master.patch` | `master` au commit `14f6e1237` (28/11/2026) | s'applique et **compile** (`amuled`), **non testé en usage** |

`master` évolue vite (le code de la file d'upload a déjà changé depuis la 3.2.0, le patch 3.2.0 ne s'y applique
plus tel quel) : le patch `master` peut cesser de s'appliquer. Dans ce cas, reporte à la main les 3 modifications.

## Ce qui a été testé

Les tests ci-dessous concernent le patch **3.2.0**.

Compilé depuis les sources du tag **3.2.0** sous **Linux Mint 22**, patch appliqué sans conflit.
Testé sur un profil réel (~140 000 fichiers partagés, HighID) :

| Composant | Résultat |
|---|---|
| `amule` (GUI monolithique) | les LowID sont refusés |
| `amuled` (démon) | les LowID sont refusés |
| `amulecmd` | fonctionne avec le démon patché |
| `amulegui` (remote GUI) | fonctionne ; après « Préférences → OK », `RejectLowIDUploads=1` reste dans l'`amule.conf` du démon (y compris après un arrêt propre) |
| `amuleweb` | répond normalement, la liste d'upload s'affiche |
| `amuleapi` | répond normalement (`/api/v1/status`, `/api/v1/clients`) |

Observé en usage : ~5 utilisateurs HighID en upload à ~30 Mo/s, CPU ~19 % d'un cœur, ~1 Go de RAM.

**Non testé** : Windows, macOS. Utilisation à tes risques, aucun support garanti.

## Pourquoi / pourquoi pas

Le LowID signifie seulement que le port TCP du client n'est pas joignable de l'extérieur (NAT non configuré, CGNAT du FAI…). Ça ne dit **rien** sur ce qu'il partage.

Ce patch répond à un choix de principe : ne pas servir de source de téléchargement à des clients qui n'ont pas fait l'effort de rendre leur port joignable. Conséquences à connaître :

- Une bonne partie du réseau eD2k est en LowID : tu **réduis mécaniquement** le nombre de pairs qui peuvent télécharger chez toi
- Tu bloques aussi des LowID subis (CGNAT imposé par le FAI, sans solution pour l'utilisateur)
- Le système de crédit d'aMule reste le mécanisme « normal » pour favoriser ceux qui partagent avec toi ; ce patch n'est qu'un filtre grossier par-dessus

## Installation (Linux, build depuis les sources)

### 1. Dépendances (Debian/Ubuntu/Mint)

```bash
sudo apt install cmake pkg-config build-essential git \
  libwxgtk3.2-dev libcrypto++-dev libssl-dev zlib1g-dev libbz2-dev \
  libupnp-dev libboost-dev gettext libglib2.0-dev libmaxminddb-dev
```

### 2. Récupérer les sources et appliquer le patch

```bash
git clone --branch 3.2.0 https://github.com/amule-org/amule.git amule-3.2.0
cd amule-3.2.0
git apply /chemin/vers/reject-lowid-uploads-3.2.0.patch
git status --short    # attendu : 3 fichiers modifiés
```

Si `git apply` échoue sur une autre version d'aMule, le contexte autour des lignes modifiées a changé : il faut reporter à la main les 3 modifications du patch.

### 3. Compiler

Client graphique seul (monolithique) :

```bash
cmake -B build -DBUILD_MONOLITHIC=YES -DBUILD_DAEMON=NO
cmake --build build -j"$(nproc)" --target amule
```

Ou tout (démon, remote GUI, ligne de commande, web) :

```bash
cmake -B build -DBUILD_MONOLITHIC=YES -DBUILD_DAEMON=YES -DBUILD_REMOTEGUI=YES \
  -DBUILD_AMULECMD=YES -DBUILD_WEBSERVER=YES -DBUILD_AMULEAPI=YES
cmake --build build -j"$(nproc)"
```

Compte 15 à 30 minutes pour le seul `amule`, davantage pour le build complet.
Les binaires sont dans `build/src/` (`amule`, `amuled`, `amulecmd`, `amulegui`) ; `amuleweb` est dans
`build/src/webserver/src/` et `amuleapi` dans `build/src/webapi/`.

### 4. Remplacer ton aMule

Un AppImage ne se patche pas : tu lances à la place ton binaire compilé.

```bash
mkdir -p ~/bin
cp build/src/amule ~/bin/amule
# build complet : copier aussi amuled, amulecmd, amulegui, amuleweb, amuleapi
```

Ton profil `~/.aMule/` (serveurs, amis, partages, config) est repris tel quel.
Pense à mettre à jour ton lanceur/raccourci s'il pointe vers l'AppImage.

**`amuleweb` sans `make install`** : les templates ne sont pas trouvés. Copie-les depuis les sources
et indique le template au lancement :

```bash
mkdir -p ~/.aMule/webserver
cp -r src/webserver/default ~/.aMule/webserver/
amuleweb -h 127.0.0.1 -p 4712 -P 'MDP_EC' -A 'MDP_WEB' -t default
```

### 5. Activer l'option

aMule (ou `amuled`) **fermé**, édite `~/.aMule/amule.conf`, section `[eMule]`, et ajoute :

```ini
RejectLowIDUploads=1
```

Relance aMule. Il n'y a pas de case à cocher dans l'interface : l'option ne s'écrit pas toute seule dans le fichier.

### 6. Vérifier

Dans l'onglet **Journal** (ou dans `~/.aMule/logfile` avec le démon), chaque refus apparaît sous la forme :

```
Local Client Protocol: Rejected upload request from X.X.X.X: LowID client, RejectLowIDUploads is enabled
```

Le message n'apparaît que lorsqu'un LowID te sollicite réellement, il peut falloir attendre quelques minutes
(être connecté en HighID aide).
Tu peux aussi vérifier que le bon binaire tourne :

```bash
strings ~/bin/amule | grep "RejectLowIDUploads is enabled"
```

### Désactiver

Mets `RejectLowIDUploads=0` (ou supprime la ligne) dans `amule.conf` aMule fermé, puis relance.

## Limites connues

- **Pas d'interface** : réglage uniquement via `amule.conf` ; l'option n'est pas exposée aux clients distants
  (`amulegui`, `amuleweb`, `amuleapi`), donc non modifiable à distance. Elle est en revanche **conservée** quand
  les préférences sont enregistrées depuis un remote GUI.
- **Édite `amule.conf` programme fermé** : aMule réécrit le fichier à la sortie.
- **Journal bavard** : une ligne par refus, et les mêmes IP reviennent régulièrement (comportement normal du protocole)
- **Exempter quelqu'un** : l'ajouter à ta liste d'amis aMule
- Le patch est à réappliquer à chaque nouvelle version d'aMule que tu compiles

## Licence

aMule est distribué sous GNU GPL v2 ou ultérieure. Ce patch est une œuvre dérivée et suit les mêmes termes
(voir `LICENSE`) : tu peux le partager et le modifier librement, en conservant la licence si tu distribues un binaire.
