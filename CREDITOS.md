# Cold Steel: créditos

De onde veio cada coisa do jogo e com que licença. Conferido em 23, 24 e 25/12/2026.

## Mapa
- Modelos e texturas do cenário: [Poly Haven](https://polyhaven.com), licença CC0. Os principais estão em `ferramentas/baixa_polyhaven.py`; os que entraram depois, na tabela abaixo. O saco de cimento (`cement_bag`) ganhou outro rótulo (`arte/saco.py`).
- Casas, ruas, passarela, contêineres, vagões e barracas: feitos para o jogo (`arte/mapa_vila.py`, `arte/pecas.py`).
- Céu: [kloofendal_48d_partly_cloudy_puresky](https://polyhaven.com/a/kloofendal_48d_partly_cloudy_puresky), do [Poly Haven](https://polyhaven.com), licença CC0. Girado, sem o disco do sol e com névoa posta por nós (`arte/ceu.py`).
- Tralha da rua, frutas, vasos e móveis largados: modelos do Poly Haven, licença CC0, simplificados e juntados num só (`arte/entulho.py`, `arte/entulho_atlas.py`):

| Autor | Modelos |
|---|---|
| Alexander Shulha | `bananas` |
| Amal Kumar | `planter_pot_clay` |
| Benny Weimer | `television_02` |
| Georgii Gorbunov | `portable_welding_cart` |
| Greg Zaal (fotos) e Jenelle van Heerden (modelo) | `namaqualand_stones_01` |
| James Ray Cock | `bleach_bottle`, `multi_cleaner_bottle`, `potted_plant_04`, `wooden_bucket_02` |
| Kirill Sannikov | `sofa_02` |
| Kuutti Siitonen | `wicker_basket_01` |
| Oliver Harries | `food_apple_01`, `food_avocado_01`, `food_lime_01`, `food_pomegranate_01` |
| Pacific Penguin | `plastic_crate_03` |
| PierreB3D | `plastic_crate_01` |
| Rahul Chaudhary | `plastic_bottle_gallon` |
| Raven van de Werken | `small_oil_can_01` |
| Rico Cilliers | `dry_branches_medium_01` |
| Ulan Cabanilla | `metal_stool_02`, `small_lpg_tank` |

- Na mesma tralha, também do Poly Haven e já na lista de `ferramentas/baixa_polyhaven.py`: `can_rusted`, `cigarette_pack`, `spray_paint_bottles`, `cardboard_box_01`, `rusted_wheel_rim_01` e `wooden_crate_01`.
- Terra e tijolo que aparecem no desgaste do cenário: texturas `dirt_floor` e `large_red_bricks`, do Poly Haven, CC0.
- Folhas, manchas, riscos, asfalto e papelão: [ambientCG](https://ambientcg.com), licença CC0:
  - folhas no chão: `ScatteredLeaves001`, `ScatteredLeaves003` e `ScatteredLeaves007`;
  - folhas das árvores: `LeafSet024`;
  - escorridos nas paredes: `Leaking003`, `Leaking006` e `Leaking008`;
  - remendo de asfalto: `AsphaltDamage001`;
  - riscos de parede: `GraffitiSet001`;
  - papelão rasgado: `CardboardSet001`.
- Placas, cartazes, pichações, grafites e mural: feitos para o jogo (`arte/cartazes.py`), com as letras da seção Letras. Os comércios e eventos são inventados.
- Casas da borda, árvores, palmeiras, bananeiras, telhas, feira, varais, antenas, fios e paisagem ao fundo: feitos para o jogo (`arte/detalhes.py`, `arte/folhagem.py`, `arte/fundo.py`).

## Personagens
- Ferro, Laje, Trilho, Oficina, Sombra e Brasa: modelos gerados no [Tripo](https://www.tripo3d.ai) (plano Pro) a partir de imagens feitas para o jogo. São pessoas inventadas.
- Pele dos rostos e braços nus: feitos para o jogo a partir das peles e do corpo do [MakeHuman / MPFB](https://static.makehumancommunity.org/mpfb.html), da equipe MakeHuman (Data Collection AB e outros), liberados em [CC0](https://creativecommons.org/publicdomain/zero/1.0/). Modificados (`arte/roupa/rosto.py`, `braco_nu.py`, `braco_vista.py`).
- Animações: [Universal Animation Library](https://opengameart.org/content/universal-animation-library), de Quaternius, CC0.
- Luvas e mangas em primeira pessoa: feitas para o jogo sobre a mão e o braço do [MakeHuman / MPFB](https://static.makehumancommunity.org/mpfb.html), CC0 (`arte/luva_*.py`, `arte/manga_*.py`).
- Balaclava, lenço e óculos dos personagens prontos: feitos para o jogo (`arte/equip.py`). O resto do equipamento está em "Farda e equipamento", logo abaixo.

### Farda e equipamento
Peças soltas, encaixadas em cada corpo, simplificadas, assadas em duas imagens comuns e pintadas de novo para o jogo (`arte/roupa/`).
- Camisas, camiseta e calça: feitas para o jogo. O molde foi traçado sobre o corpo do [MakeHuman / MPFB](https://static.makehumancommunity.org/mpfb.html) (CC0) e o caimento saiu de uma simulação de pano própria (`arte/roupa/molde.py`, `simula.py`).
- Coletes, bolsas, cinto, capacetes, fone e joelheira: "military_character_kit_1.1 FBX (CC0)" e "Clothing_And_Character_Kit 1.0 FBX (CC0)", de britdawgmasterfunk, no Sketchfab: https://sketchfab.com/3d-models/2d01eba3031f4db48eea8cdcc504b366 e https://sketchfab.com/3d-models/77da31c1350343f9ae2f9ef4cb228b8a. O autor declara CC0; a página marca [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), por isso o nome fica aqui. Modificados.
- Bota: "Magnum Elite Spider 8.0 boots Photogrammetry", de Nick G. Gizelis: https://sketchfab.com/3d-models/7193384f38024ffd839f0198d9c9d705, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Modificada (simplificada, sem marcas, cor refeita).
- Tatuagens, recortadas e pintadas na pele: antebraço do Laje, "Saint George Slaying the Dragon", gravura de Albrecht Dürer, acervo do Metropolitan Museum of Art, [CC0](https://creativecommons.org/publicdomain/zero/1.0/): https://commons.wikimedia.org/wiki/File:Saint_George_Slaying_the_Dragon_MET_DP816412.jpg ; antebraço da Brasa, "Filicinae", de Ernst Haeckel (Kunstformen der Natur), domínio público: https://commons.wikimedia.org/wiki/File:Haeckel_Filicinae.jpg

## Armas
Modelos gerados no [Tripo](https://www.tripo3d.ai) (plano Pro) a partir das fotos abaixo, que foram recortadas, retocadas ou usadas de base para outra imagem. A foto da SCAR é de uma SCAR-L, alterada. Os modelos que nasceram de foto CC BY-SA (marcadas na tabela) seguem a mesma licença da foto. Nenhum autor ou órgão citado aprova ou participa do jogo.

| Arma | Foto | Autor | Licença |
|---|---|---|---|
| Glock 17 (esquerda) | [foto](https://commons.wikimedia.org/wiki/File:GLOCK_17_Gen_4_Pistol_MOD_45160305.jpg) | Steve Dock | [OGL v1.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/1/) |
| Glock 17 (direita) | [foto](https://commons.wikimedia.org/wiki/File:Glock_17_MOD_45154998.jpg) | Andrew Linnett | [OGL v1.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/1/) |
| P90 (esquerda) | [foto](https://commons.wikimedia.org/wiki/File:FN_P90_Submachine_Gun_Left_Side.jpg) | FN Herstal | [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/) |
| P90 (direita) | [foto](https://commons.wikimedia.org/wiki/File:FN_P90_Standard_Submachine_Gun_Right_Side.jpg) | FN Herstal | [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/) |
| MP5 | [foto](https://commons.wikimedia.org/wiki/File:Heckler_%26_Koch_MP5-1.jpg) | Samuli Silvennoinen (versão de Hic et nunc) | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) |
| AWP | [foto](https://commons.wikimedia.org/wiki/File:GIGN64_Domenjod_160622.jpg) | Domenjod | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| UMP45 | [foto](https://commons.wikimedia.org/wiki/File:HKUMP45.JPG) | Asams10 | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) |
| AK-47 | [foto](https://commons.wikimedia.org/wiki/File:AK-47_type_II_Part_DM-ST-89-01131.jpg) | Cpl. D.A. Haynes, US DoD | Domínio público |
| M4A1 e M16 | [foto](https://commons.wikimedia.org/wiki/File:Coltm4a1.jpeg) | Jackolmos | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) |
| Desert Eagle | [foto](https://commons.wikimedia.org/wiki/File:Desert-Eagle-p1030134.jpg) | Rama | [CC BY-SA 2.0 fr](https://creativecommons.org/licenses/by-sa/2.0/fr/) |
| Uzi | [foto](https://commons.wikimedia.org/wiki/File:UZI_Submachine_Gun_%287414624230%29.jpg) | US Air Force | Domínio público |
| SCAR-H | [foto](https://commons.wikimedia.org/wiki/File:FN_SCAR-L_noBG.png) | Mitch Barrie | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| Minigun M134 | [foto](https://commons.wikimedia.org/wiki/File:Karabin_maszynowy_M134_Minigun_na_MSPO_2021.jpg) | Narodowe Centrum Badań i Rozwoju | [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) |
| Faca | [foto](https://commons.wikimedia.org/wiki/File:KA-BAR.jpg) | Nicolas von Kospoth | Domínio público |
| Katana | [foto](https://commons.wikimedia.org/wiki/File:Katana,_sword_%28AM_1934.316-2%29.jpg) | Auckland Museum | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Machado | [foto](https://commons.wikimedia.org/wiki/File:Old_axe_%2851880836631%29.jpg) | Joost J. Bakker IJmuiden | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) |
| Facão | [foto](https://commons.wikimedia.org/wiki/File:Machete_-_Flickr_-_The_Central_Intelligence_Agency.jpg) | CIA | Domínio público |
| Martelo | [foto](https://commons.wikimedia.org/wiki/File:Framing_hammer.jpg) | Luigi Zanasi | [CC BY-SA 2.0 ca](https://creativecommons.org/licenses/by-sa/2.0/ca/) |
| Taco de golfe | [foto](https://commons.wikimedia.org/wiki/File:Junior_left-handed_golf_clubs_%281%29.jpg) | Dave Tanchak (versão de Andrzej 22) | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) |
| Luvas de boxe | [foto](https://commons.wikimedia.org/wiki/File:Boxhanskar.jpg) | Stina Hedvall (Flygvapenmuseum) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |

Contém informação do setor público licenciada sob a Open Government Licence v1.0 (fotos da Glock, Ministério da Defesa do Reino Unido).

Modelos prontos, todos CC0:

| Arma | Autor | Página |
|---|---|---|
| Revólver .38 | LonesomeDucky | [detective-special-revolver](https://opengameart.org/content/detective-special-revolver) |
| Bazuca (RPG-7) | Lucian Pavel | [low-poly-rpg7](https://opengameart.org/content/low-poly-rpg7) |
| Barrett (KSR-29) | taradavies | [sniper-rifle-ksr-29](https://opengameart.org/content/sniper-rifle-ksr-29) |
| Granadas | locarem | [high-poly-grenades](https://opengameart.org/content/high-poly-grenades-flashbang-frag-grenade-smoke-grenade-no-textures) |
| Kar98 e parte dos itens | Poly Haven | [polyhaven.com](https://polyhaven.com) |

## Imagens
- Artes da tela de carregamento: feitas para o jogo no ChatGPT.
- Oficina do Arsenal: céu `machine_shop_03` e objetos da bancada, [Poly Haven](https://polyhaven.com), CC0.

## Feitos para o jogo
Silenciador, compensador, ponto vermelho, holográfica, bicicleta, skate, seringa, placa, comida, bebida, ícones e texturas de efeito.
Mira reflex nova (`arte/reflex.py`), cartucho da Kar98 (`arte/bala.py`), pintura, desgaste e gravações das armas (`arte/arma_*.py`), estampas, trama dos tecidos, riscos e madeira (`ferramentas/estampas.py`, `ferramentas/riscos.py`), poças, manchas do chão e cor de filme (`ferramentas/mascaras.py`, `ferramentas/filme.py`).

## Sons (OpenGameArt, todos CC0)
- Tiros: [The Free Firearm Sound Library](https://opengameart.org/content/the-free-firearm-sound-library).
- Recarga: SpringySpringo ([gun-reload-sounds](https://opengameart.org/content/gun-reload-sounds)) e BMacZero ([gun-reload-sound-effects](https://opengameart.org/content/gun-reload-sound-effects)).
- Passos: qubodup, das gravações de Fantozzi ([fantozzis-footsteps](https://opengameart.org/content/fantozzis-footsteps-grasssand-stone)) e Thimras ([metal-footsteps-on-concrete](https://opengameart.org/content/metal-footsteps-on-concrete)).
- Dor: EZduzziteh ([hurt-sound-effects](https://opengameart.org/content/hurt-sound-effects)).
- Caixa, porta, pouso e explosão: yd ([platformer-sounds](https://opengameart.org/content/platformer-sounds-terminal-interaction-door-shots-bang-and-footsteps)).
- Ambiente, rolagem da bicicleta e do skate, batidas de bala e avisos da tela: gerados para o jogo (`arte/sons_*.py`).

## Letras
[Barlow Condensed](https://fonts.google.com/specimen/Barlow+Condensed) e [Saira Stencil One](https://fonts.google.com/specimen/Saira+Stencil+One), licença SIL Open Font 1.1.

Usadas só para pintar placas, cartazes, grafites e papéis em imagem. Os arquivos das fontes não vão no jogo. Todas do [Google Fonts](https://fonts.google.com).

Licença SIL Open Font 1.1:

| Fonte | Autor |
|---|---|
| [Alfa Slab One](https://fonts.google.com/specimen/Alfa+Slab+One) | JM Sole |
| [Anton](https://fonts.google.com/specimen/Anton) | Vernon Adams |
| [Bangers](https://fonts.google.com/specimen/Bangers) | Vernon Adams |
| [Bungee](https://fonts.google.com/specimen/Bungee) | David Jonathan Ross |
| [Chango](https://fonts.google.com/specimen/Chango) | Fontstage |
| [Knewave](https://fonts.google.com/specimen/Knewave) | Tyler Finck |
| [Lobster](https://fonts.google.com/specimen/Lobster) | Impallari Type |
| [Old Standard TT](https://fonts.google.com/specimen/Old+Standard+TT) | Alexey Kryukov |
| [Oleo Script](https://fonts.google.com/specimen/Oleo+Script) | Soytutype |
| [Pacifico](https://fonts.google.com/specimen/Pacifico) | Vernon Adams |
| [Righteous](https://fonts.google.com/specimen/Righteous) | Astigmatic |
| [Rye](https://fonts.google.com/specimen/Rye) | Nicole Fally (Sorkin Type) |
| [Shrikhand](https://fonts.google.com/specimen/Shrikhand) | Jonny Pinhorn |
| [Staatliches](https://fonts.google.com/specimen/Staatliches) | Brian LaRossa e Erica Carras |
| [Stardos Stencil](https://fonts.google.com/specimen/Stardos+Stencil) | Vernon Adams |

Licença Apache 2.0: [Permanent Marker](https://fonts.google.com/specimen/Permanent+Marker), de Font Diner.

## Programas
- [Godot](https://godotengine.org) 4.8, licença MIT.
- [godot-rust](https://github.com/godot-rust/gdext), licença MPL 2.0.
- Física: Jolt, licença MIT, dentro do Godot.
Usados para calcular a luz do mapa. Não vão no jogo.
- [Open Image Denoise](https://www.openimagedenoise.org) 2.5.1, licença Apache 2.0.
- [xatlas](https://github.com/jpcy/xatlas), pelo pacote de Python [xatlas](https://github.com/mworchel/xatlas-python) 0.0.11, de Markus Worchel, licença MIT.
