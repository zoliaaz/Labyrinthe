# Écho — Les profondeurs : documentation de l'éditeur (v53)

Ce document décrit uniquement l'éditeur de monde intégré au jeu.

## Sommaire

1. Prise en main
2. Barre d'outils
3. Terrain et textures
4. Calques et eau
5. Sélection et copier-coller
6. Bibliothèque de motifs
7. Leviers, boutons, pistons, portes logiques
8. Relier des éléments
9. Piliers
10. Éléments à poser
11. Lumières
12. Autres outils
13. Sauvegarde, export et partage
14. Éditeurs de sons, de musique et de créatures
15. Raccourcis

---

## 1. Prise en main

**Emplacement des options :** les réglages de l'outil choisi s'affichent, au choix (liste « Options » à côté du bouton ●) :

- **Panneau à gauche** (par défaut sur écran large) : un panneau étroit (environ 250 px) posé juste au-dessus de la barre du bas, dans le coin gauche ; sa hauteur s'adapte à son contenu et il défile s'il est plus long. Le bouton « ▾ Options » le replie (« ▸ Options »). Il disparaît quand l'outil n'a pas de réglages.
- **En bas** : les réglages restent dans la barre du bas, comme avant.

Le choix est mémorisé. Sur petit écran (moins de 860 px de large), les options sont toujours en bas.

