# Crédits et licences des assets — Skate Rush

Deuxième passe (rendu réaliste et personnage animé). Tous les assets tiers utilisés sont sous licence libre claire et sont stockés localement dans `public/assets/` (aucun CDN, aucune requête vers un tiers à l'exécution).

## Personnage 3D animé

**Uthana n'a pas pu être utilisé depuis ce chat.** Le compte `busiecho@gmail.com` n'est pas connecté ici, aucune clé API Uthana n'est disponible dans l'environnement du projet, et l'application comme l'API refusent l'accès sans clé ou session (`https://uthana.com/app` → 401 ; téléchargement/export GLB sans clé → 404). Aucun asset Uthana n'a donc été téléchargé ni intégré.

**Remplacement retenu :** Quaternius — *Animated Men Pack* (CC0 1.0), personnage `Smooth_Male_Shirt`.

| Élément | Détail |
| --- | --- |
| Auteur | Quaternius (quaternius.com) |
| Pack d'origine | Animated Men Pack (personnages low-poly riggés + 12 animations humaines) |
| Source du fichier | Hugging Face, dataset `codepawl/quaternius-glb` (licence CC0-1.0), fichier `engine/animatedmen__Smooth_Male_Shirt/animatedmen__Smooth_Male_Shirt.glb` |
| URL | https://huggingface.co/datasets/codepawl/quaternius-glb |
| Licence | **CC0 1.0 Universal** (domaine public) — https://creativecommons.org/publicdomain/zero/1.0/ |
| Fichier local | `public/assets/models/skater.glb` (1,1 Mo, 1 maillage skiné, 31 os, 12 clips, 7 960 triangles) |
| Modifications | Mise à l'échelle ×0,36 (~1,74 m), recoloration des matériaux (tee-shirt orange, manches crème, pantalon bleu marine, chaussures claires), passage en stance latérale sur la planche, compensation verticale des hanches pendant les sauts. |

### Animations utilisées (clips d'origine Quaternius)

| État de jeu | Clip joué | Détail |
| --- | --- | --- |
| Rouler / écran titre (`idle`) | `Man_Idle` | Boucle, léger balancement debout sur la planche. |
| Pousser (`push`) | `Man_Run` | Boucle jouée uniquement pendant l'appui sur W/Z, vitesse liée à la vitesse de la planche. |
| Ollie (`jump`) | `Man_Jump` | Lecture unique, calée sur la durée du saut. |
| Figure en l'air (`flip`) | `Man_RunningJump` | Lecture unique pendant kickflip / heelflip ; la planche reste séparée et tourne sur elle-même sous les pieds. |
| Grind (`grind`) | `Man_Jump` | Pose de flexion figée à 0,24 s du clip, avec inclinaison d'équilibre. |
| Chute (`bail`) | `Man_Death` | Lecture unique, le skateur tombe ; la planche part en roulé-boulé. |

Les autres clips du pack (`Man_Walk`, `Man_Standing`, `Man_Sitting`, `Man_Punch`, `Man_Clapping`, `Man_SwordSlash`, `Man_Roll`) sont présents dans le GLB mais non utilisés.

**Autres pistes évaluées sans être intégrées :** Kinemiq `free-game-animations` (CC0 1.0, dérivé de l'Universal Animation Library de Quaternius) ; Quaternius `Smooth_Male_Casual`, `Smooth_Male_LongSleeve`, `Smooth_Male_Suit` (même pack, CC0) ; dossier `Smooth_Male_Shirt` retenu pour ses chaussures et sa tenue complète. Aucun asset Mixamo (licence non libre) ni Sketchfab sans licence CC0 explicite n'a été utilisé.

## Éclairage HDRI

| Élément | Détail |
| --- | --- |
| Asset | **Buikslotermeerplein** (HDRI équirectangulaire, 1k) |
| Auteur | Greg Zaal |
| Source | Poly Haven — https://polyhaven.com/a/buikslotermeerplein |
| Licence | **CC0 1.0** — https://polyhaven.com/license |
| Fichier local | `public/assets/hdr/buikslotermeerplein_1k.hdr` (1,6 Mo) |
| Usage | Éclairage d'environnement (PMREM) et fond du ciel en qualités Moyen et Élevé, ombres et reflets PBR. |

L'HDRI `skate_park` de Poly Haven (CC0, Greg Zaal) a été examiné puis écarté : trop sombre et couvert pour le ciel de journée du jeu. Aucun autre HDRI n'est utilisé.

## Textures PBR (qualités Moyen et Élevé)

Toutes issues de **Poly Haven** (https://polyhaven.com), licence **CC0 1.0**, téléchargées en résolution 1k (JPG) via l'API officielle `https://api.polyhaven.com/files/<asset>`.

| Usage dans le jeu | Asset Poly Haven | Auteurs | Fichiers locaux (`public/assets/textures/`) |
| --- | --- | --- | --- |
| Béton : dalle du skatepark, funbox, marches | **Concrete Floor 03** — https://polyhaven.com/a/concrete_floor_03 | Rob Tuytel (traitement), Matterfield (photographie) | `concrete_floor_03_diff_1k.jpg`, `concrete_floor_03_nor_gl_1k.jpg`, `concrete_floor_03_rough_1k.jpg` |
| Bois : flancs des quarter-pipes, banks, kickers, plateforme, funbox | **Plywood** — https://polyhaven.com/a/plywood | Rob Tuytel | `plywood_diff_1k.jpg`, `plywood_nor_gl_1k.jpg`, `plywood_rough_1k.jpg` |
| Métal : arêtes/curbs du funbox (tôle diamantée) | **Metal Plate** — https://polyhaven.com/a/metal_plate | Rob Tuytel | `metal_plate_diff_1k.jpg`, `metal_plate_nor_gl_1k.jpg`, `metal_plate_rough_1k.jpg` |

Les rails et copings utilisent un matériau PBR métallique (metalness 0,92, rugosité 0,22) sans carte, éclairé par l'HDRI ; les surfaces de rampes utilisent un matériau PBR verni (clearcoat) alimenté par le map normal du béton pour les reflets.

## Géométrie, code et polices

| Élément | Source | Licence |
| --- | --- | --- |
| Skatepark (dalle, quarter-pipes, funbox, marches, rails, kickers, murs, fresque, fanions, palmiers) | Modélisé par code dans `src/world.js` (projet Skate Rush) | Code du projet |
| Planche et personnage de secours | Modélisés par code dans `src/skater.js` et `src/skaterFallback.js` | Code du projet |
| Moteur 3D | [three.js](https://threejs.org) 0.188 (dont `GLTFLoader`, `RGBELoader`, `EffectComposer`, `UnrealBloomPass`, `FXAAPass`, `OutputPass`) | MIT |
| Polices | Bungee (David Jonathan Ross) et Outfit (Smartsheet / Rodrigo Fuenzalida) via `@fontsource` | SIL Open Font License 1.1 |
| Outil de build | Vite 8 | MIT |
| Shader d'occlusion ambiante (SSAO) et d'étalonnage | Écrits pour ce projet dans `src/post.js` | Code du projet |

## Ce qui n'a pas été utilisé

- Aucun asset Sketchfab, CGTrader, TurboSquid ou Mixamo (licences non libres ou nécessitant un compte).
- Aucun modèle de prop Poly Haven (barrières, poubelles, bancs) : la scène reste entièrement construite par code pour limiter le poids et les appels de rendu.
- Aucun asset sans licence libre claire.
