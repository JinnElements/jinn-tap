## [2.1.2](https://github.com/JinnElements/jinn-tap/compare/v2.1.1...v2.1.2) (2026-12-26)


### Bug Fixes

* keep the space alone between two inline elements on import ([5474ac0](https://github.com/JinnElements/jinn-tap/commit/5474ac0626b6ac9459697864d8d9dee524dbfa9f))
* update tiptap to 3.35.3 ([7bd2e3b](https://github.com/JinnElements/jinn-tap/commit/7bd2e3b18a100505f15f346532124ad26bba1ffc))

## [2.1.1](https://github.com/JinnElements/jinn-tap/compare/v2.1.0...v2.1.1) (2026-07-31)


### Bug Fixes

* table menu styling ([076e1ad](https://github.com/JinnElements/jinn-tap/commit/076e1ad24d62b91e776f2324eb93ad3335fb1e85))

# [2.1.0](https://github.com/JinnElements/jinn-tap/compare/v2.0.1...v2.1.0) (2026-07-31)


### Bug Fixes

* "clear formatting" operation did nothing unless some text was selected. Now it selects the parent element the cursor is in. ([e96f869](https://github.com/JinnElements/jinn-tap/commit/e96f869fcdc120bb9c17bda17866052a1cd55e7c))


### Features

* docbook 5 support ([a17d787](https://github.com/JinnElements/jinn-tap/commit/a17d7872a9a9e3b6d1c17a0383baea10705e0d9b))
* **docbook:** footnote support ([8c8681b](https://github.com/JinnElements/jinn-tap/commit/8c8681ba6c5de5b5436749b1a1eb90f845c662df))

## [2.0.1](https://github.com/JinnElements/jinn-tap/compare/v2.0.0...v2.0.1) (2026-07-29)


### Bug Fixes

* include the license text in the published package ([d4ed3c5](https://github.com/JinnElements/jinn-tap/commit/d4ed3c50cdd6c28b3f386e8258c278f48d8efe7b))

# [2.0.0](https://github.com/JinnElements/jinn-tap/compare/v1.34.6...v2.0.0) (2026-07-28)

Major improvements, bug fixes and better handling of unknown elements.


### Bug Fixes

* add gap cursor to allow moving out of a figure placed at end of text ([5b1967c](https://github.com/JinnElements/jinn-tap/commit/5b1967c15fc3391dfbe5043db78cf5a8168fa176))

## [1.34.6](https://github.com/JinnElements/jinn-tap/compare/v1.34.5...v1.34.6) (2026-07-26)


### Bug Fixes

* footnote ordering by anchor position rather than reference label, closes [#6](https://github.com/JinnElements/jinn-tap/issues/6) ([1080429](https://github.com/JinnElements/jinn-tap/commit/10804291bd0a3fa76e7fdcfa2e4ebc6fd7d30651))

## [1.34.5](https://github.com/JinnElements/jinn-tap/compare/v1.34.4...v1.34.5) (2026-07-26)


### Bug Fixes

* wrong closing of inline elements, closes [#21](https://github.com/JinnElements/jinn-tap/issues/21) ([9e7362e](https://github.com/JinnElements/jinn-tap/commit/9e7362e1d9a3e405a1b5ed7e9f2d55d3394f3e06))

## [1.34.4](https://github.com/JinnElements/jinn-tap/compare/v1.34.3...v1.34.4) (2026-07-26)


### Bug Fixes

* preserve PI and comments outside body text ([0694e29](https://github.com/JinnElements/jinn-tap/commit/0694e290d182bbf6874520998897efab46a2779e))

## [1.34.3](https://github.com/JinnElements/jinn-tap/compare/v1.34.2...v1.34.3) (2026-07-26)


### Bug Fixes

* auto-close toolbar dropdowns. Fixes [#18](https://github.com/JinnElements/jinn-tap/issues/18) ([78e04aa](https://github.com/JinnElements/jinn-tap/commit/78e04aaf625276516d6904c7207202ad957f6947))

## [1.34.2](https://github.com/JinnElements/jinn-tap/compare/v1.34.1...v1.34.2) (2026-07-26)


### Bug Fixes

* align TEI and JATS footnote linking behaviour ([1f95538](https://github.com/JinnElements/jinn-tap/commit/1f9553836ce2138252a561ad5c708b9cdcee8e5b))

## [1.34.1](https://github.com/JinnElements/jinn-tap/compare/v1.34.0...v1.34.1) (2026-07-25)


### Bug Fixes

* image picker should still allow entering a URL ([31f49ae](https://github.com/JinnElements/jinn-tap/commit/31f49ae908ad00f1a81c82bddabb16ff7ea490f3))

# [1.34.0](https://github.com/JinnElements/jinn-tap/compare/v1.33.0...v1.34.0) (2026-07-23)


### Bug Fixes

* auto close sidebar on apply ([47a0b63](https://github.com/JinnElements/jinn-tap/commit/47a0b63e03d7c21487bbe5cec4acb3045d63ae9a))
* export should omit footnote wrappers if there are no footnotes ([adf8274](https://github.com/JinnElements/jinn-tap/commit/adf82743499754b5e26d83e48a9b65c976ab4fbe))
* **jats:** incorrect XML for figure inserted ([577f02c](https://github.com/JinnElements/jinn-tap/commit/577f02cee4944ecbb09f029c8c4a539eba3552eb))
* normalize pretty-print whitespace when importing XML ([8165ad6](https://github.com/JinnElements/jinn-tap/commit/8165ad6e1c50bac200b9f6a59f38cb2ed4feedd4))
* upload content issues ([39855af](https://github.com/JinnElements/jinn-tap/commit/39855af77bf6b1887b7b1bd9dee9bcf5dd3e20b7))
* when guessing title for new document, wait until there are at least two words ([759f074](https://github.com/JinnElements/jinn-tap/commit/759f0743884c062e399e013246b3ad94c8c099a0))


### Features

* add asset manager to indexedDb storage; allow upload of images ([8037128](https://github.com/JinnElements/jinn-tap/commit/8037128fb301e9ead087237934119680f510be08))
* add asset store which manages images in a jinks app ([b154be2](https://github.com/JinnElements/jinn-tap/commit/b154be2595d8f29b15ebd4d1153a60c4292fce95))

# [1.33.0](https://github.com/JinnElements/jinn-tap/compare/v1.32.0...v1.33.0) (2026-07-22)


### Features

* add optional indexedDb backed storage layer ([3800d08](https://github.com/JinnElements/jinn-tap/commit/3800d08546617dd23a38d9664311a816d0bcb16e))

# [1.32.0](https://github.com/JinnElements/jinn-tap/compare/v1.31.0...v1.32.0) (2026-07-20)


### Bug Fixes

* add tooltips to selects ([2b43ebb](https://github.com/JinnElements/jinn-tap/commit/2b43ebbb21b438e1ddb731daf9f1871c8c3e4cb1))
* breadcrumb for current element disappears ([c44130a](https://github.com/JinnElements/jinn-tap/commit/c44130acce7dacdcd701c229449a8032c27b3053))
* entity panel should stay fixed if screen width allows ([f8a6be7](https://github.com/JinnElements/jinn-tap/commit/f8a6be7d0e43ef68d724cd45352dd2bf5c1afcfb))
* footnote re-linking bug ([71f4307](https://github.com/JinnElements/jinn-tap/commit/71f43073cd8a59c8e1ffc93b2d3f55326e5e819a))
* JinnReference outputs <unknown> wrapper element ([a54c983](https://github.com/JinnElements/jinn-tap/commit/a54c983343b2ddc5cd4c080c3e20df8b463e94db))
* links rendered with an <unknown> custom tag ([1d1efe1](https://github.com/JinnElements/jinn-tap/commit/1d1efe106588ba763d1a0ac39ea43bc2190398f3))
* preserve namespaces for unknown elements ([465a670](https://github.com/JinnElements/jinn-tap/commit/465a670f353833227d84f9c4a85a266ecd5bbabe))
* show element label in attributes panel ([bc08010](https://github.com/JinnElements/jinn-tap/commit/bc080102a200fa52f90a9b83709fc2a0b87659ee))
* split navigation breadcrumbs and attribute panel ([16540ec](https://github.com/JinnElements/jinn-tap/commit/16540ecf03fa4a080819fe3b8b441c82a7028361))
* tab in list item ([8e53c3c](https://github.com/JinnElements/jinn-tap/commit/8e53c3c15699efc11b28df62c3ddef5a723ce7c5))
* unknown element detection should look at tag name, not schema key ([1cf9884](https://github.com/JinnElements/jinn-tap/commit/1cf98841ccd9438788381a519482ffed6a77a9d0))
* use stricter whitespace preservation ([9178dfd](https://github.com/JinnElements/jinn-tap/commit/9178dfd11d4def287e5371d27570cf9a18af4f62))


### Features

* add optional fullscreen mode ([ca3a37e](https://github.com/JinnElements/jinn-tap/commit/ca3a37ee9892b23619f2612f0a5d020d0f50aede))
* documentation website and improved demo ([cb1ba5b](https://github.com/JinnElements/jinn-tap/commit/cb1ba5b8a598546580bd9cde88b1766dcfcd03dd))
* synthesize generic schema node for unknown elements ([f6e06c9](https://github.com/JinnElements/jinn-tap/commit/f6e06c97108cab9a4c33f871e8f198a3a9ef8431))

# [1.31.0](https://github.com/JinnElements/jinn-tap/compare/v1.30.0...v1.31.0) (2026-04-30)


### Features

* support mapping tags with identical name to different prosemirror node types depending on condition ([be244f2](https://github.com/JinnElements/jinn-tap/commit/be244f2561d96a7bb5b018247bb465949355414f))

# [1.30.0](https://github.com/JinnElements/jinn-tap/compare/v1.29.0...v1.30.0) (2026-04-29)


### Features

* add support for different XML formats ([050b921](https://github.com/JinnElements/jinn-tap/commit/050b921faee002449a8f0b47b8e5da19375616db))
* **jats:** add figure support ([511d1d4](https://github.com/JinnElements/jinn-tap/commit/511d1d476621ad28877d0a47328152504cb3eb4b))

# [1.29.0](https://github.com/JinnElements/jinn-tap/compare/v1.28.1...v1.29.0) (2026-02-18)


### Features

* **block-typing:** add a new attribute to block typing ([5d78e97](https://github.com/JinnElements/jinn-tap/commit/5d78e9766f9e2cb56d3d4c01dcaffecbcb443ac9))
* **block-typing:** add command to block typing ([520333d](https://github.com/JinnElements/jinn-tap/commit/520333d42918fe33958dbb3a57217b0d41fc455e))

## [1.28.1](https://github.com/JinnElements/jinn-tap/compare/v1.28.0...v1.28.1) (2026-02-17)


### Bug Fixes

* keep facsimile (and other) elements in a TEI file ([8097665](https://github.com/JinnElements/jinn-tap/commit/80976653eb336b7044c21a0923d1957502ae5b76))

# [1.28.0](https://github.com/JinnElements/jinn-tap/compare/v1.27.2...v1.28.0) (2026-02-13)


### Bug Fixes

* **authority:** do not pass the prefix to pb-authority ([b802144](https://github.com/JinnElements/jinn-tap/commit/b802144f0715d4a0929d122c150c32e9ffb4b000))


### Features

* **attributes:** allow multiple attribute defs on the same element ([bf46d48](https://github.com/JinnElements/jinn-tap/commit/bf46d488ac5645397c5fc9ea0ed9f67e076673c2))
* **attributes:** support other authority providers ([ddbc5e3](https://github.com/JinnElements/jinn-tap/commit/ddbc5e33bb87ef4658627b3a5dbe6535ff6458c5))
* **authority:** add info div to Airtable connector ([c7f236f](https://github.com/JinnElements/jinn-tap/commit/c7f236f04ce4c8464902f8d0c1e1f63ede599aa1))

## [1.27.2](https://github.com/JinnElements/jinn-tap/compare/v1.27.1...v1.27.2) (2025-09-18)


### Bug Fixes

* a figure should have a head by default ([8cbe745](https://github.com/JinnElements/jinn-tap/commit/8cbe7457368eeb24f7fa2ca162f8b441ea47c414))

## [1.27.1](https://github.com/JinnElements/jinn-tap/compare/v1.27.0...v1.27.1) (2025-09-15)


### Bug Fixes

* type and defer initialization ([82fef29](https://github.com/JinnElements/jinn-tap/commit/82fef295eb0342a8b98afe296bf4d0ef52ea0e5f))

# [1.27.0](https://github.com/JinnElements/jinn-tap/compare/v1.26.1...v1.27.0) (2025-09-14)


### Bug Fixes

* ci dependencies ([7aa5982](https://github.com/JinnElements/jinn-tap/commit/7aa59821774b9cf75ff8197977aaf7f7ac04d811))
* collaboration feature ([c3bd083](https://github.com/JinnElements/jinn-tap/commit/c3bd083e70d4b5eb52656963d1127aa6b1103ce8))
* dispatchContentChange should not dispatch immediately in collaboration mode ([c9d8bb5](https://github.com/JinnElements/jinn-tap/commit/c9d8bb5b652c8a1b6cf4788c2da05a53da37ff69))


### Features

* fix ci ([ced5ea5](https://github.com/JinnElements/jinn-tap/commit/ced5ea5bf7313c629e35bcd476b992e7309ea459))

## [1.26.1](https://github.com/JinnElements/jinn-tap/compare/v1.26.0...v1.26.1) (2025-09-14)


### Bug Fixes

* make sure the schema has been downloaded before the editor is initalized ([adce48a](https://github.com/JinnElements/jinn-tap/commit/adce48a9d2409b75efd249a63a4096fa7130a5ae))

# [1.26.0](https://github.com/JinnElements/jinn-tap/compare/v1.25.0...v1.26.0) (2025-09-13)


### Bug Fixes

* **paste:** make paragraphs a prefered way of pasting ([a3f303b](https://github.com/JinnElements/jinn-tap/commit/a3f303b4d15d7dcf2d7106906f61465cde58b4ed))


### Features

* add clickable marker to links to open target URL ([4fe3693](https://github.com/JinnElements/jinn-tap/commit/4fe36933bb554ce262cc84665a8801e8cabd5c1c))

# [1.25.0](https://github.com/JinnElements/jinn-tap/compare/v1.24.1...v1.25.0) (2025-09-12)


### Bug Fixes

* **jinn-toast:** do not register jinn-toast if its already there ([dccdb87](https://github.com/JinnElements/jinn-tap/commit/dccdb87e34225fca7ee14e7decced30a25d75165))


### Features

* **schema:** support more elements: ([dd35d45](https://github.com/JinnElements/jinn-tap/commit/dd35d45fe5daee3c68f0d93d89f13d7c83d92fb4))

## [1.24.1](https://github.com/JinnElements/jinn-tap/compare/v1.24.0...v1.24.1) (2025-09-12)


### Bug Fixes

* **toolbar:** remove z-index on toolbar ([42c2b13](https://github.com/JinnElements/jinn-tap/commit/42c2b1328a2dac989289114e8b29f8c037f59453))

# [1.24.0](https://github.com/JinnElements/jinn-tap/compare/v1.23.0...v1.24.0) (2025-08-21)


### Features

* sidebar and toolbar can now be displayed in a container outside ([dc208d5](https://github.com/JinnElements/jinn-tap/commit/dc208d50d719e25d0c737f06fc4f21476eb92b6a))

# [1.23.0](https://github.com/JinnElements/jinn-tap/compare/v1.22.4...v1.23.0) (2025-08-13)


### Bug Fixes

* add a bit of space under the document to allow scrolling ([ff49ee7](https://github.com/JinnElements/jinn-tap/commit/ff49ee7d07134e84f448bcfa622f0ec4c07426fd))
* **pb:** retain pb in tables by moving them to the cell ([c0477b7](https://github.com/JinnElements/jinn-tap/commit/c0477b7fee078d0e154a6003a598951dda2c07dc))
* **schema:** allow heading elements directly under body ([854e28c](https://github.com/JinnElements/jinn-tap/commit/854e28ca5272f50c82936e8be35d60670c4ed4e2))
* **table-menu:** hide table menu initially ([328467f](https://github.com/JinnElements/jinn-tap/commit/328467fb9b77aaef464e988949e63b9d1b285dda))
* **table-menu:** remove updatedelay used for debugging ([caad58f](https://github.com/JinnElements/jinn-tap/commit/caad58fa9054223b1eec2ddd9260b0a2ff0a16ac))
* **table-pb:** improve styling of the pb in tables ([df60615](https://github.com/JinnElements/jinn-tap/commit/df60615a628232c59094f9510b5a5e6377915931))
* **table-selection:** do not try to make a table selection over text ([5c708ae](https://github.com/JinnElements/jinn-tap/commit/5c708ae54b774cef2ba53a03cfa5f626f3afd72f))
* **table:** improve toolbar option ([ededcc7](https://github.com/JinnElements/jinn-tap/commit/ededcc7ef96b96dfa8c75fb14c80be0e5e99ccb4))
* **tables:** calculate the cols and rows on table correctly ([a8711bb](https://github.com/JinnElements/jinn-tap/commit/a8711bbf8b59c283880298f367fff9aa38131f2f))
* **tables:** disallow headings in tables for now ([de42d4f](https://github.com/JinnElements/jinn-tap/commit/de42d4f4c660c0d83cd0ae707d09c0b06ff2fce3))
* **tables:** insert pb elements at the correct place ([76db6cd](https://github.com/JinnElements/jinn-tap/commit/76db6cdd67194f0949b730396cb1b945ce4bd96f))
* **tableS:** remove rowspand and colspan attributes ([04f0df7](https://github.com/JinnElements/jinn-tap/commit/04f0df74a38dee1d89ebbd1747b3fbf73074b1bb))
* **toolbar:** use correct source for attributes ([8b4964a](https://github.com/JinnElements/jinn-tap/commit/8b4964aa4fcfb328d6a3e3ebf3c6561086cb8069))
* **toolbar:** use toolbar definition to add config for buttons ([ce4ec9c](https://github.com/JinnElements/jinn-tap/commit/ce4ec9c4b252f5c2604457ed62e669b3d576effc))


### Features

* **footnotes:** render `n` attribute for footnotes ([3e46dc4](https://github.com/JinnElements/jinn-tap/commit/3e46dc456dacf5f8c68af8bc37282d49ef902d95))
* make page begin elements in tables editable ([50afbc3](https://github.com/JinnElements/jinn-tap/commit/50afbc3be0f9cb1dda369a2dba65d0ac1783a32b))
* **tables:** add a table menu ([e74eb4f](https://github.com/JinnElements/jinn-tap/commit/e74eb4fd76520a7719288839682454bfa36873fa))
* **tables:** enable cell selection and simplify colspans ([ba3ba76](https://github.com/JinnElements/jinn-tap/commit/ba3ba76513716f063d9daff4ba3762444e929778))
* **tables:** implement TEI tables ([85f8e64](https://github.com/JinnElements/jinn-tap/commit/85f8e64223bfc98d3d7d996d74178055452c3f3f))
* **tables:** make insert row and insert column work ([307d111](https://github.com/JinnElements/jinn-tap/commit/307d1113d10b0577287e890a5b8e193d47f7db13))
* **tables:** make tab navigation work ([6cd87bd](https://github.com/JinnElements/jinn-tap/commit/6cd87bd3d84bfa3afd7da8155e5ce68ff5ca1231))

## [1.22.4](https://github.com/JinnElements/jinn-tap/compare/v1.22.3...v1.22.4) (2025-07-22)


### Bug Fixes

* **attribute-panel:** add authority key to same fieldset as other props ([e963d57](https://github.com/JinnElements/jinn-tap/commit/e963d575d65791db91a5384b113cb42163702358))

## [1.22.3](https://github.com/JinnElements/jinn-tap/compare/v1.22.2...v1.22.3) (2025-07-22)


### Bug Fixes

* **serializer:** handle characters that must be escaped ([b76c62c](https://github.com/JinnElements/jinn-tap/commit/b76c62cefaccadbbd18bbc17f1c093f49ad4b068))

## [1.22.2](https://github.com/JinnElements/jinn-tap/compare/v1.22.1...v1.22.2) (2025-07-16)


### Bug Fixes

* conflicting attribute names ([258dd9e](https://github.com/JinnElements/jinn-tap/commit/258dd9ed2538091ff0cf38dca15dd53674188e3c))

## [1.22.1](https://github.com/JinnElements/jinn-tap/compare/v1.22.0...v1.22.1) (2025-05-08)


### Bug Fixes

* title serialization ([083b5e6](https://github.com/JinnElements/jinn-tap/commit/083b5e63fa70122ed0e4450393a6e5612386fd41))

# [1.22.0](https://github.com/JinnElements/jinn-tap/compare/v1.21.5...v1.22.0) (2025-05-08)


### Bug Fixes

* serialization of inline elements coming after a mark ([bec3121](https://github.com/JinnElements/jinn-tap/commit/bec3121e15c0bc86676adf4aaef6fdcb72839864))


### Features

* warn if xml does not match schema ([2da49f3](https://github.com/JinnElements/jinn-tap/commit/2da49f3cf316e5d4bbf6af7b7320a11b67096121))

## [1.21.5](https://github.com/JinnElements/jinn-tap/compare/v1.21.4...v1.21.5) (2025-05-08)


### Bug Fixes

* footnotes not visible on initialization ([1363761](https://github.com/JinnElements/jinn-tap/commit/13637615f90728392d8b89f00f060191611321ed))

## [1.21.4](https://github.com/JinnElements/jinn-tap/compare/v1.21.3...v1.21.4) (2025-05-07)


### Bug Fixes

* initialize with empty document ([6df9407](https://github.com/JinnElements/jinn-tap/commit/6df9407142f4abe94c93f74af035413a66ddb40b))

## [1.21.3](https://github.com/JinnElements/jinn-tap/compare/v1.21.2...v1.21.3) (2025-05-06)


### Bug Fixes

* correct selection in attribute panel ([cc1a696](https://github.com/JinnElements/jinn-tap/commit/cc1a696b5b133c55bbf194d09a2a4cc6f793656c))

## [1.21.2](https://github.com/JinnElements/jinn-tap/compare/v1.21.1...v1.21.2) (2025-05-04)


### Bug Fixes

* nodes with preserveSpace:true in the schema should be serialized with xml:space="preserve" ([f5e798e](https://github.com/JinnElements/jinn-tap/commit/f5e798ef32b13a1a0a944d6fa83ead82884a8761))
* test case for xml:space="preserve" ([de1d7e2](https://github.com/JinnElements/jinn-tap/commit/de1d7e21362d630b23141b75e99c1b688b08fd18))

## [1.21.1](https://github.com/JinnElements/jinn-tap/compare/v1.21.0...v1.21.1) (2025-05-04)


### Bug Fixes

* new document should reset metadata ([9e09362](https://github.com/JinnElements/jinn-tap/commit/9e09362f95f5f2a6234b72317c6d5936faa00811))

# [1.21.0](https://github.com/JinnElements/jinn-tap/compare/v1.20.0...v1.21.0) (2025-05-04)


### Features

* **demo:** add download button ([cbfb405](https://github.com/JinnElements/jinn-tap/commit/cbfb40520dbe1dfccc0949d3ec23ed2a0e7326f6))

# [1.20.0](https://github.com/JinnElements/jinn-tap/compare/v1.19.0...v1.20.0) (2025-05-04)


### Bug Fixes

* **footnotes:** select note when cmd-click on reference ([bc39f9c](https://github.com/JinnElements/jinn-tap/commit/bc39f9c3c6fc1119eda048dba59a977fdf529da9))
* new document creation ([d54b547](https://github.com/JinnElements/jinn-tap/commit/d54b5472e01f1152c8a34091e9de95f8ffc7bb99))


### Features

* merge content to and from TEI documents on the client, therefore no longer requiring a server ([2c3f614](https://github.com/JinnElements/jinn-tap/commit/2c3f614be75dba353b94955c20ec3ffc8e42636e))

# [1.19.0](https://github.com/JinnElements/jinn-tap/compare/v1.18.1...v1.19.0) (2025-05-04)


### Features

* add input rule >> for creating subdivision ([3109a0e](https://github.com/JinnElements/jinn-tap/commit/3109a0e072a48693af0beb668f95c0b38e5b58a6))

## [1.18.1](https://github.com/JinnElements/jinn-tap/compare/v1.18.0...v1.18.1) (2025-05-03)


### Bug Fixes

* **footnotes:** reference might be undefined ([7d9f3e1](https://github.com/JinnElements/jinn-tap/commit/7d9f3e1b114eb5acfc139745fb00cc2ce1b3859b))

# [1.18.0](https://github.com/JinnElements/jinn-tap/compare/v1.17.0...v1.18.0) (2025-05-03)


### Features

* **footnotes:** support n attribute for note reference ([2886589](https://github.com/JinnElements/jinn-tap/commit/2886589eec1a00239e8f56ac8f64aa41225e902c))

# [1.17.0](https://github.com/JinnElements/jinn-tap/compare/v1.16.2...v1.17.0) (2025-05-03)


### Features

* allow notes without anchor ([0b2914e](https://github.com/JinnElements/jinn-tap/commit/0b2914ed6b31b4062e85a9c55694ef45fbdacb67))

## [1.16.2](https://github.com/JinnElements/jinn-tap/compare/v1.16.1...v1.16.2) (2025-05-02)


### Bug Fixes

* **schema:** allow head in figure ([c6df156](https://github.com/JinnElements/jinn-tap/commit/c6df156cbb1afe44bd8744364bfcec187dd753ba))

## [1.16.1](https://github.com/JinnElements/jinn-tap/compare/v1.16.0...v1.16.1) (2025-05-02)


### Bug Fixes

* **jinn-toast:** CSS classname conflict ([9e2291d](https://github.com/JinnElements/jinn-tap/commit/9e2291d2b15b22cb0158568fa82c4ed353540af4))

# [1.16.0](https://github.com/JinnElements/jinn-tap/compare/v1.15.0...v1.16.0) (2025-05-01)


### Bug Fixes

* **collaboration:** allow nickname to be changed ([c77f2a0](https://github.com/JinnElements/jinn-tap/commit/c77f2a0694235a0dae3b974b4656625bbc3e96e3))


### Features

* **collab-server:** check for allowed group ([41aa6b1](https://github.com/JinnElements/jinn-tap/commit/41aa6b1d86dbea120a00e578d7d111affe0961ad))

# [1.15.0](https://github.com/JinnElements/jinn-tap/compare/v1.14.1...v1.15.0) (2025-04-30)


### Bug Fixes

* **collaboration:** adding footnotes failed ([354b851](https://github.com/JinnElements/jinn-tap/commit/354b85166deade012081e09731d9d131a479950a))


### Features

* **collaboration:** prepare jwt token auth ([8c9b8cb](https://github.com/JinnElements/jinn-tap/commit/8c9b8cbf777e985118d82135b1f96a1647a465bc))

## [1.14.1](https://github.com/JinnElements/jinn-tap/compare/v1.14.0...v1.14.1) (2025-04-29)


### Bug Fixes

* **collaboration:** navigator and attribute panel should not react to y-sync transactions ([5499600](https://github.com/JinnElements/jinn-tap/commit/54996009d152c73c8dfe2963812e9b3f20f6f375))
* emit content-change event only if document actually changed ([cc3557b](https://github.com/JinnElements/jinn-tap/commit/cc3557b2740002a889070db5f480df1c4d229002))
* make the distinction between local and remote transaction more robust ([6b1f287](https://github.com/JinnElements/jinn-tap/commit/6b1f28716ff7a310bbd25cb0f5c5d2a7f097835b))

# [1.14.0](https://github.com/JinnElements/jinn-tap/compare/v1.13.6...v1.14.0) (2025-04-28)


### Features

* add toggle button to show/hide XML source ([263fc65](https://github.com/JinnElements/jinn-tap/commit/263fc65f285d747968e4444f6f65c52496619788))

## [1.13.6](https://github.com/JinnElements/jinn-tap/compare/v1.13.5...v1.13.6) (2025-04-28)


### Bug Fixes

* **AttributePanel:** more compact styling ([48b9f9b](https://github.com/JinnElements/jinn-tap/commit/48b9f9bc466f86429d525166edf5393a52089505))

## [1.13.5](https://github.com/JinnElements/jinn-tap/compare/v1.13.4...v1.13.5) (2025-04-28)


### Bug Fixes

* overlay not visible ([33c0c45](https://github.com/JinnElements/jinn-tap/commit/33c0c45b74fc685b199780fdc03c36a3d74d68c1))

## [1.13.4](https://github.com/JinnElements/jinn-tap/compare/v1.13.3...v1.13.4) (2025-04-28)


### Bug Fixes

* updating breadcrumbs and attributes ([07869c2](https://github.com/JinnElements/jinn-tap/commit/07869c26eec53696649656c6552b599bd6041f7b))

## [1.13.3](https://github.com/JinnElements/jinn-tap/compare/v1.13.2...v1.13.3) (2025-04-28)


### Bug Fixes

* initial selection in collab mode ([32cc89e](https://github.com/JinnElements/jinn-tap/commit/32cc89e0dea142ecbb3e0799f7dcedf2a889bacf))

## [1.13.2](https://github.com/JinnElements/jinn-tap/compare/v1.13.1...v1.13.2) (2025-04-28)


### Bug Fixes

* **NavigationPanel:** correct selection of nodes if cursor is positioned at the very end ([365c54a](https://github.com/JinnElements/jinn-tap/commit/365c54aa67ae9415f3ecf3592731466ab65dda12))

## [1.13.1](https://github.com/JinnElements/jinn-tap/compare/v1.13.0...v1.13.1) (2025-04-28)


### Bug Fixes

* prevent loading of remote document twice; assign random username ([1a9fe59](https://github.com/JinnElements/jinn-tap/commit/1a9fe59746da39e69bd1b4e2c0af77100ca184df))

# [1.13.0](https://github.com/JinnElements/jinn-tap/compare/v1.12.3...v1.13.0) (2025-04-28)


### Bug Fixes

* **editor-styles:** do not show margin-top for first head in first div ([22dfbf6](https://github.com/JinnElements/jinn-tap/commit/22dfbf6d9007055b8af401dbfec3c761cad84aa1))
* **NavigationPanel:** create node selection ([a1be550](https://github.com/JinnElements/jinn-tap/commit/a1be5502ba7efd600e7cbdb0a042f6bf9e72528e))


### Features

* support multi-user collaboration if configured ([dc4890b](https://github.com/JinnElements/jinn-tap/commit/dc4890b15d1261a6c1a4ff1b57d75e80d070d680))

## [1.12.3](https://github.com/JinnElements/jinn-tap/compare/v1.12.2...v1.12.3) (2025-04-25)


### Bug Fixes

* **footnotes:** scroll added note into view ([b50aa29](https://github.com/JinnElements/jinn-tap/commit/b50aa29b087ff249d6f36174ba8f08c7907e607c))

## [1.12.2](https://github.com/JinnElements/jinn-tap/compare/v1.12.1...v1.12.2) (2025-04-25)


### Bug Fixes

* if notes should be wrapped in listAnnotation or noteGrp is now configurable ([1a2d428](https://github.com/JinnElements/jinn-tap/commit/1a2d428868781e6cc986f89f2acc08c37962b222))

## [1.12.1](https://github.com/JinnElements/jinn-tap/compare/v1.12.0...v1.12.1) (2025-04-24)


### Bug Fixes

* toolbar ordering ([9ee63ab](https://github.com/JinnElements/jinn-tap/commit/9ee63ab12ae269e433eb059f0ba95d2512e62ca9))

# [1.12.0](https://github.com/JinnElements/jinn-tap/compare/v1.11.0...v1.12.0) (2025-04-24)


### Bug Fixes

* do not show bar above footnotes if empty ([c7477ae](https://github.com/JinnElements/jinn-tap/commit/c7477aea3fff05c9afe427682ae142b3dfcecf63))


### Features

* add jinn-toast for messages ([e772a8d](https://github.com/JinnElements/jinn-tap/commit/e772a8db8a6bc3b2e1b1eced136ce069cfbc7bf2))

# [1.11.0](https://github.com/JinnElements/jinn-tap/compare/v1.10.1...v1.11.0) (2025-04-23)


### Features

* add toolbar button "clear formatting" ([41575c2](https://github.com/JinnElements/jinn-tap/commit/41575c2d400dd6c4bbe58a028207f49d9447bbb4))

## [1.10.1](https://github.com/JinnElements/jinn-tap/compare/v1.10.0...v1.10.1) (2025-04-23)


### Bug Fixes

* use listAnnotation instead of noteGrp for footnotes ([7ac3a96](https://github.com/JinnElements/jinn-tap/commit/7ac3a96b41d6297e75948caad59923c301791b1f))

# [1.10.0](https://github.com/JinnElements/jinn-tap/compare/v1.9.3...v1.10.0) (2025-04-23)


### Bug Fixes

* always show division markers to avoid confusion ([62f2069](https://github.com/JinnElements/jinn-tap/commit/62f2069b7f0f14a0bf725d1f3aabc88187c80966))
* highlighting occurrences ([f82beb2](https://github.com/JinnElements/jinn-tap/commit/f82beb28c6a9052972c8a3a26945ef1738e66c1c))


### Features

* add optional shortcodes for headings and lists ([9116659](https://github.com/JinnElements/jinn-tap/commit/9116659a5309ee25a0354803adca5e82625cb16e))

## [1.9.3](https://github.com/JinnElements/jinn-tap/compare/v1.9.2...v1.9.3) (2025-04-22)


### Bug Fixes

* authority lookup initialization ([08e02a8](https://github.com/JinnElements/jinn-tap/commit/08e02a8088c3d402325396bc4026406fc9f23320))

## [1.9.2](https://github.com/JinnElements/jinn-tap/compare/v1.9.1...v1.9.2) (2025-04-22)


### Bug Fixes

* choice/abbr/expan broken by toolbar refactoring ([b6c1665](https://github.com/JinnElements/jinn-tap/commit/b6c16658d85bf148b6666a2bcdfa9239958c8e68))

## [1.9.1](https://github.com/JinnElements/jinn-tap/compare/v1.9.0...v1.9.1) (2025-04-22)


### Bug Fixes

* make empty nodes selectable ([5ebd143](https://github.com/JinnElements/jinn-tap/commit/5ebd14362c70aa83c3363bf5789191f527f8d247))

# [1.9.0](https://github.com/JinnElements/jinn-tap/compare/v1.8.1...v1.9.0) (2025-04-22)


### Features

* support figure/graphic/figDesc ([f267414](https://github.com/JinnElements/jinn-tap/commit/f267414f0315bd96dc98b8ed7a7d5a8cd66d614f))

## [1.8.1](https://github.com/JinnElements/jinn-tap/compare/v1.8.0...v1.8.1) (2025-04-21)


### Bug Fixes

* styling improvements ([03f0f13](https://github.com/JinnElements/jinn-tap/commit/03f0f13b954224e3ed4a287cb2eed28e0fc6b051))

# [1.8.0](https://github.com/JinnElements/jinn-tap/compare/v1.7.1...v1.8.0) (2025-04-21)


### Bug Fixes

* correct serialization of nested marks ([006e0aa](https://github.com/JinnElements/jinn-tap/commit/006e0aaf7931a641ef0346f5879dbab775a12af8))
* order toolbar buttons ([ff73c48](https://github.com/JinnElements/jinn-tap/commit/ff73c483331fba101855691a15b57568dcc240ef))


### Features

* add gap/supplied/unclear/choice/abbr/expan ([b04fe28](https://github.com/JinnElements/jinn-tap/commit/b04fe2896dfcc61d1a3425768b45684dc529a536))
* add support for inserting snippets with placeholders; add choice/abbr/expan ([80b4414](https://github.com/JinnElements/jinn-tap/commit/80b4414676e0fd101e91def29b3b25b36b34ea32))

## [1.7.1](https://github.com/JinnElements/jinn-tap/compare/v1.7.0...v1.7.1) (2025-04-18)


### Bug Fixes

* check type of data loaded from url ([efd2292](https://github.com/JinnElements/jinn-tap/commit/efd229259911151202e187f93654a6c58ab0cd06))
* test configuration ([cdbbd1a](https://github.com/JinnElements/jinn-tap/commit/cdbbd1a6538abbca276b47fc8144cb2c81f016a8))

# [1.7.0](https://github.com/JinnElements/jinn-tap/compare/v1.6.0...v1.7.0) (2025-04-18)


### Features

* also support open attribute values using datalist ([84ec945](https://github.com/JinnElements/jinn-tap/commit/84ec94505a11698a1f0338f64a1c49cb082bf8d2))
* support dynamic loading of the schema ([0220465](https://github.com/JinnElements/jinn-tap/commit/0220465eaa108fc7e2eb6d86512e669788758dbb))

# [1.6.0](https://github.com/JinnElements/jinn-tap/compare/v1.5.0...v1.6.0) (2025-04-17)


### Bug Fixes

* applying attribute changes to higher level blocks ([49e848a](https://github.com/JinnElements/jinn-tap/commit/49e848abad30f1eef94ea8dafd9172d2fd8b5221))
* **navigator:** fix selection of high-level blocks ([04075a4](https://github.com/JinnElements/jinn-tap/commit/04075a4bc7ab4242fd9964f7d53abb7ed591fc72))


### Features

* add command to move up a division into its parent ([cd9e6f4](https://github.com/JinnElements/jinn-tap/commit/cd9e6f4a8cfbbac5dc2ef9ce09ddde2ce228bfe7))

# [1.5.0](https://github.com/JinnElements/jinn-tap/compare/v1.4.0...v1.5.0) (2025-04-16)


### Features

* add input rules for en and em dash ([8b5a2b5](https://github.com/JinnElements/jinn-tap/commit/8b5a2b5c8c4a288f57614df76aea72462b3dda5e))

# [1.4.0](https://github.com/JinnElements/jinn-tap/compare/v1.3.0...v1.4.0) (2025-04-16)


### Bug Fixes

* allow a slot to be addressed more than once ([85b9205](https://github.com/JinnElements/jinn-tap/commit/85b92059e724cffb3e4c3564d227feb2963d5d69))


### Features

* add copy tei to clipboard action ([89be0a0](https://github.com/JinnElements/jinn-tap/commit/89be0a04d0de12667f6de56fb721117565583ea2))

# [1.3.0](https://github.com/JinnElements/jinn-tap/compare/v1.2.0...v1.3.0) (2025-04-16)


### Features

* add support for opener, closer and lb ([55b9a04](https://github.com/JinnElements/jinn-tap/commit/55b9a04cc07fa3f8cf191e0e128a8d101779977b))

# [1.2.0](https://github.com/JinnElements/jinn-tap/compare/v1.1.3...v1.2.0) (2025-04-15)


### Features

* allow head inside a list ([ec29379](https://github.com/JinnElements/jinn-tap/commit/ec2937973bc890323c3d2dc0647ac67fbaf2fc26))

## [1.1.3](https://github.com/JinnElements/jinn-tap/compare/v1.1.2...v1.1.3) (2025-04-15)


### Bug Fixes

* **attribute-panel:** scroll the highlighted occurrence into view ([d1065e8](https://github.com/JinnElements/jinn-tap/commit/d1065e8dd7acf54dc085d3552a53b3e62c14f4fa))

## [1.1.2](https://github.com/JinnElements/jinn-tap/compare/v1.1.1...v1.1.2) (2025-04-15)


### Bug Fixes

* refactor mechanism to inject into slots to be more generic ([eecc798](https://github.com/JinnElements/jinn-tap/commit/eecc798f84b1d2324bd20f0f93fabe3058a28001))

## [1.1.1](https://github.com/JinnElements/jinn-tap/compare/v1.1.0...v1.1.1) (2025-04-15)


### Bug Fixes

* close toolbar dropdown after selection ([e9ba367](https://github.com/JinnElements/jinn-tap/commit/e9ba367f4b67d91eaca594541e726bd65b34ca8f))

# [1.1.0](https://github.com/JinnElements/jinn-tap/compare/v1.0.1...v1.1.0) (2025-04-15)


### Features

* add apply-all button to occurrences ([fdb1abc](https://github.com/JinnElements/jinn-tap/commit/fdb1abc13066a5111217c1a598e1c90bce66fbb3))
* add support for ref links ([0a5e238](https://github.com/JinnElements/jinn-tap/commit/0a5e23882b25e674f2f859dd8d21398e3e7a5506))

## [1.0.1](https://github.com/JinnElements/jinn-tap/compare/v1.0.0...v1.0.1) (2025-04-15)


### Bug Fixes

* entity assignments should always be applied automatically ([24602ef](https://github.com/JinnElements/jinn-tap/commit/24602efb3d125eaeca377e8b033ad19cfa486da0))

# 1.0.0 (2025-04-15)


### Bug Fixes

* add tooltip to debug toolbar button ([c742b63](https://github.com/JinnElements/jinn-tap/commit/c742b63d267145b117cf0a03ae5079d5a4210e42))
* after setting content, move cursor to start ([ec374ef](https://github.com/JinnElements/jinn-tap/commit/ec374ef53884e175c7065e644be78f216cd93db3))
* allow custom items to be added to toolbar via slot ([ea12340](https://github.com/JinnElements/jinn-tap/commit/ea1234003027f94f9ca4067e481e4d641321450d))
* another attempt to fix list handling ([b71f71a](https://github.com/JinnElements/jinn-tap/commit/b71f71a3a20fc10cfacc8c278de9d336e28b7436))
* **AttributePanel:** code cleanup ([ad4a8a8](https://github.com/JinnElements/jinn-tap/commit/ad4a8a8dcccbdd9cc05b18bf74d1c5603ff9ff06))
* changing attributes on an existing mark failed: selection needs to cover the entire mark ([3cde4ab](https://github.com/JinnElements/jinn-tap/commit/3cde4abdf8a1c7db6e48ee2d54e8d634dc1f0e24))
* clicking on footnote anchor should select associated note ([25ed362](https://github.com/JinnElements/jinn-tap/commit/25ed362f8b6ff7cd2127c60c113773a4e893695c))
* clicking on node in navigator should show node's attributes ([658feee](https://github.com/JinnElements/jinn-tap/commit/658feeed7ee4b8d92cd4ad5412b0ca6c7c451594))
* correct serialization of nested marks ([3946968](https://github.com/JinnElements/jinn-tap/commit/394696876aef0b5ac312e6e1dcf2f6798ec9fcf7))
* display current reference for entities ([2044453](https://github.com/JinnElements/jinn-tap/commit/2044453c9ca82fac46bf1443ff53e5849030dd8c))
* do not bundle pb-components ([b03b6f0](https://github.com/JinnElements/jinn-tap/commit/b03b6f0d61cdd334252b1cb40a226f62678ecff3))
* emit ready event ([6816003](https://github.com/JinnElements/jinn-tap/commit/6816003aa12e907a2fa9a777c0d172202099c0cf))
* entering lists ([80b27c9](https://github.com/JinnElements/jinn-tap/commit/80b27c994a478fd684990917af1bf6b13da8a06c))
* footnote handling ([a65cbb9](https://github.com/JinnElements/jinn-tap/commit/a65cbb90fd4668668978c4b23d0d6fa1b97498c3))
* footnote reshuffling after insert ([acaa181](https://github.com/JinnElements/jinn-tap/commit/acaa18115d028ea96526232ea041dc20ccf082d8))
* further fix to list handling ([1c5f780](https://github.com/JinnElements/jinn-tap/commit/1c5f7807df2f358e185d3d3bec072367b344a33e))
* handle footnote deletion ([b50f677](https://github.com/JinnElements/jinn-tap/commit/b50f677a28aad35d943010f2652456ab6dfcd416))
* handling of footnotes already in the text ([cad53c0](https://github.com/JinnElements/jinn-tap/commit/cad53c012e2fdcf06eb3fbca6f75d32ab672e9b6))
* ignore attributes starting with _; add global id attribute ([3b2ca5b](https://github.com/JinnElements/jinn-tap/commit/3b2ca5bc08d227ac4a73737cbad52416f4d1b12a))
* make highlight overlay more visible ([6b578f7](https://github.com/JinnElements/jinn-tap/commit/6b578f72ac6d9454329857dee61d86afedbe9c58))
* more compact TEI output view ([de860be](https://github.com/JinnElements/jinn-tap/commit/de860be43c8ab21ec0f10806a25cf5d6b790e628))
* output self-closing element for empty content nodes ([94b64cf](https://github.com/JinnElements/jinn-tap/commit/94b64cfc68c74b133cd979f8c63f1d262ebbb9c9))
* serialization of nested marks ([cc3165f](https://github.com/JinnElements/jinn-tap/commit/cc3165f95ffc0923d17ac83cf33592edf26844b3))
* serialization of xml:id; allow content to be loaded from url ([1dc4b2e](https://github.com/JinnElements/jinn-tap/commit/1dc4b2e58c618afb8496a7d18256be2172e950d9))
* specify initial content as children of component ([b285ccb](https://github.com/JinnElements/jinn-tap/commit/b285ccb879b78443ff87293d6985a70deb81e3a7))
* still update attribute panel if authority attribute changed ([2582dae](https://github.com/JinnElements/jinn-tap/commit/2582dae68010be8aff390e06cc15b14948c96027))
* styling fixes: make toolbar and attribute panel sticky ([52bcdae](https://github.com/JinnElements/jinn-tap/commit/52bcdae17d0db2f4fa460a325e983cc6e36411ae))
* try to fix submission of authority key ([8dc4ca8](https://github.com/JinnElements/jinn-tap/commit/8dc4ca80cdbbdbfbcc3ccd3d2f02191626372b59))
* use _ for internal attributes and ignore them when serializing ([8dcb1c6](https://github.com/JinnElements/jinn-tap/commit/8dcb1c666822c40cd038a44a0ba35fc345f290ba))
* use a nav for the toolbar to be more compact ([a67c71b](https://github.com/JinnElements/jinn-tap/commit/a67c71bc03d01f4630d51ef9d35494b449683ead))
* when moving into a mark, also check if it has the same parent node to decide if attribute panel needs to refresh ([a3a2224](https://github.com/JinnElements/jinn-tap/commit/a3a2224c3adee9dc39f32d422384290c445e3aa8))


### Features

* add debug mode to see type of elements ([31c399d](https://github.com/JinnElements/jinn-tap/commit/31c399d307b2ff50144ce7b20ec504d591ea168c))
* add navigation panel to allow selecting ancestor nodes ([7cc21a6](https://github.com/JinnElements/jinn-tap/commit/7cc21a61d21490d74b7365e3c3fa9a24a1bcc4dd))
* add orgName and date, unset empty attributes ([2380d7d](https://github.com/JinnElements/jinn-tap/commit/2380d7d0c6a162fe8b70c67fa1710461bd7f0ce5))
* add support for entity lookups via tei-publisher-components ([4145099](https://github.com/JinnElements/jinn-tap/commit/41450997f970fdf09d055b4198fa3ba01cc77839))
* add upload button ([df9a015](https://github.com/JinnElements/jinn-tap/commit/df9a0156a3da64633eb77407eef7efbdd9bb6e90))
* add wrap and lift commands to blocks ([cb4d1dd](https://github.com/JinnElements/jinn-tap/commit/cb4d1dd2f13d68a2390ae850092145f7252249ec))
* allow toolbar buttons to be grouped into dropdown ([af923d7](https://github.com/JinnElements/jinn-tap/commit/af923d73b8f4aed36911610b58fde91335ad4171))
* refactor schema and support global attributes ([dbf53ae](https://github.com/JinnElements/jinn-tap/commit/dbf53ae5df0135348ac9255c8d48b470de501157))
* show placeholder text ([472eaae](https://github.com/JinnElements/jinn-tap/commit/472eaaef80d0bb4151f001bb65c9aaafc673c646))
* support numbered lists ([9999433](https://github.com/JinnElements/jinn-tap/commit/9999433c01d1eabc4bd3161d149927138a4093da))
* support search for other occurrences of entity in text ([edab724](https://github.com/JinnElements/jinn-tap/commit/edab724a7a01b03fbb967bc26a6bb71920dbd28a))
* WIP: add support for footnotes ([81e11b5](https://github.com/JinnElements/jinn-tap/commit/81e11b543a61ed0ea48bfe5b2ad829fa9adb4140))
