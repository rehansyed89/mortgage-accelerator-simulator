# 🏡 Simulateur de Crédit Immobilier v2 - Guide Complet

## 🆕 Nouveautés Version 2

### 💾 Persistance Automatique avec localStorage

**Tous vos scénarios sont maintenant sauvegardés automatiquement** dans le navigateur !

- ✅ **Sauvegarde automatique** : Chaque modification est immédiatement sauvegardée
- ✅ **Rechargement de page** : Vos scénarios sont conservés même après fermeture
- ✅ **Pas de compte nécessaire** : Tout est stocké localement dans votre navigateur
- ✅ **Indicateur visuel** : Badge vert "Sauvegarde automatique" en haut à droite

### 📤 Export / Import

**Partagez ou sauvegardez vos configurations** :

#### Export (📤 Exporter)
- Télécharge un fichier JSON avec tous vos scénarios
- Format : `scenarios_credit_2026-03-24.json`
- Utilisations :
  - Sauvegarde externe (Dropbox, Drive, etc.)
  - Partage avec un conseiller financier
  - Backup avant expérimentation

#### Import (📥 Importer)
- Charge des scénarios depuis un fichier JSON
- Remplace tous les scénarios actuels
- Validation automatique du format

### 🔄 Réinitialisation

**Bouton "🔄 Réinitialiser"** en haut à droite :
- Restaure les 5 scénarios par défaut
- Efface tous les scénarios personnalisés
- Demande confirmation avant action

### 🛡️ Validation Intelligente (améliorée)

Quand vous ajoutez une année de remboursement :

1. **Affichage du capital restant** :
```
💡 Capital restant au 05 déc 2032
   42 150,37 €
```

2. **Détection de crédit terminé** :
```
❌ Crédit déjà remboursé
   Date de fin prévue: 05 déc 2031
```

3. **Proposition automatique** :
Si vous saisissez 50 000€ mais qu'il reste 42 150€ :
```
⚠️ Le montant (50 000€) est supérieur au capital restant (42 150€)

Voulez-vous utiliser le montant exact de 42 150€ ?
```

### 📊 Échéanciers Complets

- **Clic sur 👁️** : Affiche l'échéancier complet
- **Statistiques détaillées** : Total lignes, mensualités, RA
- **Multiple ouverts** : Comparez plusieurs échéanciers côte à côte
- **Scroll fluide** : Header fixe pour garder les colonnes visibles
- **Highlight vert** : Lignes de remboursement anticipé

## 📖 Guide d'Utilisation

### Démarrage Rapide

1. **Ouvrir le fichier** `simulateur_credit_v2.html` dans votre navigateur
2. **5 scénarios pré-configurés** vous attendent :
   - Référence (sans RA)
   - 30k par an
   - 35k par an
   - 40k par an
   - 45k par an

### Comparer les Scénarios

Le tableau affiche pour chaque scénario :
- **Date de fin** : Quand le crédit sera remboursé
- **Durée** : Nombre de mois restants
- **Intérêts** : Total des intérêts à payer
- **Indemnités** : Total des indemnités de RA
- **Coût total** : Intérêts + Indemnités
- **Économie** : Gain ou perte vs référence (en vert ou rouge)

### Modifier un Scénario

1. **Cliquer sur ✏️** (Modifier)
2. **Changer le nom** si souhaité
3. **Voir les RA existants** avec montants
4. **Ajouter une année** :
   - Saisir l'année (ex: 2027)
   - Le système affiche le capital restant
   - Saisir le montant
   - Validation automatique
   - Cliquer "➕ Ajouter"
5. **Fermer** : Modifications sauvegardées automatiquement !

### Voir l'Échéancier

1. **Cliquer sur 👁️** sur n'importe quel scénario
2. **Consulter les statistiques** en haut
3. **Scroller** pour voir toutes les lignes
4. **Repérer les RA** en vert
5. **Garder ouvert** et ouvrir d'autres pour comparer

### Exporter vos Scénarios

1. **Cliquer sur 📤 Exporter**
2. **Fichier JSON téléchargé** automatiquement
3. **Sauvegarder** où vous voulez

### Importer des Scénarios

1. **Cliquer sur 📥 Importer**
2. **Sélectionner** un fichier JSON
3. **Confirmation** si succès
4. **Tous vos scénarios** sont maintenant chargés

### Créer un Nouveau Scénario

1. **Cliquer sur "+ Nouveau Scénario"**
2. **Un scénario vierge** est créé
3. **Cliquer sur ✏️** pour le configurer
4. **Ajouter des années** de remboursement

### Supprimer un Scénario

1. **Cliquer sur 🗑️** sur le scénario à supprimer
2. **Confirmation** demandée
3. **Suppression** et sauvegarde automatique

### Exporter un Échéancier en CSV

1. **Cliquer sur 📥** sur n'importe quel scénario
2. **Fichier CSV téléchargé** avec toutes les lignes
3. **Ouvrir dans Excel** ou LibreOffice

## 🔧 Fonctionnalités Techniques

### localStorage

**Clé de stockage** : `simulateur_credit_scenarios`

