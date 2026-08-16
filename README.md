## 概要
COACHTECH 教材 Tutorial 10-1-6 認証機能 ハンズオン演習 で作成した成果物です。
Laravel Fortifyを使ったログイン・ログアウト・ユーザー登録機能と、認証が必要なダッシュボードを作成しました。

## 使用技術
- PHP 8.5
- Laravel 10.0
- Laravel Fortify（認証）
- MySQL

## 学んだこと
- Laravel Fortifyを使ったログイン・ログアウト・ユーザー登録機能の基本構造
- auth()ヘルパーを使った認証ユーザーの取得の仕方
- authミドルウェアを使ってルートを保護する方法

## 動作確認
./vendor/bin/sail up -dでsailを起動し http://localhost/register にアクセスする。