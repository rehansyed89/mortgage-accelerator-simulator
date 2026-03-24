# 🏡 Simulateur de Crédit Immobilier - Contexte Complet

## 📋 Vue d'ensemble

Application web interactive pour simuler des scénarios de remboursement anticipé de crédit immobilier avec flexibilité totale.

## 🎯 Fonctionnalités

### 1. **Flexibilité Totale**
- Définir des remboursements anticipés variables par année
- Exemple: 40k€ en 2026, 30k€ en 2027, pause en 2028, 50k€ en 2029
- Ajouter/supprimer des années à volonté
- Aucune contrainte de montant ou de fréquence

### 2. **Comparaison Multi-Scénarios**
- Créer autant de scénarios que souhaité
- Tableau comparatif avec:
  - Date de fin du crédit
  - Durée totale en mois
  - Total des intérêts
  - Total des indemnités de remboursement anticipé
  - Coût total (intérêts + indemnités)
  - Économies vs scénario de référence
  - Gain de temps en mois

### 3. **Échéancier Détaillé**
- Visualisation mois par mois
- Pour chaque ligne:
  - Date (format français)
  - Numéro d'échéance
  - Mensualité
  - Part de principal
  - Part d'intérêts
  - Capital restant dû
  - Remboursement anticipé (si applicable)
  - Indemnité de RA (si applicable)
- Highlight visuel des remboursements anticipés

### 4. **Export CSV**
- Export de l'échéancier complet en CSV
- Compatible Excel
- Toutes les données incluses

## 📊 Paramètres du Crédit (Votre Situation)

```javascript
Capital initial (au 05/12/2026): 212 184,37 €
Taux annuel: 1.25%
Mensualité: 1 378,07 €
Date de début des RA: 05/12/2026
```

## 🔧 Architecture Technique

### Stack Technologique
- **Frontend**: React 18 (via CDN)
- **Styling**: Tailwind CSS (via CDN)
- **Transpilation**: Babel Standalone
- **Fichier unique**: HTML autonome

### Pourquoi ce choix ?
✅ **Pas de build** - Fonctionne directement dans le navigateur
✅ **Portable** - Un seul fichier HTML
✅ **Interactif** - React pour la réactivité
✅ **Design moderne** - Tailwind CSS
✅ **Facile à partager** - Aucune dépendance externe à installer

### Structure du Code

```
simulateur_credit.html
├── <head>
│   ├── React 18 CDN
│   ├── ReactDOM 18 CDN
│   ├── Babel Standalone CDN
│   └── Tailwind CSS CDN
├── <body>
│   └── <div id="root">
└── <script type="text/babel">
    ├── Fonctions utilitaires
    │   ├── calculerIndemnite()
    │   ├── formaterDateFr()
    │   └── genererEcheancier()
    ├── Composant App
    │   ├── États (useState)
    │   │   ├── scenarios
    │   │   ├── scenarioActif
    │   │   ├── editMode
    │   │   └── nouvelleLigne
    │   ├── Calculs (useMemo)
    │   │   └── resultats
    │   ├── Fonctions d'actions
    │   │   ├── ajouterScenario()
    │   │   ├── supprimerScenario()
    │   │   ├── modifierNomScenario()
    │   │   ├── modifierRemboursements()
    │   │   ├── ajouterAnnee()
    │   │   └── exporterCSV()
    │   └── UI Components
    │       ├── En-tête
    │       ├── Tableau comparatif
    │       ├── Éditeur de scénario
    │       └── Échéancier détaillé
    └── ReactDOM.render()
```

## 🧮 Algorithme de Calcul

### Calcul de l'Indemnité de Remboursement Anticipé

Selon le Code de la Consommation (article R. 313-25):
```
Indemnité = MIN(
    6 mois d'intérêts sur capital remboursé,
    3% du capital restant dû
)
```

```javascript
function calculerIndemnite(capitalRembourse, capitalRestant, tauxAnnuel) {
    const tauxMensuel = tauxAnnuel / 12;
    const indemnite6Mois = capitalRembourse * tauxMensuel * 6;
    const plafond3Pourcent = capitalRestant * 0.03;
    return Math.min(indemnite6Mois, plafond3Pourcent);
}
```

