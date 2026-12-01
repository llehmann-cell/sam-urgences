# SAM · Pré-enregistrement aux urgences (MVP)

Projet Startup Week · Eugenia School · Cours « Entrepreneuriat & Itération ».

Le patient (ou un proche) prépare son dossier administratif avant d'arriver aux urgences
et reçoit un QR code. À l'accueil, l'agent scanne le QR code : le dossier s'affiche déjà rempli.

## Les 3 vues
- `#demo` : téléphone du patient + écran de l'agent côte à côte (démo)
- `#patient` : parcours patient, à ouvrir sur téléphone
- `#accueil` : écran de l'agent d'accueil (scan du QR code par photo)

## Règles du MVP
- Données fictives uniquement : jamais de vraies données de santé ni de vrais papiers.
- Aucun tri médical, aucune priorité : l'infirmier d'orientation décide.
- Un signe d'urgence vitale renvoie immédiatement vers le 15 ou le 112.
- La lecture des papiers par IA ne fonctionne que dans la version hébergée sur Claude ;
  ailleurs, le formulaire se remplit à la main.

## Technique
Page HTML unique (React 18, Tailwind compilé, qrcode-generator, jsQR). Aucune étape de build :
le site se déploie tel quel (Vercel, Netlify, GitHub Pages).
