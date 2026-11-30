# BUGS-NOTES

Defauts cote fork trouves en travaillant sur **Dread Drumz**, gardes ici parce qu'ils vivent dans HISE
et non dans le projet de plugin. Le suivi cote plugin est `~/GitHub/Dread-Drumz/BUGS-TO-FIX.md` ;
les entrees de ce fichier qui s'averent etre des bugs moteur sont referencees depuis celui-ci.

Vocabulaire de statut : **open** (reproductible), **latent** (le code fautif est toujours la mais le
declencheur a disparu), **fixed** (corrige ici, avec le commit).

---

## NOTE 1 -- `mcl::TextEditor::Error::rebuild()` segfault sur un soulignement d'erreur -- *fixed, pas encore rebuild*

Reference croisee : BUG 68 dans le suivi Dread Drumz.

**Symptome.** HISE meurt avec `EXC_BAD_ACCESS` / `KERN_INVALID_ADDRESS at 0x10` sur le JUCE Message
Thread pendant qu'il *dessine* un soulignement d'erreur de compilation -- pas pendant la compilation. Comme le processus meurt
avant que la reponse REST soit envoyee, un `POST /api/recompile` renvoie simplement un corps vide.

```
mcl::TextDocument::getUnderlines(mcl::Selection const&, mcl::TextDocument::Metric) const
mcl::TextDocument::getUnderlines(...)                       <- inlined
mcl::TextEditor::Error::rebuild()
mcl::TextEditor::updateAfterTextChange(juce::Range<int>)::$_0
juce::MessageQueue::runLoopSourceCallback
```

**Un dereferencement nul sur ce chemin.** `hi_tools/mcl_editor/code_editor/TextDocument.cpp:1223` --
`lines.lines[l]->getUnderlines({ left, right }, !s.isSingular())`. L'index `l` est valide avec
`isPositiveAndBelow(l, getNumRows())`, mais l'indexation se fait sur `lines.lines`, un tableau *different* :
`getNumRows()` renvoie `doc.getNumLines()` (`TextDocument.cpp:31`, le `CodeDocument`),
alors que `lines.lines` est le cache de glyphes `GlyphArrangementArray` (`GlyphArrangementArray.h:116`),
resynchronise separement. Dans l'intervalle entre les deux, l'index passe la garde et sort du
cache.

Ce n'est *pas* une lecture hors limites. `ReferenceCountedArray::operator[]`
(`JUCE/modules/juce_core/containers/juce_ReferenceCountedArray.h:181` -> `:205` ->
`juce_ArrayBase.h:155`) verifie les bornes et renvoie un `ObjectClassPtr` par defaut, c'est-a-dire **nullptr** ;
le `->getUnderlines(...)` appelle ensuite a travers lui. Ca correspond exactement au rapport de crash :
`KERN_INVALID_ADDRESS at 0x10` est un offset depuis un `this` nul, pas une adresse hors limites aleatoire.
`GlyphArrangementArray::operator[]` (`GlyphArrangementArray.cpp:273`) protege justement ce cas ;
`lines.lines[l]` est le seul acces du fichier qui le contourne.

**Correction : les deux sites de `Error::rebuild` sont inoffensifs.**
`hi_tools/mcl_editor/code_editor/TextEditor.cpp:1099` et `:1104` -- `errorLines[0].getLength()`
et `document.getSelectionRegion(errorWord).getRectangle(0)` -- etaient listes ici comme non proteges.
Les deux sont verifies en bornes dans JUCE : `Array::operator[]` (`juce_Array.h:237`) et
`RectangleList::getRectangle` (`juce_RectangleList.h:92`) passent par `getValueWithDefault` et
renvoient un `Line<float>` / `Rectangle<float>` construit par defaut. Un `errorLines` vide donne une
`area` vide et un marqueur invisible -- cosmetique, jamais un segfault. Pas de correctif necessaire.

Hypothese de travail : une `Error` restee d'une compilation precedente garde des positions ligne/colonne dans
un document que la recompilation a depuis remplace, et `updateAfterTextChange` la reconstruit contre le
nouveau.

**Ce n'est pas l'analyseur de surete temps reel.** Le suspect evident etait
`hi_scripting/scripting/engine/JavascriptEngineParser.cpp:3341`, qui leve
`"Unsafe API call in audio-thread callback: ..."`. Il est conditionne a `strictness > SL::Unsafe` et ne
*lance* une exception qu'a `SL::Strict` (`:3327`). `JavascriptProcessor::getStrictnessLevel()`
(`hi_scripting/scripting/ScriptProcessor.cpp:919`) lit
`HiseSettings::Scripting::CallScopeWarnings`, et sur la machine de dev macOS
`~/Library/Application Support/HISE/ScriptSettings.xml` contient
`<CallScopeWarnings value="Unset"/>` -> `SL::Unset`, qui vaut `0` dans
`enum class StrictnessLevel { Unset, Unsafe, Warn, Strict }`
(`hi_scripting/scripting/api/ScriptingBaseObjects.h:277`). `0 > 1` est faux, donc le bloc ne
s'execute jamais la-bas. Sur une machine reglee sur `Strict`, il s'execute, et c'est dans cette configuration que
`hise-cli script compile` rejette les scripts qui appellent `getSliderValueAt` depuis `onNoteOn`.

