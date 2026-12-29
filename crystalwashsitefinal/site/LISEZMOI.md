# Site Crystal Wash – Car Shine

Site statique (HTML/CSS/JS, aucune compilation). Hébergement possible sur Netlify, Vercel, OVH, o2switch, GitHub Pages…

## Mise en ligne
1. Déposer tout le dossier à la racine de l'hébergement.
2. Domaine : crystallwash.fr (déjà renseigné dans `robots.txt` et `sitemap.xml`).
3. Dans `index.html`, passer les URLs Open Graph (`og:image`) et JSON-LD (`image`, `logo`) en adresses absolues (https://www.votre-domaine.fr/img/...).
4. Compléter les mentions légales (forme juridique, SIRET, directeur de publication, hébergeur) dans la fenêtre « Mentions légales ».

## Recevoir les demandes directement par e-mail
Créer un formulaire gratuit sur Formspree (ou Web3Forms, Getform) relié à contact.crystallwash@gmail.com,
puis coller son URL dans `CONFIG.formEndpoint` (début du script dans `index.html`).
- Sans endpoint : le visiteur envoie sa demande via son application e-mail (bouton « Envoyer par e-mail ») ou la copie.
- Avec endpoint : la demande part directement et le message « Votre demande de rendez-vous a bien été transmise… » s'affiche.
Aucune réservation n'est confirmée automatiquement.

## Modifier les tarifs
Tableau `FORMULES` dans le script (et les fourchettes de prix du bloc JSON-LD dans le `<head>`).
L'acompte (20 %) se règle dans la constante `ACOMPTE`.

## Galerie photos
- Réalisations : copier la photo dans `img/realisations/`, puis ajouter une ligne dans le tableau `SHOTS` (ordre d'affichage = ordre du tableau).
- Avant / après : uniquement des photos du MÊME véhicule et de la MÊME zone, sans retouche, même cadrage et même lumière si possible.
  Copier dans `img/avant/` et `img/apres/`, puis ajouter une ligne dans `PAIRS`. Tableau vide = section masquée.
  Chaque paire s'affiche côte à côte, avec un bouton pour passer au curseur interactif.

## Bibliothèques
- Lenis 1.3.11 (défilement fluide, chargé depuis unpkg ; respecte « réduire les animations »).
- Polices Google : Cormorant + Montserrat (recommandation UI UX Pro Max).
