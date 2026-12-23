# Changelog

## [1.2.2](https://github.com/fulldecent/zellij-layout-manager-ng/compare/v1.2.1...v1.2.2) (2026-12-23)


### Bug Fixes

* keep a labeled button continuous after an unnamed key ([6ee7bc5](https://github.com/fulldecent/zellij-layout-manager-ng/commit/6ee7bc57919abea33fcaeb705219ae4b4e8a3040))
* keep labels on a cut row when they still fit ([ba6c75a](https://github.com/fulldecent/zellij-layout-manager-ng/commit/ba6c75a223f4c4921ac45609c42b636ea1a3a8a1))

## [1.2.1](https://github.com/fulldecent/zellij-layout-manager-ng/compare/v1.2.0...v1.2.1) (2026-12-23)


### Bug Fixes

* classify skipped commits by subject and ignore superseded pending releases ([47e9064](https://github.com/fulldecent/zellij-layout-manager-ng/commit/47e90642d61824c0883f3a2bbfce622a0658f7ab))
* treat a draft release as still unpublished ([1d44b98](https://github.com/fulldecent/zellij-layout-manager-ng/commit/1d44b987d36bcc53b653036460d8c0f00cc57a23))
* use a published release or the bootstrap tag as the scan baseline ([1cba906](https://github.com/fulldecent/zellij-layout-manager-ng/commit/1cba906051c0eb8dd4b7c57d99385e569c8e2a29))
* use an unreleased version tag as the bootstrap scan baseline ([b692b31](https://github.com/fulldecent/zellij-layout-manager-ng/commit/b692b31bfeab187d76cc17a158c622850ad3e99d))

## [1.2.0](https://github.com/fulldecent/zellij-layout-manager-ng/compare/v1.1.0...v1.2.0) (2026-12-22)


### Features

* delete a layout with backspace ([b0a15f9](https://github.com/fulldecent/zellij-layout-manager-ng/commit/b0a15f94fb87462a88bc6dce2dfad0299f1cc50b))


### Bug Fixes

* delete with the delete key and clip names by grapheme ([70a6e66](https://github.com/fulldecent/zellij-layout-manager-ng/commit/70a6e66e26aa4c637d9f52cfb75bed55cbe68142))
* keep a layout in the list when delete fails ([20b5873](https://github.com/fulldecent/zellij-layout-manager-ng/commit/20b58731afa691827c1cf1d79248bc74b74ae773))
* pad layout rows by grapheme width ([2391314](https://github.com/fulldecent/zellij-layout-manager-ng/commit/23913142cda73b08e223f4c7e32319c8bd6f7c31))
* reset layout scope after deleting the selected file ([34d5297](https://github.com/fulldecent/zellij-layout-manager-ng/commit/34d52978d5607235ba7a96b5824bf4f4b5b77aee))

## [1.1.0](https://github.com/fulldecent/zellij-layout-manager-ng/compare/v1.0.0...v1.1.0) (2026-12-02)


### Features

* attest the download URL and the latest manifest ([2b9e787](https://github.com/fulldecent/zellij-layout-manager-ng/commit/2b9e787c5b81372efc23b33696234d474622a183))
* paint hover from the theme ribbon ([e35d7d7](https://github.com/fulldecent/zellij-layout-manager-ng/commit/e35d7d740a722b2c389ac1658d13b8f4d59d4d41))
* paint hover from the theme ribbon ([8db6e65](https://github.com/fulldecent/zellij-layout-manager-ng/commit/8db6e6538ac42cd2d210a23472d60c27316b169f))


### Bug Fixes

* guard draft recovery against the wrong release ([b525ad6](https://github.com/fulldecent/zellij-layout-manager-ng/commit/b525ad68bc62e1858bfd5ac3e854151bfb3e430c))
* make the latest reference a valid resource descriptor ([e92eaa4](https://github.com/fulldecent/zellij-layout-manager-ng/commit/e92eaa4cd832afef5052efde6312f7c951b0262e))
* page through stored bundles and keep a valid draft ([d78ff06](https://github.com/fulldecent/zellij-layout-manager-ng/commit/d78ff06315c5aca7cf6f918ad9c1a095053226c5))
* publish a recovered draft on the verified commit ([329c026](https://github.com/fulldecent/zellij-layout-manager-ng/commit/329c026c260f05c4301dff433f80cf708be0a95f))
* publish a verified draft and delete a broken one ([8094604](https://github.com/fulldecent/zellij-layout-manager-ng/commit/8094604fae2df7bfc6258efb75e7f0c0037702bb))
* publish the release before storing its attestations ([df90bc2](https://github.com/fulldecent/zellij-layout-manager-ng/commit/df90bc2094674a114dc712fbff03ae2ce1538989))
* recover a draft before its tag exists ([3016dbf](https://github.com/fulldecent/zellij-layout-manager-ng/commit/3016dbfd627d3393c36962dc8874f37ff8db6355))
* require the stored attestation to match the local bundle ([64899d7](https://github.com/fulldecent/zellij-layout-manager-ng/commit/64899d7b0035d75a04c8b516bc01575cbc6c6c6f))
* resume attestation upload from the published sidecar ([b1ce541](https://github.com/fulldecent/zellij-layout-manager-ng/commit/b1ce54186f8533d1333311a97f3e761722861f70))
* show the layout list in the screenshot ([e7c394b](https://github.com/fulldecent/zellij-layout-manager-ng/commit/e7c394b93c2a609ceee340a0fc1ec57998000427))

## 1.0.0 (2026-11-25)


### Features

* add a window for opening, applying, and recording layouts ([7ff24ee](https://github.com/fulldecent/zellij-layout-manager-ng/commit/7ff24eeacd72d8d33137d6528fa2a42ffd7233e9))


### Miscellaneous Chores

* count unreleased layout work toward 1.0.0 ([4b15ea4](https://github.com/fulldecent/zellij-layout-manager-ng/commit/4b15ea4cdb059d21b01db3326a7a52a3c5afd906))

## Changelog

## Unreleased

- The list shows layout files and the built-in layouts `default`, `compact`, `classic`, `strider`, and `disable-status-bar`.
- Enter opens the selection as new tabs. `⌥W` applies it to the session. Apply To Tab chooses the current tab or every tab. Unmatched Terminals and Unmatched Plugins start on Close.
- Import keeps the pasted or typed layout on the page and parses it.
- Key names on the bar use ENTER, ESC, TAB, and DEL.
- A layout page shows its tabs and panes. A file can be edited, renamed, or deleted. A file that failed to parse shows the diagnostic.
- New records the current session or imports pasted KDL.