**Historique.** Reproduit 4 fois le 2026-09-04 sur le build de `cfd2705fe`, a peu pres un
module sur dix pendant une serie de recompilations, en tombant a chaque fois sur un module *different*
(`midiHumanizer`, `midiPlayCh4`, `midiPlayCh18`, une fois entre `midiPlayCh11` et `midiPlayCh12`) --
chacun d'eux recompilant proprement dans une autre session. Ce n'etait donc jamais lie a un script particulier.

**Maintenant latent, sur `07b0614ee`.** `git diff cfd2705fe..HEAD -- hi_tools/mcl_editor/` est vide : les deux
dereferencements ci-dessus sont identiques a l'octet pres. Ce qui a disparu, c'est le declencheur, tres probablement `49cd3d2db`
(*report the actual required callback level in `validateEventObject`*), qui supprime une erreur de
compilation parasite -- pas d'erreur, pas de marqueur, pas de rebuild, pas de crash.

Verifie sur le build de 09:48 de `07b0614ee` : 3 passes completes sur les 25 script processors de Dread Drumz,
**75 recompilations, 0 crash**, aucun rapport de diagnostic ecrit. Puis le chemin du crash a ete teste
de front -- une vraie erreur de syntaxe injectee dans `scriptFlamCatcher.onNoteOn` via
`POST /api/set_script`. Le compilateur *renvoie* maintenant l'erreur
(`Found ';' when expecting an expression` a `scriptFlamCatcher.js:3:37`) au lieu de faire tomber le
processus ; 3 recompilations de plus avec le marqueur d'erreur actif, puis 5 autres modules recompiles par
dessus, tout a survecu.

**Corrige le 2026-09-11**, `TextDocument.cpp:1215` :

```cpp
if (isPositiveAndBelow(l, lines.size()) && !foldManager.isFolded(l))
```

`GlyphArrangementArray::size()` (`GlyphArrangementArray.cpp:17`) renvoie `lines.size()`, donc la
garde et l'indexation visent enfin le meme tableau. Un index perime saute maintenant sa ligne au lieu
d'appeler a travers un `Entry::Ptr` nul : le marqueur d'erreur perd une ligne de soulignement pendant un paint et
revient au `rebuild()` suivant, une fois le cache resynchronise.

Ca repond aussi au troisieme point ci-dessous -- avec la garde en place, le rebuild est inoffensif, donc un
marqueur perime n'a pas besoin d'etre invalide au rechargement.

- [x] Borner l'indexation sur `lines.lines` dans `getUnderlines`, plutot que de faire confiance a `getNumRows()`.
- [x] Proteger `errorLines` / `getSelectionRegion` contre un tableau vide dans `Error::rebuild` --
      abandonne : JUCE verifie deja les bornes des deux, voir plus haut.
- [x] Decider si un marqueur d'erreur perime devrait simplement etre invalide quand le document est
      recharge, au lieu d'etre reconstruit -- non, la garde bornee le couvre.

**Pas encore rebuild ni reverifie a l'execution.** Le declencheur est absent depuis `07b0614ee`, donc
le crash ne peut pas etre reproduit pour confirmer le correctif ; ce que la garde supprime, c'est l'appel
nul lui-meme. Necessite un rebuild de HISE avant que la prochaine session de dev compte dessus.

---

## NOTE 2 -- `AutoStartRestServer` ne correspond jamais a sa valeur stockee -- *open*

`hi_backend/backend/BackendRootWindow.cpp:1003` demarre le serveur REST quand le reglage est
egal a la chaine `"Yes"` :

```cpp
else if (bp->getSettingsObject().getSetting(HiseSettings::Scripting::AutoStartRestServer).toString() == "Yes")
```

mais `~/Library/Application Support/HISE/ScriptSettings.xml` le stocke sous la forme
`<AutoStartRestServer value="1"/>`. Observe sous macOS : avec ce reglage present, un lancement via
`open -a` n'ecoute rien sur le port 1900, et tous les outils runtime MCP signalent "cannot connect" face a un
HISE qui a l'air parfaitement sain a l'ecran.

