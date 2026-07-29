# Template "Artisan" — Site vitrine commerce alimentaire

Merci d'avoir choisi ce template ! Voici comment le personnaliser rapidement, même sans compétence technique avancée.

## 📁 Ce que contient ce package

- `index.html` — le site complet (HTML + CSS intégrés, aucune dépendance externe)
- `README.md` — ce guide

## 🎨 1. Changer les couleurs

Ouvrez `index.html` avec un éditeur de texte (Bloc-notes, VS Code, Sublime Text...).
Tout en haut du fichier, dans la section `<style>`, vous trouverez :

```css
:root{
  --crust: #2E2118;   /* Couleur sombre principale */
  --crumb: #F4EBD8;   /* Couleur claire secondaire */
  --wheat: #C89B3C;   /* Couleur d'accent (boutons) */
  --jam: #8C2F39;     /* Couleur d'accent secondaire */
  --paper: #FBF6EC;   /* Fond général */
}
```

Remplacez simplement les codes couleur (par exemple `#2E2118`) par les vôtres.
Vous pouvez trouver des codes couleur sur [coolors.co](https://coolors.co) ou avec un sélecteur de couleur en ligne.

## ✏️ 2. Changer les textes

Cherchez (Ctrl+F) les textes suivants dans le fichier et remplacez-les par les vôtres :

- `Boulangerie Ferron` → le nom de votre commerce
- `Le pain se lève à 4h du matin` → votre accroche principale
- Les descriptions de produits dans la section `Nos pains phares`
- Les horaires et l'adresse dans le pied de page

## 🖼️ 3. Ajouter vos propres photos

La section "photo" du template utilise actuellement un motif décoratif en CSS (pas de vraie photo, pour éviter tout souci de droits d'auteur).
Pour ajouter une vraie photo, remplacez la div `.about-photo` par :

```html
<img src="votre-photo.jpg" alt="Description" style="width:100%; height:320px; object-fit:cover;">
```

## 🚀 4. Mettre le site en ligne

Plusieurs options gratuites ou payantes :
- **GitHub Pages** (gratuit) : idéal si vous êtes à l'aise avec les bases techniques
- **Netlify** ou **Vercel** (gratuit) : glissez-déposez simplement le fichier
- Votre hébergeur web habituel (OVH, o2switch, etc.) via FTP

## 💬 Besoin d'aide ou d'une personnalisation complète ?

Je propose aussi un service de personnalisation complète (couleurs, textes, photos, mise en ligne) si vous préférez que je m'en occupe pour vous.
Contactez-moi : rowan.bade.dev@gmail.com

---
Merci et bonne création ! 🥖
