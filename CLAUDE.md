# AGENTS.md - Depot des modules HISE

## REGLES ABSOLUES

**PAS DE TIRETS CADRATINS. PAS DE GUILLEMETS TYPOGRAPHIQUES. AUCUN CARACTERE NON-ASCII. JAMAIS.** Toute sortie texte - code, commentaires, documentation, chaines, messages de commit - doit etre en ASCII strict. Utiliser des tirets simples (-), des guillemets droits et trois points (...). Cette regle n'est pas negociable et s'applique a tous les fichiers de ce depot sans exception.

## Vue d'ensemble du projet

HISE (Hart Instruments Sampling Engine) est un framework audio C++17 multiplateforme construit sur JUCE pour creer des instruments virtuels (plugins VST/AU/AAX et applications standalone). Ce depot contient la couche des modules coeur (`hi_core`, `hi_backend`, `hi_scripting`, `hi_dsp_library`, etc.).

## Systeme de build

HISE utilise **Projucer** (l'outil de projet de JUCE) pour generer les projets IDE a partir des fichiers `.jucer`. Il n'y a pas de build CMake au niveau du projet.

**IMPORTANT : ne jamais tenter de builder HISE soi-meme sous macOS ou Windows. C'est toujours le mainteneur (Christoph) qui build.**

**Exception - Linux :** sous Linux, builder HISE est autorise. Utiliser le makefile genere par Projucer :
`cd projects/standalone/Builds/LinuxMakefile && make CONFIG=<Debug|Release|DebugWithFaust|ReleaseWithFaust> -j16`

**Git :** ce checkout est un fork personnel de HISE (`origin` = `Matt-Dub/HISE`), pas le depot de Christoph. Les operations Git sur le fork sont autorisees : commit, merge, pull et push sur la branche de dev personnelle `custom-develop` et sur toute branche d'`origin`. Ce qui reste interdit, c'est tout ce qui vise `upstream` (`christophhart/HISE`) -- ne jamais y pousser, et ne jamais reecrire un historique publie. Christoph gere tous les commits sur le depot upstream.

### Configurations de build

| Config | Usage | Defines cles |
|--------|-------|--------------|
| Debug | Developpement | Debug standard |
| Release | Production (avec LTO) | Optimise |
| CI | Builds CI + tests unitaires | `HI_RUN_UNIT_TESTS=1`, `HISE_CI=1` |
| Minimal Build | Debug sans les modules optionnels | Sans Faust/Loris/rLottie/RTNeural |

Les builds sont faits a la main par le mainteneur avec les projets IDE generes par Projucer (Visual Studio / Xcode). Les tests unitaires sont lances par le mainteneur dans le debugger apres chaque iteration de fonctionnalite. Ne jamais tenter de builder ou de lancer les tests soi-meme, sauf le build sous Linux (voir plus haut).

## Cibles de build (Backend vs Frontend vs DLL)

HISE a trois cibles de build avec des configurations de preprocesseur mutuellement exclusives :

| Cible de build | `USE_BACKEND` | `USE_FRONTEND` | `HI_EXPORT_AS_PROJECT_DLL` |
|----------------|---------------|----------------|---------------------------|
| **IDE HISE** | 1 | 0 | 0 |
| **Plugin exporte** | 0 | 1 | 0 |
| **DLL de projet** | 0 | 0 | 1 |

- **Backend** (`BackendProcessor`, module `hi_backend`) : IDE complet avec editeurs, console, outils d'export, API REST
- **Frontend** (`FrontendProcessor`, module `hi_frontend`) : plugins exportes avec presets embarques, empreinte minimale
- **DLL de projet** : code DSP C++ personnalise charge par l'IDE HISE a l'execution ; a l'export, ce code est integre directement dans le binaire du plugin

Le code specifique a l'IDE (editeurs, sortie de debug, outils de dev) doit etre protege par `#if USE_BACKEND` pour eviter d'alourdir le binaire et le cout a l'execution dans les plugins exportes. Voir `guidelines/development/build-configurations.md` pour le detail complet.

## Style de code

### Langage et framework

- **C++17** avec le framework JUCE
- **Unity builds** : chaque module a un header de premier niveau (ex. `hi_core.h`) et un ou plusieurs fichiers `.cpp` qui font `#include` de tous les fichiers source. Les gros modules utilisent plusieurs unites de traduction (ex. `hi_scripting_02.cpp`) pour eviter que le compilateur manque de memoire, ou pour isoler du code tiers incompatible avec les unity builds (ex. `hi_loris_12.cpp`). Ne PAS ajouter de fichiers `.cpp` individuels aux systemes de build -- ajouter des directives `#include` dans le `.cpp` unity du module.
- Tout le code vit dans le namespace `hise` avec `using namespace juce;`

### Conventions de nommage

| Element | Convention | Exemples |
|---------|-----------|----------|
| Classes/Structs | PascalCase | `MainController`, `RestServer` |
| Methodes/Fonctions | camelCase | `setupUIUpdater()`, `handleRequest()` |
| Variables membres | camelCase, sans prefixe | `sampleRate`, `blockSize` |
| Constantes | kPascalCase | `kSampleRate`, `kBlockSize` |
| Macros/Defines | ALL_CAPS | `HI_RUN_UNIT_TESTS`, `SIGNAL_COLOUR` |
| Parametres template | Majuscule unique ou PascalCase | `T`, `NV`, `NumVoices` |
| Identifiants (JUCE) | `DECLARE_ID(camelCase)` | `DECLARE_ID(moduleId)` |

### Formatage

Style de code JUCE par defaut avec des modifications propres a HISE :
- **Tabulations** pour l'indentation (pas d'espaces)
- **Style d'accolades Allman/break** (accolade ouvrante sur sa propre ligne)
- Longueur de ligne max **120 caracteres**
- Pas de prefixe sur les variables membres (`m_`, `_`, etc.)

