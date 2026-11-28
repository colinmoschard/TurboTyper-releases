<!-- Fichier publié automatiquement depuis le dépôt de développement de TurboTyper : ne pas modifier ici. -->

<div align="center">

<img src="app-icon.svg" width="84" alt="" />

# TurboTyper

**Test de vitesse de frappe minimaliste, hors ligne, pour Windows.**

[**Télécharger pour Windows**](https://github.com/colinmoschard/TurboTyper-releases/releases/latest) · [Installation](#installation) · [Utilisation](#utilisation)

<br />

<img src="docs/demo.gif" width="720" alt="Frappe d'un extrait de roman en mode story : le curseur orange glisse de lettre en lettre, une faute est surlignée en rouge." />

</div>

<br />

Quelques secondes, un texte, votre vitesse. Pas de publicité, pas de compte, pas de statistiques dans tous les sens : un fond sombre, un curseur orange qui glisse sous vos doigts, et vos records.

## Ce que propose TurboTyper

- **Mode classique** : les 1000 mots les plus courants, sans majuscules ni ponctuation.
- **Mode story** : un extrait de roman avec majuscules, ponctuation et dialogues, toujours depuis le même point de départ pour mesurer sa progression.
- **Quatre durées** : 15, 30, 60 ou 120 secondes, 60 par défaut.
- **Français et anglais**, pensé pour les francophones qui entraînent aussi leur anglais.
- **Vos propres textes** : collez un article ou un chapitre, la typographie est convertie en caractères tapables.
- **Records** par mode, langue et durée : vos meilleurs scores d'un coup d'œil, et un historique daté de tous vos records.
- **Réglages** : trois polices de développeur, cinq tailles, trois styles de curseur, plein écran.
- **100 % hors ligne** : tout reste sur votre ordinateur.

## Aperçu

<table>
  <tr>
    <td width="33%"><img src="docs/resultats.png" alt="Écran de résultats : wpm, précision et meilleurs scores par langue et par durée, nouveau record en orange." /></td>
    <td width="33%"><img src="docs/historique.png" alt="Historique : une colonne par durée, le meilleur score en tête, en orange." /></td>
    <td width="33%"><img src="docs/parametres.png" alt="Paramètres : police, taille, curseur, départ du mode story." /></td>
  </tr>
  <tr>
    <td align="center"><sub>Résultats et meilleurs scores</sub></td>
    <td align="center"><sub>Historique des records</sub></td>
    <td align="center"><sub>Paramètres</sub></td>
  </tr>
</table>

## Utilisation

Choisissez le mode, la langue et la durée, puis tapez : le chrono démarre à la première touche.

| Touche               | Effet                                                            |
| -------------------- | ---------------------------------------------------------------- |
| `Espace`             | Mot suivant (un mot incomplet est compté comme sauté)            |
| `Backspace`          | Efface une lettre, ou revient sur le mot précédent s'il est faux |
| `Ctrl` + `Backspace` | Efface le mot entier                                             |
| `Ctrl` + `R`         | Recommencer avec un nouveau texte                                |
| `F11`                | Plein écran                                                      |
| `Échap`              | Fermer l'historique ou les paramètres                            |

## Vos données

Records, réglages et textes personnalisés sont enregistrés dans `%APPDATA%\TurboTyper\` (`records.json`, `settings.json`, `texts.json`). Ils sont conservés lors des mises à jour.

Pour désinstaller : **Paramètres Windows → Applications → Applications installées → TurboTyper**. Le dossier de données est conservé ; supprimez-le à la main pour repartir de zéro.

---

<sub>Ce dépôt héberge les versions publiées de TurboTyper : installeurs, notes de version et cette page. Chaque nouvelle version y est publiée automatiquement.</sub>
