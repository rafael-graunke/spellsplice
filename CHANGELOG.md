# [1.4.0](https://github.com/rafael-graunke/spellsplice/compare/v1.3.0...v1.4.0) (2026-12-03)


### Bug Fixes

* **live:** truncate card name, keep mana cost visible ([de671c5](https://github.com/rafael-graunke/spellsplice/commit/de671c5b68f1c13fd4c8e249c40ffea0c2f8a63e))
* **theme:** apply stored theme before first paint ([ba6b836](https://github.com/rafael-graunke/spellsplice/commit/ba6b836f8f37e7f66f4831944e2e9ffd6196f8e0))


### Features

* **annotations:** replace deck stack with slot-based annotations ([6f23d46](https://github.com/rafael-graunke/spellsplice/commit/6f23d4672544f1149edf5768224710930fa4f85a))
* **cards:** first-run download/prepare progress bar ([29764ce](https://github.com/rafael-graunke/spellsplice/commit/29764ce2b2d36909199878454b96a931489fa848))
* **cards:** serve timeline card data from offline bulk ([ae3ea7f](https://github.com/rafael-graunke/spellsplice/commit/ae3ea7f6b1ffea00ca5d6d8708857fb5d8fbbfd5))
* **cards:** source canonical printing from oracle-cards bulk ([0328289](https://github.com/rafael-graunke/spellsplice/commit/032828977109dcb0790ce4fd6d5abe14eb24e717))
* **overlay:** share live renderers with timeline ([08bc07b](https://github.com/rafael-graunke/spellsplice/commit/08bc07b21565d636293e8811808cf83c850ef0a6))


### Performance Improvements

* **cards:** two-store name-keyed card DB, no secondary indexes ([74efe76](https://github.com/rafael-graunke/spellsplice/commit/74efe7634534ad1d5c71c840ec69fd2e036f5c43))
* **live:** stop drag re-renders from cascading through the tree ([1da5958](https://github.com/rafael-graunke/spellsplice/commit/1da5958b3eda05f4535ecf82466dfc94b34ef2bb))
* **preview:** drive playback time via ref, not React state ([6e767b7](https://github.com/rafael-graunke/spellsplice/commit/6e767b79ad8267ecb06544f5e347ef57e39a276d))

# [1.3.0](https://github.com/rafael-graunke/spellsplice/compare/v1.2.1...v1.3.0) (2026-07-21)


### Bug Fixes

* centers life total on pro tour presets ([9c5dbae](https://github.com/rafael-graunke/spellsplice/commit/9c5dbaec3c991574e60d68e18e04881909182856))
* **save:** uses project title as filename on save ([c96fb90](https://github.com/rafael-graunke/spellsplice/commit/c96fb9073425e719eb79c74c06bea762c1f9e160))


### Features

* **live:** add annotation config to pro tour presets ([88a38bd](https://github.com/rafael-graunke/spellsplice/commit/88a38bd9c16737c45ea2570f45269df291608f27))
* **live:** add annotation overlay config ([28afa7f](https://github.com/rafael-graunke/spellsplice/commit/28afa7f334b61a319ce0e1ec7d311cb775fc90b9))
* **live:** add players section and overlay refinements ([e2b8db9](https://github.com/rafael-graunke/spellsplice/commit/e2b8db9922931d96311d22e5414ea36679589281))
* **live:** add pro-tour presets and preset fields ([2954c04](https://github.com/rafael-graunke/spellsplice/commit/2954c0496ca41acf3ca4b8809ca5e3c3e3cce74e))
* **live:** extend overlay config and add hand stack limits ([7990c21](https://github.com/rafael-graunke/spellsplice/commit/7990c219d3e4d4e41f5a7ba752a472aebba9cf1a))
* **live:** revamp overlay settings and add presets ([8749a03](https://github.com/rafael-graunke/spellsplice/commit/8749a03d1e65a819479864eac9cab29979611ecf))
* **live:** serve built-in overlay presets from public dir ([6c9ac1f](https://github.com/rafael-graunke/spellsplice/commit/6c9ac1f5c709d5d3ba03166e4ba24a3943c05325))
* **ui:** add accordion and select primitives ([1c778ff](https://github.com/rafael-graunke/spellsplice/commit/1c778ff240c3f5aed41081fcd9d7112810e6418c))

# [1.3.0-rc.1](https://github.com/rafael-graunke/spellsplice/compare/v1.2.1...v1.3.0-rc.1) (2026-07-21)


### Bug Fixes

* centers life total on pro tour presets ([9c5dbae](https://github.com/rafael-graunke/spellsplice/commit/9c5dbaec3c991574e60d68e18e04881909182856))
* **save:** uses project title as filename on save ([c96fb90](https://github.com/rafael-graunke/spellsplice/commit/c96fb9073425e719eb79c74c06bea762c1f9e160))


### Features

* **live:** add annotation config to pro tour presets ([88a38bd](https://github.com/rafael-graunke/spellsplice/commit/88a38bd9c16737c45ea2570f45269df291608f27))
* **live:** add annotation overlay config ([28afa7f](https://github.com/rafael-graunke/spellsplice/commit/28afa7f334b61a319ce0e1ec7d311cb775fc90b9))
* **live:** add players section and overlay refinements ([e2b8db9](https://github.com/rafael-graunke/spellsplice/commit/e2b8db9922931d96311d22e5414ea36679589281))
* **live:** add pro-tour presets and preset fields ([2954c04](https://github.com/rafael-graunke/spellsplice/commit/2954c0496ca41acf3ca4b8809ca5e3c3e3cce74e))
* **live:** extend overlay config and add hand stack limits ([7990c21](https://github.com/rafael-graunke/spellsplice/commit/7990c219d3e4d4e41f5a7ba752a472aebba9cf1a))
* **live:** revamp overlay settings and add presets ([8749a03](https://github.com/rafael-graunke/spellsplice/commit/8749a03d1e65a819479864eac9cab29979611ecf))
* **live:** serve built-in overlay presets from public dir ([6c9ac1f](https://github.com/rafael-graunke/spellsplice/commit/6c9ac1f5c709d5d3ba03166e4ba24a3943c05325))
* **ui:** add accordion and select primitives ([1c778ff](https://github.com/rafael-graunke/spellsplice/commit/1c778ff240c3f5aed41081fcd9d7112810e6418c))

## [1.2.1](https://github.com/rafael-graunke/spellsplice/compare/v1.2.0...v1.2.1) (2026-07-17)


### Bug Fixes

* build ([3a271e3](https://github.com/rafael-graunke/spellsplice/commit/3a271e32ef3480829a72d3a7d701aa625faff66f))

# [1.2.0](https://github.com/rafael-graunke/spellsplice/compare/v1.1.0...v1.2.0) (2026-07-17)


### Bug Fixes

* **relay:** bind to 127.0.0.1 only ([7dc2e54](https://github.com/rafael-graunke/spellsplice/commit/7dc2e54b6322a73b5fd1199f43008df151e86c84))


### Features

* **live-mode:** guard websocket against mixed content and bad URLs ([027645f](https://github.com/rafael-graunke/spellsplice/commit/027645f00f244f1639782ff6ad986be7899d89b5))

# [1.2.0-rc.1](https://github.com/rafael-graunke/spellsplice/compare/v1.1.0...v1.2.0-rc.1) (2026-07-17)


### Bug Fixes

* **relay:** bind to 127.0.0.1 only ([7dc2e54](https://github.com/rafael-graunke/spellsplice/commit/7dc2e54b6322a73b5fd1199f43008df151e86c84))


### Features

* **live-mode:** guard websocket against mixed content and bad URLs ([027645f](https://github.com/rafael-graunke/spellsplice/commit/027645f00f244f1639782ff6ad986be7899d89b5))

# [1.1.0](https://github.com/rafael-graunke/spellsplice/compare/v1.0.0...v1.1.0) (2026-07-17)


### Bug Fixes

* **cards:** render split-layout card art correctly ([d8d29b1](https://github.com/rafael-graunke/spellsplice/commit/d8d29b19cc741fc8f3b84ec5c3c7afebc25ae6ac))
* drops art-card from indexedDB ([55857aa](https://github.com/rafael-graunke/spellsplice/commit/55857aac1ed0fe25710dc4a87d50c08f6d15b845))
* **live-mode:** include sideboard cards in library ([1d2df7f](https://github.com/rafael-graunke/spellsplice/commit/1d2df7fb29d3640623ed95d75f65b12c6bb63c55))
* **overlay:** style card strip placeholder like DraggableCard ([8935192](https://github.com/rafael-graunke/spellsplice/commit/89351922c255d6743c32aea87a3c40b69910e6a2))


### Features

* **live-mode:** add annotation editing and collapse ([3dcc2aa](https://github.com/rafael-graunke/spellsplice/commit/3dcc2aa3cf35faf8fd4a4b7a084b23341d25ad48))
* **live-mode:** add configurable card display duration ([ad41d42](https://github.com/rafael-graunke/spellsplice/commit/ad41d425ba657c59323036d1ead06e67fb8c4cd4))
* **live-mode:** add downloadable websocket relay script ([10821da](https://github.com/rafael-graunke/spellsplice/commit/10821da23a00351b2629f54beb2a7392ad26815d))
* **live-mode:** add generic annotation system for graveyard/top deck ([84a6ea2](https://github.com/rafael-graunke/spellsplice/commit/84a6ea27f20fa1c8212b7e4cd4dd94b9823947e5))
* **live-mode:** add live overlay mode entry and welcome screen ([f77ce48](https://github.com/rafael-graunke/spellsplice/commit/f77ce48e4dc3ba32dfb56b2545037ab7bf962ac9))
* **live-mode:** add player control panel with graveyard/top-deck slots ([d980a7c](https://github.com/rafael-graunke/spellsplice/commit/d980a7ce72d28a3202fb4f99eaed614096326d0b))
* **live-mode:** add reset-match control between games ([b0a0c15](https://github.com/rafael-graunke/spellsplice/commit/b0a0c15da66603319d837e4294080eacf68628f4))
* **live-mode:** add SVG template overlay system ([89e5b3d](https://github.com/rafael-graunke/spellsplice/commit/89e5b3d505be6c69191205f55dcff227625185ef))
* **live-mode:** animate annotation cards ([3152949](https://github.com/rafael-graunke/spellsplice/commit/315294968b4ba15277e725ba80362b894a40c461))
* **live-mode:** animate card face flip with 3D rotation ([f10d60b](https://github.com/rafael-graunke/spellsplice/commit/f10d60b28e039a685aec21b8d2c31be8e51f9242))
* **live-mode:** animate overlay cards, configurable card display ([e14844e](https://github.com/rafael-graunke/spellsplice/commit/e14844e3d956b98cbb2ea9151d4646490ac569e5))
* **live-mode:** auto-load default overlay template ([204d5a6](https://github.com/rafael-graunke/spellsplice/commit/204d5a6edb058e4a91031396ae9b0721d699057a))
* **live-mode:** gradient border for two-color card chips ([d0231d2](https://github.com/rafael-graunke/spellsplice/commit/d0231d245c9fcdd9ff0376369b19a1279b968bd6))
* **live-mode:** nest Scoreboard and Card Strip under Overlay Appearance ([5a24fc3](https://github.com/rafael-graunke/spellsplice/commit/5a24fc3d6299ba436a70e05fd5a01223f568801d))
* **live-mode:** preload deck card images for instant overlay render ([de80ad4](https://github.com/rafael-graunke/spellsplice/commit/de80ad488fdc1aeb4edca44d4652ecffa29beec5))
* **live-mode:** seed default overlay template on first run ([b2019e5](https://github.com/rafael-graunke/spellsplice/commit/b2019e599d0032eca3f5abdfcd540d637d38b392))
* **live-mode:** slide display card out before in on swap ([22d56aa](https://github.com/rafael-graunke/spellsplice/commit/22d56aaf61d288b6562aafeb06783ef798345911))
* **live-mode:** split Card Display into Play and Display drops ([64ee6b0](https://github.com/rafael-graunke/spellsplice/commit/64ee6b0783d8983b7b9f82cb9ffaccc667762e68))
* **live-mode:** sync card flip state and add card DB refresh ([c52b4de](https://github.com/rafael-graunke/spellsplice/commit/c52b4ded04d13a4d77f0c5733a838e4ed2207a55))
* **live-mode:** sync hand state to overlay over websocket ([30479bb](https://github.com/rafael-graunke/spellsplice/commit/30479bb108b9b543dfd7dead7f98ce839129fbe8))
* **overlay:** add ?fps=1 rAF frame-rate meter ([27a79bd](https://github.com/rafael-graunke/spellsplice/commit/27a79bdfec54a3ee35e482e4a993f72082a830af))


### Performance Improvements

* **card-cache:** load card images lazily on render ([7ba005c](https://github.com/rafael-graunke/spellsplice/commit/7ba005c693cef0365846d2eb8a744f62ac65ba38))

# [1.1.0-rc.1](https://github.com/rafael-graunke/spellsplice/compare/v1.0.0...v1.1.0-rc.1) (2026-07-17)


### Bug Fixes

* **cards:** render split-layout card art correctly ([d8d29b1](https://github.com/rafael-graunke/spellsplice/commit/d8d29b19cc741fc8f3b84ec5c3c7afebc25ae6ac))
* drops art-card from indexedDB ([55857aa](https://github.com/rafael-graunke/spellsplice/commit/55857aac1ed0fe25710dc4a87d50c08f6d15b845))
* **live-mode:** include sideboard cards in library ([1d2df7f](https://github.com/rafael-graunke/spellsplice/commit/1d2df7fb29d3640623ed95d75f65b12c6bb63c55))
* **overlay:** style card strip placeholder like DraggableCard ([8935192](https://github.com/rafael-graunke/spellsplice/commit/89351922c255d6743c32aea87a3c40b69910e6a2))


### Features

* **live-mode:** add annotation editing and collapse ([3dcc2aa](https://github.com/rafael-graunke/spellsplice/commit/3dcc2aa3cf35faf8fd4a4b7a084b23341d25ad48))
* **live-mode:** add configurable card display duration ([ad41d42](https://github.com/rafael-graunke/spellsplice/commit/ad41d425ba657c59323036d1ead06e67fb8c4cd4))
* **live-mode:** add downloadable websocket relay script ([10821da](https://github.com/rafael-graunke/spellsplice/commit/10821da23a00351b2629f54beb2a7392ad26815d))
* **live-mode:** add generic annotation system for graveyard/top deck ([84a6ea2](https://github.com/rafael-graunke/spellsplice/commit/84a6ea27f20fa1c8212b7e4cd4dd94b9823947e5))
* **live-mode:** add live overlay mode entry and welcome screen ([f77ce48](https://github.com/rafael-graunke/spellsplice/commit/f77ce48e4dc3ba32dfb56b2545037ab7bf962ac9))
* **live-mode:** add player control panel with graveyard/top-deck slots ([d980a7c](https://github.com/rafael-graunke/spellsplice/commit/d980a7ce72d28a3202fb4f99eaed614096326d0b))
* **live-mode:** add reset-match control between games ([b0a0c15](https://github.com/rafael-graunke/spellsplice/commit/b0a0c15da66603319d837e4294080eacf68628f4))
* **live-mode:** add SVG template overlay system ([89e5b3d](https://github.com/rafael-graunke/spellsplice/commit/89e5b3d505be6c69191205f55dcff227625185ef))
* **live-mode:** animate annotation cards ([3152949](https://github.com/rafael-graunke/spellsplice/commit/315294968b4ba15277e725ba80362b894a40c461))
* **live-mode:** animate card face flip with 3D rotation ([f10d60b](https://github.com/rafael-graunke/spellsplice/commit/f10d60b28e039a685aec21b8d2c31be8e51f9242))
* **live-mode:** animate overlay cards, configurable card display ([e14844e](https://github.com/rafael-graunke/spellsplice/commit/e14844e3d956b98cbb2ea9151d4646490ac569e5))
* **live-mode:** auto-load default overlay template ([204d5a6](https://github.com/rafael-graunke/spellsplice/commit/204d5a6edb058e4a91031396ae9b0721d699057a))
* **live-mode:** gradient border for two-color card chips ([d0231d2](https://github.com/rafael-graunke/spellsplice/commit/d0231d245c9fcdd9ff0376369b19a1279b968bd6))
* **live-mode:** nest Scoreboard and Card Strip under Overlay Appearance ([5a24fc3](https://github.com/rafael-graunke/spellsplice/commit/5a24fc3d6299ba436a70e05fd5a01223f568801d))
* **live-mode:** preload deck card images for instant overlay render ([de80ad4](https://github.com/rafael-graunke/spellsplice/commit/de80ad488fdc1aeb4edca44d4652ecffa29beec5))
* **live-mode:** seed default overlay template on first run ([b2019e5](https://github.com/rafael-graunke/spellsplice/commit/b2019e599d0032eca3f5abdfcd540d637d38b392))
* **live-mode:** slide display card out before in on swap ([22d56aa](https://github.com/rafael-graunke/spellsplice/commit/22d56aaf61d288b6562aafeb06783ef798345911))
* **live-mode:** split Card Display into Play and Display drops ([64ee6b0](https://github.com/rafael-graunke/spellsplice/commit/64ee6b0783d8983b7b9f82cb9ffaccc667762e68))
* **live-mode:** sync card flip state and add card DB refresh ([c52b4de](https://github.com/rafael-graunke/spellsplice/commit/c52b4ded04d13a4d77f0c5733a838e4ed2207a55))
* **live-mode:** sync hand state to overlay over websocket ([30479bb](https://github.com/rafael-graunke/spellsplice/commit/30479bb108b9b543dfd7dead7f98ce839129fbe8))
* **overlay:** add ?fps=1 rAF frame-rate meter ([27a79bd](https://github.com/rafael-graunke/spellsplice/commit/27a79bdfec54a3ee35e482e4a993f72082a830af))


### Performance Improvements

* **card-cache:** load card images lazily on render ([7ba005c](https://github.com/rafael-graunke/spellsplice/commit/7ba005c693cef0365846d2eb8a744f62ac65ba38))

# [1.0.0](https://github.com/rafael-graunke/spellsplice/compare/v0.9.0...v1.0.0) (2026-06-30)


* docs!: mark v1 as released ([0aafb98](https://github.com/rafael-graunke/spellsplice/commit/0aafb98be3610d768b30b4591039750e5452a90b))


### BREAKING CHANGES

* triggers 1.0.0 release cut. v1 feature set is
  complete — video export, project files, decklist import, NLE,
  cards-in-hand overlay, settings dialog.

# [1.0.0-rc.1](https://github.com/rafael-graunke/spellsplice/compare/v0.9.0...v1.0.0-rc.1) (2026-06-30)


* docs!: mark v1 as released ([0aafb98](https://github.com/rafael-graunke/spellsplice/commit/0aafb98be3610d768b30b4591039750e5452a90b))


### BREAKING CHANGES

* triggers 1.0.0 release cut. v1 feature set is
  complete — video export, project files, decklist import, NLE,
  cards-in-hand overlay, settings dialog.

# [0.9.0](https://github.com/rafael-graunke/spellsplice/compare/v0.8.0...v0.9.0) (2026-06-30)


### Bug Fixes

* **export:** fix animation frame duplication and broken exit animations ([9ad7165](https://github.com/rafael-graunke/spellsplice/commit/9ad7165cbc2c0341e2a6fd96f58d340d2d1c01a9))
* **export:** include HIDE_UI/SHOW_UI in overlay animation guard ([48f3565](https://github.com/rafael-graunke/spellsplice/commit/48f3565b11d7d5207c69c46b16e7e36c90d1c575))
* **export:** pass overlayStartHidden to video export pipeline ([82619e5](https://github.com/rafael-graunke/spellsplice/commit/82619e591c57228ed337801b4b55d4557df6eea8))
* **inspector:** restore autofocus on event creation from command palette ([cb380d3](https://github.com/rafael-graunke/spellsplice/commit/cb380d3b0d080bf7263a7bd1c748a472616edb73))
* **nle:** enable cross-player event drag ([001e782](https://github.com/rafael-graunke/spellsplice/commit/001e7820777e3de728ef2856f6eb5d361a85d2c8))
* **nle:** fix cross-group drag companion placement ([7de38c7](https://github.com/rafael-graunke/spellsplice/commit/7de38c76c56bc4fdba3435ea9e3b67e71b4494b0))
* **nle:** fix multi-select, delete, copy, undo bugs and remove dead code ([36cf6fe](https://github.com/rafael-graunke/spellsplice/commit/36cf6fe79d96e72894798f36daf7ba5a25c5fea2))
* **nle:** persist clips/overrides, clamp drags, fix audio sync on seek ([83ba9f2](https://github.com/rafael-graunke/spellsplice/commit/83ba9f2f3fd2e01caa4e80efb9e1f25ce4890d05))
* **nle:** require mouse movement before activating event drag ([8e9dabc](https://github.com/rafael-graunke/spellsplice/commit/8e9dabc5018e60707290bb44d4ab8f1ac6b6432c))
* **nle:** resolve inspector using wrong player after cross-player drag ([85377af](https://github.com/rafael-graunke/spellsplice/commit/85377af54d4dd5e57ab10cc931e132776fddf48b))
* **renders:** tune crop constants and hand stack bottom margin ([26b29c7](https://github.com/rafael-graunke/spellsplice/commit/26b29c74b2de44d6b2c2be9a751929bf46776f33))
* **timeline:** add horizontal edge scroll and fix time delta during scroll ([572493e](https://github.com/rafael-graunke/spellsplice/commit/572493eecfa329487394c0201fb69ab8014765a5))
* **timeline:** replace background-attachment:local with scroll-synced backgroundPositionY ([b76a23c](https://github.com/rafael-graunke/spellsplice/commit/b76a23cc5a24ab4273445f53f3ddc8fe71e9e4b1))


### Features

* add error boundary with crash screen and issue report link ([fff3fbe](https://github.com/rafael-graunke/spellsplice/commit/fff3fbe2e4c9146c1f088c59d8820187c7e0546b))
* **appbar:** show app version in top bar ([fc1c411](https://github.com/rafael-graunke/spellsplice/commit/fc1c411f3c69ea36602a8b2e33a8643a77448299))
* **inspector:** autofocus, Escape blur, life defaults, combobox fix ([2f1fcd8](https://github.com/rafael-graunke/spellsplice/commit/2f1fcd80dad4a93eb2f4ff2a6866e03f87b8ea7f))
* **inspector:** overhaul edition picker with virtual list + preview ([9899fa2](https://github.com/rafael-graunke/spellsplice/commit/9899fa237c59333886054ba61d8dea1934ded205))
* NLE export pipeline and player settings section ([e1ae0fa](https://github.com/rafael-graunke/spellsplice/commit/e1ae0fa191ffcdbd29ed9fdf1a1a4e5a239e5049))
* **nle:** add clip delete, undo/redo, and fix playback on delete ([636fa52](https://github.com/rafael-graunke/spellsplice/commit/636fa5226daae19cff433e8f9ae3c4957258a8d7))
* **nle:** add delete track context menu option ([e223494](https://github.com/rafael-graunke/spellsplice/commit/e2234940cb869f232429bb0482662fec66a9c91a))
* **nle:** add NLE timeline foundation with decoupled scroll/zoom ([31fd0d3](https://github.com/rafael-graunke/spellsplice/commit/31fd0d3a9379e51273770f71f3a0dcf3f51e7d7f))
* **nle:** add NLECursor playhead and arrow key seeking ([6418952](https://github.com/rafael-graunke/spellsplice/commit/6418952d26c157b022205aefceb7e6cd5fdce542))
* **nle:** add NLECursor playhead to track area ([368938c](https://github.com/rafael-graunke/spellsplice/commit/368938c7cd1e07dc71cee69bbaacf62acd703158))
* **nle:** add NLEEvent with cross-track drag for event tracks ([62bd3b7](https://github.com/rafael-graunke/spellsplice/commit/62bd3b77d9e62fc619b634fdc376108bdfe10be5))
* **nle:** add target player selection via TAB and track group click ([b7008e6](https://github.com/rafael-graunke/spellsplice/commit/b7008e65a3b4ac6af228d92e2da7a4fa6e98d1ee))
* **nle:** auto-layer event creation, persist config to autosave ([2620f1d](https://github.com/rafael-graunke/spellsplice/commit/2620f1d27897075a22bdcb16a532cca5340a426c))
* **nle:** give target track full event-panel width on focus ([b5f8f61](https://github.com/rafael-graunke/spellsplice/commit/b5f8f611e65b9dd37455228392d05273756bf319))
* **nle:** implement track mute, hide, and block controls ([65adda7](https://github.com/rafael-graunke/spellsplice/commit/65adda72a6a308c9950c669ae6424f55a761e821))
* **nle:** render waveforms and frame thumbnails on clips ([076c436](https://github.com/rafael-graunke/spellsplice/commit/076c43630f708f88c4d61341d9ce161b660de6fb))
* **nle:** replace Timeline with NLETimeline ([1f08fdd](https://github.com/rafael-graunke/spellsplice/commit/1f08fddc29e22072dc270f8bca12e52439481049))
* **nle:** wire zoom slider and split track groups into resizable panels ([f9ce498](https://github.com/rafael-graunke/spellsplice/commit/f9ce498e9e43400a603f4f16ab45642ff1c4d45a))
* **overlay:** add HIDE_UI, SHOW_UI, RESET events; unify hand state ([4955167](https://github.com/rafael-graunke/spellsplice/commit/4955167ce09821401b16858d9144586e67d91b01))
* **preview:** add hover volume slider ([260dcff](https://github.com/rafael-graunke/spellsplice/commit/260dcffd06c31017c6b82f01103ac8553d8bd2a6))
* **renders:** add anti-aliased pill clip for modern frame strips ([d087002](https://github.com/rafael-graunke/spellsplice/commit/d087002520228e1e87de2e82015ba75ac3a20f29))
* **renders:** animate display-card and deck-stack overlays ([6741da3](https://github.com/rafael-graunke/spellsplice/commit/6741da39a905794b03a042ae293181ebf84d79a6))
* **renders:** animate hand stack entries and exits ([e0a89e0](https://github.com/rafael-graunke/spellsplice/commit/e0a89e07c65403c509ac195df1f03fc733c6632b))
* **renders:** per-card strip height from crop dimensions ([4d8b38c](https://github.com/rafael-graunke/spellsplice/commit/4d8b38c3ccca19c3eaae5776d26c6b52a4084122))
* **settings:** add settings dialog with overlay-start-hidden option ([764f2dc](https://github.com/rafael-graunke/spellsplice/commit/764f2dcf8d4a78c9e3fd81079803c905107fe0a9))
* source management, NLE view modes, and session persistence ([920813b](https://github.com/rafael-graunke/spellsplice/commit/920813be591ab1041f41eae377de165c6585d985))
* **sources:** offline detection and relink on project open ([76cd7bc](https://github.com/rafael-graunke/spellsplice/commit/76cd7bc926d6ec34468a80baf937bb8a7401e3a1))
* **timeline:** add 'Create event' context menu item, platform-aware shortcuts ([2780041](https://github.com/rafael-graunke/spellsplice/commit/2780041ada4ec54bbbd94d89a6d77180466be0e9))
* **timeline:** add delta-based undo/redo with Ctrl+Z ([bd3bc4d](https://github.com/rafael-graunke/spellsplice/commit/bd3bc4d821e6650ffc78088a22349c6a9e43bf0d))
* **timeline:** add edge-scroll, dynamic lanes, and fix ghost sizing ([3f51e85](https://github.com/rafael-graunke/spellsplice/commit/3f51e85b0105c1f19cb36b6b0b20dc98b03b7cb2))
* **timeline:** add WIN event and UX polish ([5c897db](https://github.com/rafael-graunke/spellsplice/commit/5c897dbdf6251e94a1a151d2617f6d690a690033))
* **timeline:** copy/paste events, keyboard delete, fix context menu deselect ([d5fc5fc](https://github.com/rafael-graunke/spellsplice/commit/d5fc5fc590f4652cc19b2bdc93707b53c8ca2719))


### Performance Improvements

* **nle:** debounce waveform canvas redraw on zoom ([1b4a2bb](https://github.com/rafael-graunke/spellsplice/commit/1b4a2bb9018f3bf6b916f6b58cfd79ba27953b4a))
* **timeline:** memoize component tree to eliminate cascade re-renders ([7755a34](https://github.com/rafael-graunke/spellsplice/commit/7755a348b46100465c345839311ed05b92dc0959))

# [0.9.0-rc.2](https://github.com/rafael-graunke/spellsplice/compare/v0.9.0-rc.1...v0.9.0-rc.2) (2026-06-30)


### Bug Fixes

* **export:** include HIDE_UI/SHOW_UI in overlay animation guard ([48f3565](https://github.com/rafael-graunke/spellsplice/commit/48f3565b11d7d5207c69c46b16e7e36c90d1c575))
* **export:** pass overlayStartHidden to video export pipeline ([82619e5](https://github.com/rafael-graunke/spellsplice/commit/82619e591c57228ed337801b4b55d4557df6eea8))


### Features

* **nle:** auto-layer event creation, persist config to autosave ([2620f1d](https://github.com/rafael-graunke/spellsplice/commit/2620f1d27897075a22bdcb16a532cca5340a426c))

# [0.9.0-rc.1](https://github.com/rafael-graunke/spellsplice/compare/v0.8.0...v0.9.0-rc.1) (2026-06-30)


### Bug Fixes

* **export:** fix animation frame duplication and broken exit animations ([9ad7165](https://github.com/rafael-graunke/spellsplice/commit/9ad7165cbc2c0341e2a6fd96f58d340d2d1c01a9))
* **inspector:** restore autofocus on event creation from command palette ([cb380d3](https://github.com/rafael-graunke/spellsplice/commit/cb380d3b0d080bf7263a7bd1c748a472616edb73))
* **nle:** enable cross-player event drag ([001e782](https://github.com/rafael-graunke/spellsplice/commit/001e7820777e3de728ef2856f6eb5d361a85d2c8))
* **nle:** fix cross-group drag companion placement ([7de38c7](https://github.com/rafael-graunke/spellsplice/commit/7de38c76c56bc4fdba3435ea9e3b67e71b4494b0))
* **nle:** fix multi-select, delete, copy, undo bugs and remove dead code ([36cf6fe](https://github.com/rafael-graunke/spellsplice/commit/36cf6fe79d96e72894798f36daf7ba5a25c5fea2))
* **nle:** persist clips/overrides, clamp drags, fix audio sync on seek ([83ba9f2](https://github.com/rafael-graunke/spellsplice/commit/83ba9f2f3fd2e01caa4e80efb9e1f25ce4890d05))
* **nle:** require mouse movement before activating event drag ([8e9dabc](https://github.com/rafael-graunke/spellsplice/commit/8e9dabc5018e60707290bb44d4ab8f1ac6b6432c))
* **nle:** resolve inspector using wrong player after cross-player drag ([85377af](https://github.com/rafael-graunke/spellsplice/commit/85377af54d4dd5e57ab10cc931e132776fddf48b))
* **renders:** tune crop constants and hand stack bottom margin ([26b29c7](https://github.com/rafael-graunke/spellsplice/commit/26b29c74b2de44d6b2c2be9a751929bf46776f33))
* **timeline:** add horizontal edge scroll and fix time delta during scroll ([572493e](https://github.com/rafael-graunke/spellsplice/commit/572493eecfa329487394c0201fb69ab8014765a5))
* **timeline:** replace background-attachment:local with scroll-synced backgroundPositionY ([b76a23c](https://github.com/rafael-graunke/spellsplice/commit/b76a23cc5a24ab4273445f53f3ddc8fe71e9e4b1))


### Features

* add error boundary with crash screen and issue report link ([fff3fbe](https://github.com/rafael-graunke/spellsplice/commit/fff3fbe2e4c9146c1f088c59d8820187c7e0546b))
* **appbar:** show app version in top bar ([fc1c411](https://github.com/rafael-graunke/spellsplice/commit/fc1c411f3c69ea36602a8b2e33a8643a77448299))
* **inspector:** autofocus, Escape blur, life defaults, combobox fix ([2f1fcd8](https://github.com/rafael-graunke/spellsplice/commit/2f1fcd80dad4a93eb2f4ff2a6866e03f87b8ea7f))
* **inspector:** overhaul edition picker with virtual list + preview ([9899fa2](https://github.com/rafael-graunke/spellsplice/commit/9899fa237c59333886054ba61d8dea1934ded205))
* NLE export pipeline and player settings section ([e1ae0fa](https://github.com/rafael-graunke/spellsplice/commit/e1ae0fa191ffcdbd29ed9fdf1a1a4e5a239e5049))
* **nle:** add clip delete, undo/redo, and fix playback on delete ([636fa52](https://github.com/rafael-graunke/spellsplice/commit/636fa5226daae19cff433e8f9ae3c4957258a8d7))
* **nle:** add delete track context menu option ([e223494](https://github.com/rafael-graunke/spellsplice/commit/e2234940cb869f232429bb0482662fec66a9c91a))
* **nle:** add NLE timeline foundation with decoupled scroll/zoom ([31fd0d3](https://github.com/rafael-graunke/spellsplice/commit/31fd0d3a9379e51273770f71f3a0dcf3f51e7d7f))
* **nle:** add NLECursor playhead and arrow key seeking ([6418952](https://github.com/rafael-graunke/spellsplice/commit/6418952d26c157b022205aefceb7e6cd5fdce542))
* **nle:** add NLECursor playhead to track area ([368938c](https://github.com/rafael-graunke/spellsplice/commit/368938c7cd1e07dc71cee69bbaacf62acd703158))
* **nle:** add NLEEvent with cross-track drag for event tracks ([62bd3b7](https://github.com/rafael-graunke/spellsplice/commit/62bd3b77d9e62fc619b634fdc376108bdfe10be5))
* **nle:** add target player selection via TAB and track group click ([b7008e6](https://github.com/rafael-graunke/spellsplice/commit/b7008e65a3b4ac6af228d92e2da7a4fa6e98d1ee))
* **nle:** give target track full event-panel width on focus ([b5f8f61](https://github.com/rafael-graunke/spellsplice/commit/b5f8f611e65b9dd37455228392d05273756bf319))
* **nle:** implement track mute, hide, and block controls ([65adda7](https://github.com/rafael-graunke/spellsplice/commit/65adda72a6a308c9950c669ae6424f55a761e821))
* **nle:** render waveforms and frame thumbnails on clips ([076c436](https://github.com/rafael-graunke/spellsplice/commit/076c43630f708f88c4d61341d9ce161b660de6fb))
* **nle:** replace Timeline with NLETimeline ([1f08fdd](https://github.com/rafael-graunke/spellsplice/commit/1f08fddc29e22072dc270f8bca12e52439481049))
* **nle:** wire zoom slider and split track groups into resizable panels ([f9ce498](https://github.com/rafael-graunke/spellsplice/commit/f9ce498e9e43400a603f4f16ab45642ff1c4d45a))
* **overlay:** add HIDE_UI, SHOW_UI, RESET events; unify hand state ([4955167](https://github.com/rafael-graunke/spellsplice/commit/4955167ce09821401b16858d9144586e67d91b01))
* **preview:** add hover volume slider ([260dcff](https://github.com/rafael-graunke/spellsplice/commit/260dcffd06c31017c6b82f01103ac8553d8bd2a6))
* **renders:** add anti-aliased pill clip for modern frame strips ([d087002](https://github.com/rafael-graunke/spellsplice/commit/d087002520228e1e87de2e82015ba75ac3a20f29))
* **renders:** animate display-card and deck-stack overlays ([6741da3](https://github.com/rafael-graunke/spellsplice/commit/6741da39a905794b03a042ae293181ebf84d79a6))
* **renders:** animate hand stack entries and exits ([e0a89e0](https://github.com/rafael-graunke/spellsplice/commit/e0a89e07c65403c509ac195df1f03fc733c6632b))
* **renders:** per-card strip height from crop dimensions ([4d8b38c](https://github.com/rafael-graunke/spellsplice/commit/4d8b38c3ccca19c3eaae5776d26c6b52a4084122))
* **settings:** add settings dialog with overlay-start-hidden option ([764f2dc](https://github.com/rafael-graunke/spellsplice/commit/764f2dcf8d4a78c9e3fd81079803c905107fe0a9))
* source management, NLE view modes, and session persistence ([920813b](https://github.com/rafael-graunke/spellsplice/commit/920813be591ab1041f41eae377de165c6585d985))
* **sources:** offline detection and relink on project open ([76cd7bc](https://github.com/rafael-graunke/spellsplice/commit/76cd7bc926d6ec34468a80baf937bb8a7401e3a1))
* **timeline:** add 'Create event' context menu item, platform-aware shortcuts ([2780041](https://github.com/rafael-graunke/spellsplice/commit/2780041ada4ec54bbbd94d89a6d77180466be0e9))
* **timeline:** add delta-based undo/redo with Ctrl+Z ([bd3bc4d](https://github.com/rafael-graunke/spellsplice/commit/bd3bc4d821e6650ffc78088a22349c6a9e43bf0d))
* **timeline:** add edge-scroll, dynamic lanes, and fix ghost sizing ([3f51e85](https://github.com/rafael-graunke/spellsplice/commit/3f51e85b0105c1f19cb36b6b0b20dc98b03b7cb2))
* **timeline:** add WIN event and UX polish ([5c897db](https://github.com/rafael-graunke/spellsplice/commit/5c897dbdf6251e94a1a151d2617f6d690a690033))
* **timeline:** copy/paste events, keyboard delete, fix context menu deselect ([d5fc5fc](https://github.com/rafael-graunke/spellsplice/commit/d5fc5fc590f4652cc19b2bdc93707b53c8ca2719))


### Performance Improvements

* **nle:** debounce waveform canvas redraw on zoom ([1b4a2bb](https://github.com/rafael-graunke/spellsplice/commit/1b4a2bb9018f3bf6b916f6b58cfd79ba27953b4a))
* **timeline:** memoize component tree to eliminate cascade re-renders ([7755a34](https://github.com/rafael-graunke/spellsplice/commit/7755a348b46100465c345839311ed05b92dc0959))

# [0.8.0](https://github.com/rafael-graunke/spellsplice/compare/v0.7.0...v0.8.0) (2026-05-05)


### Features

* **inspector:** add dnd-kit drag-to-reorder for card lists ([461ff16](https://github.com/rafael-graunke/spellsplice/commit/461ff16c537e4d3b540157c9ca875dd06106326d))
* **renders:** add deck stack overlay and fix paused-frame image refresh ([2dbd2c1](https://github.com/rafael-graunke/spellsplice/commit/2dbd2c1a1add8b9f69ec1e2a8eb7b259c0db74ed))
* **state:** implement STACK_DECK replace semantics with pre-population ([f3f121d](https://github.com/rafael-graunke/spellsplice/commit/f3f121db86db178fe19ebbdbd2750b4067656b33))

# [0.8.0-rc.1](https://github.com/rafael-graunke/spellsplice/compare/v0.7.0...v0.8.0-rc.1) (2026-05-05)


### Features

* **inspector:** add dnd-kit drag-to-reorder for card lists ([461ff16](https://github.com/rafael-graunke/spellsplice/commit/461ff16c537e4d3b540157c9ca875dd06106326d))
* **renders:** add deck stack overlay and fix paused-frame image refresh ([2dbd2c1](https://github.com/rafael-graunke/spellsplice/commit/2dbd2c1a1add8b9f69ec1e2a8eb7b259c0db74ed))
* **state:** implement STACK_DECK replace semantics with pre-population ([f3f121d](https://github.com/rafael-graunke/spellsplice/commit/f3f121db86db178fe19ebbdbd2750b4067656b33))

# [0.7.0](https://github.com/rafael-graunke/spellsplice/compare/v0.6.0...v0.7.0) (2026-05-03)


### Bug Fixes

* **assets:** move static SVGs into public/assets/ ([3635d32](https://github.com/rafael-graunke/spellsplice/commit/3635d3231109c0430fac2736ee81d7eed1b21230))
* **export:** add Opus audio to WebM export ([e8f96fd](https://github.com/rafael-graunke/spellsplice/commit/e8f96fd6ec6647b6a2a55dcc670fb70aca781e7b))
* **export:** replace decoder.flush() with reset() to fix Windows hang ([2b19e62](https://github.com/rafael-graunke/spellsplice/commit/2b19e62be0f3510c73d98aaf2191862c3b81e124))
* **export:** use AVCC format for AVC encoder output ([f86a26f](https://github.com/rafael-graunke/spellsplice/commit/f86a26f373788ff0f146faae6c948cf2c40911fb))
* **export:** use H.264 High L4.2 for codec detection ([c751ed4](https://github.com/rafael-graunke/spellsplice/commit/c751ed4ddc0c552595667083ec3eaa5cf18ec490))
* **export:** use realtime latency mode to prevent encoder stall ([bb3d529](https://github.com/rafael-graunke/spellsplice/commit/bb3d52988da706ea0f5cee102a6a7cd8fc94f2fd))
* **timeline,inspector:** sticky ruler, cursor fixes, card/hand UX ([b4fccd7](https://github.com/rafael-graunke/spellsplice/commit/b4fccd7b67e8f109c86c98df29646d894f2915e1))
* **timeline:** clip cursor overflow to prevent phantom scrollbar ([bb565a3](https://github.com/rafael-graunke/spellsplice/commit/bb565a371541a53f3fa54e23bf0f95425d02df5d))
* **timeline:** time seek bugged ([4f630ac](https://github.com/rafael-graunke/spellsplice/commit/4f630ac755120f1ec19d20313284c8b3eaeb5e65))


### Features

* adds decklist import and user info editing ([de96727](https://github.com/rafael-graunke/spellsplice/commit/de9672724f55e1735e6ed898a233396806582d5f))
* **export:** add in-browser video export with overlay baking ([3b64064](https://github.com/rafael-graunke/spellsplice/commit/3b640646024b8ffc0d9c04500e149b8ff6b1ae78))
* **export:** WIP in-browser video export with overlay baking ([74dbf51](https://github.com/rafael-graunke/spellsplice/commit/74dbf5139136de2bb45b00fd1f4585424338163b))
* **export:** WIP replace ffmpeg with mp4-muxer + mp4box audio passthrough ([ebe34c9](https://github.com/rafael-graunke/spellsplice/commit/ebe34c973038f19361d36140c431c1e0a1b1cad6))


### Performance Improvements

* **export:** raise bitrate to 20 Mbps, keyframe interval to 10s ([ddbd3e4](https://github.com/rafael-graunke/spellsplice/commit/ddbd3e43ba018471fe5de25ebd34dc0573ad4f13))
* **preview:** switch to WebGL compositor + requestVideoFrameCallback ([e2edb82](https://github.com/rafael-graunke/spellsplice/commit/e2edb82c09f3256b76f7f63781e77efa2f2e7264))
* **timeline:** drive cursor via rAF + imperative ref ([166f72e](https://github.com/rafael-graunke/spellsplice/commit/166f72eeecb585f12e6545143d5e6ad2315396c3))

# [0.7.0-rc.2](https://github.com/rafael-graunke/spellsplice/compare/v0.7.0-rc.1...v0.7.0-rc.2) (2026-05-03)


### Bug Fixes

* **assets:** move static SVGs into public/assets/ ([3635d32](https://github.com/rafael-graunke/spellsplice/commit/3635d3231109c0430fac2736ee81d7eed1b21230))
* **export:** replace decoder.flush() with reset() to fix Windows hang ([2b19e62](https://github.com/rafael-graunke/spellsplice/commit/2b19e62be0f3510c73d98aaf2191862c3b81e124))
* **export:** use AVCC format for AVC encoder output ([f86a26f](https://github.com/rafael-graunke/spellsplice/commit/f86a26f373788ff0f146faae6c948cf2c40911fb))
* **export:** use H.264 High L4.2 for codec detection ([c751ed4](https://github.com/rafael-graunke/spellsplice/commit/c751ed4ddc0c552595667083ec3eaa5cf18ec490))
* **export:** use realtime latency mode to prevent encoder stall ([bb3d529](https://github.com/rafael-graunke/spellsplice/commit/bb3d52988da706ea0f5cee102a6a7cd8fc94f2fd))


### Performance Improvements

* **export:** raise bitrate to 20 Mbps, keyframe interval to 10s ([ddbd3e4](https://github.com/rafael-graunke/spellsplice/commit/ddbd3e43ba018471fe5de25ebd34dc0573ad4f13))

# [0.7.0-rc.1](https://github.com/rafael-graunke/spellsplice/compare/v0.6.0...v0.7.0-rc.1) (2026-05-01)


### Bug Fixes

* **export:** add Opus audio to WebM export ([e8f96fd](https://github.com/rafael-graunke/spellsplice/commit/e8f96fd6ec6647b6a2a55dcc670fb70aca781e7b))
* **timeline,inspector:** sticky ruler, cursor fixes, card/hand UX ([b4fccd7](https://github.com/rafael-graunke/spellsplice/commit/b4fccd7b67e8f109c86c98df29646d894f2915e1))
* **timeline:** clip cursor overflow to prevent phantom scrollbar ([bb565a3](https://github.com/rafael-graunke/spellsplice/commit/bb565a371541a53f3fa54e23bf0f95425d02df5d))
* **timeline:** time seek bugged ([4f630ac](https://github.com/rafael-graunke/spellsplice/commit/4f630ac755120f1ec19d20313284c8b3eaeb5e65))


### Features

* adds decklist import and user info editing ([de96727](https://github.com/rafael-graunke/spellsplice/commit/de9672724f55e1735e6ed898a233396806582d5f))
* **export:** add in-browser video export with overlay baking ([3b64064](https://github.com/rafael-graunke/spellsplice/commit/3b640646024b8ffc0d9c04500e149b8ff6b1ae78))
* **export:** WIP in-browser video export with overlay baking ([74dbf51](https://github.com/rafael-graunke/spellsplice/commit/74dbf5139136de2bb45b00fd1f4585424338163b))
* **export:** WIP replace ffmpeg with mp4-muxer + mp4box audio passthrough ([ebe34c9](https://github.com/rafael-graunke/spellsplice/commit/ebe34c973038f19361d36140c431c1e0a1b1cad6))


### Performance Improvements

* **preview:** switch to WebGL compositor + requestVideoFrameCallback ([e2edb82](https://github.com/rafael-graunke/spellsplice/commit/e2edb82c09f3256b76f7f63781e77efa2f2e7264))
* **timeline:** drive cursor via rAF + imperative ref ([166f72e](https://github.com/rafael-graunke/spellsplice/commit/166f72eeecb585f12e6545143d5e6ad2315396c3))

# [0.6.0](https://github.com/rafael-graunke/spellsplice/compare/v0.5.3...v0.6.0) (2026-04-26)


### Features

* **caching:** persist players and card cache to localStorage ([d224da7](https://github.com/rafael-graunke/spellsplice/commit/d224da7d77f02e68484f6671a800e3735c1ebd0e))

## [0.5.3](https://github.com/rafael-graunke/spellsplice/compare/v0.5.2...v0.5.3) (2026-04-24)


### Bug Fixes

* **caching:** save all cache to project file ([a38c485](https://github.com/rafael-graunke/spellsplice/commit/a38c485c3163b62938f203c7a67ae4f8d1dcca62))

## [0.5.2](https://github.com/rafael-graunke/spellsplice/compare/v0.5.1...v0.5.2) (2026-04-23)


### Bug Fixes

* **preview:** player boxes placement ([552679e](https://github.com/rafael-graunke/spellsplice/commit/552679eeba47ae29bca181b66e14cf545ed63e5d))

## [0.5.1](https://github.com/rafael-graunke/spellsplice/compare/v0.5.0...v0.5.1) (2026-04-23)


### Bug Fixes

* **preview:** fix flip card ([8ed35b2](https://github.com/rafael-graunke/spellsplice/commit/8ed35b2c1caf5776d4b7f8497f500df2cfb05565))

# [0.5.0](https://github.com/rafael-graunke/spellsplice/compare/v0.4.0...v0.5.0) (2026-04-22)


### Features

* added project export ([4568303](https://github.com/rafael-graunke/spellsplice/commit/456830303b43ac8748b5fc27a32dad337c6e1380))

# [0.4.0](https://github.com/rafael-graunke/spellsplice/compare/v0.3.0...v0.4.0) (2026-04-22)


### Bug Fixes

* **inspector:** added missing type prompt ([74450e1](https://github.com/rafael-graunke/spellsplice/commit/74450e17903a504396171d1d0e0caa951da0c7d7))
* **inspector:** amount field ([6c2df8d](https://github.com/rafael-graunke/spellsplice/commit/6c2df8df1660ba6dc8343f7e43ff8bd22fe72c9f))


### Features

* **inspector:** changes inspector style; adds printing selection ([589a632](https://github.com/rafael-graunke/spellsplice/commit/589a632914ca37d224f70b0c0dfa11cea047d9fa))

# [0.3.0](https://github.com/rafael-graunke/spellsplice/compare/v0.2.0...v0.3.0) (2026-04-21)


### Features

* **preview:** add card reveal icon ([7025d02](https://github.com/rafael-graunke/spellsplice/commit/7025d025252925d2ffcbd01935f213cca106fe63))

# [0.2.0](https://github.com/rafael-graunke/spellsplice/compare/v0.1.0...v0.2.0) (2026-04-21)


### Features

* **preview:** added cards in hand display ([34d500a](https://github.com/rafael-graunke/spellsplice/commit/34d500aaf2397263081146a2b2a9856178246f3b))

# [0.1.0](https://github.com/rafael-graunke/spellsplice/compare/v0.0.0...v0.1.0) (2026-04-21)


### Features

* **preview:** add card display render ([29d2670](https://github.com/rafael-graunke/spellsplice/commit/29d2670e8a19090a7bb5b1a20205d1c8e9a1868d))
