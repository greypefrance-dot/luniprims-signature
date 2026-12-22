# Signatures e-mail LUNIPRIM'S

Ce dépôt contient les images des signatures Outlook de LUNIPRIM'S : un **bandeau événement**
commun à tout le monde, et une **signature nominative** par personne ou service.

**Le principe :** chaque signature Outlook contient deux adresses d'images qui ne changent
jamais. Pour changer ce qui s'affiche, on remplace l'image ici, sur GitHub.
**Il n'y a rien à faire sur les postes ni dans Outlook.**

Le fonctionnement est proche de celui de GREYPE, décrit dans
[`greypefrance-dot/signature`](https://github.com/greypefrance-dot/signature), et le relais
Cloudflare est commun aux deux. Deux différences ici :

- il n'y a **pas d'extinction automatique** : le bandeau s'éteint à la main ;
- il n'y a **pas de bouton dans *Actions***.

## À ne jamais faire

- **Renommer `banniere_evenement_1108x277.gif`** : c'est le nom que lit le relais. Il reste
  le même quelle que soit la taille réelle de l'image.
- **Renommer une image de `nominatives/`** : son nom fait partie de l'adresse collée dans Outlook.
- **Ajouter un attribut `height` aux images des gabarits** : le bandeau éteint laisserait un vide.
- **Changer la largeur de 1108 px** : il faudrait recoller toutes les signatures. La hauteur est libre.

## Publier un bandeau

### Depuis github.com, sans rien installer

1. Préparer un **GIF de 1108 px de large**, de moins de 2 Mo.
2. Le déposer dans le dossier [`bandeau/`](bandeau) sous le nom `evenement_courant.gif`
   (*Add file* → *Upload files* → *Commit changes*). Cette copie sert à le rallumer plus tard.
3. Déposer le même GIF à la racine du dépôt, sous le nom exact
   `banniere_evenement_1108x277.gif`. C'est cette étape qui l'affiche.

### Avec le script

Il faut un clone du dépôt, Python 3 et Pillow (`pip install pillow`).

```bash
git switch main
git pull
python tools/bandeau.py nouveau visuel.gif --push
```

Le visuel doit déjà être un GIF de 1108 px de large. Pour convertir une image ou une vidéo
(avec `ffmpeg` et `gifsicle` installés) :

```bash
python tools/normalise_banniere.py visuel.mp4 --out visuel.gif
```

Cette conversion donne toujours 1108 × 277 px, avec des bandes blanches si les proportions
sont différentes. Pour garder la hauteur du visuel, utiliser le script du même nom dans le
dépôt GREYPE.

### Vérifier

Au bout de 10 minutes environ, ouvrir <https://greype-sig.greype.workers.dev/lp/bandeau> en
navigation privée : c'est l'image que reçoivent les signatures. Une image vide signifie que le
bandeau est éteint.

## Éteindre ou rallumer le bandeau

| Je veux… | Sur github.com | Avec le script |
|---|---|---|
| Éteindre | télécharger `bandeau/veille_1108x1.gif`, le renommer `banniere_evenement_1108x277.gif` et le déposer à la racine | `python tools/bandeau.py off --push` |
| Rallumer le dernier bandeau | faire de même avec `bandeau/evenement_courant.gif` | `python tools/bandeau.py on --push` |
| Connaître l'état | ouvrir [l'image servie](https://greype-sig.greype.workers.dev/lp/bandeau) | `python tools/bandeau.py status` |

`bandeau/evenement_courant.gif` n'existe qu'à partir du premier bandeau publié.

## Modifier ou ajouter une signature

1. Mettre les visuels reçus dans un dossier, puis lancer :

   ```bash
   python tools/normaliser_nominatives.py dossier_recu/ -o nominatives/
   ```

   Un visuel fixe devient `nom.jpg`, un visuel animé `nom.gif` (`gifsicle` nécessaire).
2. Lire la liste « A VERIFIER » affichée à la fin. Si le script affiche une « HAUTEUR A METTRE
   DANS LE HTML », **l'ignorer** : les gabarits actuels n'en ont pas besoin.
3. Si le format change (`.gif` vers `.jpg` par exemple), **supprimer l'ancien fichier**. Le
   relais cherche `.gif`, puis `.jpg`, puis `.png`, et sert le premier trouvé.
4. Publier sur `main`, puis vérifier `https://greype-sig.greype.workers.dev/lp/n/NOM` après
   10 minutes environ.

Une signature déjà installée se met à jour toute seule.

## Installer une signature dans Outlook

À faire **une seule fois par personne**.

1. Générer les gabarits HTML (commande sur une seule ligne) :

   ```bash
   python tools/generer_gabarits.py --worker https://greype-sig.greype.workers.dev --prefixe lp --titre "Signature LUNIPRIM'S" --alt "LUNIPRIM'S" --salutation "Atentamente," -o gabarits/
   ```

2. Ouvrir `gabarits/signature_NOM.html` dans Chrome ou Edge, puis Ctrl+A et Ctrl+C.
3. Coller avec Ctrl+V dans l'éditeur de signature d'Outlook et enregistrer.
4. **Tester :** envoyer un mail vers une adresse Gmail, puis *Afficher l'original*. Le texte
   doit contenir `greype-sig.greype.workers.dev`. S'il contient `cid:` à la place, Outlook a
   copié les images dans le mail, et cette signature ne suivra pas les changements.

Le bandeau fait déjà partie des gabarits, même éteint. Le jour où on l'allume, il n'y a aucune
signature à modifier.

## Fonctionnement technique

```
Outlook  →  relais Cloudflare (adresse fixe)  →  image dans ce dépôt, branche main
```

| Image | Adresse dans les signatures | Fichier servi |
|---|---|---|
| Bandeau | `https://greype-sig.greype.workers.dev/lp/bandeau` | `banniere_evenement_1108x277.gif` |
| Nominative | `https://greype-sig.greype.workers.dev/lp/n/NOM` | `nominatives/NOM` en `.gif`, `.jpg` ou `.png` |

```
banniere_evenement_1108x277.gif    image servie : bandeau en cours ou image vide
bandeau/
  evenement_courant.gif            dernier bandeau publié (absent avant le premier)
  veille_1108x1.gif                image vide, utilisée quand le bandeau est éteint
nominatives/                       une image par personne ou service
tools/
  bandeau.py                       publier, allumer, éteindre
  normalise_banniere.py            conversion d'un visuel en GIF 1108 × 277
  normaliser_nominatives.py        mise au format des signatures nominatives
  generer_gabarits.py              gabarits HTML à coller dans Outlook
```

Le code du relais et les consignes sur le compte Cloudflare sont dans le
[dépôt GREYPE](https://github.com/greypefrance-dot/signature#url-stable-cloudflare-worker).
Si le relais s'arrête, les signatures des deux sociétés perdent leurs images.

Ce dépôt est public : n'y mettre que des visuels et des coordonnées professionnelles.
