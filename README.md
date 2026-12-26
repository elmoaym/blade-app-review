# blade-app-review

## 概要

COACHTECH 教材 Tutorial 9-2-5「Bladeテンプレート - ハンズオン演習」の復習として作成した成果物です。

提供されたBladeファイルを読み解き、商品名・カテゴリ・価格・在庫状況を表示する商品一覧ページを作成しました。

## 使用技術

- PHP 8.x
- Laravel 10.x
- Blade テンプレート
- Laravel Sail（Docker）

## 学んだこと

- Bladeファイルを読み、Controllerから渡す必要があるデータを特定する方法
- `collect()` と `(object)` を使って商品データを用意する方法
- ControllerからViewにデータを渡し、商品一覧を表示する方法

## 動作確認

1. `sail up -d` で開発環境を起動する
2. ブラウザで `http://localhost:8001/products` にアクセスする
3. 商品3件の情報、在庫状況、最終更新日時が表示されることを確認する
