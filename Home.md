### Aperçu des modifications apportées

#### Résumé des corrections les plus notables

#### Version 1.2.x
- v1.2.1. Correction des élisions "(à|À) le(s?) " séparées par un tag de couleur de texte.

- v1.2.0. Mise-à-jour vers la version 1.2 de RimWorld. Les prénoms commençant par 'H' ou les prénoms courts
    (fixés à moins de 5 caractères) débutant par une voyelle n'ont pas d'élision.
    Ex. "le chapeau de Anne" ou "le chapeau de Hector" au lieu de "le chapeau d'Anne" ou
    "le chapeau d'Hector". Sinon, on devrait avoir des textes similaires à "le chapeau
    d'Alexandre"

#### Version 1.1.0
- v1.1.0. Grosse mise à jour sur les pluriels, les genres des objets et les tags de traduction.
 -- Corrections pour fixer le genre des mots considérés neutre en anglais (patchs des RulesForDef et 
    RulesForBodyPartRecord). Plusieurs marqueurs "x_possessive" sont donc fonctionnels pour les traducteurs de
    RimWorld-fr, au lieu de "son/sa" (ou "le/la") jusqu'ici.
  - Les labels toujours au pluriel sont détectés. Comme il se doit, ils se résoudront en "ses" pour les tags 
   "x_possessive", "les x" pour "x_definite" et "des x" pour "x_indefinite".
  - Développement complet de la fonction de pluralisation pour presque tous les labels dans le jeu (1555 labels),
    et correction de certains d'entre eux dans la traduction RimWorld-fr.

[[images/Plurals-1.1.0.png]]

- v1.1.0-beta. Le mod paramètre automatiquement le module de traitement pour le langage français (languageWorkerClass). Il n'y a plus besoin de toucher au fichier LanguageInfo.xml du langage. Il y a maintenant une image preview dans l'onglet de sélection de mods.
- v1.0.3. Correction des genres grammaticaux des espèces d'animaux qui sont soit toujours au féminin (ex. une tortue mâle, une gazelle mâle, etc.) ou toujours au masculin (ex. un grizzly femelle etc.). La liste complète est donnée ci-dessous.
- v1.0.2. Correction des genres masculins/féminins des espèces d'animaux, un bug très gênant à lire dans les rapports de combat depuis RimWorld 1.1. Chaque animal sauvage reçoit correctement un nom en fonction de son genre.
- v1.0.1. Correction des titres et des noms affichés : les sites sur la planète, les noms des lieux et villages, les noms des personnages, les objets d'arts et enfin, les noms des factions et marchands.
- v1.0.0. Correction des élisions occultées par les nouveaux tags de couleur sur les noms.

#### Version 1.0.0
- Correction des élisions occultées par les nouveaux tags de couleur sur les noms.

[[images/Elision-v1.0.0.png]]

#### Version 1.0.1
- Correction des noms affichés : les sites sur la planète, les noms des lieux et villages, les noms des personnages, les objets d'arts et enfin, les noms des factions et marchands.
- Les mots comme "de", "d'", 'l'', "sur", "lez", etc restent en minuscule. 
- Les traits d'union sont gérés

[[images/Planet-Settlemet-v1.0.1.png]]

- Les mots tribaux sont en majuscule.

[[images/Tribal-v1.0.1.png]]

- Les déterminants des noms s'intègrent dans le texte : noms des factions et marchands (ces derniers nécessitent une mise à jour des fichiers de RimWorld-fr).

[[images/Caravan-TraderShio-v1.0.1.png]]

- Les titres des quêtes sont dans la bonne casse. (le troisième erreur ici est aussi dans les todo)

[[images/QuestTitle-v1.0.1.png]]

#### Version 1.0.2
- Correction des genres masculins/féminins des espèces d'animaux, un bug très gênant à lire dans les rapports de combat depuis RimWorld 1.1. Chaque animal sauvage reçoit correctement un nom en fonction de son genre.
EDIT: depuis la version de RimWorld 1.1.2618, c'est corrigé dans le jeu Vanilla.

[[images/PawnKind.Label-v1.0.2.png]]

#### Version 1.0.3
- Correction des genres grammaticaux des espèces d'animaux qui sont soit toujours au féminin (ex. une tortue mâle, une gazelle mâle etc. au lieu de le tortue ou le gazelle) ou toujours au masculin (ex. un grizzly femelle etc.)
- PawnKind toujours au féminin en français : Boomalope, Gazelle, Megaspider, Ostrich, Tortoise.
- PawnKind toujours au masculin en français : Alphabeaver, Bear_Grizzly, Boomrat, Capybara, Caribou, Cassowary, Chinchilla, Cobra, Cougar, Dromedary, Elk, Emu, Fox_Fennec, GuineaPig, Husky, Iguana, LabradorRetriever, Lynx, Megascarab, Megasloth, Muffalo, Raccoon, Rhinoceros, Spelopede, Squirrel, Thrumbo, Warg, YorkshireTerrier.

[[images/AnimalEpicene-1.0.3.png]]

#### Version 1.1.0-beta
- v1.1.0-beta. Le mod paramètre automatiquement le module de traitement pour le langage français (languageWorkerClass). Il n'y a plus besoin de toucher au fichier LanguageInfo.xml du langage. Il y a maintenant une image preview dans l'onglet de sélection de mods. 

[[images/Preview-1.1.0.png]]

### Derniers rapports de test
(colony tribal, make colony, quests, incident map, trader ships, battle royale).

- 4 mai 2020. Test sur les pluriels.
https://htmlpreview.github.io/?https://github.com/b606/RimWorld-LanguageWorker_French/blob/master/Archives/doc/TestReport-Pluralize.html

- 4 mai 2020. Test sur les patchs, révélant le problème des pluriels.
https://htmlpreview.github.io/?https://github.com/b606/RimWorld-LanguageWorker_French/blob/master/Archives/doc/TestReport-RulesPatch.html

- 24 avril 2020. Test sur les noms de factions.
https://htmlpreview.github.io/?https://github.com/b606/RimWorld-LanguageWorker_French/blob/master/Archives/doc/TestReport-FactionName.html

- 23 avril 2020. Test sur les noms d'objets d'arts.
https://htmlpreview.github.io/?https://github.com/b606/RimWorld-LanguageWorker_French/blob/master/Archives/doc/TestReport-ArtNames.html

- 21 avril 2020. Test sur les noms.
https://htmlpreview.github.io/?https://github.com/b606/RimWorld-LanguageWorker_French/blob/master/Archives/doc/TestReport.html