### Génération de l'Échéancier

1. **Boucle mensuelle** jusqu'à capital restant ≈ 0
2. Pour chaque mois:
   - Calcul des intérêts: `capital × taux mensuel`
   - Calcul du principal: `mensualité - intérêts`
   - Mise à jour du capital restant
   - Ajout à l'échéancier
3. Si décembre ET remboursement anticipé défini:
   - Calcul de l'indemnité
   - Réduction du capital restant
   - Ajout d'une ligne RA à l'échéancier
4. Passage au mois suivant

```javascript
function genererEcheancier(capitalInitial, tauxAnnuel, mensualite, dateDebut, remboursementsAnticipes = {}) {
    const tauxMensuel = tauxAnnuel / 12 / 100;
    // ... voir code complet dans le fichier HTML
}
```

## 📝 Format des Données

### Structure d'un Scénario
```javascript
{
    id: 1,
    nom: "40k par an",
    remboursements: {
        2026: 40000,
        2027: 40000,
        2028: 40000,
        2029: 40000
    }
}
```

### Structure d'une Ligne d'Échéancier
```javascript
{
    date: Date,                    // Objet Date JavaScript
    numero: number | string,       // Ex: 1, 2, "3RA"
    mensualite: number,            // Montant de la mensualité
    principal: number,             // Part remboursant le capital
    interets: number,              // Part d'intérêts
    capitalRestant: number,        // Capital dû après cette ligne
    totalInteretsCumules: number,  // Intérêts cumulés depuis le début
    remboursementAnticipe: number, // Montant du RA (0 si mensualité normale)
    indemniteRA: number,           // Indemnité du RA (0 si mensualité normale)
    type: string                   // "Mensualité" ou "Remboursement anticipé"
}
```

## 🎨 Interface Utilisateur

### Sections Principales

1. **En-tête**
   - Titre et description
   - Paramètres du crédit (capital, taux, mensualité, date)

2. **Tableau Comparatif**
   - Liste de tous les scénarios
   - Bouton "Nouveau Scénario"
   - Colonnes: Nom, Date fin, Durée, Intérêts, Indemnités, Coût total
   - Actions: Modifier ✏️, Voir 👁️, Exporter 📥, Supprimer 🗑️

3. **Éditeur de Scénario** (modal)
   - Modification du nom
   - Liste des remboursements par année
   - Ajout/suppression d'années
   - Interface intuitive avec inputs numériques

4. **Échéancier Détaillé** (modal)
   - Tableau scrollable avec toutes les lignes
   - Highlight des RA en vert
   - Format français pour les dates
   - Bouton de fermeture

### Design System

**Couleurs**:
- Background: Gradient blue-50 → indigo-50 → purple-50
- Primary: blue-600
- Success: green-600
- Danger: red-600
- Neutral: gray-600

**Composants**:
- Glass effect: `backdrop-filter: blur(10px)`
- Rounded corners: `rounded-2xl`
- Shadows: `shadow-xl`

## 🚀 Utilisation

### Ouvrir l'Application
```bash
# Option 1: Double-cliquer sur simulateur_credit.html
# Option 2: Dans un navigateur, ouvrir le fichier
# Option 3: Serveur local
python -m http.server 8000
# Puis ouvrir http://localhost:8000/simulateur_credit.html
```

### Créer un Scénario
1. Cliquer sur "Nouveau Scénario"
2. Cliquer sur ✏️ pour modifier
3. Renommer le scénario
4. Ajouter des années de remboursement
5. Définir les montants
6. Fermer l'éditeur

### Comparer les Scénarios
- Tous les scénarios sont automatiquement recalculés
- Le tableau affiche les différences vs référence
- Économies en vert (gain) ou rouge (perte)
- Gains de temps affichés

