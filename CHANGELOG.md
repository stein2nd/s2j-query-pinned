# S2J Query Pinned - CHANGELOG

## unreleased

### Fixed

* `includes/` 未実装の間も `npm run lint:php` が落ちないよう、`includes/Plugin.php` のプレースホルダとプラグイン本体・`uninstall.php` の最小ヘッダーを追加した。`phpcs.xml.dist` / `phpcs.wpcs.xml.dist` を S2J Content Dates に合わせた。

## 0.0.1 - 2026-12-22

### Fixed

* `src/` 未実装の間も `npm run lint` が落ちないよう、ESLint に `--no-error-on-unmatched-pattern`、Stylelint に `--allow-empty-input` を付けた。空だった `eslint.config.js` を S2J Content Dates と同型の設定にした。

### Added

* `.cursor/rules/japanese-locale.mdc`: Cursor エージェント向け日本語ロケールルール (中国語・簡体字語彙の混入防止。README、`docs/**`、CHANGELOG 等)
* `scripts/sync-package-lock-version.mjs` と npm `version:sync:lock` / `version:check:lock`: `package.json` の `version` を `package-lock.json` のルートバージョンに同期 (`--check` で差分のみ検証)
* `scripts/apply-heading-tags.py` と npm `docs:heading-tags`: `docs_mod/**`・`docs/**` の ATX 見出しに `{@<doc>:s…}` 形式のタグを付与 (`CHANGELOG.md` は対象外。コードブロック内、各ファイル先頭見出しも対象外)

### Changed

* **repo**: `.gitignore`: ローカル向け `*.code-workspace` を除外し、共有 `.cursor/rules/**` を追跡対象に含める
* 開発依存 npm を更新 (Rollup v5、Sass v2、Vite v8.4.5、`@s2j/docs-linter` v1.0.41、ESLint v10.17、`@typescript-eslint/*` v8.76、`@wordpress/*` パッチ版等)
* Composer 開発依存を更新 (`wordpress-stubs` v6.9.12、`nikic/php-parser` v5.10.0等、`composer.lock`)

## 0.0.1 - 2026-11-20

### Changed

* GitHub Actions を Node.js v24にそろえ、`actions/checkout@v5` と `actions/setup-node@v5` に更新 (`docs-lint.yml`、`phpunit.yml`、`dist-zip.yml`)。配布 zip は `actions/upload-artifact@v6` を使う。
* 開発依存 npm を更新 (`@wordpress/components` v45、Stylelint v18.1、`stylelint-config-standard-scss` v18、Vite v8.3.8、Rollup v4.68.7、`@s2j/docs-linter` v1.0.34、`@typescript-eslint/*` v8.73.0等)
* Composer 開発依存の PHPStan を v2.3.7、PHPUnit を v9.6.39に更新 (`composer.lock`)

## 0.0.1 - 2026-11-05

### Changed

* 開発依存 npm を更新 (`@wordpress/block-editor` v20、`@wordpress/components` v44、Stylelint v18、Vite v8.3.6、Rollup v4.67.5、`@s2j/docs-linter` v1.0.32等)
* Composer 開発依存の PHPStan を v2.3.5に更新 (`composer.lock`)

## 0.0.1 - 2026-10-30

### Changed

* 開発依存 npm を更新 (`@s2j/docs-linter` v1.0.31、Rollup v4.66.0、Sass v1.107.0、`@typescript-eslint/*` v8.72.1等)
* Composer 開発依存の PHPStan を v2.3.4に更新 (`composer.lock`)

## 0.0.1 - 2026-10-26

### Changed

* `makejson` のデフォルトを purge ありにし、孤児 JED を削除する。`--no-purge` は `makejson:keep` のみにした。
* `languages/*-{32hex}.json` (JED) はコミット対象のままとし、`.gitignore` に方針コメントを足した。
* `vite.config.ts` に wp-plugin-spec I18N 向けのプレースホルダと参照コメントを置いた。

## 0.0.1 - 2026-10-24

### Added

* `phpunit.unit.xml.dist` とユニット PHPUnit のスモークテストを追加。CI は WordPress 未起動の `composer test:unit` を実行する。
* `package.json` に `phpunit:wp-env` を追加し、GitHub Actions「PHPUnit」が未定義 script で落ちないようにした。

### Changed

* WordPress [必須要件](https://ja.wordpress.org/about/requirements/)に合わせ、実行環境の PHP 下限を v8.3にそろえた。`composer.json`、`phpcs.xml.dist`、`phpstan.neon.dist`、`.github/workflows/phpunit.yml`、`.github/workflows/dist-zip.yml`、`docs_mod/specs.md`、`README.md` を更新した。
* GitHub Actions「docs-lint」の paths に `composer.json` を追加した。

## 0.0.1 - 2026-10-15

### Added

* GitHub Actions に配布 zip ビルド (`dist-zip.yml`) と PHPUnit (`phpunit.yml`) を追加
* `tools/dist/make-dist-zip.mjs` で本番ビルドから配布 zip を生成

### Changed

* 開発依存 npm を更新 (React v19.3.1、Rollup v4.64.7、`@s2j/docs-linter` v1.0.29、`@typescript-eslint/*` v8.71.2等)
* textlint の許可パターンに `#status-*` アンカー ID を追加

## 0.0.1 - 2026-10-11

### Changed

* 開発依存 npm を更新 (`@wordpress/components` v42、`@wordpress/element` v9、Vite v8.3.4、Rollup v4.64.5、`@typescript-eslint/*` v8.71.1等)
* 開発依存の `braces` v3.0.3 (GHSA-vfj7-8cjw-p6xm) は修正版が未公開のため、深刻度 high の指摘7件 (CVE-2026-93687) は残す。

## 0.0.1 - 2026-10-10

### Changed

* 仕様ドラフトの Archive 組立手順で、「サービスへ渡す」を「サービスに渡す」にした。

## 0.0.1 - 2026-10-08

### Changed

* 仕様ドラフトの文言を、ドキュメント lint に合わせた。「とき」は「場合」または「際」、「次」は「下記」にした。

## 0.0.1 - 2026-10-05

### Changed

* 仕様ドラフトで、一覧のピン留め列を初版に含めた。初期値は出さない。サイト全体の `s2j_query_pinned_column` と、タイプごとの `show_column` で出し分ける。添付ファイルの列はメディアライブラリに出す。
* Composer の `s2j/query-pinned-service` は、S2J Slug Generater と同じく Packagist のパッケージ名だけで require する。
* `show_ui` だけで `public` ではない CPT も、設定の表に出す。
* 固定記事の Query Loop は、「ピン留めを先頭にする」の初期値を off にし、そのブロックだけ on にできる。
* アンインストールで消す対象に、オプション `s2j_query_pinned_column` を加えた。

## 0.0.1 - 2026-10-04

### Added

* プラグイン仕様ドラフトを `docs_mod/specs.md` に記載
* npm v12以降向けに `.npmrc` の `allow-git=all` と `package.json` の `allowScripts` を追加

### Changed

* 開発依存の `braces` v3.0.3 (GHSA-vfj7-8cjw-p6xm: 深くネストしたパターンで Node.js プロセスが終了する) は修正版が未公開のため、深刻度 high の指摘7件 (CVE-2026-93687) は残す。
