# Démarrage : Docker et travail en équipe

Cette page explique comment chacun installe et lance l'environnement de simulation
sur son propre PC, et comment on travaille ensemble sur le code avec git.

## En résumé

- **On partage le code, pas le Docker.** Le dépôt contient le code ROS 2 (`src/`)
  et la « recette » du Docker (`docker/Dockerfile`). Chacun construit le Docker sur
  son PC à partir de cette recette : tout le monde a exactement le même environnement
  (ROS 2 Jazzy + MuJoCo 4.0.1).
- **Chacun travaille dans sa branche** (`johan/dev`, `nathan/dev`, `laura/dev`) et
  intègre son travail dans `rolling` par une *pull request*.
- **La doc se publie toute seule** à chaque fusion dans `rolling`.

## Organisation du dépôt

```text
Projet_5barres_MnPlMj/
├── docker/          la recette du Docker (Dockerfile, start.sh)
├── src/             le code ROS 2 : c'est ici qu'on travaille
├── doc/sphinx/      cette documentation
├── .github/
│   └── workflows/
│       ├── documentation.yml   publie la doc à chaque push sur rolling
│       └── ci.yml              lance les tests dans Docker à chaque push
└── README.md
```

## Comment marche le Docker

Il y a trois notions à distinguer :

| Élément | Ce que c'est | Où il se trouve |
|---|---|---|
| **Dockerfile** | La recette : partir de ROS 2 Jazzy, installer MuJoCo, Python, gtest… | Dans git (`docker/Dockerfile`) |
| **Image** `five_bars:dev` | Le résultat de la recette, un système tout prêt (~3 Go) | Sur le PC de chacun, **jamais dans git** |
| **Conteneur** | L'image en train de tourner, dans laquelle on ouvre un terminal | Temporaire : supprimé quand on le quitte |

Le point important : **le dossier `src/` n'est pas copié dans le conteneur, il y est
« monté »**. C'est le même dossier, vu des deux côtés :

```text
Votre PC                                  Conteneur Docker
Projet_5barres_MnPlMj/src/   <── même dossier ──>   /ws/src/
(on édite ici, avec VS Code)                 (on compile et on teste ici)
```

Conséquences :

- on modifie le code **sur son PC**, avec son éditeur habituel ;
- le conteneur voit les modifications immédiatement ;
- quand on quitte le conteneur, **rien n'est perdu**, puisque le code est sur le PC.

## Installation (une seule fois)

### Prérequis

- Linux (Ubuntu conseillé). Sous Windows ou Mac, les tests fonctionnent mais
  l'affichage des fenêtres MuJoCo est plus compliqué.
- Docker installé : <https://docs.docker.com/engine/install/ubuntu/>
- Pouvoir lancer `docker` sans `sudo` :

  ```bash
  sudo usermod -aG docker $USER
  ```

  `usermod -aG docker` ajoute votre utilisateur au groupe `docker`. Il faut ensuite
  **se déconnecter puis se reconnecter** pour que ce soit pris en compte.

### Récupérer le projet

```bash
git clone https://github.com/nathan97232/Projet_5barres_MnPlMj.git
cd Projet_5barres_MnPlMj
```

`git clone` télécharge le dépôt complet dans un nouveau dossier.

### Construire l'image et ouvrir le conteneur

```bash
docker/start.sh
```

La **première fois**, ce script construit l'image à partir du Dockerfile (environ
10 minutes). Les fois suivantes, il réutilise l'image existante et démarre en
quelques secondes.

À chaque lancement, il :

1. monte votre dossier `src/` dans le conteneur ;
2. compile le code (`colcon build`) ;
3. autorise l'affichage des fenêtres (MuJoCo, RViz) sur votre écran ;
4. vous donne un terminal **à l'intérieur** du conteneur.

Pour quitter le conteneur : `exit`.

## Utiliser le conteneur

Toutes ces commandes se lancent **depuis la racine du dépôt, sur votre PC**.

| Commande | Ce qu'elle fait |
|---|---|
| `docker/start.sh` | Ouvre un terminal dans le conteneur |
| `docker/start.sh test` | Compile et lance tous les tests, sans fenêtre |
| `docker/start.sh ros2 run five_bars_mujoco direct_gui` | Ouvre directement la simulation avec les curseurs `q1` / `q4` |
| `docker/start.sh --rebuild` | Reconstruit l'image, seulement si quelqu'un a modifié le `Dockerfile` |

