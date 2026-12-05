# 1179 Alphabets — Site statique hors-ligne

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 1179_Alphabets »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/1179_Alphabets/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | HTML : 1 · sous-dossiers (non versionnés) : 40 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Site genere par le script `_build_gen.py` (supprime apres livraison).
Pages HTML pures, fonctionnent en `file://` sans serveur ni internet.

## Ouverture locale

Double-cliquer sur `index.html` a la racine. Le navigateur (Chrome / Firefox / Edge recent) ouvre le site directement.

## Arborescence

```
1179_Alphabets/
├── index.html              # Accueil racine
├── README.md
├── image/
│   ├── index.html          # Hub des collections alphabetiques
│   ├── 01/index.html     # 26 images
│   ├── 02/index.html     # 47 images
│   ├── 03/index.html     # 26 images
│   ├── 04/index.html     # 26 images
│   ├── 05/index.html     # 36 images
│   ├── 06/index.html     # 26 images
│   ├── 07/index.html     # 26 images
│   ├── 08/index.html     # 26 images
│   ├── 09/index.html     # 27 images
│   ├── 10/index.html     # 26 images
│   ├── 11/index.html     # 35 images
│   ├── 12/index.html     # 40 images
│   ├── 13/index.html     # 40 images
│   ├── 14/index.html     # 26 images
│   ├── 15/index.html     # 36 images
│   ├── 16/index.html     # 26 images
│   ├── 17/index.html     # 45 images
│   ├── 18/index.html     # 36 images
│   ├── 19/index.html     # 26 images
│   ├── 20/index.html     # 27 images
│   ├── 21/index.html     # 26 images
│   ├── 22/index.html     # 27 images
│   ├── 23/index.html     # 26 images
│   ├── 24/index.html     # 35 images
│   ├── 25/index.html     # 42 images
│   ├── 26/index.html     # 26 images
│   ├── 27/index.html     # 26 images
│   ├── 28/index.html     # 26 images
│   ├── 29/index.html     # 36 images
│   ├── 30/index.html     # 26 images
│   ├── 31/index.html     # 36 images
│   ├── 32/index.html     # 26 images
│   ├── 33/index.html     # 28 images
│   ├── 34/index.html     # 26 images
│   ├── 35/index.html     # 26 images
│   ├── 36/index.html     # 26 images
│   ├── 37/index.html     # 36 images
│   ├── 38/index.html     # 66 images (+ 1 page(s) paginees)
│   ├── 39/index.html     # 27 images
│   ├── 40/index.html     # 26 images
└── musique/
    ├── index.html          # Lecteur audio
    └── *.mp3               # 7 pistes
```

## Fonctionnalites

- **Trois menus** sur chaque page (centrage triple-verrouille : CSS `!important` + attribut `style` + JS `setProperty`) :
  1. Menu principal (11 entrees vers le site Pascal externe)
  2. Menu social (Pinterest, Flickr, Tumblr, X, YouTube)
  3. Barre d'outils : ♪ Musique (popup 480×380), Police (cycle 5 polices), Accueil, Mode clair/sombre
- **Lightbox** : clic sur une image → vue plein ecran. Echap ferme, fleches naviguent.
- **Persistance** : police et theme sauvegardes en `localStorage` (try/catch — file:// safe).
- **Pagination** : > 50 medias par dossier → split par pages de 50 (Precedent / numeros / Suivant).
- **Hors-ligne integral** : tout le CSS et JS necessaire est inline dans chaque page. Les ressources distantes (style commun Pascal, favicon) ont `onerror="this.remove()"`.

## Ressources externes

| Ressource | Statut | Verdict audit pre-flight (§4) |
|-----------|--------|-------------------------------|
| `style.css` distant | KEEP | inoffensif |
| `basedusite.css` distant | KEEP | inoffensif |
| `script.js` distant | **DROP** | MutationObserver non borne + `innerHTML` destructeur + ecrasement `document.title` |
| `menu.js` distant | **DROP** | ecrase `header.innerHTML` (detruirait la barre d'outils) |

Tous les liens distants sont silencieux en cas d'echec (`onerror="this.remove()"`). Le site reste pleinement fonctionnel si filedn.eu est inaccessible.

## Recapitulatif

- **44** pages HTML produites
- **1248** images indexees
- **7** pistes audio
- **40** collections alphabetiques

## Curseurs

Aucun fichier `.cur` / `.ani` dans cette livraison. Pour installer un curseur Windows : 
Parametres → Peripheriques → Souris → Options de souris supplementaires → Pointeurs → Parcourir.
