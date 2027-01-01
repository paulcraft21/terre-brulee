# Terre Brûlée

FPS tactique Seconde Guerre mondiale (Unity), fait par Paul avec Claude.
Bots en équipe, plusieurs factions et classes, armurerie, véhicules, et des cartes construites à partir de **vrais lieux** —
dont **Montigny-Mornay-Villeneuve-sur-Vingeanne** (Côte-d'Or) reconstitué d'après les données de l'IGN : relief au mètre,
bâtiments à leur emplacement et à leur hauteur réels, routes, ponts, rivière, canal, **hangars agricoles et coopérative céréalière**.

## Jouer (Windows 64 bits)

1. Télécharger **TerreBruleeLauncher.exe** ([lien direct](../../releases/download/lanceur-v1.2.1/TerreBruleeLauncher.exe)) et le lancer : il installe la derniere version.
2. Pour jouer à plusieurs : menu Multijoueur, créer un compte, puis héberger ou choisir une partie dans la liste.

Version **1.10.0**.

## Deux téléchargements (version 1.10.0)

- **Windows** : [TerreBrulee-Windows-v1.10.0.zip](../../releases/download/v1.10.0/TerreBrulee-Windows-v1.10.0.zip), ou le lanceur ci-dessus qui l'installe.
- **Chrome** : [TerreBrulee-Chrome-1.10.0.zip](../../releases/download/v1.10.0/TerreBrulee-Chrome-1.10.0.zip). Extraire toute l'archive dans un dossier, ouvrir `launcher.html` avec Google Chrome, puis « Jouer » seul ou choisir une partie dans la liste.

Jouer ensemble : l'ami fait **« Créer une partie »** dans Chrome ; le joueur Windows fait **MULTIJOUEUR > REJOINDRE UN AMI** puis choisit la ligne **« Chromebook »**.

Limite : la version Chrome est **en essai** et n'a pas été testée sur Chromebook.

## Images

![Montigny-sur-Vingeanne vu d'en haut : l'église, les rues, les fermes](images/village-montigny.png)

| | |
|---|---|
| ![La coopérative céréalière au bord du canal](images/cooperative.png) | ![Hangars agricoles de Mornay](images/mornay-solaire.png) |
| ![Mornay et ses hangars](images/mornay-village.png) | ![Le canal, la coopérative et sa tour](images/canal-silo.png) |
| ![Une rue de Montigny](images/rue.png) | ![La Vingeanne](images/riviere.png) |
| ![Le château](images/chateau.png) | ![Les champs et le village](images/champ-ble.png) |
| ![Un combat dans les champs](images/combat.png) | ![Chars et camions](images/vehicules.png) |

![La carte vue du ciel : le village, les routes et la rivière](images/carte.png)

## Nouveau en 1.10.0

Plusieurs de ces nouveautés n'ont pas été essayées en jeu.

- Discussion vocale en escouade.
- Parties en équipes, y compris avec les joueurs Chrome.
- Chrome : bac à sable sur le relief réel (26 x 26 km) avec construction.
- Armes : éclairs de tir, fumées et impacts retravaillés ; effets des bombes retravaillés.
- Véhicules et avions : détails retravaillés d'après photos.
- Clos de Vougeot : hangar d'exposition et souterrain retravaillés.
- Fluidité, réglages, menus et affichage en jeu revus.
- Multijoueur Windows : tout le monde doit être en 1.10.0.

## Nouveau en 1.7.34

- **Hangars agricoles et coopérative** (d'après la BD TOPO de l'IGN) : 33 hangars en bardage de tôle, toit de tôle à faible pente et portail
  coulissant, 8 tours et cellules de silo, silos ronds galvanisés ; la **coopérative Dijon Céréales** (deux grands hangars et sa tour de
  manutention, au bord du canal) et l'exploitation de Mornay avec ses **deux toits à panneaux solaires**. Ils étaient montés comme des granges de village.
- **Moins de saccades** : début de partie lissé (le monde se construit pendant qu'on joue), creusage de la terre en **Rust** (module natif,
  résultat identique à l'ancien code), cloches et menu de construction sans à-coups, véhicules garés endormis, explosions
  beaucoup moins saccadées (un souffle de 32 kg : 577 → 181 ms).
- **Plus beau** : prairies vertes sous l'herbe, herbe en plaques, feuillage éclairé à contre-jour et sans stries, sous-bois à litière brune,
  façades vieillies (humidité au pied, taches), pierre calcaire moins orange, grillages enfin transparents, gouttières en zinc patiné.
- **Vie** : papillons dans les prés, libellules au-dessus de l'eau, réglage du **volume des oiseaux**, silhouettes d'habitants réparées au loin.
- **Véhicules** : tous franchissent bordures et murets (camions, chars, tracteurs), chars qui couchent les arbres au pas, frein à main
  (Espace) pour le drift, mode réaliste ou arcade, eau vivante.
- **Outils et armes** : pelle 3D, TNT, détonateur et pistolet de réparation, ceinture 1-9 à la Minecraft, inspection de l'arme (R),
  10 armes modélisées avec pièces mobiles, sons de tir refaits à partir de vrais enregistrements libres de droits.
- **Habitants, grades et livre créatif** (touche N) : habitants des villages, grades au mérite, icônes 3D de tous les objets.

Limite connue : les hangars agricoles ont des murs pleins (on ne peut pas y entrer).

## Sources des données

Relief, bâti, routes et photo aérienne : IGN (licence ouverte Etalab 2.0) · Cadastre (Etalab) · © contributeurs OpenStreetMap (ODbL) ·
textures Poly Haven (CC0) · musique MusicGen (CC-BY-NC 4.0) · bruitages BBC Sound Effects (licence RemArc, usage personnel et non commercial). Jeu gratuit, non commercial.

Voir [LICENSE](LICENSE) : tous droits réservés, copie et décompilation interdites.
