# 🏥 Health App — Plateforme Santé

[![Statut](https://img.shields.io/badge/statut-prototype-orange?style=flat-square)](https://github.com/intello-agence)
[![Licence](https://img.shields.io/badge/licence-MIT-blue?style=flat-square)](./LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/fr/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/fr/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/fr/docs/Web/JavaScript)
[![Chart.js](https://img.shields.io/badge/Chart.js-4.4.0-ff6384?style=flat-square)](https://www.chartjs.org/)

> **Prototype premium de plateforme de santé**  
> Dashboard signes vitaux temps réel, suivi patients, gestion RDV, export PDF rapports médicaux

---

## 📋 Vue d'ensemble

**Health App** est un prototype complet de système de gestion médicale et suivi patients. Il démontre une expérience utilisateur moderne avec :

- 🎨 **Design glassmorphism** violet/cyan médical
- 📱 **Responsive** (mobile-first)
- ♿ **Accessibilité WCAG 2.1 AA** (ARIA, focus-visible, skip link, sr-only)
- 🔒 **Sécurité** (validation stricte, escapeHTML, pas de eval)
- 💓 **Temps réel** : fréquence cardiaque animée (2.2s)
- 📊 **Chart.js** : tendance HR sur 24h/7j/30j
- 📈 **Sparkline SVG** : visualisation légère
- 💾 **Export PDF** : rapports médicaux imprimables

---

## ✨ Fonctionnalités

### 🏥 Dashboard Médical

#### Signes vitaux temps réel
- **Fréquence cardiaque** :
  - Affichage principal animé (78 bpm)
  - Icon cœur ❤️ battant (vitesse adaptée au BPM)
  - Update automatique toutes les 2.2s
  - Plage 60-105 bpm (valeurs réalistes)
- **Tension artérielle** : 118/76 mmHg avec historique
- **SPO₂** (Saturation oxygène) : 97% stable
- **Température** : 36.8°C normal
- **Dernière mise à jour** : horodatage automatique

#### Graphique Chart.js
- **3 périodes** : 24h (40 points), 7j (70 points), 30j (140 points)
- **Gradient** violet/cyan sous la courbe
- **Stats dynamiques** : Min, Moy, Max calculés en temps réel
- **Tooltip** personnalisé (fond dark, valeurs précises)
- **Responsive** : height 220px fixe
- **Destruction** avant re-création (pas de memory leak)

#### Sparkline SVG
- **Tracé léger** : path SVG animé
- **Stroke dasharray** : animation reveal 1.1s
- **Gradient** : #7c3aed → #06b6d4
- **40 points** par défaut (24h)
- **Responsive** : viewBox 200×60

#### Notifications & Alertes
- **Liste rappels** : prise de tension, consultations
- **Alertes visuelles** : 
  - ⚠️ Montée fréquence cardiaque (11:24)
  - Bordure orange sur alertes warning
  - Background rgba(249,115,22,0.08)

#### Agenda du jour
- **2 consultations** affichées :
  - 14:30 — Consultation Dr. Camara
  - 16:00 — Téléconsultation Nutrition
- **Heure** en violet accent
- **Cards** glassmorphism cliquables

---

### 👨‍⚕️ Gestion Patients

#### Liste patients en attente
- **3 patients** affichés :
  - Aïssata Diop (28 ans, RDV 14:30) — Stable
  - Mamadou Barry (42 ans, ECG requis) — Suivi
  - Khady Sow (50 ans, Diabète) — Prioritaire
- **Avatar** initiales (gradient vert/cyan)
- **Status coloré** :
  - Vert : Stable
  - Orange : Prioritaire
  - Gris : Suivi
- **Cliquable** : affiche toast sélection

#### Rendez-vous aujourd'hui
- **Tableau** scrollable
- **2 RDV** : 14:30 et 16:00
- **Détails** : nom, type consultation, heure

---

### 📅 Nouveau Rendez-vous

#### Formulaire modal complet
- **Champs** :
  - 👤 Nom patient (min 2, max 100 caractères)
  - 📅 Âge (min 1, max 150)
  - 📅 Date (input date, future obligatoire)
  - 🕐 Heure (select 12 créneaux)
  - 👨‍⚕️ Médecin (select 4 médecins)
  - 🏥 Type consultation (4 types)
  - 📱 Téléphone (regex Sénégal)
  - 💬 Notes médicales (optionnel, max 500)

#### Validation stricte
- **Nom** : min 2 caractères
- **Âge** : 1-150
- **Date** : future obligatoire (vérification JS)
- **Téléphone** : `/^(\+221|00221)?\s?\d{2}\s?\d{3}\s?\d{2}\s?\d{2}$/`
- **Toasts** : feedback erreur/succès

#### Raccourci clavier
- **Touche N** : ouvre modal nouveau RDV
- **ESC** : ferme modal
- **FAB** (bouton flottant) : accès rapide mobile

---

### 📄 Export PDF

#### Rapport médical complet
- **Génération** : nouvelle fenêtre popup
- **Contenu** :
  - Nom patient + âge
  - Horodatage (date + heure)
  - Signes vitaux (HR, tension, SPO₂, température)
  - Mise en page pro (styles inline)
- **Print automatique** : window.print() après 300ms
- **Format** : A4 optimisé pour impression
- **Sécurisé** : escapeHTML sur données patient

---

### 🔍 Recherche

#### Barre recherche globale
- **Debounced** 400ms
- **Recherche** : patients, médecins
- **Toast info** : affiche résultat (prototype)
- **Icon** loupe SVG

---

## 📸 Screenshots

### Dashboard Principal

![Dashboard complet](./screenshots/dashboard_main.png)
*Vue d'ensemble : signes vitaux, graphique Chart.js, alertes*

![Signes vitaux temps réel](./screenshots/patient_vitals_realtime.png)
*Card patient avec fréquence cardiaque animée et métriques secondaires*

### Gestion Rendez-vous

![Modal nouveau RDV](./screenshots/appointment_modal.png)
*Formulaire création rendez-vous avec validation complète*

![Sidebar patients](./screenshots/patients_sidebar.png)
*Liste patients en attente avec status colorés*

### Export

![Rapport PDF](./screenshots/export_pdf_report.png)
*Rapport médical exporté prêt à imprimer*

---

## 🚀 Installation

### Prérequis
- Navigateur moderne (Chrome, Firefox, Safari, Edge)
- Serveur local (pour éviter CORS) ou ouvrir directement `index.html`

### Étapes

```bash
# Cloner le repo
git clone https://github.com/intello-agence/health-app.git
cd health-app

# Option 1 : Serveur local Python
python3 -m http.server 8000
# Puis ouvrir http://localhost:8000

# Option 2 : Live Server (VS Code)
# Clic droit sur index.html → "Open with Live Server"

# Option 3 : Ouvrir directement
open index.html
```

### Fichiers principaux
```
health-app/
├── index.html          # Structure HTML sémantique
├── styles.css          # Design glassmorphism + a11y
├── app.js              # Logique métier (IIFE strict)
├── screenshots/        # Captures d'écran
│   ├── dashboard_main.png
│   ├── patient_vitals_realtime.png
│   ├── appointment_modal.png
│   ├── patients_sidebar.png
│   └── export_pdf_report.png
└── README.md
```

---

## 🏗️ Structure du projet

### HTML (`index.html`)
- **SEO light** : meta robots noindex, description, author
- **Skip link** : `#mainContent` (visible au focus)
- **ARIA** :
  - `role="dialog"` + `aria-modal="true"` sur modal
  - `aria-labelledby` sur sections
  - `aria-live="polite"` sur HR, lastUpdate, toasts
  - `role="progressbar"` (si ajouté)
- **Formulaires sécurisés** :
  - Labels `for`/`id` associés
  - `autocomplete`, `required`, `minlength`/`maxlength`, `min`/`max`, `pattern`
  - `novalidate` (validation custom JS)
- **Libs en defer** : Chart.js (sans SRI)

### CSS (`styles.css`)
- **Variables CSS** (`:root`) : palette violet/cyan médical
- **Utilitaires a11y** :
  - `.skip-link` (visible au focus)
  - `.sr-only` (screen reader only)
  - `*:focus-visible` (outline accent)
  - States `:disabled`
  - Support `aria-pressed`
- **Responsive** :
  - Breakpoints : 1024px, 768px, 600px
  - Main-grid : 1.2fr 1fr desktop → 1fr mobile
- **Performance** :
  - `will-change` sur `.toast`, `.modal.active`
  - `@media (prefers-reduced-motion: reduce)`
- **Animations** :
  - `@keyframes heartbeat` : icon cœur (1s)
  - `@keyframes slideIn` : toasts (0.3s)
  - SVG stroke dasharray : sparkline reveal

### JavaScript (`app.js`)
- **IIFE** + `'use strict'`
- **State centralisé** : currentHR, currentPatient, hrHistory, chart, updateInterval
- **Helpers** :
  - `escapeHTML()` : protection XSS sur toutes injections
  - `debounce()` : recherche (400ms)
  - `showToast()` : notifications accessibles (aria-live)
  - `nowStr()`, `formatDate()` : dates localisées
- **Données fictives** :
  - Patient du jour : Aïssata Diop, 28 ans
  - Signes vitaux : BP 118/76, SPO₂ 97%, Temp 36.8°C
  - HR : 78 bpm base, updates 60-105 bpm
- **Chart.js** :
  - Destruction avant re-création (`chart.destroy()`)
  - Gradient canvas (`createLinearGradient`)
  - 3 périodes : 24h (40pts), 7j (70pts), 30j (140pts)
- **Sparkline SVG** :
  - Génération path dynamique
  - Animation stroke-dasharray reveal
- **Validation formulaire** :
  - RDV : nom (min 2), âge (1-150), date future, téléphone regex
  - Toasts feedback erreur/succès
- **Export PDF** :
  - window.open() nouvelle fenêtre
  - HTML inline styles
  - escapeHTML sur données
  - window.print() automatique
- **Updates temps réel** :
  - setInterval 2200ms
  - HR aléatoire 60-105 bpm
  - Animation heart icon

---

## 🎨 Design System

### Palette de couleurs
| Variable          | Valeur                   | Usage                     |
|-------------------|--------------------------|---------------------------|
| `--bg-start`      | `#0f172a`                | Fond dégradé haut         |
| `--bg-end`        | `#07103a`                | Fond dégradé bas          |
| `--surface`       | `rgba(255,255,255,0.04)` | Cartes glassmorphism      |
| `--surface-2`     | `rgba(255,255,255,0.06)` | Hover surfaces            |
| `--border`        | `rgba(255,255,255,0.08)` | Bordures subtiles         |
| `--text`          | `#e6eef8`                | Texte principal           |
| `--muted`         | `rgba(255,255,255,0.72)` | Texte secondaire          |
| `--muted-2`       | `rgba(255,255,255,0.52)` | Texte tertiaire           |
| `--accent`        | `#7c3aed`                | Violet principal (CTA)    |
| `--accent-2`      | `#06b6d4`                | Cyan highlights           |
| `--accent-gradient` | `linear-gradient(135deg, #7c3aed, #06b6d4)` | Dégradés |
| `--success`       | `#22c55e`                | Toasts succès, stable     |
| `--danger`        | `#ef4444`                | Erreurs, urgences         |
| `--warning`       | `#f97316`                | Alertes, prioritaire      |
| `--info`          | `#06b6d4`                | Informations              |

### Typographie
- **Font** : Inter, Poppins (titres), system-ui fallback
- **Titres** : 800-900 (black), letterspacing ajusté
- **Corps** : 14px/1.5, antialiased
- **Hiérarchie** : h1 (24px) → h2 (20px) → h3 (16px)
- **Valeurs métriques** : Poppins 800 (42px pour HR principale)

### Espacements
- Container : `max-width: 1280px`, `padding: 0 24px`
- Sections : `gap: 20px` (dashboard)
- Cards : `padding: 18-20px`, `margin-bottom: 18px`

### Effets
- **Glassmorphism** : `backdrop-filter: blur(8px)` + surfaces rgba
- **Box-shadow** : `0 6px 24px rgba(2,6,23,0.62)` sur cards
- **Hover** : `translateY(-3px)` sur cards
- **Transitions** : `0.2s ease` (défaut), `0.3s` modals

---

## 🛠️ Stack Technique

| Technologie  | Version | Rôle                          |
|--------------|---------|-------------------------------|
| **HTML5**    | —       | Structure sémantique          |
| **CSS3**     | —       | Design glassmorphism          |
| **JavaScript**| ES6    | Logique métier (Vanilla)      |
| **Chart.js** | 4.4.0   | Graphique tendance HR         |
| **SVG**      | 1.1     | Sparkline légère              |

### CDN utilisés
```html
<!-- Chart.js (sans SRI) -->
<script defer src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.js"></script>
```

---

## ⚡ Performance

### Optimisations appliquées
- ✅ **Scripts en defer** : chargement non-bloquant
- ✅ **will-change** sur animations intensives (toasts, modals)
- ✅ **Debounce** recherche (400ms) → réduit re-renders
- ✅ **Destruction Chart.js** avant re-création → pas de memory leak
- ✅ **GPU acceleration** : `translateY`, `opacity` sur animations
- ✅ **Reduced motion** : `@media (prefers-reduced-motion)` → annule animations
- ✅ **setInterval efficient** : 2200ms (pas trop fréquent)

### Metrics estimées
- **First Paint** : < 0.7s
- **Interactive** : < 1.5s (Chart.js defer)
- **Taille totale** : ~38 Ko (HTML+CSS+JS, sans libs)

---

## 🔒 Sécurité & Accessibilité

### Sécurité
- ✅ **escapeHTML()** sur toutes les injections `innerHTML`
- ✅ **Pas de `eval()` / `Function()`**
- ✅ **Validation stricte** :
  - Téléphone : regex Sénégal `/^(\+221|00221)?\s?\d{2}\s?\d{3}\s?\d{2}\s?\d{2}$/`
  - Nom : min 2 caractères, max 100
  - Âge : 1-150
  - Date : future obligatoire (vérification JS)
- ✅ **Pattern HTML5** sur inputs (`type="tel"`, `type="date"`, `type="number"`)
- ✅ **Export PDF** : escapeHTML sur données patient avant injection
- ✅ **Données fictives** côté client (pas de backend)

### Accessibilité (WCAG 2.1 AA)
- ✅ **Skip link** visible au focus (`#mainContent`)
- ✅ **ARIA complet** :
  - Modal : `role="dialog"`, `aria-modal="true"`, `aria-labelledby`
  - Live regions : `aria-live="polite"` (HR, lastUpdate, toasts)
  - Lists : `role="list"` sur patients/agenda
  - Icons : `aria-hidden="true"` sur décoratifs
- ✅ **Focus-visible** : outline 2px accent sur tous les interactifs
- ✅ **Hiérarchie titres** : h1 unique → h2 (sections) → h3 (cards)
- ✅ **Labels associés** : `for`/`id` sur tous les inputs
- ✅ **Keyboard navigation** :
  - ESC ferme modals
  - N ouvre modal RDV
  - Tab sur tous les interactifs
- ✅ **States disabled** visuels (opacity 0.5, cursor not-allowed)
- ✅ **Screen reader only** : `.sr-only` pour contexte
- ✅ **Toasts** : `role="status"`, `aria-live="polite"`

---

## 🧪 Tests manuels

### Checklist fonctionnelle
- [ ] **HR temps réel** : valeur change toutes les 2.2s
- [ ] **Heart icon** : animation vitesse adaptée au BPM
- [ ] **Chart.js** : affichage correct, pas d'erreur console
- [ ] **Sparkline SVG** : animation reveal fonctionne
- [ ] **Period filter** : change les données (24h/7j/30j)
- [ ] **Stats** : Min/Moy/Max calculés correctement
- [ ] **Modal RDV** :
  - [ ] Validation champs vides → toast erreur
  - [ ] Âge invalide → toast erreur
  - [ ] Date passée → toast erreur
  - [ ] Téléphone invalide → toast erreur
  - [ ] Formulaire valide → toast succès + fermeture
- [ ] **Export PDF** : popup s'ouvre, print auto, données correctes
- [ ] **Recherche** : debounce 400ms, toast info
- [ ] **FAB** : ouvre modal RDV
- [ ] **Touche N** : ouvre modal RDV (si pas dans input)
- [ ] **Click patient** : toast sélection
- [ ] **Toasts** : disparaissent après 3.5s
- [ ] **Modals** : overlay + ESC ferment

### Checklist responsive
- [ ] **Mobile (375px)** : grille 1 col, vitals empilées, FAB visible
- [ ] **Tablet (768px)** : formulaires 1 col
- [ ] **Desktop (1280px+)** : main-grid 1.2fr 1fr optimal

### Checklist accessibilité
- [ ] **Tab** : navigation complète au clavier
- [ ] **Skip link** : focus → visible, Enter → scroll au contenu
- [ ] **Lecteur d'écran** : ARIA annonce modals, toasts, HR updates
- [ ] **Focus-visible** : outline violet visible partout
- [ ] **Réduit mouvement** : animations désactivées si préférence OS

---

## 🐛 Limitations & Roadmap

### Limitations actuelles
- ❌ **Pas de backend** : données non persistées (localStorage possible)
- ❌ **HR simulation** : pas de vrai capteur (WebBluetooth possible)
- ❌ **Téléconsultation** : non implémentée (WebRTC possible)
- ❌ **SMS rappels** : simulation uniquement (Twilio possible)
- ❌ **Multi-médecins** : 1 seul dashboard

### Roadmap V2
- 🔜 **Backend** : Node.js + MongoDB pour persistance
- 🔜 **Capteurs IoT** : intégration WebBluetooth (oxymètre, tensiomètre)
- 🔜 **Téléconsultation** : WebRTC vidéo + chat
- 🔜 **SMS via Twilio** : rappels RDV automatiques
- 🔜 **Auth médecin** : login JWT, multi-comptes
- 🔜 **Dossier patient** : historique complet, ordonnances
- 🔜 **Notifications push** : alertes signes vitaux critiques
- 🔜 **Multi-langues** : FR/EN/WO (i18n)

---

## 👨‍💻 Auteur

**Patrick Junior Samba Ntadi**  
Fondateur & Lead Developer @ [Intello](https://github.com/intello-agence)

- 🌐 Portfolio : *(à venir)*
- 💼 LinkedIn : *(à ajouter)*
- 📧 Email : *(intellopjsn@gmail.com)*

---

## 📄 Licence

Ce projet est sous licence **MIT**.

```
MIT License

Copyright (c) 2025 Intello — Patrick Junior Samba Ntadi

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 🙏 Crédits

- **Chart.js** : [chartjs.org](https://www.chartjs.org/) — Graphiques canvas
- **Emojis** : Système natif (fallback Unicode)
- **Fonts** : Google Fonts (Inter, Poppins)
- **Inspiration UX** : Apple Health, Fitbit, Withings

---

**Conçu par [Intello](https://github.com/intello-agence) | © 2025**

*Prototype de démonstration — Données fictives — Non-indexable*