Contournement -- lancer le binaire interne avec le flag de ligne de commande, qui prend l'autre branche
(`BackendProcessor::isUsingCommandLineServerMode()`) :

```bash
nohup ".../HISE.app/Contents/MacOS/HISE" start_server -port:1900 >/tmp/hise.log 2>&1 &
```

**A faire**
- [ ] Normaliser le booleen comme le sont les autres flags `"Yes"`/`"No"`, ou comparer avec
      les deux ecritures.

---

## NOTE 3 -- `GET /api/status` renvoie un `commitHash` perime -- *open*

Sur le build du 2026-09-03 19:20, dont l'arbre etait a `cfd2705fe`, `/api/status` renvoyait
`"commitHash": "e93c0c8dc96e52eba51ea5ef93bdbc483c922073"` -- date du 2026-08-10, dix commits en retard.
Le hash vient d'un header genere qui n'est pas regenere a chaque build, donc il ne peut pas servir
a savoir a partir de quel commit un HISE en cours d'execution a ete builde. Comparer plutot le mtime du binaire avec
`git log --date=iso`.

**A faire**
- [ ] Regenerer le hash comme etape de build, ou supprimer le champ plutot que de le renvoyer faux.

---

## NOTE 4 -- un synth en soft bypass fige tous les meters qui lui sont attaches -- *patched, non verifie*

Trouve sur le mixer de Dread Drumz : une voie dont le bouton BP est desactive laisse son VU-metre allume
au niveau du dernier bloc qu'elle a joue, au lieu de retomber au silence. Il reste ainsi tant que
la voie est bypassee.

**Cause.** Les cretes que lit un `MatrixPeakMeter` vivent dans `RoutableProcessor::MatrixData`, et la seule
chose qui les ecrit est `MatrixData::handleDisplayValues` (`hi_core/hi_dsp/Routing.cpp:459`),
appelee depuis le callback de rendu -- `ModulatorSynthChain.cpp:415`, `ModulatorSynth.cpp:681`. Une chaine en soft
bypass retourne avant :

```cpp
// ModulatorSynthChain::renderNextBlockWithModulators, ModulatorSynthChain.cpp:257
if (isSoftBypassed()) return;
```

Le tableau garde donc sa derniere valeur. La decroissance ne le sauve pas non plus : `UpDecayTime` /
`DownDecayTime` sont appliques dans `MatrixData::setGainValues` (`Routing.cpp:516`), qui n'est atteint
que par ce meme `handleDisplayValues`. Pas de rendu, pas de decroissance. Cote meter,
`MatrixPeakMeter::InternalComp::timerCallback` continue de tourner et de lire le meme nombre fige,
donc rien n'est faux de ce cote-la.

**Correctif.** `MatrixData::clearDisplayValues()` remet a zero `sourceGainValues` et `targetGainValues`,
et `ModulatorSynth::softBypassStateChanged` l'appelle quand le synth passe en bypass. Ce callback
tourne deja sur le sample loading thread avec les voix coupees, c'est-a-dire au meme endroit ou
l'etat de bypass lui-meme est stocke. Le debypass n'a besoin de rien : le callback de rendu recommence a ecrire.

Le meter tombe au silence d'un coup au lieu de decroitre -- il ne reste plus d'audio a partir duquel decroitre.
`ShowMaxPeak` se vide tout seul, son compteur est pilote par le propre timer du meter.

Deux choses que la premiere version faisait mal, toutes deux corrigees le 2026-09-05 :

- `clearDisplayValues` prenait un `ScopedTryReadLock` et retournait silencieusement en cas d'echec, en copiant
  `setGainValues`. C'est correct pour `setGainValues`, qui tourne a chaque bloc et a une autre
  chance au suivant ; c'est faux ici, parce que c'est la *derniere* ecriture que la matrice recoit
  avant que le processeur arrete de rendre. Un try lock rate figeait le meter pour de bon. Il prend maintenant
  le `ScopedReadLock` bloquant -- le meme lock sous lequel `setGainValues` ecrit, le write lock ne
  protegeant qu'un changement du nombre de canaux -- ce qui est permis parce que ce n'est jamais le thread audio.
