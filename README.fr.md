# Outil de contrôle d'écran (Monitor Check)

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · **Français** · [العربية](README.ar.md) · [বাংলা](README.bn.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [اردو](README.ur.md) · [Bahasa Indonesia](README.id.md)

Un outil HTML autonome pour vérifier moniteurs, téléphones et tablettes **avant la fin du délai de retour**. Aucune installation, aucun compte et aucune requête externe : les résultats restent dans le navigateur actuel.

**▶ [Ouvrir Monitor Check](https://euuuuuuan.github.io/monitor-check/)**

## Modes de test

Choisissez l'écran à contrôler en haut de la page. La progression et les dates de chaque mode sont enregistrées séparément.

- **Moniteur PC — 14 étapes :** pixels morts, fuites de lumière, couleurs RVB et mixtes, uniformité des gris, dégradés, grille, texte et mouvement
- **Mobile — 15 étapes :** motifs communs, noir OLED à 5 %, repères de bord/encoche et grille tactile 12×18 à remplir
- **Six vérifications manuelles par mode :** câbles, ports, USB-C PD, état extérieur, chaleur, garantie, multitouch, luminosité, fréquence variable, rotation, protection et politique de marquage

Au premier lancement, les enregistrements PC de `monitor-check-v2` sont automatiquement migrés vers le mode PC de `monitor-check-v3`.

## Langues

L'application et le README existent en 13 langues. L'application mémorise la langue choisie. Si la langue principale du navigateur n'est pas prise en charge, elle choisit la première langue compatible de la liste de préférences. L'arabe et l'ourdou passent toute la page en lecture de droite à gauche.

## Ce que le navigateur peut et ne peut pas contrôler

Le navigateur peut mesurer ou aider à vérifier la taille d'écran × `devicePixelRatio`, l'API plein écran, l'orientation, une fréquence approximative et les variations de trame via `requestAnimationFrame`, ainsi que l'arrivée des événements dans les 216 cellules tactiles. Sur un appareil à pointeur grossier, l'étape est automatiquement notée correcte lorsque toutes les cellules répondent.

Une page web sur l'appareil **ne peut ni photographier ni lire la dalle physique**. Pixels morts, fuites, mura OLED, marquage, écarts de couleur et rémanence réelle exigent une inspection visuelle ou une caméra/un instrument externe étalonné. Une cellule vide peut aussi avoir été oubliée : repassez sur la grille avant de conclure à une panne.

## Utilisation

1. Choisissez **Moniteur PC** ou **Mobile**, puis une langue.
2. Nettoyez l'écran et désactivez luminosité automatique, HDR, True Tone, Night Shift et traitements similaires.
3. Laissez le moniteur chauffer environ 20 minutes et réglez le zoom à 100 %.
4. Lancez le **test plein écran** et notez chaque motif comme correct ou problématique.
5. Sur mobile, remplissez chaque cellule tactile et revérifiez les zones vides.
6. Terminez les six contrôles manuels, saisissez les dates de retour et copiez le rapport.

| Touche | Action |
|---|---|
| <kbd>→</kbd> / <kbd>Space</kbd> | Écran suivant |
| <kbd>←</kbd> | Écran précédent |
| <kbd>P</kbd> / <kbd>1</kbd> | Noter correct et continuer |
| <kbd>F</kbd> / <kbd>2</kbd> | Noter un problème et continuer |
| <kbd>H</kbd> | Afficher/masquer les instructions |
| <kbd>Esc</kbd> | Terminer le test |

Le panneau d'instructions se masque après quatre secondes pour ne pas couvrir le motif. Sélectionnez l'écran pour le faire réapparaître.

## Fonctions principales

- Résultats, contrôles et dates séparés pour PC et mobile
- États correct / problème / sans objet et reprise au premier point inachevé
- Date de décision sûre entre réception et échéance confirmée par le vendeur
- Carte de verdict et rapport copiable dans la langue actuelle
- Clavier, tactile, mise en page adaptative et solution de repli plein écran
- Aucune dépendance, analyse, police externe ni transmission serveur

## Données et utilisation hors ligne

Langue, mode, résultats et dates restent uniquement dans le `localStorage` du navigateur actuel. Téléchargez le dépôt et ouvrez directement `index.html` pour travailler hors ligne.

```bash
python3 -m http.server 4173
```

## Licence

MIT
