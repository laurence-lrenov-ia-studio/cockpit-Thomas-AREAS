# Cockpit Agent Aréas Assurances — Agence Thomas Muresan

Maquette de présentation du **Système Agence Assureur** — version générique
pour démonstration et mise en vente.

Conçu par **L'Rénov IA Studio**.

## 📁 Structure

| Fichier | Rôle |
|---|---|
| `index.html` | Accueil du cockpit — vue d'ensemble des 3 espaces |
| `production.html` | Espace 01 · Production (12 modules) |
| `sinistre.html` | Espace 02 · Sinistre (11 modules) |
| `onboarding.html` | Espace 03 · Onboarding (6 modules) |
| `proposition.html` | Proposition commerciale — Système Agence Assureur |
| `questionnaire-cadrage.html` | Questionnaire de cadrage Production |

## 🔗 Navigation

- **index → 3 espaces** via les tuiles
- **3 espaces ↔ index** via la topbar (breadcrumb) + bouton "Accueil"
- **3 espaces ↔ 3 espaces** via les boutons "Espace précédent / suivant"
- **index → proposition / questionnaire** via le menu déroulant "Documents"
- **proposition / questionnaire → index** via le bouton flottant "Cockpit"

## 🎨 Charte générique

Volontairement neutre (ni bleu, ni vert typés assurance) pour éviter d'évoquer
une compagnie en particulier :

- Anthracite slate `#2b3a4f` (principal)
- Or vieilli `#b8945f` (accent)
- Crème `#f5efe5` / gris chaud `#e8ecf2`
- Polices : DM Serif Display + DM Sans

Charte L'Rénov IA Studio conservée sur `proposition.html` et
`questionnaire-cadrage.html` (or `#d4893a`).

## 🛠️ Notes techniques

- 100% HTML/CSS/JS standalone — aucune dépendance externe (sauf Google Fonts CDN)
- Photos remplacées par des SVG placeholders inline (très légers)
- Compatible navigateurs modernes (Chrome, Firefox, Safari, Edge)
- Tous les noms propres remplacés par des placeholders `Thomas Muresan`,
  `Agence Muresan`, `Aréas Assurances`, `ORIAS n°12345678`

## ✏️ Personnalisation rapide pour un prospect

Avant une démo client, faire un find & replace sur les placeholders :

| Placeholder | À remplacer par |
|---|---|
| `Thomas Muresan` | Nom du prospect |
| `THOMAS MURESAN` | NOM EN MAJUSCULES |
| `Thomas` | Prénom du prospect |
| `Agence Muresan` | Nom commercial de l'agence |
| `Aréas Assurances` | Nom de la compagnie (Allianz, AXA, MAIF…) |
| `ORIAS n°12345678` | Vrai numéro ORIAS |
| `agence-muresan.fr` | URL pressentie |

## 📅 Version

V1 · Démo générique · Mai 2026