- Seule la matrice du synth bypasse etait videe. `ModulatorSynthChain` saute un enfant bypasse
  *avant* `renderNextBlockWithModulators` (`ModulatorSynthChain.cpp:364`), donc tout ce qui est sous le
  bypass arrete de rendre sans jamais recevoir son propre `softBypassStateChanged`, et chaque
  `RoutableProcessor` la-dessous se fige de la meme facon. `clearDisplayValuesRecursive` parcourt maintenant
  tout le sous-arbre. Il parcourt `getChildProcessor` directement plutot que d'utiliser `Processor::Iterator`,
  dont le constructeur prend l'iterator lock : ceci tourne sur le sample loading thread, qui peut tenir
  le sample lock, et `LockHelpers` donne a ces deux-la la meme priorite, donc ils ne doivent pas etre imbriques.

  Celui-ci est uniquement cote moteur aujourd'hui. Les 32 tuiles `MatrixPeakMeter` de l'UI Dread Drumz se lient a
  `containerChN`, `gainMaster` ou un `send*Channel`, jamais a un processeur *a l'interieur* d'un container, donc le
  bypass de voie n'a jamais touche ce trou sur ce projet. Ca mordrait des qu'un meter viserait
  un effet ou un sampler sous un container bypassable.

**Pas encore verifie dans un build.** Le signalement que le bug etait toujours present venait d'un HISE builde le
2026-09-04 09:48 et d'un `Dread Drumz.vst3` builde le 2026-09-05 08:57, tous deux plus anciens que la modification du
source de 09:32. Comparer le mtime du binaire avec celui du source avant de conclure quoi que ce soit sur celui-ci.

## NOTE 5 -- un preset browser a deux colonnes ne selectionne jamais sa colonne de banque -- *patched, non verifie*

Trouve sur Dread Drumz (BUG 72) : le navigateur de kits s'ouvre avec le preset selectionne a droite et
**rien** de selectionne dans la colonne de banque a gauche, donc l'utilisateur voit quel preset est charge mais
pas a quelle banque il appartient. `NumColumns: 2` dans les donnees de la floating tile.

**Cause, deux chemins.**

*Construction.* `numColumns` vaut `3` par defaut (`PresetBrowser.h:292`). Le constructeur appelle
`showLoadedPreset()` (`PresetBrowser.cpp:586`) **avant** que `setOptions()` applique la disposition que
l'interface demande reellement. Avec trois colonnes, cette fonction calcule

```cpp
File category = f.getParentDirectory();
File bank = category.getParentDirectory();
if (numColumns == 2) bank = category;      // not taken: numColumns is still 3
bankColumn->setSelectedFile(bank, dontSendNotification);
```

donc elle cherche le repertoire *grand-parent* du preset dans une colonne qui liste ses *parents*.
`ColumnListModel::getIndexForFile` renvoie -1 et `setSelectedFile` tombe sur
`listbox->deselectAllRows()`. `setNumColumns()` n'appelait ensuite que `resized()`, donc rien ne la
selectionnait plus jamais.

*Chaque chargement suivant.* `presetChanged()` (`PresetBrowser.cpp:822`) court-circuite vers la seule colonne
des presets quand `allPresets[currentlyLoadedPreset] == newPreset`. Ce n'est pas l'exception, c'est le
chemin courant : un preset charge depuis l'exterieur du navigateur -- un hote qui restaure son etat, les boutons
precedent/suivant, un appel de script -- arrive au callback avec `currentlyLoadedPreset` pointant deja dessus.
La colonne de banque n'etait jamais touchee.

**Correctif.** Trois morceaux :

- `setNumColumns()` relance `showLoadedPreset()` quand le nombre change, pour que les colonnes soient calees
  sur la disposition desormais en vigueur. Protege pour sauter le mode une colonne, ou `rebuildAllPresets()`
  vient de re-enraciner la colonne des presets a la racine de la bibliotheque pour lister tous les presets a plat, et ou
  `showLoadedPreset()` la reduirait de nouveau a un seul dossier.
- le court-circuit de `presetChanged()` appelle le nouveau `selectParentColumnsFor(newPreset)`.
- `selectParentColumnsFor()` selectionne la colonne de banque (et, avec trois colonnes, celle de categorie)
  *sans* re-enraciner. `showLoadedPreset()` re-enracine au passage, ce qui eloignerait l'utilisateur
  de ce qu'il etait en train de parcourir -- correct quand le navigateur est en cours d'initialisation, faux a chaque
  changement de preset.

Les deux chemins ont ete deduits du source plutot qu'observes au debugger : le symptome cote plugin
correspond (colonne de banque vide au demarrage, et apres `Engine.loadUserPreset`), et reconstruire la tuile
via `setContentData` -- constructeur, donc `showLoadedPreset()` avec le mauvais nombre de colonnes --
ne la restaurait pas non plus, ce qui a oriente vers l'ordre du constructeur.

**Verifie le 2026-09-11.** Dans l'IDE HISE : la colonne de banque se selectionne correctement aussi bien quand un preset est
charge par script que quand le chargement tombe dans une autre banque, la colonne des presets se re-enracinant comme
avant. L'auteur de Dread Drumz a ensuite confirme que le plugin exporte compile et fonctionne dans REAPER.