### Includes

- Ne jamais mettre de code de test dans les headers (l'enregistrement statique provoque des tests executes en double)
- Les fichiers de test sont des `.cpp` inclus sous des gardes `#if HI_RUN_UNIT_TESTS` dans les fichiers unity build
- Les headers de module incluent les headers des autres modules et tous les headers internes

### Gestion des erreurs et memoire

- `jassert(condition)` pour les assertions de debug ; `jassertfalse` pour une assertion de debug inconditionnelle
- `req->fail(statusCode, "msg")` pour les erreurs de l'API REST
- `if (auto x = ...)` pour les patterns RAII de lock/garde avec `operator bool()`
- `std::unique_ptr<T>` ou `ScopedPointer<T>` pour les objets possedes
- `ReferenceCountedObjectPtr<T>` pour les objets JUCE a comptage de references
- Toujours ajouter `JUCE_DECLARE_NON_COPYABLE_WITH_LEAK_DETECTOR(ClassName)` aux classes de composants

### Threading

HISE utilise une architecture audio sans lock. Le `MainController::KillStateHandler` coordonne les operations inter-threads sures en suspendant le traitement audio (coupure des voix, sortie de silence) plutot qu'en bloquant. Utiliser `killVoicesAndCall()` pour toute operation qui modifie des donnees accessibles depuis le thread audio. Ne jamais bloquer le thread audio -- pas de locks, pas d'allocations, pas d'I/O. Voir `guidelines/development/threading-system.md` pour le detail complet, y compris la priorite des locks, `SimpleReadWriteLock` et `AudioThreadGuard`.

### Commentaires et documentation

```cpp
/** Doxygen-style for classes and public methods */
// Inline comments for implementation details
```

La documentation des tests utilise un format en trois parties :
```cpp
/** Setup: [test configuration]
 *  Scenario: [what happens]
 *  Expected: [verified behavior]
 */
```

### Conventions du code UI

- Polices : `GLOBAL_FONT()`, `GLOBAL_BOLD_FONT()`
- Couleurs : `Colour(SIGNAL_COLOUR)` (accent), `HISE_OK_COLOUR`, `HISE_WARNING_COLOUR`, `HISE_ERROR_COLOUR`
- Fond : `Colour(0xFF333333)`, texte : `Colours::white.withAlpha(0.8f)`
- Padding standard : 4px ; entre elements : 8px
- Utiliser `GlobalHiseLookAndFeel` pour le style ; le sous-classer pour des surcharges personnalisees

## Principes d'architecture

1. **Se renseigner avant d'agir** -- comprendre le code existant et le "pourquoi" architectural avant de proposer des changements
2. **Etendre les patterns existants** plutot qu'inventer de nouvelles abstractions
3. **Ne pas sur-concevoir** -- commencer par des correctifs minimaux et cibles
4. **Separer la verification de la logique de l'implementation** -- comprendre, verifier la conception, puis implementer
5. **Verifier les changements de bout en bout** -- surveiller les casts inutiles, les contournements, les violations de patterns
6. **Commenter les ecarts** -- expliquer pourquoi, quand, et en quoi c'est sur quand on s'ecarte des patterns
7. **Remettre en question les propositions** -- ne pas supposer que les suggestions sont optimales ; exprimer ses reserves explicitement

## Repertoires cles

| Repertoire | Role |
|-----------|------|
| `hi_core/` | Coeur : MainController, base DSP, buffers d'evenements |
| `hi_backend/` | IDE backend, serveur API REST, outils IA (`USE_BACKEND` uniquement) |
| `hi_scripting/` | Moteur HISEScript, ScriptNode, API JavaScript |
| `hi_dsp_library/` | Noeuds DSP, filtres, effets, tests unitaires |
| `hi_streaming/` | Streaming audio, time stretching |
| `hi_tools/` | Utilitaires : markdown, CSS, donnees binaires |
| `hi_frontend/` | Runtime des plugins exportes (`USE_FRONTEND` uniquement) |
| `hi_snex/` | Compilateur JIT SNEX |
| `guidelines/` | Docs de developpement orientees IA (style, API, architecture) |
| `tools/auto_build/` | Scripts CI, automatisation du build |

## Developpement de l'API REST

Pour travailler sur l'API REST (`hi_backend/backend/ai_tools/`) :

1. Ajouter la route a l'enum `ApiRoute` dans `RestHelpers.h`
2. Ajouter les metadonnees dans `getRouteMetadata()` de `RestHelpers.cpp` (dans l'ordre de l'enum)
3. Declarer le handler dans `RestHelpers.h`, l'implementer dans `RestHelpers.cpp`
4. Ajouter le case du switch dans `onAsyncRequest()` de `BackendProcessor.cpp`
5. Ajouter un test unitaire dans `ServerUnitTests.cpp` (verifie automatiquement par `verifyAllEndpointsTested()`)

## Pour aller plus loin

Guides detailles dans `guidelines/` : `development/build-configurations.md` (architecture backend/frontend/DLL), `development/threading-system.md` (systeme de threading), `development/cpp-architecture.md` (architecture), `development/unit-testing.md` (patterns de test), `development/voice-setter-system.md` (UIUpdater/protection des voix), `style/cpp-ui.md` (conventions UI), `style/hisescript.md` (bizarreries de HISEScript), `api/rest-api.md` (spec complete de l'API REST), `api/rest-api-development.md` (ajout d'endpoints).

SilverBullet : Projects/HISE Fork/
