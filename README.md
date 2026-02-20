# Candidature Roleplay — Azrael, Nécromancien (Serveur EGA FairyTail)

Ce mini-site statique présente une candidature RP pour un nécromancien nommé “Azrael” sur le serveur EGA FairyTail.  
Aucune installation n’est requise (Tailwind via CDN, Google Fonts, Material Symbols).

## 1) Contenu du dossier
- index.html — La page principale (dark mode forcé).
- README.md — Ce guide.
- assets/ — Dossier prévu pour vos images/documents (à créer si besoin, cf. ci-dessous).

## 2) Ouvrir en local
- Méthode simple: double-cliquez sur `index.html` (s’ouvre dans votre navigateur).
- VS Code (optionnel): extension “Live Server”, puis “Open with Live Server”.

## 3) Modifier le contenu
Ouvrez `index.html` et éditez directement les textes:
- Section “Identity”: titre, sous-titre, paragraphe d’introduction.
- Section “Vision”: 3 cartes (Order, Regulation, Strength).
- Section “Credentials”: 3 cartes (Diplomacy, Necrotic Intelligence, Loyalty).
- Section “Philosophy”: citation et auteur.

Pour passer tout le site en français:
- Changez l’attribut `lang="en"` en `lang="fr"`.
- Remplacez les textes anglais par leur version française.

## 4) Image du portrait
L’image actuelle est chargée depuis une URL distante (Googleusercontent).
Pour utiliser une image locale:
1. Créez un dossier `assets/`.
2. Copiez votre portrait en `assets/portrait.jpg`.
3. Dans `index.html`, remplacez l’attribut `src` de l’image:

```html
<img alt="Portrait d'Azrael" class="w-full h-full object-cover grayscale brightness-75 contrast-125"
     src="assets/portrait.jpg" />
```

## 5) Boutons et liens (Manifesto / Records)
Les boutons sont purement visuels par défaut. Pour lier un PDF (ex: manifeste):

- Créez `assets/manifesto.pdf`.
- Remplacez le bouton par un lien stylé:

```html
<a href="assets/manifesto.pdf" download
   class="px-8 py-4 bg-primary text-white font-bold rounded-lg hover:scale-105 transition-transform flex items-center gap-2">
  <span>Télécharger le Manifeste</span>
  <span class="material-symbols-outlined">auto_stories</span>
</a>
```

Pour “View Ancestral Records”, liez vers une page interne ou externe:
```html
<a href="https://votre-lien-ou-page.html"
   class="px-8 py-4 border border-primary/40 text-primary font-bold rounded-lg hover:bg-primary/10 transition-colors">
  Registres Ancestraux
</a>
```

## 6) SEO et métadonnées
- Titre (balise `<title>`): ajustez selon le serveur (“EGA FairyTail — Candidature Azrael”).
- Description: vous pouvez ajouter une meta description:
```html
<meta name="description" content="Candidature RP — Azrael, Nécromancien d'Era pour le Conseil (Serveur EGA FairyTail).">
```

## 7) Déploiement rapide
- GitHub Pages:
  1. Créez un dépôt et envoyez ce dossier (ou le contenu du dossier) à la branche `main`.
  2. Paramètres → Pages → Deploy from branch → `main` / root → Save.
  3. Ouvrez l’URL fournie par GitHub Pages.
- Hébergement statique quelconque: uploadez `index.html` et `assets/` si utilisés.

## 8) Personnalisation visuelle
- Couleur principale: modifiez `primary` dans la config Tailwind inline (`<script id="tailwind-config">`) pour changer le thème.
- Police: “Space Grotesk” (Google Fonts); remplacez-la si souhaité.
- Icônes: Material Symbols (Google) via `<link>` existants.

## 9) Notes
- Le site s’appuie sur des CDN (connexion internet requise pour les polices, icônes et Tailwind).
- Vous pouvez exporter un build “offline” plus tard (ex: intégrer une feuille CSS générée), mais ce n’est pas nécessaire pour un simple rendu.

Bon usage et bonne candidature !
