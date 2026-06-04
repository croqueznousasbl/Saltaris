# Cie SaltariS — Site web

Site vitrine de la **Compagnie SaltariS**, trio musical féminin belge (voix, violon, percussions, accordéon).

🔗 **Site en ligne :** [https://votre-username.github.io/saltaris/](https://votre-username.github.io/saltaris/)

---

## Structure du site

| Page | Fichier | Contenu |
|------|---------|---------|
| Accueil | `index.html` | Hero, aperçus spectacle/album, lien Facebook actualités, galerie mini, vidéo |
| Spectacle | `spectacle.html` | Le Grand Voyage (1h30) et Le Mini-Trip (dès 30 min) |
| Musique | `musique.html` | Vidéo YouTube, extraits SoundCloud, commande CD (15 €) |
| Galerie | `galerie.html` | 25 photos — Le Grand Voyage + Le Mini-Trip |
| Bio | `bio.html` | Histoire de la compagnie + bios de Monique, Aurélie et Virginie |
| Espace Pro | `espace-pro.html` | Fiche technique, logos, playlist SABAM, photos presse téléchargeables |
| Contact | `contact.html` | Formulaire + email + téléphone + réseaux sociaux |

Styles partagés : `style.css`

### Palette couleurs

| Couleur | Code | Usage |
|---------|------|-------|
| Rouge dominant | `#b44b4c` | Couleur principale, liens, boutons |
| Rouge foncé | `#783233` | Arrière-plans, dégradés |
| Rose clair | `#cd9192` | Accents légers |
| Brun chaud | `#7B6D64` | Titres, sous-titres, texte secondaire |

---

## Déploiement sur GitHub Pages

1. Créer un nouveau repository sur GitHub (ex : `saltaris`)
2. Déposer **tous les fichiers** à la racine du repo (y compris `hero-bg.jpg`)
3. Aller dans **Settings → Pages**
4. Source : branche `main`, dossier `/ (root)`
5. Sauvegarder — le site sera accessible sous `https://votre-username.github.io/saltaris/`

---

## À configurer après déploiement

### Images en local (recommandé)

Les images pointent actuellement vers le CDN Wix (`static.wixstatic.com`). Pour rendre le site autonome :

1. Créer un dossier `images/` à la racine
2. Télécharger toutes les images depuis les URLs Wix
3. Remplacer les URLs dans les fichiers HTML par des chemins relatifs (`images/nom-du-fichier.jpg`)

### Formulaire de contact

Le formulaire est cosmétique (site statique). Pour le rendre fonctionnel :

- **Formspree** (gratuit, sans backend) : remplacer `<form>` par `<form action="https://formspree.io/f/VOTRE_ID" method="POST">`
- Ou intégrer un Google Form en iframe

### Nom de domaine personnalisé

Pour utiliser un domaine propre (ex : `compagniesaltaris.be`) :

1. Dans le repo GitHub, créer un fichier `CNAME` contenant le domaine
2. Chez le registrar du domaine, ajouter un enregistrement CNAME pointant vers `votre-username.github.io`

---

## Contact

- **Email :** saltaris.info@gmail.com
- **Téléphone :** 0476 65 04 23
- **Facebook :** [facebook.com/compagniesaltaris](https://www.facebook.com/compagniesaltaris/)
- **YouTube :** [Cie SaltariS](https://www.youtube.com/channel/UCyxFRrzbyn2iZWX1fUWGoBw)
