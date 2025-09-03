
# Rails初学者ガイド

## Rails とは

Ruby on Rails（略してRails）は、Rubyで書かれたWebアプリケーションフレームワークです。「設定より規約」の原則に基づき、効率的なWeb開発を可能にします。

## プロジェクト構成の説明

このRailsアプリケーションは以下のような構造になっています：

### 📁 主要なディレクトリ

#### `/app` - アプリケーションの核となるディレクトリ
```
app/
├── controllers/     # リクエストを処理し、レスポンスを返す
├── models/         # データベースとのやり取りやビジネスロジック
├── views/          # ユーザーに見せる画面（HTML）
├── helpers/        # ビューで使うヘルパーメソッド
├── assets/         # CSS、JavaScript、画像などの静的ファイル
├── jobs/           # バックグラウンドで実行されるジョブ
└── mailers/        # メール送信機能
```

#### `/config` - 設定ファイル
```
config/
├── routes.rb       # URL と コントローラーを結ぶルーティング設定
├── database.yml    # データベース接続設定
├── application.rb  # アプリケーション全体の設定
└── environments/   # 環境別設定（development, production, test）
```

#### `/db` - データベース関連
```
db/
├── migrate/        # データベース変更履歴（マイグレーションファイル）
├── seeds.rb        # 初期データを投入するスクリプト
└── schema.rb       # 現在のデータベース構造
```

#### その他の重要なディレクトリ
- `/public` - 静的ファイル（画像、CSS、JSなど）の公開ディレクトリ
- `/test` - テストファイル
- `/lib` - 自作のライブラリやモジュール
- `/log` - ログファイル
- `/tmp` - 一時ファイル

### 📋 重要なファイル

- `Gemfile` - 使用するgemの一覧
- `config.ru` - Webサーバーとの接続設定
- `Rakefile` - Rakeタスク定義

## Rails の処理の流れ（リクエストからレスポンスまで）

```
1. ユーザーがブラウザでURLにアクセス
     ↓
2. routes.rb でルーティングをチェック
     ↓
3. 該当するコントローラーのアクションを実行
     ↓
4. 必要に応じてモデルでデータベース操作
     ↓
5. ビューでHTML生成
     ↓
6. ユーザーのブラウザに結果を返す
```

### 具体的な例

例えば、ユーザーが `http://localhost:3000/users` にアクセスした場合：

1. **ルーティング** (`config/routes.rb`)
   ```ruby
   get '/users' => 'users#index'
   ```

2. **コントローラー** (`app/controllers/users_controller.rb`)
   ```ruby
   class UsersController < ApplicationController
     def index
       @users = User.all  # モデルからデータを取得
     end
   end
   ```

3. **モデル** (`app/models/user.rb`)
   ```ruby
   class User < ApplicationRecord
     # データベースのusersテーブルと連携
   end
   ```

4. **ビュー** (`app/views/users/index.html.erb`)
   ```erb
   <h1>ユーザー一覧</h1>
   <% @users.each do |user| %>
     <p><%= user.name %></p>
   <% end %>
   ```

## MVC アーキテクチャ

RailsはMVC（Model-View-Controller）パターンを採用しています：

### 🎯 Model（モデル）
- **役割**: データの管理とビジネスロジック
- **場所**: `app/models/`
- **例**: ユーザー情報の保存、バリデーション

### 👁️ View（ビュー）
- **役割**: ユーザーインターフェースの表示
- **場所**: `app/views/`
- **例**: HTML、JSON、XMLの生成

### 🎮 Controller（コントローラー）
- **役割**: ユーザーの入力を受け取り、モデルとビューを制御
- **場所**: `app/controllers/`
- **例**: フォームの処理、認証、ページ遷移

## 開発環境とファイル

### 現在のプロジェクトの特徴

このプロジェクトは以下の特徴があります：

- **Rails 8.0** を使用
- **PostgreSQL** をデータベースに使用
- **Turbo & Stimulus** でSPAライクな体験を提供
- **Docker** 対応（Dockerfile、docker-compose.yml）
- **Kamal** でデプロイ対応

### 開発を始める前に

1. **gemのインストール**
   ```bash
   bundle install
   ```

2. **データベース作成**
   ```bash
   rails db:create
   rails db:migrate
   ```

3. **サーバー起動**
   ```bash
   rails server
   ```

## 次のステップ

1. **簡単なページを作ってみる**
   - コントローラーを作成
   - ルーティングを追加
   - ビューファイルを作成

2. **データベースを使ってみる**
   - モデルを作成
   - マイグレーションファイルを作成
   - データの保存・取得

3. **フォームを作ってみる**
   - ユーザー入力の受け取り
   - バリデーション
   - エラーハンドリング

頑張って学習してください！ 🚀