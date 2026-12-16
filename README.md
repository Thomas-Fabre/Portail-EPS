# Portail EPS

Portail unique qui regroupe les sites et applications d’EPS de **[NOM DU COLLÈGE]** (REP / Politique de la Ville).
Une seule page HTML à onglets, installable comme application et utilisable hors-ligne.

Dépôt : https://github.com/Thomas-Fabre/Portail-EPS

## Structure du portail

| Onglet | Contenu |
|---|---|
| APSA | Activités classées par champ d’apprentissage (CA1 à CA4) |
| EPI · Sortie · Voyage | Projets interdisciplinaires, sorties, voyages |
| UNSS | Association sportive |
| Coordination EPS | Outils de coordination du département |
| Professeur Principal | Outils de professeur principal |
| Devoirs faits |
| Répertoire | Tous les sites, par ordre alphabétique |
| Perso (caché) | S’ouvre après 5 clics rapides sur le logo. Absent du répertoire |

> La page Perso est masquée, pas protégée : son contenu reste lisible dans le code source public. Ne pas y placer de lien sensible.

### Champs d’apprentissage

- **CA1** : Produire une performance optimale, mesurable à une échéance donnée
- **CA2** : Adapter ses déplacements à des environnements variés
- **CA3** : S’exprimer devant les autres par une prestation artistique et/ou acrobatique
- **CA4** : Conduire et maîtriser un affrontement collectif ou interindividuel

### Statuts

✅ Exploitable · 🔧 MAJ nécessaire (avec précision) · 🔍 À vérifier · ❌ Non exploitable

## Fiches des sites

### 🧭 Course d’orientation
- **Rubrique** : APSA · CA2
- **Statut** : 🔧 MAJ nécessaire (MAJ en cours)
- **Lien** : https://thomas-fabre.github.io/Course-orientation/

## Répertoire alphabétique

| Site | Catégorie | Statut | Lien |
|---|---|---|---|
| Course d’orientation | APSA · CA2 | 🔧 MAJ nécessaire | https://thomas-fabre.github.io/Course-orientation/ |

## Ajouter ou modifier un site

Tout se règle dans `index.html`, dans le bloc `DONNÉES` (tableau `SITES`). Une ligne par site :

```js
{ico:"🧭",nom:"Nom",sub:"Sous-titre",st:"ok",desc:"Description courte.",url:"https://...",rub:"CA2"}
```

- `st` : `ok`, `maj` (ajouter `prec:"précision"`), `verif`, `ko`
- `rub` : `CA1` `CA2` `CA3` `CA4` `EPI` `UNSS` `COORD` `PP`

Les cartes et le répertoire alphabétique se génèrent automatiquement. Mettre ensuite à jour ce README (fiches et répertoire) avec les mêmes liens, et augmenter `VERSION` dans `sw.js` (`v2`, `v3`…) pour que les appareils se mettent à jour.

## Technologies

HTML, CSS et JavaScript sans dépendance dans un fichier unique · Google Fonts (Bricolage Grotesque, Atkinson Hyperlegible) · PWA (`manifest.json`, `sw.js`, stratégie réseau d’abord puis cache).

## Fichiers

`index.html` · `README.md` · `manifest.json` · `sw.js` · `icon-192.png` · `icon-512.png`

## Déploiement sur GitHub Pages

1. Déposer tous les fichiers à la racine du dépôt (Add file → Upload files → Commit changes).
2. Settings → Pages → Source : *Deploy from a branch* → branche `main`, dossier `/ (root)` → Save.
3. Après une à deux minutes, le site est disponible sur https://thomas-fabre.github.io/Portail-EPS/