- Ouvrir l'éditeur avec le bouton ✎ du jeu, le quitter avec ✕.
- Choisir un outil dans la barre du haut, puis cliquer ou glisser sur la carte.
- Annuler avec `Ctrl+Z` ou le bouton ↶ (les dernières modifications sont gardées, quelques dizaines).
- Supprimer l'élément sélectionné avec `Suppr`, ou avec l'outil « Suppr. clic » (clic sur l'élément).

**Navigation**

| Geste | Effet |
|---|---|
| Molette | Zoom |
| `Ctrl` + molette | Taille du pinceau |
| Clic molette, ou outil « Main » | Déplacer la vue |
| Bouton « Tout voir » | Dézoomer sur le monde entier |

**Rangée de réglages**

- ● / ■ : forme du pinceau (rond ou carré).
- « Repères » : affiche des étiquettes sur les éléments.
- « Pinceau » : taille du pinceau.
- ↶ : annuler.

**Réglages du monde**

- « Afficher les touches » : montre ou cache le mur des touches.
- « Luminosité du monde » : ambiance générale.
- « Taille du monde » : boutons ×1 (taille d'origine), ×4, ×9, ×12, ou dimensions libres avec « Appliquer ».
- Ligne « Monde » : choisir, créer ou supprimer un monde.

---

## 2. Barre d'outils

| Outil | Rôle |
|---|---|
| Roche | Pose de la roche |
| Vide | Creuse (efface le terrain) |
| Creux | Mur creux cassable |
| Premier plan | Décor devant le personnage (il passe derrière) |
| Arrière-plan | Décor derrière le personnage (il passe devant) |
| Eau | Eau mortelle : le personnage réapparaît d'où il est tombé |
| Sélection | Sélectionner une zone, copier, couper, effacer, enregistrer en motif |
| Bibliothèque | Poser un motif enregistré |
| Levier, Bouton, Piston | Mécanismes |
| Logique | Porte logique ET / OU |
| Relier | Relier une source à une cible |
| Son zone | Déclencheur de son au passage |
| Créature | Insecte ou animal |
| Touches | Mur des touches d'aide |
| Écrans | Nom et ambiance de chaque écran |
| Messages | Textes et tracés permanents à la craie |
| Lumière | Source de lumière |
| Éléments | Poser et déplacer piliers, orbes, objets, murs spéciaux |
| Départ | Point de départ du test |
| Main | Déplacer la vue |
| Suppr. clic | Supprimer l'élément cliqué |

Boutons de la rangée de sauvegarde : ▶ tester, 💾 sauvegarder, 📦 HTML jouable, ⤓ exporter, ⤒ importer, ⟲ niveau d'origine, ♫ éditeur de musique, ♪ éditeur de sons, ✕ quitter.

---

## 3. Terrain et textures

Outils **Roche**, **Vide** et **Creux** : clic ou glisser pour peindre, avec la taille et la forme de pinceau choisies.

### Style bloc (outils Roche, Creux, Premier plan et Arrière-plan)

Le panneau « Style bloc » choisit la texture des cases posées :

- Roche (défaut), Neige, Mousse, Végétation ;
- « Couleur… » : une couleur libre.

Deux aides :

- **💧 Pipette** : cliquer un bloc existant copie son style dans le panneau.
- **＋ Enregistrer** : range la couleur choisie dans une **palette de textures** (pastilles). Un clic sur une pastille la sélectionne, la croix la retire.

---

## 4. Calques et eau

Deux calques de décor s'ajoutent au terrain. Ils **ne bloquent pas** le personnage.

| Outil | Effet en jeu |
|---|---|
| **Premier plan** | Le décor est dessiné devant le personnage, qui passe derrière et disparaît. |
| **Arrière-plan** | Le décor est dessiné derrière le personnage, qui passe devant. Il n'est visible que dans les zones vides (la roche le recouvre). |

- **Poser** : clic ou glisser, avec la taille et la forme du pinceau.
- **Effacer** : clic droit (ou `Alt` + clic) avec l'outil du calque ; l'outil Vide n'efface pas les calques.
- **Texture** : le panneau « Style bloc » s'applique (roche, neige, mousse, végétation, couleur libre), pipette et palette comprises. Avec l'outil Premier plan ou Arrière-plan, la pipette lit le style du calque.
- **Dans l'éditeur** : le premier plan est dessiné à demi transparent avec une teinte orange, l'arrière-plan avec une teinte bleue, pour les repérer.
- **Mur caché** : peindre du premier plan avec la texture de la roche voisine crée un mur ou un passage invisible, que le personnage traverse sans se voir. Le calque se règle aussi en couleur ou texture libre, ce qui permet des murs cachés de n'importe quel style.
- Les calques s'annulent avec `Ctrl+Z`, se copient avec la **Sélection** et s'enregistrent dans les **motifs** ; ils sont inclus dans les mondes exportés et les HTML jouables.
- Les salles cachées de l'ancien outil « Caché » (qui se révèlent quand un mur creux voisin est cassé) restent fonctionnelles dans les mondes existants, mais l'outil n'est plus proposé.

### Eau

Outil **Eau** : se pose et s'efface comme les calques (clic ou glisser pour peindre, clic droit ou `Alt` + clic pour effacer).

- En jeu, le personnage qui touche l'eau **meurt** : il coule en s'effaçant, puis réapparaît à l'endroit d'où il est tombé, c'est-à-dire sa dernière position sûre (sol non immergé), avec un court moment d'invulnérabilité.
- L'eau se dessine par-dessus le terrain (translucide, avec une surface qui ondule), sauf dans la roche. Elle n'ajoute ni courant ni flottaison.
- Un son « Chute dans l'eau » est joué ; il se règle dans l'éditeur de sons (♪) comme les autres.
- L'eau se copie avec la Sélection, s'enregistre dans les motifs et dans les mondes exportés.

---

## 5. Sélection et copier-coller

Outil **Sélection** :

1. Glisser un rectangle sur la carte.
2. Utiliser les boutons du panneau ou les raccourcis :

| Bouton | Raccourci |
|---|---|
| Copier | `Ctrl+C` |
| Couper | `Ctrl+X` |
| Effacer | `Suppr` |
| Coller | `Ctrl+V` |
| ★ Enregistrer en motif | — |

`Échap` annule la sélection.

**Ce qui est copié :** la roche, le vide, les murs creux, les salles cachées, les deux calques (premier plan, arrière-plan) et l'eau, avec leurs textures.
**Ce qui n'est pas copié :** leviers, boutons, pistons, lumières, piliers, portes (pour ne pas casser les liaisons).

« Coller » passe sur l'outil Bibliothèque avec le contenu copié, prêt à être posé.

---

## 6. Bibliothèque de motifs

Outil **Bibliothèque** : les décors enregistrés sont rangés par catégories repliables.

**Enregistrer un motif** : sélectionner une zone, saisir un nom et une catégorie (facultatifs) dans le panneau Sélection, puis « ★ Enregistrer en motif ». Un nom vide donne « Motif 1 », « Motif 2 »…

**Poser un motif**

1. Cliquer une miniature.
2. Cliquer sur la carte : le motif se pose centré sur le curseur, avec un aperçu. On peut le poser autant de fois que voulu.
3. `Ctrl+Z` annule une pose. `Échap` lâche le motif.

**Avant la pose**

- ↻ Pivoter (90°), ↔ miroir gauche/droite, ↕ miroir haut/bas.
- « Vide inclus » : les cases vides du motif effacent aussi le terrain (par défaut elles le laissent intact).
- « Texture » : garder celle du motif, ou appliquer celle choisie dans « Style bloc ».

**Gérer la bibliothèque**

- Un clic sur l'en-tête d'une catégorie la replie ou la déplie ; « Tout replier » / « Tout déplier » agissent sur toutes. L'état est mémorisé.
- Les champs « Nom du motif » et « Catégorie » se remplissent quand on clique un motif ; modifier puis cliquer **✔ Appliquer nom et catégorie**. Une catégorie vide remet le motif dans « Sans catégorie ».
- **🗑 Supprimer** demande un second clic (« Confirmer ? ») dans les 3 secondes.
- **⬇ Exporter** : fichier `echo-motifs.json` (motifs, catégories, palette de textures).
- **⬆ Importer** : ajoute le contenu du fichier à la bibliothèque sans rien remplacer.

---

## 7. Leviers, boutons, pistons, portes logiques

Chaque outil pose l'élément au clic ; un clic sur un élément existant le sélectionne et ouvre son panneau.

**Levier**

- Sens : penche à gauche ou à droite.
- Caillou : côté d'inclinaison (défaut), tous côtés, jamais.
- Action : cible (piston, mur cassable, porte, lumière, porte logique).
- Usage : illimité ou unique (reste actif).
- « Actif au départ ».
- « +n cible(s) » : nombre de cibles supplémentaires ; « Vider » les retire.

**Bouton**

- Type : monostable ou bistable.
- Action, usage (illimité ou unique), « Enfoncé au départ » (bistable), cibles supplémentaires.

**Piston**

- Sens : droite, gauche, bas, haut.
- Portée : de 1 à 8.
- « Déplié au départ ».
- « 👁 Prévisualisation » : montre la course du piston.

**Porte logique**

- Opérateur : ET (toutes les entrées) ou OU (au moins une).
- Liste des entrées, bouton « Vider ».
- Action : ce qu'elle commande, avec cibles supplémentaires.

---

## 8. Relier des éléments

Outil **Relier** :

1. Cliquer la source : levier, bouton, pilier ou porte logique.
2. Cliquer la cible : piston, mur cassable, porte, lumière ou porte logique.

- `Alt` + clic, ou la case « Ajouter une cible », ajoute une cible sans retirer les autres. Une source peut donc commander plusieurs éléments.
- Les liens sont tracés en pointillés dans l'éditeur.
- Pour commander une porte logique, la relier comme cible d'une source ; elle devient une entrée.

---

## 9. Piliers

- Cliquer un pilier avec l'outil Éléments ou Relier ouvre son panneau, qui indique son rôle (« Énigme d'origine » ou « Commande : … »).
- Relié à une cible, un pilier se comporte comme un levier : allumé, il active sa cible ; éteint, il la désactive.
- Réglages : « Allumé au départ », « Usage » (bascule, ou une seule fois et il reste allumé).
- « Délier » retire tous les liens et remet le pilier dans l'énigme d'origine.
- Un pilier relié ne fait plus partie de l'énigme d'origine ; si tous sont reliés, celle-ci ne se déclenche plus.

---

## 10. Éléments à poser

Outil **Éléments** : choisir dans la liste « Poser / Déplacer », puis cliquer sur la carte. Glisser un élément existant le déplace. L'option « ✋ Déplacer seulement » évite de poser par erreur.

- Pilier.
- Orbes de pouvoir : double saut, ruée, pierre, lumière.
- Objets : carte, crayon, crayons de couleur, craie, gomme, boussole.
- Point de contrôle, caillou posé.
- Mur cassable (bloc), porte (bloc), **mur au poing (bloc, 3 coups)**. Ces blocs se posent un par un ; le mur au poing s'ouvre en le frappant 3 fois de suite, son étiquette indique « Mur au poing ».
- Stèle séquence, indice piliers, tuile puzzle, plaque note (éléments des énigmes d'origine) ; avec « Mode » (normal, strict, chrono) et « Détours ».

`Maj` + clic droit retire un pilier, une tuile puzzle, une plaque, une orbe ou un point de contrôle.

---

## 11. Lumières

Outil **Lumière** :

- Clic sur la carte : pose une lampe.
- Clic sur une lampe existante : la sélectionne ; les réglages du panneau s'appliquent à elle, et on peut la déplacer en glissant.
- Outil « Suppr. clic » : retire une lampe.

| Réglage | Valeurs |
|---|---|
| Couleur | libre |
| Rayon | 60 à 360 |
| Angle | 20° à 360° (360° = tout autour) |
| Orientation | 0° = droite, 90° = bas, 270° = haut |
| Intensité | 10 % à 100 % |
| La roche bloque la lumière | case à cocher |
| Commandée (éteinte au début) | case à cocher, à relier ensuite |
| Ambiance | luminosité générale du monde |

Les derniers réglages sont repris pour la lampe suivante.

---

## 12. Autres outils

**Son zone** — déclenche un son au passage.

- Son à jouer, déclenchement (à chaque passage ou une fois), qui déclenche (personnage, caillou, ou les deux), rayon.

**Créature** — pose un insecte ou un animal.

- Type, ouïe, vitesse, « ne tombe pas des plateformes », zone d'évolution.
- **« Vole en permanence (se promène sans alerte) »** (créatures volantes agressives, comme la chauve-souris) : au lieu de dormir accrochée à son point de départ, elle se promène lentement en vol autour de lui (dans sa zone si elle en a une, sinon dans un rayon d'environ 120). Elle reste agressive : un bruit ou la proximité du personnage la lance en chasse, et elle reprend sa promenade ensuite. Réglage à fixer avant de poser la créature.
- « ✎ Créatures… » ouvre l'éditeur de créatures.

**Touches** — mur des touches d'aide.

- Poser les touches une par une, choisir l'action, touche large, « ??? tant que non débloquée », supprimer une touche, « Mur d'origine ».
- Clic = poser ; clic sur une touche = la choisir ; glisser = la déplacer.

**Écrans**

- Nom de l'écran, musique et son volume, musique par défaut du monde, grille d'écrans, taille d'un écran.
- **Ambiance sonore à plusieurs sons** (paysage sonore) : chaque écran peut superposer jusqu'à 8 sons d'ambiance. Pour chacun : le son, « Toutes les N s » (1 à 30) et le volume. Les sons se déclenchent au hasard autour de cet intervalle, avec à chaque fois une hauteur, un volume et une position stéréo (gauche/droite) légèrement différents, ce qui donne un rendu vivant et non répétitif.
- **Sons de nature et d'animaux fournis** : Grillon, Criquet grave, Goutte d'eau, Goutte lointaine, Crapaud, Hibou, Oiseau, Chauve-souris (cri), Insecte volant, Souffle de vent, Ruissellement, Petits pas, Couinement, Craquement de roche, Grondement lointain. Ils sont réglables dans l'éditeur de sons (♪) comme les autres.
- **Préréglages** (liste « Préréglage… » puis « Appliquer », qui remplace les sons de l'écran) : Grotte humide, Nuit vivante, Souterrain mystérieux, Ruisseau en sous-bois, Forêt calme.
- « ▶ Écouter l'ambiance » joue le paysage sonore de l'écran choisi pour l'essayer (« ■ Arrêter » pour couper).
- Les anciennes ambiances à un seul son continuent de fonctionner et se convertissent en une couche dès qu'on les modifie.

**Messages** — textes ou tracés libres permanents dans le monde.

- Mode Texte ou Tracé libre, message (plusieurs lignes), couleur, taille, inclinaison, « Lumineux (visible dans le noir) ».
- Clic = poser, clic sur un message = le choisir, glisser = le déplacer.

**Départ** — point de départ du test. **Main** — déplace la vue.

---

## 13. Sauvegarde, export et partage

- **💾 Sauvegarder** : enregistre le monde dans le navigateur.
- **▶ Tester** : lance le monde en cours.
- **📦 HTML jouable** : génère un fichier HTML autonome, jouable sans l'éditeur.
- **⤓ Exporter / ⤒ Importer** : fichier `.json` d'un monde ; l'import accepte aussi un HTML jouable.
- **⟲** : revenir au niveau d'origine.

La bibliothèque de motifs et la palette de textures ne sont pas contenues dans un monde exporté : pour les partager, utiliser leur propre export (`echo-motifs.json`).

Tout est conservé dans le stockage du navigateur : changer de navigateur ou vider ses données efface mondes, motifs et textures. Pensez à exporter.

---

## 14. Éditeurs de sons, de musique et de créatures

Accessibles depuis la rangée de boutons de l'éditeur.

- **♪ Éditeur de sons** : volumes et réglages des sons du jeu.
- **♫ Éditeur de musique** : « + Nouvelle » génère un morceau à modifier. Réglages : nom, tempo (40 à 200), longueur (de 1 à **32 mesures**), gamme, note de base, réverbération de grotte, écho, instruments par canal (volume, muet, **attaque jusqu'à 3 s, relâche jusqu'à 6 s**, filtre ; instruments : carré, impulsion, dent de scie, triangle, sinus et **souffle** — un bruit filtré qui prend la hauteur de la note, utile pour le vent et les textures). Longueur des notes : de 1 à **64 pas** (un pas = une double croche ; 16 pas = une mesure). Clic = poser une note (glisser = la rallonger) ; clic sur une note ou clic droit = la retirer ; clic sur le nom d'une note = l'écouter. Boutons : Écouter, Stop, Annuler, Hasard (ce canal), Vider ce canal.
- **Éditeur de créatures** : partir d'un modèle (Scarabée, Chauve-souris, Luciole) ou créer la sienne.
- Musiques et créatures s'exportent et s'importent en `.json` (un élément seul ou toute la bibliothèque) ; la case « Remplacer toute la bibliothèque » choisit entre remplacer et ajouter (par défaut : ajouter).

---

## 15. Raccourcis

| Raccourci | Effet |
|---|---|
| `Ctrl+Z` | Annuler |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | Copier / couper / coller la sélection |
| `Suppr` | Supprimer l'élément sélectionné ; efface la zone avec l'outil Sélection |
| `Échap` | Annuler la sélection, le motif tenu ou la pipette |
| Molette | Zoom |
| `Ctrl` + molette | Taille du pinceau |
| Clic molette | Déplacer la vue |
| `Alt` + clic (outil Relier) | Ajouter une cible |
| Clic droit ou `Alt` + clic (outils Premier plan / Arrière-plan / Eau) | Effacer le calque ou l'eau |
| `Maj` + clic droit | Retirer un pilier, une tuile, une plaque, une orbe ou un point de contrôle |