**Format** :
```json
[
  {
    "id": 1,
    "nom": "Mon scénario",
    "remboursements": {
      "2026": 40000,
      "2027": 35000
    },
    "expanded": false
  }
]
```

### Gestion des Erreurs

- **Chargement** : Si localStorage corrompu → Scénarios par défaut
- **Sauvegarde** : Erreurs loguées dans la console
- **Import** : Validation du format JSON + message d'erreur

### React Hooks Utilisés

- `useState` : Gestion des états (scénarios, éditeur, etc.)
- `useMemo` : Calcul optimisé des résultats
- `useEffect` : Sauvegarde automatique dans localStorage

## 💡 Cas d'Usage

### Cas 1 : Planification Simple

**Objectif** : "Je veux voir combien je peux économiser avec 40k€ par an"

1. Ouvrir le simulateur
2. Le scénario "40k par an" est déjà là !
3. Comparer avec la référence
4. Voir l'échéancier détaillé

### Cas 2 : Planification Variable

**Objectif** : "40k en 2026, puis 30k les années suivantes"

1. Créer un nouveau scénario
2. Le nommer "Variable"
3. Ajouter 2026 → 40 000€
4. Ajouter 2027 → 30 000€
5. Ajouter 2028 → 30 000€
6. etc.

### Cas 3 : Avec Pause

**Objectif** : "40k pendant 2 ans, pause 1 an, puis 50k"

1. Créer un nouveau scénario
2. Ajouter 2026 → 40 000€
3. Ajouter 2027 → 40 000€
4. **NE PAS ajouter 2028** (pause)
5. Ajouter 2029 → 50 000€

### Cas 4 : Remboursement Final

**Objectif** : "40k par an jusqu'au solde"

1. Créer un scénario "40k par an"
2. Cliquer sur ✏️
3. Ajouter 2026 → 40 000€
4. Ajouter 2027 → 40 000€
5. Ajouter 2028 → Le système affiche le capital restant
6. Si reste < 40k, utiliser le montant exact proposé

### Cas 5 : Partage avec Conseiller

**Objectif** : "Montrer mes scénarios à mon banquier"

1. Configurer tous vos scénarios
2. Cliquer sur 📤 Exporter
3. Envoyer le fichier JSON par email
4. Votre conseiller peut l'importer sur son ordinateur

## ⚠️ Limitations et Notes

### localStorage

- **Taille** : Maximum ~5-10 MB (largement suffisant)
- **Scope** : Par navigateur et par domaine
- **Synchronisation** : Pas de sync entre appareils
- **Effacement** : Clearing browser data efface les scénarios

### Navigateur

- **Compatibilité** : Chrome, Firefox, Safari, Edge modernes
- **Private Mode** : localStorage peut être limité
- **Cookies désactivés** : Peut affecter le stockage

### Calculs

- **Précision** : Arrondi à 2 décimales
- **Date de RA** : Toujours le 5 décembre
- **Taux variable** : Non supporté (taux fixe uniquement)

## 🚀 Améliorations Futures Possibles

1. **Sync Cloud** : Synchronisation entre appareils
2. **Graphiques** : Courbes d'évolution du capital
3. **Comparaison visuelle** : Diagrammes de Gantt
4. **Export PDF** : Rapport professionnel
5. **Notifications** : Rappels d'échéances
6. **Multi-devises** : Support € / $ / £
7. **Taux variable** : Simulation de changement de taux
8. **Assurance** : Prise en compte de l'assurance emprunteur

## 📞 Support

### Problèmes Courants

**Mes scénarios ont disparu !**
→ Vérifiez que vous n'avez pas vidé le cache du navigateur
→ Utilisez l'export régulier pour des backups

**L'import ne fonctionne pas**
→ Vérifiez que le fichier est bien un JSON valide
→ Essayez d'ouvrir le fichier dans un éditeur de texte

**Les calculs semblent incorrects**
→ Vérifiez les paramètres du crédit (capital, taux, mensualité)
→ Comparez avec l'échéancier détaillé ligne par ligne

**Le bouton "Ajouter" est grisé**
→ Assurez-vous d'avoir saisi un montant > 0
→ Vérifiez que l'année n'est pas déjà dans la liste

### Réinitialisation Complète

Si vous voulez tout effacer et recommencer :

1. **Option 1** : Cliquer sur "🔄 Réinitialiser"
2. **Option 2** : Dans la console du navigateur :
```javascript
localStorage.removeItem('simulateur_credit_scenarios');
location.reload();
```

## 🔒 Sécurité et Confidentialité

- ✅ **Aucune donnée envoyée** : Tout reste dans votre navigateur
- ✅ **Pas de tracking** : Aucune analytique, aucun cookie
- ✅ **Pas de compte** : Aucune inscription requise
- ✅ **Open source** : Code visible et modifiable
- ✅ **Hors ligne** : Fonctionne sans internet

## 📄 Licence

Usage personnel libre.
Pas de garantie sur les calculs - toujours vérifier avec votre banque.

---

**Version** : 2.0 avec localStorage
**Date** : Mars 2026
**Auteur** : Claude (Anthropic)
