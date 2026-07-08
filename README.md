## authorization-app-practice

## 概要

COACHTECH 教材 Tutorial 10-3「認可機能　ハンズオン演習」で作成した成果物です。

- 自分の投稿のみ編集・削除ができる
- 他人の投稿には編集・削除ボタンが表示されない
- 他人の投稿を直接URL指定で編集・削除しようとすると403エラーになる

## 使用技術

- PHP 8.x
- Laravel 10.x
- Policy / Gate（認可）
- Laravel Fortify（認証）

## 学んだこと

- sail artisan make:policy PostPolicy --model=Post
  を使ってポリシーを生成
  =>update/deleteメソッドを実装
  =>PostControllerで$this->authorize()を追加
  =>Bladeで@canディレクティブを追加の順番で実装

- @can @endcan の＠の記述もれに気を付ける

## 動作確認

- http://localhost にアクセス
- 「ログイン」をクリック
- usera@example.com / password でログイン
- 投稿一覧が表示されることを確認
