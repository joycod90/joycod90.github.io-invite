# Access-granted-
initial : invite card on a NFC card that land on contzct to a wensite with an animation and an invite
 // voici le .m du README complet avec explication complete 
# 🐆 OBR — Landing NFC

> Une carte NFC, un tap, et une page qui s'ouvre comme un rituel : noir, tambour, traces de pas dorées, puis l'invitation. Un projet léger en HTML/CSS/JS vanilla, hébergé sur GitHub Pages et pensé d'abord pour le téléphone.

**Démo** : https://joycod90.github.io/joycod90.github.io-invite/ (à ouvrir sur téléphone)

## Concept

Les événements de l'OBR (Ordre de la Banane Radieuse) se partagent avec une carte NFC. Plutôt que d'ouvrir un simple lien, la carte déclenche une expérience d'environ douze secondes qui installe une ambiance d'« accès secret » avant de révéler l'invitation. Aucun framework, aucun serveur : des fichiers statiques servis tels quels par GitHub Pages, avec Google Fonts pour seule dépendance externe.

## Parcours

Les temps sont comptés depuis la fin du fondu de l'écran d'entrée.

| Moment | Ce qui se passe |
|---|---|
| Tap de la carte | `index.html` s'ouvre sur l'écran « Hit the Drums » |
| Tap sur l'écran | Le son est débloqué, l'écran s'efface |
| 0,5 s | Le noir se dissipe |
| 1,2 s | Titre « ACCESS GRANTED » |
| 2,7 à 3,7 s | Trois phrases apparaissent en cascade |
| 4,2 s | Le countdown de 7 s démarre, avec barre de progression et traces de pas |
| 10,2 s | Un 🐆 apparaît au centre |
| 11,2 s | Flash blanc, puis redirection vers `invitation.html` |

`invitation.html` présente l'image d'invitation encadrée, le programme, l'adresse, un bouton « Ajouter au calendrier » (fichier `.ics` généré en JavaScript) et un bouton 🤫 qui déroule un message caché.

## Direction artistique

Ambiance mystérieuse, premium, « rituel moderne » : rien ne surgit, tout se révèle.

- **Palette** : noir profond, or (`#C9A84C`, `#E8C97A`), crème (`#F5ECD7`)
- **Typographies** : Playfair Display, Cormorant Garamond, Montserrat
- **Textures** : grain SVG, voile sombre qui « respire », lueurs dorées
- **Mouvement** : fondus lents, aucune animation brusque
- **Fil conducteur** : des pas lumineux partent du bas gauche, longent le bas de l'écran, puis remontent en diagonale vers le centre

## Images, son et code

Une seule timeline JavaScript, dans `index.html`, orchestre tout. Le countdown sert d'horloge : la barre de progression suit sa durée, les neuf traces de pas sont espacées pour que la dernière se pose au centre juste avant le léopard, et le flash final déclenche la redirection.

- `bg.jpg` : fond fixe, visible sous un voile sombre
- `jingle.mp3` : lancé au tap sur l'écran d'entrée. Les navigateurs mobiles refusent le son sans geste de l'utilisateur, c'est la raison d'être de cet écran
- `invitation.jpg` : l'image affichée sur `invitation.html`

Ces trois fichiers se remplacent sans toucher au code, tant que leurs noms restent identiques.

## Arborescence

```
.
├── index.html        # écran d'entrée + séquence cinématique
├── invitation.html   # page de destination
├── bg.jpg
├── invitation.jpg
├── jingle.mp3
└── README.md
```

## Déploiement

1. Placer les fichiers à la racine du dépôt, noms en minuscules (GitHub Pages distingue la casse).
2. **Settings → Pages → Deploy from a branch**, branche `main`, dossier `/ (root)`.
3. Récupérer l'URL `https://<utilisateur>.github.io/<dépôt>/`.
4. Écrire cette URL sur la carte avec une app comme NFC Tools : *Write → Add a record → URL/URI*.

**Limite connue** : sur le navigateur Android natif testé, le son reste muet malgré le tap. Il n'a pas été testé avec Chrome via la carte NFC elle-même. Quand le lien est partagé puis ouvert dans un navigateur, Chrome compris, il a parfois fonctionné, notamment sur des Android dont Chrome est le navigateur par défaut.

## Réutiliser pour un nouvel événement

1. Remplacer `invitation.jpg` (même nom).
2. Dans `invitation.html` : titre, date, programme, adresse et objet `event` du fichier `.ics` (heures en UTC : la Belgique est à UTC+2 l'été, UTC+1 l'hiver).
3. Dans `index.html` : vérifier `REDIRECT_URL`.
4. Le message derrière 🤫 est lisible dans le code source : n'y mettre rien de confidentiel.

## Licence

Aucune licence n'est définie pour l'instant : par défaut, tous droits réservés.
