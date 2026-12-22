# Wolcen Editor
[Français plus bas](#wolcen-editor-français)

![Wolcen Editor](main.jpg)

**[Download the latest version](../../releases/latest)** (Windows 10/11)


A simple save editor for **offline solo characters**, in 11 languages. Items are chosen by picture, sorted by family, in a window that looks like the game.
Current version: **1.5**. The full list of changes, version by version, is below.

## Features

- Character: level, base attributes, stat and passive points, gold, Primordial Affinity, hunt currency
- Equipment, bag and stash: add, edit, equip, duplicate or delete items, with search
- Drag and drop: bag, stash tabs, equipment and skill bar
- Item tooltip with stats, compared with what you wear
- 1156 items with names and pictures, in 26 families. Search by name and send an item to any character's bag
- Item editor: rarity, quality, level, damage, sockets, gems and affixes
- Skills: unlock, level, modifiers laid out like in the game, damage type, duplicate and the 6 slots of the skill bar
- Passive tree: take points and turn the rings, like in the game
- Builds: 18 player builds from 2023, with or without their gear and gems, applied with one button, with a short guide to play each one
- Your own builds: create them step by step, keep them, share them as a file
- Cosmetics: armor and weapon skins, 140 dyes, face, hair and pets, with a preview. Unlock them with one click
- Campaign: choose the act, quest and step
- 5 color themes and a background for each page
- Builds at the strength you want: complete, to progress, or no items, with the gems you choose
- To find: a list to tick of what your build still needs, also in a small window on top of the game
- Delete items from the bag and stash in one click, and take them back like at a merchant. Tidy both in one click
- Undo and redo every change
- Live panel: see at once what each choice changes on your character (estimated totals)
- See my changes: read what will change before you save
- Automatic backup before every save, with Restore and Delete
- Refuses to save while Wolcen is running
- Languages: English, French, German, Spanish, Brazilian Portuguese, Polish, Hungarian, Russian, Simplified Chinese, Japanese, Korean

## How to use

1. Unzip into its own folder and run **Wolcen Editor.exe** (no installation)
1. The first launch uses your Windows language. To change it, open the list at the bottom left
1. Close Wolcen, pick a character, change what you want, click Save
1. Not happy? Backups > Restore

Needs Windows 10/11 and Microsoft Edge WebView2 (already there on most PCs). The exe is not signed, so Windows may show a warning.
To update: close the editor and replace Wolcen Editor.exe. Keep the Copies, Reglages and Builds folders.

## Please read

- **Offline only.** Do not use edited characters online.
- Made for game version 1.1.7.16.
- Start with a small change and check it in the game. Damage types, created builds and cosmetics are still young.
- Base damage and defence of many new items are estimates. The editor shows a warning on them.
- The editor does not check if a character has the level to wear an item.
- Items added to the game after 2020 may be missing.
- Skipping quests can lose their rewards or block an area. Try it on a test character. Some Act 4 quests are not listed.
- Not included: city.
- Iosonic Rain modifiers are not shown: no reliable list was found.
- The preview colors are approximate, and faces and hairstyles are numbered.
- The nine newest languages were translated with AI and not proofread by native speakers.

## Pictures

![Live panel](en-live-panel.jpg)
![Create a build](en-create-gear.jpg)
![Choose the strength of a build](en-build-strength.jpg)
![To find](en-to-find.jpg)

## All changes

### Version 1.5
Create and share your own builds, read your changes before saving, and use the editor in 11 languages.
**New, your builds**

- Create a build in five guided steps: skills, tree, gear, attributes, done. No character is touched
- See live what each choice gives or takes away
- Copy a ready build and edit it, or keep one of your characters as a build
- Share a build as a file, and import the file of a friend. You look at it before keeping it

**New, your character live**

- Change a skill, an item, an attribute or a tree point: a panel on the right shows at once what it changes overall
- Two views: your last choice, or everything since your last save. Green goes up, red goes down
- The same panel shows your totals: attributes, gear, skills and tree

**New, how strong you start**

- Put a build on a character with three item strengths: Complete, To progress (weaker items, so you still find better ones as you play), or Nothing
- Choose the gems too: high, medium, small, or empty sockets
- The item level is now shown on every item. You can choose it when you add an item or use a build, from 1 to 217

**New, To find**

- A list of the items and gems your build still needs, with boxes to tick
- The editor ticks what your character already has. You can also tick by hand
- Open it in a small window that stays on top of the game. It updates when the game saves, and never writes to your saves
- If the game hides the small window, set the game to borderless window

**New, clean up your bag and stash**

- Delete in one click: turn it on, then click each item to throw away. You can also drag items onto the Deleted items list
- Made a mistake? Like buying back from a merchant, click the item in Deleted items and it goes back to its place, even after Save
- The list is cleared when you close the editor
- Tidy the bag, or a stash tab, in one click: items are grouped by family

**New, undo**

- Undo your last change, then the one before, up to 100 steps, on every page of a character. Redo puts it back
- Buttons at the bottom, or Ctrl+Z and Ctrl+Y. Works even after Save and after Discard all

**New, skills**

- Modifiers are now laid out like in the game, with points left and a reset button
- Damage type: the bottom row of the game, for all skills that have a choice. It is free, one at a time
- The editor warns you when a skill level is too low for its modifiers

**New, saving**

- See my changes: a clear list of what is added, changed or removed, before you save
- Character and stash are now checked together. If one has a problem, nothing is written

**New, languages**

- 11 languages: English, French, German, Spanish, Brazilian Portuguese, Polish, Hungarian, Russian, Simplified Chinese, Japanese and Korean
- Pick yours in the list at the bottom left. The first launch uses your Windows language
- Item, skill and tree names mostly come from the game's own texts. Searching by English name always works

**Fixed**

- 358 of 640 skill modifier names were in the wrong place. If you changed modifiers with an older version, check them
- Talon Shot now shows its modifiers

### Version 1.4
Dress up your character: skins, dyes, face and pets, with a preview. The help page now explains the whole editor.
**New, cosmetics**

- Skins: 482 armor skins and 247 weapon skins, by piece and by style. Search in English or French
- Dyes: 140 colors, on the whole piece or on one area
- Preview: your character piece by piece, with what you really wear. Hover over a skin or a color to try it before you click
- Face: sex, face, skin color, hairstyle, hair color, beard and eyes
- Pets: 10 pets to choose from, or none
- Unlock: click a locked skin, color or pet to unlock it for all your characters, or use Unlock all for skins and colors

**New, help page**

- How it works now covers the whole editor: 13 chapters instead of 7, each with a small animation
- New chapters: drag and drop, skills, passive tree, builds, cosmetics and campaign
- Buttons in the chapters open the right page directly
- More words in the small dictionary, and one more blunder to avoid

**Improved**

- Backups now also cover the account files used by cosmetics, with clear names

### Version 1.3
The biggest update so far: the passive tree, 18 ready builds with their gear and gems, drag and drop everywhere, and a new look. It also includes everything from 1.2, which was never published.
**New: Passive tree**

- The whole wheel: 620 points in 21 sections, laid out like in the game
- Click a point to take it, click again to give it back. Points must link to the center, like in the game
- Turn the three rings left or right, with an animated rotation. Points cut off from the center are shown
- Hover over a point to see its name and effects
- Search a point or an effect, in English or French
- "What the tree gives you" adds up all your bonuses
- Zoom, move around, change your total of points, or give everything back with Respec

**New: Builds**

- 18 player builds from 2023, sorted by style: melee, ranged, magic and summoner. Each one names its author, game version and video
- See everything before you use it: skills with their modifiers, gear with gems, attributes and the full tree
- How to play it: a short summary, the order of the skills, and tips for bosses and survival. Each line says if it comes from the author or from the editor
- One button to apply it to the character you choose: skills, modifiers, skill bar, tree and attributes
- Full build (level 90) or Keep my level (only the points you already have)
- Equip the build: 13 or 14 items with their sockets and gems. What you were wearing goes to the bag, then to the stash. If it does not all fit, nothing changes
- Replace my gear: the same items, but what you were wearing is deleted. Your bag and stash do not move
- Or Keep my gear: no item moves

**Also new**

- **Drag and drop items** in the bag and the stash, and from one stash tab to another. Hold an item over a tab to open it and pick the cell
- **Drag to equip**: from the bag onto your character, and back. The cells that fit light up in green. If something is already there, the two items swap
- **Drag and drop skills** onto the skill bar. Click a skill in the bar to change its level right there
- **Duplicate skills**: up to two copies of a level 90 skill, each with its own level and modifiers. Copies made in the game are now shown correctly
- **Stash**: each tab now shows all 10 rows (only 6 were handled before)
- **Item tooltip**: hover over an item to see its damage, defence, level, effects, sockets and gems, compared with what you wear
- **Characters page redone**: portrait cards with class style, level, attributes, gear and skills. Search, sort, change the save folder, import a character
- **Character page with tabs**, like in the game: Attributes, Skills, Defense, Constitution, Afflictions
- **Appearance**: 5 color themes and a background for each page. The moving background can be turned off

**Improved**

- Skills: the editor now shows what your chosen modifiers do
- Campaign: the last step of act 4 hides the merchants, the War Table and the city builder. The editor now says so and offers a step where they are in town
- New look in the colors of the game, with sharper backgrounds
- Redesigned help page
- The window opens larger, to fit your screen
- The back and forward buttons of the mouse work, like in a web browser

### Version 1.1
**New**

- **Items page**: search all 1156 items by English or French name, see their details, and put them in the bag of the character you choose
- **Campaign page**: choose the act, quest and step. Uncertain steps are marked
- **Gems**: choose the stone and its strength for each socket, with its bonus shown
- **Skill bar**: choose what goes in the 6 slots, swap two skills or empty a slot
- **Locked skills**: unlock one or all of them. Two skills added: 42 in total
- **Search** in the bag, the whole stash and the skills, in English or French whatever the editor language
- **Character panel** next to the equipment: portrait, level, money, attributes, sockets, campaign and skill bar
- **Backups**: delete one, or tick several and delete them together, with a confirmation

**Improved**

- Level and money are now edited in the character panel
- Sockets show how many you have and the maximum for the item (for example 1 of 3)
- Attributes show their damage, health and Force Shield bonus. The game adds your equipment on top
- First launch uses the Windows language: French, or English for any other language

**Fixed**

- Sockets can now be edited on two-handed swords

### Version 1.0
First version: characters, equipment, bag, stash, skills, item choice by picture, English and French, automatic backups.

## Credits

- Builds: made by players with the wolcen.dev planner. Each author is named in the editor
- Game art, item data and game texts: Wolcen Studio. Unofficial fan tool.
- Cosmetics lists: game data shared on GitHub by the erosson/wolcendb and hiimzech/wolcen-umbra projects
- The program, the translations and this page were mostly written with generative AI (Claude)
- The character portraits and the passive tree background were made with generative AI (Gemini), and some pictures were sharpened with an AI upscaler

## About this page

This page shares the program only. The source code is not published here.

---

# Wolcen Editor (Français)
Éditeur de sauvegarde simple pour **persos solo hors ligne**, en 11 langues. Les objets se choisissent par image, rangés par famille, dans une fenêtre qui ressemble au jeu.
Version actuelle : **1.5**. La liste complète des changements, version par version, est plus bas.

## Ce qu'il fait

- Perso : niveau, attributs, points à donner, or, Affinité primordiale, monnaie de chasse
- Équipement, sac et coffre : ajouter, modifier, porter, dupliquer ou supprimer des objets, avec recherche
- Glisser-déposer : sac, onglets du coffre, équipement et barre de compétences
- Info-bulle avec les stats, comparées à ce que tu portes
- 1156 objets avec nom et image, dans 26 familles. Cherche un nom et envoie l'objet dans le sac du perso de ton choix
- Réglage des objets : rareté, qualité, niveau, dégâts, châsses, gemmes et effets
- Compétences : débloquer, niveau, bonus rangés comme en jeu, type de dégâts, dupliquer, et les 6 cases de la barre
- Arbre passif : prends des points et tourne les plateaux, comme en jeu
- Builds : 18 builds de joueurs de 2023, avec ou sans équipement et gemmes, posés avec un seul bouton, et un petit guide pour jouer chacun
- Tes builds à toi : crée-les étape par étape, garde-les, partage-les en fichier
- Cosmétiques : skins d'armure et d'arme, 140 teintures, visage, coiffure et familiers, avec un aperçu. Un clic pour les débloquer
- Campagne : choisis l'acte, la quête et l'étape
- 5 thèmes de couleurs et un fond pour chaque page
- Builds à la force que tu veux : complet, pour progresser, ou sans objets, avec les gemmes de ton choix
- À trouver : une liste à cocher de ce qui manque à ton build, aussi en petite fenêtre au-dessus du jeu
- Supprime les objets du sac et du coffre en un clic, et reprends-les comme chez le marchand. Range-les en un clic
- Retour arrière et refaire pour chaque changement
- Panneau en direct : vois tout de suite ce que chaque choix change sur ton perso (totaux estimés)
- Voir mes changements : lis ce qui va changer avant d'enregistrer
- Copie automatique avant chaque enregistrement, boutons Restaurer et Supprimer
- Refuse d'enregistrer quand Wolcen est ouvert
- Langues : français, anglais, allemand, espagnol, portugais du Brésil, polonais, hongrois, russe, chinois simplifié, japonais, coréen

## Comment faire

1. Décompresse le zip dans son propre dossier et ouvre **Wolcen Editor.exe** (rien à installer)
1. Au premier lancement, l'éditeur prend la langue de Windows. Pour changer, ouvre la liste en bas à gauche
1. Ferme Wolcen, choisis un perso, change ce que tu veux, clique sur Enregistrer
1. Pas content ? Copies > Restaurer

Il faut Windows 10/11 et Microsoft Edge WebView2 (déjà là sur la plupart des PC). L'exe n'est pas signé : Windows peut montrer un avertissement.
Pour mettre à jour : ferme l'éditeur et remplace Wolcen Editor.exe. Garde les dossiers Copies, Reglages et Builds.

## À lire

- **Hors ligne seulement.** Ne joue pas en ligne avec un perso modifié.
- Fait pour la version 1.1.7.16 du jeu.
- Commence par un petit changement et vérifie en jeu. Types de dégâts, builds créés et cosmétiques sont encore jeunes.
- Les dégâts et la défense de base de beaucoup d'objets récents sont estimés. L'éditeur le signale.
- L'éditeur ne vérifie pas si ton perso a le niveau pour porter un objet.
- Des objets ajoutés au jeu après 2020 peuvent manquer.
- Sauter des quêtes peut faire perdre des récompenses ou bloquer une zone. Essaie sur un perso de test. Certaines quêtes de l'acte 4 ne sont pas dans la liste.
- Pas inclus : la ville.
- Les bonus de Pluie iosonique ne sont pas montrés : pas de liste sûre trouvée.
- Les couleurs de l'aperçu sont approchées, visages et coiffures sont numérotés.
- Les neuf langues les plus récentes ont été traduites par IA et pas relues par des gens du pays.

## Tous les changements

### Version 1.5
Crée et partage tes builds, lis tes changements avant d'enregistrer, et utilise l'éditeur en 11 langues.
**Nouveau, tes builds**

- Crée un build en cinq étapes guidées : sorts, arbre, équipement, attributs, c'est fini. Aucun perso n'est touché
- Vois en direct ce que chaque choix donne ou enlève
- Copie un build tout prêt et modifie-le, ou garde un de tes persos comme build
- Partage un build en fichier, et importe celui d'un ami. Tu le regardes avant de le garder

**Nouveau, ton perso en direct**

- Change un sort, un objet, un attribut ou un point de l'arbre : un panneau à droite montre tout de suite ce que ça change au total
- Deux vues : ton dernier choix, ou tout depuis ton dernier enregistrement. Vert, ça monte. Rouge, ça descend
- Le même panneau montre tes totaux : attributs, équipement, sorts et arbre

**Nouveau, choisis ta force de départ**

- Pose un build sur un perso avec trois forces d'objets : Complet, Pour progresser (des objets plus faibles, tu trouves encore mieux en jouant), ou Rien
- Choisis aussi les gemmes : hautes, moyennes, petites, ou châsses vides
- Le niveau est maintenant écrit sur chaque objet. Tu le choisis quand tu ajoutes un objet ou poses un build, de 1 à 217

**Nouveau, À trouver**

- La liste des objets et des gemmes qui manquent à ton build, avec des cases à cocher
- L'éditeur coche ce que ton perso a déjà. Tu peux aussi cocher à la main
- Ouvre-la en petite fenêtre : elle reste au-dessus du jeu. Elle se met à jour quand le jeu sauvegarde, et n'écrit jamais dans tes sauvegardes
- Si le jeu cache la petite fenêtre, mets-le en fenêtré sans bordure

**Nouveau, fais le tri dans ton sac et ton coffre**

- Supprimer en un clic : active-le, puis clique sur chaque objet à jeter. Tu peux aussi glisser un objet sur la liste Objets supprimés
- Une erreur ? Comme un rachat chez le marchand : clique sur l'objet dans Objets supprimés et il revient à sa place, même après Enregistrer
- La liste s'efface quand tu fermes l'éditeur
- Range le sac, ou un onglet du coffre, en un clic : les objets se mettent par famille

**Nouveau, retour arrière**

- Annule ton dernier changement, puis celui d'avant, jusqu'à 100 pas, sur toutes les pages d'un perso. Refaire le remet
- Boutons en bas, ou Ctrl+Z et Ctrl+Y. Marche même après Enregistrer et après Tout annuler

**Nouveau, compétences**

- Les bonus sont rangés comme en jeu, avec les points restants et un bouton pour tout enlever
- Type de dégâts : la rangée du bas du jeu, pour tous les sorts qui ont le choix. C'est gratuit, un seul à la fois
- L'éditeur prévient quand le niveau d'un sort est trop bas pour ses bonus

**Nouveau, enregistrement**

- Voir mes changements : une liste claire de ce qui est ajouté, changé ou enlevé, avant d'enregistrer
- Perso et coffre sont vérifiés ensemble. Si un seul a un souci, rien n'est écrit

**Nouveau, langues**

- 11 langues : français, anglais, allemand, espagnol, portugais du Brésil, polonais, hongrois, russe, chinois simplifié, japonais et coréen
- Choisis la tienne dans la liste en bas à gauche. Au premier lancement, l'éditeur prend la langue de Windows
- Les noms d'objets, de sorts et de l'arbre viennent en grande partie des textes du jeu. Chercher un nom anglais marche toujours

**Corrigé**

- 358 noms de bonus de sorts sur 640 étaient au mauvais endroit. Si tu as changé des bonus avec une ancienne version, vérifie-les
- Tir pèlerin montre maintenant ses bonus

### Version 1.4
Habille ton perso : skins, teintures, visage et familiers, avec un aperçu. La page d'aide explique maintenant tout l'éditeur.
**Nouveau, cosmétiques**

- Skins : 482 skins d'armure et 247 skins d'arme, par pièce et par style. Recherche en français ou en anglais
- Teintures : 140 couleurs, sur toute la pièce ou sur une seule zone
- Aperçu : ton perso pièce par pièce, avec ce que tu portes vraiment. Passe la souris sur un skin ou une couleur pour l'essayer avant de cliquer
- Visage : sexe, visage, couleur de peau, coiffure, couleur des cheveux, barbe et yeux
- Familiers : 10 familiers au choix, ou aucun
- Déblocage : clique sur un skin, une couleur ou un familier fermé pour le débloquer pour tous tes persos, ou utilise Tout débloquer pour les skins et les couleurs

**Nouveau, page d'aide**

- Comment ça marche explique maintenant tout l'éditeur : 13 chapitres au lieu de 7, chacun avec une petite animation
- Nouveaux chapitres : glisser-déposer, compétences, arbre, builds, cosmétiques et campagne
- Des boutons dans les chapitres ouvrent directement la bonne page
- Plus de mots dans le petit dico, et une bourde de plus à éviter

**Amélioré**

- Les copies couvrent aussi les fichiers du compte utilisés par les cosmétiques, avec des noms clairs

### Version 1.3
La plus grosse mise à jour : l'arbre passif, 18 builds prêts avec leur équipement et leurs gemmes, le glisser-déposer partout et un nouveau style. Contient aussi tout ce que la 1.2 apportait, car elle n'a jamais été publiée.
**Nouveau : l'arbre**

- Toute la roue : 620 points dans 21 sections, placés comme en jeu
- Clique sur un point pour le prendre, clique encore pour le rendre. Les points doivent être reliés au centre, comme en jeu
- Tourne les trois plateaux à gauche ou à droite, avec une rotation animée. Les points coupés du centre sont signalés
- Passe la souris sur un point pour voir son nom et ses effets
- Cherche un point ou un effet, en français ou en anglais
- « Ce que l'arbre te donne » additionne tous tes bonus
- Zoome, déplace-toi, change ton total de points, ou rends tout avec Réattribuer

**Nouveau : les builds**

- 18 builds de joueurs de 2023, rangés par style : corps à corps, distance, magie et invocation. Chacun nomme son auteur, sa version du jeu et sa vidéo
- Vois tout avant de l'utiliser : compétences et variantes, équipement et gemmes, attributs et arbre complet
- Comment le jouer : un résumé court, l'ordre des sorts, et des conseils pour les boss et la survie. Chaque ligne dit si elle vient de l'auteur ou de l'éditeur
- Un bouton pour le poser sur le perso de ton choix : compétences, variantes, barre, arbre et attributs
- Build complet (niveau 90) ou Garder mon niveau (seulement les points que tu as déjà)
- Équiper le build : 13 ou 14 objets avec leurs châsses et leurs gemmes. Ce que tu portais va dans le sac, puis dans le coffre. Si tout ne rentre pas, rien ne change
- Remplacer mon équipement : les mêmes objets, mais ce que tu portais est supprimé. Ton sac et ton coffre ne bougent pas
- Ou Garder mon équipement : aucun objet ne bouge

**Aussi nouveau**

- **Glisser-déposer des objets** dans le sac et le coffre, et d'un onglet du coffre à l'autre. Reste un instant sur un onglet pour l'ouvrir et choisir la case
- **Glisser pour porter** : du sac vers ton perso, et retour. Les cases qui vont bien s'allument en vert. S'il y a déjà un objet, les deux s'échangent
- **Glisser-déposer des compétences** sur la barre. Clique sur une compétence de la barre pour changer son niveau directement
- **Dupliquer une compétence** : jusqu'à deux copies d'une compétence de niveau 90, chacune avec son niveau et ses variantes. Les copies faites en jeu s'affichent maintenant bien
- **Coffre** : chaque onglet a maintenant ses 10 rangées (avant, seulement 6 étaient gérées)
- **Info-bulle des objets** : passe la souris sur un objet pour voir ses dégâts, sa défense, son niveau, ses effets, ses châsses et ses gemmes, comparés à ce que tu portes
- **Page Mes persos refaite** : cartes avec portrait selon le style, niveau, attributs, équipement et compétences. Recherche, tri, choix du dossier, import d'un perso
- **Page Perso avec des onglets**, comme en jeu : Attributs, Compétences, Défense, Constitution, Afflictions
- **Apparence** : 5 thèmes de couleurs et un fond pour chaque page. Le fond qui bouge peut être désactivé

**Amélioré**

- Compétences : l'éditeur montre ce que font les variantes choisies
- Campagne : la dernière étape de l'acte 4 cache les marchands, la Table de Guerre et le bâtisseur. L'éditeur le dit maintenant et propose une étape où ils sont en ville
- Nouveau style aux couleurs du jeu, avec des fonds plus nets
- Page d'aide refaite
- La fenêtre s'ouvre plus grande, selon ton écran
- Les boutons précédent et suivant de la souris marchent, comme sur le web

### Version 1.1
**Nouveau**

- **Page Objets** : cherche parmi les 1156 objets avec le nom français ou anglais, vois leurs infos, et mets-les dans le sac du perso de ton choix
- **Page Campagne** : choisis l'acte, la quête et l'étape. Les étapes pas sûres sont signalées
- **Gemmes** : choisis la pierre et sa force pour chaque châsse, avec le bonus affiché
- **Barre de compétences** : choisis quoi mettre dans les 6 cases, échange deux compétences ou vide une case
- **Compétences fermées** : débloque-en une ou toutes. Deux compétences ajoutées : 42 au total
- **Recherche** dans le sac, tout le coffre et les compétences, en français ou en anglais, peu importe la langue de l'éditeur
- **Fiche du perso** à côté de l'équipement : portrait, niveau, argent, attributs, châsses, campagne et barre de compétences
- **Copies** : supprime-en une, ou coche-en plusieurs et supprime-les d'un coup, avec confirmation

**Amélioré**

- Le niveau et l'argent se changent maintenant dans la fiche du perso
- Les châsses montrent combien tu en as et le maximum de l'objet (par exemple 1 sur 3)
- Les attributs montrent leur bonus de dégâts, de vie et de bouclier de force. Le jeu ajoute ton équipement par-dessus
- Au premier lancement, la langue suit Windows : français, ou anglais pour toute autre langue

**Corrigé**

- Les châsses des épées à deux mains se modifient maintenant

### Version 1.0
Première version : persos, équipement, sac, coffre, compétences, choix des objets par image, français et anglais, copies automatiques.

## Crédits

- Builds : faits par des joueurs avec le planificateur wolcen.dev. Chaque auteur est nommé dans l'éditeur
- Images, données et textes du jeu : Wolcen Studio. Outil de fan, non officiel.
- Listes de cosmétiques : données du jeu partagées sur GitHub par les projets erosson/wolcendb et hiimzech/wolcen-umbra
- Le programme, les traductions et cette page ont été écrits en grande partie avec une IA générative (Claude)
- Les portraits et le fond de l'arbre ont été faits avec une IA générative (Gemini), et certaines images ont été rendues plus nettes par IA