Lancer `docker/start.sh` une deuxième fois, pendant qu'un conteneur tourne déjà,
ouvre un **deuxième terminal dans le même conteneur**. C'est utile pour lancer un
nœud dans un terminal et observer les topics dans l'autre.

Une fois **dans** le conteneur, après avoir modifié le code :

```bash
colcon build
source install/setup.bash
```

`colcon build` recompile le code et `source install/setup.bash` le rend utilisable
par les commandes `ros2`.

Pour lancer seulement les tests de cinématique Python :

```bash
python3 -m pytest src/five_bars_kinematics/test/test_kinematics.py -v
```

Si les fenêtres ne s'ouvrent pas, lancez sur votre PC (hors du conteneur) :

```bash
xhost +local:docker
```

Cette commande autorise Docker à afficher des fenêtres sur votre écran.

## Travailler chacun dans sa branche

### Les branches

| Branche | Rôle |
|---|---|
| `rolling` | Branche de référence. **On n'y commite jamais directement.** |
| `<nom>/dev` | Branche de travail personnelle (`johan/dev`, `nathan/dev`, `laura/dev`) |
| `gh-pages` | Site de la doc, généré automatiquement. **Ne pas modifier à la main.** |

### Créer sa branche (une seule fois)

```bash
git checkout rolling
git pull
git checkout -b nathan/dev
```

- `git checkout rolling` : se placer sur la branche de référence ;
- `git pull` : la mettre à jour avec GitHub ;
- `git checkout -b nathan/dev` : créer sa branche à partir de `rolling` et passer
  dessus (remplacer `nathan` par son prénom).

### Le cycle de travail

**1. Avant de commencer : récupérer le travail des autres**

```bash
git checkout rolling
git pull
git checkout nathan/dev
git merge rolling
```

On met `rolling` à jour, puis on l'intègre dans sa branche. On part ainsi toujours
de la dernière version, ce qui évite les conflits.

**2. Coder et tester**

On modifie le code sur son PC, puis on teste dans le conteneur
(`docker/start.sh test`).

**3. Enregistrer son travail**

```bash
git status
git add .
git commit -m "Implémente forward_kinematics"
```

- `git status` montre les fichiers modifiés (en rouge) ;
- `git add .` les prépare pour l'enregistrement (ils passent en vert) ;
- `git commit -m "..."` les enregistre avec un message qui décrit le changement.

**4. Envoyer sur GitHub**

```bash
git push
```

La première fois sur une nouvelle branche : `git push -u origin nathan/dev`.

**5. Intégrer dans `rolling` : la pull request**

Sur GitHub : **Pull requests → New pull request**, choisir
**base : `rolling`** ← **compare : `nathan/dev`**, puis **Create pull request**.
Un autre membre de l'équipe relit, puis clique sur **Merge**.

À la fusion, la documentation est reconstruite et publiée automatiquement
(onglet **Actions** pour suivre).

### Éviter les conflits

- **Se répartir les fichiers** : deux personnes qui modifient les mêmes lignes du
  même fichier en même temps provoquent un conflit.
- **Faire des petits commits souvent**, plutôt qu'un énorme commit à la fin.
- **Toujours faire l'étape 1** (récupérer `rolling`) avant de commencer.

## Ce qu'il y a à faire

Le travail consiste à implémenter, en Python, les modèles géométriques dans
`src/five_bars_kinematics/five_bars_kinematics/kinematics.py` :

- `forward_kinematics(q1, q4, geometry)` : angles des moteurs → position du stylo ;
- `inverse_kinematics(x, y, geometry)` : position du stylo → angles des moteurs.

Les tests (`src/five_bars_kinematics/test/test_kinematics.py`) comparent les
résultats à la simulation MuJoCo. **Ils échouent au départ, c'est normal** : le but
est de les faire passer. Les détails (conventions, géométrie) sont dans la page
{doc}`five_bars`.

Les tests C++ (`test_kinematics_cpp`) resteront en échec, puisque nous ne codons
que la version Python.

## Construire la doc sur son PC

```bash
cd doc/sphinx
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
make html
firefox build/html/index.html
```

La page {doc}`code_python` est générée automatiquement à partir des docstrings
du code : **commentez vos fonctions**, la doc se met à jour toute seule.