### Voir les Détails
1. Cliquer sur 👁️ sur un scénario
2. Échéancier complet affiché
3. Scroll pour voir toutes les lignes
4. Lignes de RA en vert

### Exporter
1. Cliquer sur 📥 sur un scénario
2. Fichier CSV téléchargé automatiquement
3. Ouvrir dans Excel ou LibreOffice

## 🔄 Réutilisation avec Claude Code

### Prompt pour Claude Code

```
Je veux créer une application Next.js basée sur ce simulateur de crédit immobilier.

Voici le contexte complet:

[COPIER LE CONTENU DE CE DOCUMENT]

Et voici le code source complet:

[COPIER LE CONTENU DE simulateur_credit.html]

Objectifs:
1. Convertir en Next.js 14 avec App Router
2. Utiliser TypeScript
3. Créer des composants réutilisables
4. Ajouter persistance avec localStorage
5. Améliorer l'export (Excel au lieu de CSV)
6. Ajouter des graphiques (Chart.js ou Recharts)

Structure souhaitée:
- app/page.tsx (page principale)
- components/Header.tsx
- components/ScenarioTable.tsx
- components/ScenarioEditor.tsx
- components/AmortizationSchedule.tsx
- lib/calculations.ts (fonctions de calcul)
- types/index.ts (types TypeScript)
```

### Évolutions Possibles

1. **Persistance**
   - localStorage pour sauvegarder les scénarios
   - Import/Export JSON

2. **Graphiques**
   - Évolution du capital restant
   - Comparaison des coûts totaux
   - Répartition intérêts/principal

3. **Fonctionnalités Avancées**
   - Modulation de mensualité (pas que RA)
   - Simulation de changement de taux
   - Multi-emprunteurs
   - Assurance emprunteur

4. **Partage**
   - Génération de lien partageable
   - Export PDF professionnel
   - Impression optimisée

5. **Mobile**
   - Responsive design (déjà fait avec Tailwind)
   - App mobile React Native
   - PWA

## 📚 Références

### Code de la Consommation
- Article R. 313-25: Indemnités de remboursement anticipé
- https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000032807521

### Documentation Technique
- React: https://react.dev/
- Tailwind CSS: https://tailwindcss.com/
- Babel Standalone: https://babeljs.io/docs/en/babel-standalone

## 💾 Fichiers du Projet

```
.
├── simulateur_credit.html          # Application complète (fichier unique)
├── contexte_complet.md             # Ce document
└── echeanciers_credit.xlsx         # Fichiers Excel générés précédemment
```

## 🎓 Concepts Clés

### Remboursement Anticipé
Action de rembourser une partie ou la totalité du capital restant dû avant l'échéance prévue. Soumis à indemnités selon la loi française.

### Indemnité de Remboursement Anticipé (IRA)
Compensation versée à la banque en cas de remboursement anticipé. Plafonnée par la loi.

### Capital Restant Dû (CRD)
Montant du crédit qu'il reste à rembourser à une date donnée.

### Taux Mensuel
Taux annuel divisé par 12. Utilisé pour calculer les intérêts de chaque mensualité.

### Échéancier
Tableau récapitulatif de toutes les mensualités d'un crédit avec détail du capital, des intérêts et du capital restant dû.

## ⚠️ Notes Importantes

1. **Dates**: Les remboursements anticipés sont programmés en décembre de chaque année (configurable dans le code)

2. **Arrondi**: Tous les montants sont arrondis à 2 décimales pour correspondre aux pratiques bancaires

3. **Sécurité**: Boucle limitée à 600 itérations pour éviter les boucles infinies

4. **Précision**: Calculs en virgule flottante, précision suffisante pour usage personnel

5. **Navigateur**: Testé sur Chrome, Firefox, Safari, Edge modernes

## 🤝 Support

Pour toute question ou amélioration, vous pouvez:
1. Modifier directement le fichier HTML (code commenté)
2. Utiliser ce contexte avec Claude Code pour générer une version avancée
3. Me contacter pour des ajustements spécifiques

---

**Version**: 1.0
**Date**: Mars 2026
**Licence**: Usage personnel
