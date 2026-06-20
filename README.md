# relation-app-practice

## 概要
COACHTECH 教材 Tutorial 9-5「リレーション ハンズオン演習」で作成した成果物です。
リレーションを使ったブログシステムを作成しました。
投稿に１対多のコメントと、多対多のタグを関連付けました。

## 使用技術
- PHP 8.x
- Laravel 10.x
- Eloquent ORM（hasMany / belongsTo / belongsToMany）
- MySQL
- migration
- relation
- Tinker
- GitHub

## 学んだこと
- リレーションを使った実装について、１対多・多対多の考え方を学びました。
- Tinkerでテストデータを作成する手順を学びました。
- N+1問題の概念とそれを解決するための、Eager Loadingについて学びました。

## 動作確認
  ### 環境構築について
  - ブラウザで http://localhost にアクセスし、Laravelのウェルカムページが表示されることを確認しました。

  ### ブログシステムについて
  - ブラウザで http://localhost/posts にアクセスし、投稿一覧・コメント・タグ数の表示、絞り込み機能有無、詳細ページへの遷移が出来ていることを確認しました。
