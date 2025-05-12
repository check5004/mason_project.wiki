# Wiki Documentation for https://github.com/check5004/mason_project

Generated on: 2025-05-12 04:26:25

## Table of Contents

- [プロジェクト概要とセットアップ](#page-1)
- [isd_clean_architecture ブリックの詳細](#page-2)
- [アーキテクチャ概要](#page-3)
- [主要コンポーネントとデータフロー](#page-4)
- [テスト戦略](#page-5)
- [トラブルシューティングと既知の問題](#page-6)

<a id='page-1'></a>

## プロジェクト概要とセットアップ

### Related Files

- `README.md`
- `isd_clean_architecture/README.md`

### Related Pages

Related topics: [isd_clean_architecture ブリックの詳細](#page-2), [アーキテクチャ概要](#page-3)

## プロジェクト概要とセットアップ

このページでは、Flutterアプリケーション開発のためのテンプレートを提供するMasonブリックプロジェクトの概要とセットアップについて説明します。このプロジェクトは、ボイラープレートコードの作成時間を削減し、一貫性のあるコードベースを維持することを目的としています。

### プロジェクトの目的と機能

このプロジェクトは、Flutterアプリケーション開発における初期設定の手間を省き、開発者がビジネスロジックに集中できるように設計されています。主な機能は以下の通りです。

*   **再利用可能なプロジェクト構造**: クリーンアーキテクチャに基づいたディレクトリ構造を自動生成します。
*   **必要なパッケージの自動インストール**: プロジェクトに必要な依存関係を自動的にインストールします。
*   **コード生成の設定**: Freezed、json\_serializableなどのコード生成ツールを事前に設定します。

<p>ソース: <a href="https://github.com/check5004/mason_project/blob/main/README.md" target="_blank" rel="noopener noreferrer" class="mb-1 mr-1 inline-flex items-stretch font-mono text-xs !no-underline">README.md</a></p>

### 提供しているブリック

このリポジトリで提供している主なブリックは`isd_clean_architecture`です。

| ブリック名                 | 説明                                                                     | 機能                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 

### 1. Mason CLIのインストール

Mason CLIをまだインストールしていない場合は、以下のコマンドを実行してインストールします。

```bash
dart pub global activate mason_cli
```

### 2. テンプレートの使用方法

GitHubリポジトリから直接インストールする方法を推奨します。

```bash
mason add -g isd_clean_architecture --git-url https://github.com/check5004/mason_project --git-path isd_clean_architecture
```

これにより、`isd_clean_architecture`ブリックがグローバルにインストールされます。

### 3. プロジェクトの生成

以下のコマンドを実行して、新しいFlutterプロジェクトを生成します。

```bash
mason make isd_clean_architecture -o ~/path/to/your_project_directory
```

`-o`オプションは、プロジェクトの出力先ディレクトリを指定します。

### 4. プロンプトへの応答

プロジェクト生成時に、いくつかのプロンプトが表示されます。

*   **プロジェクト名**: アプリケーションの識別子として使用されます。
*   **Flutterバージョン**: 使用するFlutter SDKのバージョンを指定します。
*   **プラットフォーム**: サポートするプラットフォーム（iOS、Androidなど）を指定します。

### 5. プロジェクトのセットアップ

プロジェクトが生成されたら、以下の手順に従ってセットアップを完了します。

```bash
cd your_project_directory
flutter pub get
flutter pub run build_runner build --delete-conflicting-outputs
flutter run
```

<p>ソース: <a href="https://github.com/check5004/mason_project/blob/main/README.md" target="_blank" rel="noopener noreferrer" class="mb-1 mr-1 inline-flex items-stretch font-mono text-xs !no-underline">README.md</a></p>

### プロジェクト構造

`isd_clean_architecture`ブリックは、以下のディレクトリ構造を生成します。

```
lib/
  ├── main.dart            # アプリケーションのエントリーポイント
  ├── core/                # アプリケーションのコア機能
  │   ├── constants/       # 定数とアプリケーション設定
  │   ├── exceptions/      # 例外クラス
  │   ├── network/         # ネットワーク関連（インターセプターなど）
  │   └── utils/           # ユーティリティ関数
  ├── data/                # データレイヤー
  │   ├── datasources/     # データソース（APIクライアントなど）
  │   ├── models/          # データモデル（Freezedモデルなど）
  │   ├── repositories/    # リポジトリの実装
  │   └── local/           # ローカルデータ関連
  ├── domain/              # ドメインレイヤー
  │   ├── entities/        # ドメインエンティティ
  │   ├── repositories/    # リポジトリのインターフェース
  │   └── use_cases/       # ビジネスロジックをカプセル化
  ├── presentation/        # プレゼンテーションレイヤー
  │   ├── view_models/     # ViewModel（Riverpodによる状態管理）
  │   ├── views/           # 画面単位のView
  │   └── widgets/         # 再利用可能なカスタムWidget
  ├── di/                  # 依存性注入
  └── routes/              # ルーティング(go_router)
```

<p>ソース: <a href="https://github.com/check5004/mason_project/blob/main/isd_clean_architecture/__brick__/README.md" target="_blank" rel="noopener noreferrer" class="mb-1 mr-1 inline-flex items-stretch font-mono text-xs !no-underline">isd\_clean\_architecture/\_\_brick\_\_/README.md</a></p>

### 依存関係

このプロジェクトでは、以下の主要なパッケージを使用しています。

*   **UI/UX**: `flex_color_scheme`, `material_symbols_icons`, `awesome_dialog`, `google_fonts`
*   **状態管理**: `hooks_riverpod`, `riverpod_annotation`
*   **ルーティング**: `go_router`
*   **データ処理**: `freezed`, `json_serializable`
*   **ネットワーク通信**: `dio`, `retrofit`, `connectivity_plus`
*   **ローカルストレージ**: `shared_preferences`, `sqflite`
*   **開発ツール**: `talker_flutter`, `talker_dio_logger`

<p>ソース: <a href="https://github.com/check5004/mason_project/blob/main/isd_clean_architecture/__brick__/README.md" target="_blank" rel="noopener noreferrer" class="mb-1 mr-1 inline-flex items-stretch font-mono text-xs !no-underline">isd\_clean\_architecture/\_\_brick\_\_/README.md</a></p>

### コーディング規約

プロジェクトでは、以下のコーディング規約に従います。

*   **命名規則**: パスカルケース（クラス）、キャメルケース（変数・メソッド）
*   **ファイル名**: スネークケース
*   **状態管理**: Riverpodのみを使用し、setState使用は避ける
*   **テスト**: ビジネスロジックには単体テストを作成

<p>ソース: <a href="https://github.com/check5004/mason_project/blob/main/isd_clean_architecture/__brick__/README.md" target="_blank" rel="noopener noreferrer" class="mb-1 mr-1 inline-flex items-stretch font-mono text-xs !no-underline">isd\_clean\_architecture/\_\_brick\_\_/README.md</a></p>

### Windowsでの既知の問題

Windows環境では、`fvm use`コマンドで処理が停止する問題が報告されています。以下の手順で回避できます。

1.  `mason make`コマンドを実行してテンプレートファイルを生成します。
2.  `fvm use`コマンドで処理が止まったら、`Ctrl+C`を押して処理を中断します。
3.  以下のコマンドを手動で実行して、プロジェクトのセットアップを完了させます。

```bash
cd your_project_directory
flutter create --platforms=ios,android . --project-name=your_app_name
flutter pub add hooks_riverpod flutter_hooks riverpod_annotation go_router ...
flutter pub add --dev build_runner freezed json_serializable riverpod_generator ...
flutter pub run build_runner build --delete-conflicting-outputs
```

<p>ソース: <a href="https://github.com/check5004/mason_project/blob/main/README.md" target="_blank" rel="noopener noreferrer" class="mb-1 mr-1 inline-flex items-stretch font-mono text-xs !no-underline">README.md</a></p>

### 依存関係のインストール

プロジェクトに必要なパッケージをインストールします。

```bash
flutter pub get
```

### コード生成

Freezedやjson\_serializableなどのコード生成を実行します。

```bash
flutter pub run build_runner build --delete-conflicting-outputs
```

### アーキテクチャ概要

このプロジェクトのアーキテクチャを視覚的に表現した図を以下に示します。

```mermaid
graph TD
    subgraph Presentation Layer
        ViewModel[ViewModel]
        View[View]
    end

    subgraph Domain Layer
        UseCase[UseCase]
        Entity[Entity]
        RepositoryInterface[Repository Interface]
    end

    subgraph Data Layer
        RepositoryImpl[Repository Implementation]
        DataSource[Data Source]
        Model[Model]
    end

    subgraph Core Layer
        CoreUtils[Core Utilities]
        CoreExceptions[Core Exceptions]
    end

    View --> ViewModel
    ViewModel --> UseCase
    UseCase --> RepositoryInterface
    RepositoryInterface --> RepositoryImpl
    RepositoryImpl --> DataSource
    DataSource --> Model
    RepositoryImpl --> CoreExceptions
    ViewModel --> CoreExceptions
    DataSource --> CoreUtils
    RepositoryImpl --> CoreUtils
```

この図は、各レイヤー間の依存関係とデータの流れを示しています。プレゼンテーションレイヤーはドメインレイヤーに依存し、ドメインレイヤーはデータレイヤーに依存します。コアレイヤーは他のすべてのレイヤーから独立しています。

### シーケンス図

```mermaid
sequenceDiagram
    participant User
    participant View
    participant ViewModel
    participant UseCase
    participant Repository
    participant DataSource

    User->>View: Interaction (e.g., button press)
    activate View
    View->>ViewModel: Call ViewModel method
    activate ViewModel
    ViewModel->>+UseCase: Execute UseCase
    activate UseCase
    UseCase->>+Repository: Get data
    activate Repository
    Repository->>+DataSource: Fetch data from API/DB
    activate DataSource
    DataSource-->>-Repository: Return data
    deactivate DataSource
    Repository-->>-UseCase: Return data
    deactivate Repository
    UseCase-->>-ViewModel: Return data
    deactivate UseCase
    ViewModel->>View: Update UI
    View-->>User: Display updated UI
    deactivate View
    deactivate ViewModel
```

このシーケンス図は、ユーザーインタラクションからデータソースまでの処理の流れを示しています。

### まとめ

このプロジェクトは、Flutterアプリケーション開発を効率化し、高品質なコードベースを維持するための強力なツールです。Masonブリックを使用することで、開発者はボイラープレートコードの作成に費やす時間を削減し、アプリケーションのビジネスロジックに集中することができます。


---

<a id='page-2'></a>

## isd_clean_architecture ブリックの詳細

### Related Files

- `isd_clean_architecture/README.md`
- `isd_clean_architecture/__brick__/lib/`

### Related Pages

Related topics: [アーキテクチャ概要](#page-3), [主要コンポーネントとデータフロー](#page-4)

## isd_clean_architecture ブリックの詳細

このページでは、[check5004/mason_project](https://github.com/check5004/mason_project) リポジトリで提供されている `isd_clean_architecture` ブリックの詳細について説明します。このブリックは、クリーンアーキテクチャに基づいた Flutter アプリケーションのテンプレートを生成し、プロジェクトの初期セットアップを効率化することを目的としています。

### 目的と機能

`isd_clean_architecture` ブリックは、以下の機能を提供します。

*   **クリーンアーキテクチャベースのプロジェクト構造の自動生成**: データ層、ドメイン層、プレゼンテーション層に分離された構造を自動的に作成します。
*   **必要なパッケージの自動インストール**: 状態管理、UI、ネットワーク通信など、一般的な Flutter 開発に必要なパッケージを自動的にインストールします。
*   **コード生成の設定**: `freezed`, `json_serializable`, `riverpod_generator` などのコード生成ツールを設定し、開発効率を向上させます。
*   **カスタマイズ可能な設定**: プロジェクト名、Flutter バージョン、対応プラットフォームなどをカスタマイズできます。

このブリックを使用することで、開発者はプロジェクトの初期段階でアーキテクチャ設計に時間を費やすことなく、ビジネスロジックの実装に集中できます。

### ファイル構成

`isd_clean_architecture` ブリックは、以下のファイルとディレクトリで構成されています。

*   **`isd_clean_architecture/README.md`**: ブリックの説明、インストール方法、使い方などが記載されています。
    <p>Sources: <a href="https://github.com/check5004/mason_project/blob/main/isd_clean_architecture/README.md" target="_blank" rel="noopener noreferrer" class="mb-1 mr-1 inline-flex items-stretch font-mono text-xs !no-underline">SOURCE_DISPLAY</a></p>
*   **`isd_clean_architecture/brick.yaml`**: ブリックの設定ファイル。名前、説明、バージョン、変数などが定義されています。
    <p>Sources: <a href="https://github.com/check5004/mason_project/blob/main/isd_clean_architecture/brick.yaml" target="_blank" rel="noopener noreferrer" class="mb-1 mr-1 inline-flex items-stretch font-mono text-xs !no-underline">SOURCE_DISPLAY</a></p>
*   **`isd_clean_architecture/__brick__/`**: テンプレートファイルが格納されているディレクトリ。このディレクトリ内のファイルが、`mason make` コマンドによって生成されます。
    *   **`isd_clean_architecture/__brick__/lib/`**: Flutter アプリケーションのソースコードが格納されているディレクトリ。
        <p>Sources: <a href="https://github.com/check5004/mason_project/blob/main/isd_clean_architecture/__brick__/lib/" target="_blank" rel="noopener noreferrer" class="mb-1 mr-1 inline-flex items-stretch font-mono text-xs !no-underline">SOURCE_DISPLAY</a></p>
    *   **`isd_clean_architecture/__brick__/lib/core/`**: アプリケーションのコア機能を提供するファイルが格納されているディレクトリ。
    *   **`isd_clean_architecture/__brick__/lib/data/`**: データ層に関連するファイルが格納されているディレクトリ。
    *   **`isd_clean_architecture/__brick__/lib/domain/`**: ドメイン層に関連するファイルが格納されているディレクトリ。
    *   **`isd_clean_architecture/__brick__/lib/presentation/`**: プレゼンテーション層に関連するファイルが格納されているディレクトリ。
    *   **`isd_clean_architecture/__brick__/lib/di/`**: 依存性注入に関連するファイルが格納されているディレクトリ。
    *   **`isd_clean_architecture/__brick__/lib/routes/`**: ルーティングに関連するファイルが格納されているディレクトリ。
*   **`isd_clean_architecture/hooks/`**: ブリックの生成前後の処理をカスタマイズするためのフックが格納されているディレクトリ。

### クリーンアーキテクチャの構造

`isd_clean_architecture` ブリックは、クリーンアーキテクチャの原則に基づいて、アプリケーションを以下の層に分離します。

*   **プレゼンテーション層 (Presentation Layer)**: UI と状態管理を担当します。
*   **ドメイン層 (Domain Layer)**: ビジネスロジックを担当します。
*   **データ層 (Data Layer)**: データソース (API、データベースなど) とのやり取りを担当します。
*   **コア層 (Core Layer)**: アプリケーション全体で使用される共通の機能を提供します。

各層は、疎結合になるように設計されており、依存性の方向は内側に向かうように制御されています。これにより、各層の独立性が高まり、テスト容易性、保守性、柔軟性が向上します。

### `brick.yaml` の詳細

`brick.yaml` ファイルは、`isd_clean_architecture` ブリックの設定を定義します。

```yaml
name: isd_clean_architecture
description: Mason CLI を使用して作成された新しい brick。ISDアプリの基本アーキテクチャを設定し、必要なプラグインを自動インストールします。
version: 0.1.0+1
environment:
  mason: ">=0.1.0 <0.2.0"
vars:
  project_name:
    type: string
    description: プロジェクト名 (アプリID)
    prompt: プロジェクト名を入力してください（出力先ディレクトリ名がデフォルトで使用されます）
  flutter_version:
    type: string
    description: FVMで使用するFlutterのバージョン。このテンプレートはFlutter 3.29.2 で作成されています。
    default: 3.29.2
    prompt: 使用するFlutterのバージョンを入力してください（例： 3.29.2）
  platforms:
    type: string
    description: 対応するプラットフォーム。flutter createの --platforms オプションで指定します。カンマ区切りで複数指定できます。
    default: ios,android
    prompt: 対応するプラットフォームを入力してください（例： ios,android）
```

このファイルでは、ブリックの名前、説明、バージョン、および変数が定義されています。変数は、`mason make` コマンド実行時にユーザーに入力を求めるために使用されます。

### `lib/` ディレクトリの構造

`isd_clean_architecture/__brick__/lib/` ディレクトリには、Flutter アプリケーションのソースコードが格納されています。以下は、主要なディレクトリとその内容です。

*   **`core/`**: アプリケーションのコア機能を提供します。
    *   `constants/`: 定数とアプリケーション設定
    *   `exceptions/`: 例外クラス
    *   `network/`: ネットワーク関連（インターセプターなど）
    *   `utils/`: ユーティリティ関数
*   **`data/`**: データ層に関連するファイルが格納されています。
    *   `datasources/`: データソース (API クライアントなど)
    *   `models/`: データモデル (Freezed モデルなど)
    *   `repositories/`: リポジトリの実装
    *   `local/`: ローカルデータ関連
*   **`domain/`**: ドメイン層に関連するファイルが格納されています。
    *   `entities/`: ドメインエンティティ
    *   `repositories/`: リポジトリのインターフェース
    *   `use_cases/`: ビジネスロジックをカプセル化
*   **`presentation/`**: プレゼンテーション層に関連するファイルが格納されています。
    *   `view_models/`: ViewModel (Riverpod による状態管理)
    *   `views/`: 画面単位の View
    *   `widgets/`: 再利用可能なカスタム Widget
*   **`di/`**: 依存性注入に関連するファイルが格納されています。
*   **`routes/`**: ルーティングに関連するファイルが格納されています。

### 依存関係の注入 (DI)

`isd_clean_architecture` ブリックでは、依存性の注入に Riverpod を使用しています。`di/` ディレクトリには、プロバイダーが定義されており、各層のコンポーネントに必要な依存関係を提供します。

### 統合方法

`isd_clean_architecture` ブリックは、以下の手順でプロジェクトに統合できます。

1.  Mason CLI をインストールします。

    ```bash
    dart pub global activate mason_cli
    ```

2.  ブリックをグローバルにインストールします。

    ```bash
    mason add -g isd_clean_architecture --git-url https://github.com/check5004/mason_project --git-path isd_clean_architecture
    ```

3.  プロジェクトを生成します。

    ```bash
    mason make isd_clean_architecture -o プロジェクト作成先パス
    ```

4.  プロンプトに従って必要な情報を入力します。
5.  作成されたプロジェクトディレクトリに移動します。

    ```bash
    cd プロジェクト作成先パス
    ```

6.  Flutter パッケージを取得します。

    ```bash
    flutter pub get
    ```

7.  コード生成を実行します。

    ```bash
    flutter pub run build_runner build --delete-conflicting-outputs
    ```

8.  アプリケーションを実行します。

    ```bash
    flutter run
    ```

### シーケンス図

以下は、`isd_clean_architecture` ブリックを使用してプロジェクトを生成する際のシーケンス図です。

```mermaid
sequenceDiagram
  participant User
  participant MasonCLI
  participant isd_clean_architecture Brick
  participant Flutter
  
  User->>MasonCLI: mason make isd_clean_architecture -o project_dir
  activate MasonCLI
  MasonCLI->>isd_clean_architecture Brick: テンプレートファイルを要求
  activate isd_clean_architecture Brick
  isd_clean_architecture Brick-->>MasonCLI: テンプレートファイルを提供
  deactivate isd_clean_architecture Brick
  MasonCLI->>User: プロジェクト名などの入力を要求
  User->>MasonCLI: 入力値を送信
  MasonCLI->>Flutter: flutter create --platforms ... project_dir
  activate Flutter
  Flutter-->>MasonCLI: プロジェクト作成完了
  deactivate Flutter
  MasonCLI->>Flutter: flutter pub get
  activate Flutter
  Flutter-->>MasonCLI: パッケージ取得完了
  deactivate Flutter
  MasonCLI->>Flutter: flutter pub run build_runner build --delete-conflicting-outputs
  activate Flutter
  Flutter-->>MasonCLI: コード生成完了
  deactivate Flutter
  MasonCLI-->>User: プロジェクト生成完了
  deactivate MasonCLI
```

### まとめ

`isd_clean_architecture` ブリックは、クリーンアーキテクチャに基づいた Flutter アプリケーションのテンプレートを生成し、プロジェクトの初期セットアップを効率化するための強力なツールです。このブリックを使用することで、開発者はアーキテクチャ設計に時間を費やすことなく、ビジネスロジックの実装に集中できます。


---

<a id='page-3'></a>

## アーキテクチャ概要

### Related Files

- `isd_clean_architecture/__brick__/lib/domain/`
- `isd_clean_architecture/__brick__/lib/data/`
- `isd_clean_architecture/__brick__/lib/presentation/`

### Related Pages

Related topics: [isd_clean_architecture ブリックの詳細](#page-2), [主要コンポーネントとデータフロー](#page-4)

# アーキテクチャ概要

このページでは、`mason_project` リポジトリにおけるクリーンアーキテクチャの概要について説明します。特に、`domain`、`data`、`presentation` の各層の役割と相互作用に焦点を当てます。クリーンアーキテクチャは、ソフトウェアの関心事を分離し、テスト容易性、保守性、柔軟性を高めることを目的とした設計原則です。

## 各層の目的と機能

このプロジェクトでは、クリーンアーキテクチャを以下の3つの主要な層に分けて実装しています。

- **Domain層**: アプリケーションのビジネスロジックとドメインモデルを定義します。外部の依存関係から独立しています。
- **Data層**: 外部データソース（API、データベースなど）からのデータ取得と変換を担当します。
- **Presentation層**: ユーザーインターフェースと状態管理を担当します。ユーザーからの入力を受け付け、画面の表示とUI状態を管理します。

## Domain層 (`isd_clean_architecture/__brick__/lib/domain/`)

Domain層はアプリケーションの中核となるレイヤーで、ビジネスロジックとドメインエンティティを定義します。このレイヤーは、UIやデータベースなどの外部要因から完全に独立している必要があります。

**主な要素:**

- **Entities (エンティティ)**: ビジネスロジックで使用するドメインモデル。
- **Repositories (リポジトリ)**: データアクセスを抽象化するインターフェース。
- **Use Cases (ユースケース)**: 特定のビジネスロジックをカプセル化するクラス。

**例:**

```dart
// domain/entities/user.dart
class User {
  final String id;
  final String name;
  final String email;

  User({required this.id, required this.name, required this.email});
}
```
<p>Sources: <a href="https://github.com/check5004/mason_project/blob/main/isd_clean_architecture/__brick__/lib/domain/entities/user.dart" target="_blank" rel="noopener noreferrer" class="mb-1 mr-1 inline-flex items-stretch font-mono text-xs !no-underline">SOURCE_DISPLAY</a></p>

```dart
// domain/repositories/user_repository.dart
abstract class UserRepository {
  Future<User> getUser(String id);
}
```
<p>Sources: <a href="https://github.com/check5004/mason_project/blob/main/isd_clean_architecture/__brick__/lib/domain/repositories/user_repository.dart" target="_blank" rel="noopener noreferrer" class="mb-1 mr-1 inline-flex items-stretch font-mono text-xs !no-underline">SOURCE_DISPLAY</a></p>

Domain層は、アプリケーションのビジネスルールを定義し、データ層やプレゼンテーション層に依存しません。これにより、ビジネスロジックの変更が他の層に影響を与えることを防ぎます。

## Data層 (`isd_clean_architecture/__brick__/lib/data/`)

Data層は、外部データソースからのデータ取得と変換を担当します。APIクライアント、データベース、ローカルストレージなど、さまざまなデータソースにアクセスします。

**主な要素:**

- **Data Sources (データソース)**: APIクライアントやデータベースヘルパーなど。
- **Models (モデル)**: APIからのレスポンスデータ構造。
- **Repositories (リポジトリの実装)**: ドメイン層のリポジトリインターフェースを実装したクラス。

**例:**

```dart
// data/datasources/user_api_client.dart
import 'package:dio/dio.dart';
import 'package:retrofit/retrofit.dart';

part 'user_api_client.g.dart';

@RestApi()
abstract class UserApiClient {
  factory UserApiClient(Dio dio) = _UserApiClient;

  @GET('/users/{id}')
  Future<Map<String, dynamic>> getUser(@Path('id') String id);
}
```
<p>Sources: <a href="https://github.com/check5004/mason_project/blob/main/isd_clean_architecture/__brick__/lib/data/datasources/user_api_client.dart" target="_blank" rel="noopener noreferrer" class="mb-1 mr-1 inline-flex items-stretch font-mono text-xs !no-underline">SOURCE_DISPLAY</a></p>

Data層は、ドメイン層で定義されたリポジトリインターフェースを実装し、外部データソースから取得したデータをドメインエンティティに変換します。

## Presentation層 (`isd_clean_architecture/__brick__/lib/presentation/`)

Presentation層は、ユーザーインターフェースと状態管理を担当します。ユーザーからの入力を受け付け、画面の表示とUI状態を管理します。

**主な要素:**

- **Views (ビュー)**: Flutterのウィジェットで実装されたUI。
- **View Models (ビューモデル)**: Riverpodプロバイダーで実装された状態管理クラス。
- **Widgets (ウィジェット)**: 再利用可能なUIコンポーネント。

**例:**

```dart
// presentation/view_models/user_view_model.dart
import 'package:riverpod_annotation/riverpod_annotation.dart';
import '../../domain/entities/user.dart';
import '../../domain/repositories/user_repository.dart';

part 'user_view_model.g.dart';

@riverpod
class UserViewModel extends _$UserViewModel {
  @override
  Future<User> build(String userId) async {
    final userRepository = ref.read(userRepositoryProvider);
    return await userRepository.getUser(userId);
  }
}
```
<p>Sources: <a href="https://github.com/check5004/mason_project/blob/main/isd_clean_architecture/__brick__/lib/presentation/view_models/user_view_model.dart" target="_blank" rel="noopener noreferrer" class="mb-1 mr-1 inline-flex items-stretch font-mono text-xs !no-underline">SOURCE_DISPLAY</a></p>

Presentation層は、ドメイン層のユースケースを呼び出し、UIの状態を管理します。Riverpodを使用して、状態の変更をUIに通知し、画面を再描画します。

## アーキテクチャの統合

これらの層は、依存性の方向が内側に向かうように統合されています。Presentation層はDomain層に依存し、Domain層はData層に依存します。これにより、各層が独立して変更でき、テスト容易性と保守性が向上します。

```mermaid
graph TD
    Presentation[Presentation Layer] --> Domain[Domain Layer]
    Domain --> Data[Data Layer]
    Data --> External[External Sources]
    style Presentation fill:#f9f,stroke:#333,stroke-width:2px
    style Domain fill:#ccf,stroke:#333,stroke-width:2px
    style Data fill:#fcf,stroke:#333,stroke-width:2px
```

## データの流れ

一般的なデータフローは以下のようになります。

1. ユーザーがUIでアクションを実行します。
2. Presentation層のViewModelがアクションを処理し、Domain層のユースケースを呼び出します。
3. Domain層のユースケースがビジネスロジックを実行し、Data層のリポジトリからデータを取得します。
4. Data層のリポジトリが外部データソースからデータを取得し、ドメインエンティティに変換します。
5. Presentation層のViewModelが結果を受け取り、UIの状態を更新します。
6. UIが更新された状態に基づいて再描画されます。

```mermaid
sequenceDiagram
    participant User
    participant View
    participant ViewModel
    participant UseCase
    participant Repository
    participant DataSource

    User->>View: Interaction
    activate View
    View->>ViewModel: Action
    activate ViewModel
    ViewModel->>UseCase: Execute Use Case
    activate UseCase
    UseCase->>Repository: Get Data
    activate Repository
    Repository->>DataSource: Fetch Data
    activate DataSource
    DataSource-->>Repository: Data
    deactivate DataSource
    Repository-->>UseCase: Domain Entity
    deactivate Repository
    UseCase-->>ViewModel: Result
    deactivate UseCase
    ViewModel->>View: Update State
    deactivate ViewModel
    View->>User: Display Update
    deactivate View
```

## まとめ

このドキュメントでは、`mason_project` リポジトリにおけるクリーンアーキテクチャの概要について説明しました。各層の役割と機能を理解することで、より保守しやすく、テストしやすいアプリケーションを構築できます。


---

<a id='page-4'></a>

## 主要コンポーネントとデータフロー

### Related Files

- `isd_clean_architecture/__brick__/lib/data/datasources/feature/customer/`
- `isd_clean_architecture/__brick__/lib/data/repositories/feature/`
- `isd_clean_architecture/__brick__/lib/domain/use_cases/`
- `isd_clean_architecture/__brick__/lib/presentation/view_models/feature/customer/`

### Related Pages

Related topics: [アーキテクチャ概要](#page-3), [テスト戦略](#page-5)

## 主要コンポーネントとデータフロー

このページでは、アプリケーションの主要コンポーネントとその間のデータフローについて詳しく説明します。特に、顧客機能に関連するデータソース、リポジトリ、ユースケース、ビューモデルの連携に焦点を当てます。これにより、アプリケーションのアーキテクチャ全体におけるこれらのコンポーネントの役割と統合を理解することができます。

### 顧客機能のコンポーネント

以下は、顧客機能に関連する主要なコンポーネントです。

1.  **データソース (Data Sources)**: `isd_clean_architecture/__brick__/lib/data/datasources/feature/customer/`

    *   目的: 外部データソース（API、データベースなど）から顧客データを取得します。
    *   機能:
        *   APIクライアントを使用して、バックエンドAPIから顧客情報を取得します。
        *   ローカルデータベースから顧客情報を取得します。
    *   例: `customer_api_client.dart`

2.  **リポジトリ (Repositories)**: `isd_clean_architecture/__brick__/lib/data/repositories/feature/`

    *   目的: データソースから取得したデータを抽象化し、ドメイン層に提供します。
    *   機能:
        *   データソースからデータを取得し、ドメインエンティティに変換します。
        *   データのキャッシュや永続化を管理します。
    *   例: `customer_repository_impl.dart`

3.  **ユースケース (Use Cases)**: `isd_clean_architecture/__brick__/lib/domain/use_cases/`

    *   目的: ビジネスロジックをカプセル化し、プレゼンテーション層に提供します。
    *   機能:
        *   リポジトリを使用してデータを取得し、ビジネスルールを適用します。
        *   トランザクションやエラーハンドリングを管理します。
    *   例: `get_customer_use_case.dart`

4.  **ビューモデル (View Models)**: `isd_clean_architecture/__brick__/lib/presentation/view_models/feature/customer/`

    *   目的: UIの状態を管理し、ユースケースを呼び出してデータを取得します。
    *   機能:
        *   UIからの入力を処理し、ユースケースを呼び出します。
        *   UIの状態を更新し、表示するデータを準備します。
        *   エラーハンドリングとUIの更新を管理します。
    *   例: `customer_view_model.dart`

### データフローの概要

以下のMermaid図は、顧客機能におけるデータフローを示しています。

```mermaid
graph TD
  subgraph Presentation Layer
    CustomerViewModel[Customer View Model]
  end
  
  subgraph Domain Layer
    GetCustomerUseCase[Get Customer Use Case]
    CustomerRepository[Customer Repository Interface]
  end

  subgraph Data Layer
    CustomerRepositoryImpl[Customer Repository Implementation]
    CustomerApiClient[Customer API Client]
    LocalDatabase[Local Database]
  end

  subgraph External Data Source
    BackendAPI[Backend API]
  end

  CustomerViewModel -->|Calls| GetCustomerUseCase
  GetCustomerUseCase -->|Uses| CustomerRepository
  CustomerRepository -->|Implements| CustomerRepositoryImpl
  CustomerRepositoryImpl -->|Fetches Data| CustomerApiClient
  CustomerRepositoryImpl -->|Fetches Data| LocalDatabase
  CustomerApiClient -->|Requests Data| BackendAPI
  LocalDatabase -->|Provides Data| CustomerRepositoryImpl
```

### コード例

以下は、`customer_api_client.dart`の例です。

```dart
// isd_clean_architecture/__brick__/lib/data/datasources/feature/customer/customer_api_client.dart
import 'package:dio/dio.dart';
import 'package:retrofit/retrofit.dart';

part 'customer_api_client.g.dart';

@RestApi()
abstract class CustomerApiClient {
  factory CustomerApiClient(Dio dio, {String baseUrl}) = _CustomerApiClient;

  @GET("/customers/{id}")
  Future<CustomerModel> getCustomer(@Path("id") String id);
}
```

以下は、`customer_repository_impl.dart`の例です。

```dart
// isd_clean_architecture/__brick__/lib/data/repositories/feature/customer_repository_impl.dart
import '../../datasources/feature/customer/customer_api_client.dart';
import '../../../domain/repositories/customer_repository.dart';

class CustomerRepositoryImpl implements CustomerRepository {
  final CustomerApiClient customerApiClient;

  CustomerRepositoryImpl(this.customerApiClient);

  @override
  Future<Customer> getCustomer(String id) async {
    final customerModel = await customerApiClient.getCustomer(id);
    return customerModel.toEntity();
  }
}
```

以下は、`get_customer_use_case.dart`の例です。

```dart
// isd_clean_architecture/__brick__/lib/domain/use_cases/get_customer_use_case.dart
import '../entities/customer.dart';
import '../repositories/customer_repository.dart';

class GetCustomerUseCase {
  final CustomerRepository customerRepository;

  GetCustomerUseCase(this.customerRepository);

  Future<Customer> execute(String id) async {
    return await customerRepository.getCustomer(id);
  }
}
```

以下は、`customer_view_model.dart`の例です。

```dart
// isd_clean_architecture/__brick__/lib/presentation/view_models/feature/customer/customer_view_model.dart
import 'package:riverpod_annotation/riverpod_annotation.dart';
import '../../../domain/use_cases/get_customer_use_case.dart';
import '../../../domain/entities/customer.dart';

part 'customer_view_model.g.dart';

@riverpod
class CustomerViewModel extends _$CustomerViewModel {
  @override
  Future<Customer> build(String customerId) async {
    final getCustomerUseCase = ref.read(getCustomerUseCaseProvider);
    return await getCustomerUseCase.execute(customerId);
  }
}
```

### 全体的なアーキテクチャとの統合

これらのコンポーネントは、クリーンアーキテクチャの原則に従って、明確に分離された層で構成されています。プレゼンテーション層（ビューモデル）はドメイン層（ユースケース）に依存し、ドメイン層はデータ層（リポジトリ）に依存します。これにより、各層の独立性が保たれ、テスト容易性と保守性が向上します。

### まとめ

このページでは、顧客機能に関連する主要なコンポーネントとその間のデータフローについて説明しました。データソース、リポジトリ、ユースケース、ビューモデルの連携を理解することで、アプリケーションのアーキテクチャ全体におけるこれらのコンポーネントの役割と統合を把握することができます。

<p>Sources:
<a href="https://github.com/check5004/mason_project/blob/main/isd_clean_architecture/__brick__/lib/data/datasources/feature/customer/customer_api_client.dart" target="_blank" rel="noopener noreferrer" class="mb-1 mr-1 inline-flex items-stretch font-mono text-xs !no-underline">isd_clean_architecture/__brick__/lib/data/datasources/feature/customer/customer_api_client.dart</a>
<a href="https://github.com/check5004/mason_project/blob/main/isd_clean_architecture/__brick__/lib/data/repositories/feature/customer_repository_impl.dart" target="_blank" rel="noopener noreferrer" class="mb-1 mr-1 inline-flex items-stretch font-mono text-xs !no-underline">isd_clean_architecture/__brick__/lib/data/repositories/feature/customer_repository_impl.dart</a>
<a href="https://github.com/check5004/mason_project/blob/main/isd_clean_architecture/__brick__/lib/domain/use_cases/get_customer_use_case.dart" target="_blank" rel="noopener noreferrer" class="mb-1 mr-1 inline-flex items-stretch font-mono text-xs !no-underline">isd_clean_architecture/__brick__/lib/domain/use_cases/get_customer_use_case.dart</a>
<a href="https://github.com/check5004/mason_project/blob/main/isd_clean_architecture/__brick__/lib/presentation/view_models/feature/customer/customer_view_model.dart" target="_blank" rel="noopener noreferrer" class="mb-1 mr-1 inline-flex items-stretch font-mono text-xs !no-underline">isd_clean_architecture/__brick__/lib/presentation/view_models/feature/customer/customer_view_model.dart</a>
</p>


---

<a id='page-5'></a>

## テスト戦略

### Related Files

- `isd_clean_architecture/__brick__/test/`

### Related Pages

Related topics: [主要コンポーネントとデータフロー](#page-4)

テスト戦略

## はじめに

テスト戦略とは、ソフトウェア開発プロジェクトにおいて、ソフトウェアの品質を確保するために実施するテスト活動の全体的な計画です。テスト戦略は、テストの目的、範囲、方法、リソース、スケジュールなどを定義し、開発チームが効率的かつ効果的にテストを実施できるようにします。

## 目的と機能

このプロジェクトにおけるテスト戦略の目的は、以下のとおりです。

*   **品質の確保**: アプリケーションが仕様どおりに動作し、ユーザーの要求を満たすことを保証します。
*   **早期のバグ検出**: 開発の初期段階でバグを検出し、修正コストを削減します。
*   **リスクの軽減**: リリース前の重大な問題を特定し、リリース後のトラブルを回避します。
*   **信頼性の向上**: アプリケーションの信頼性を高め、ユーザーの満足度を向上させます。

このテスト戦略は、次の機能を提供します。

*   **テストの種類**: ユニットテスト、統合テスト、ウィジェットテスト、MVVMテスト、シナリオテスト、境界コンテキストテスト、ゴールデンテストなど、さまざまなテストの種類を定義します。
*   **テストの範囲**: 各テストの種類が対象とするコンポーネントや機能を明確にします。
*   **テストの実施方法**: テストの実行方法、テストデータの準備方法、テスト結果の評価方法などを規定します。
*   **テスト環境**: テストに必要なハードウェア、ソフトウェア、データなどを定義します。
*   **テストスケジュール**: テストの開始時期、終了時期、テスト期間などを設定します。
*   **テストリソース**: テストに必要な人員、設備、予算などを割り当てます。

## テストの種類

`isd_clean_architecture/__brick__/test/` ディレクトリには、さまざまな種類のテストが含まれています。

*   **ユニットテスト (Unit Tests)**: アプリケーションの個々のコンポーネントを単体でテストします。
    *   `core/`: コアユーティリティと基本機能のテスト
    *   `data/`: データソース、リポジトリ実装、モデルのテスト
    *   `domain/`: ユースケース、ドメインエンティティのテスト
    *   `presentation/`: ビューモデルとプレゼンテーションロジックのテスト

*   **統合テスト (Integration Tests)**: 複数のコンポーネントが連携して動作する際の動作を確認します。
    *   リポジトリとAPIの連携テスト
    *   ビューモデルとユースケースの連携テスト
    *   データフローの検証テスト

*   **ウィジェットテスト (Widget Tests)**: UIコンポーネントをテストします。
    *   個別のウィジェットのレンダリングテスト
    *   ユーザー操作シミュレーションテスト
    *   画面遷移のテスト

*   **MVVMテスト (MVVM Tests)**: ViewとViewModelの連携に特化したテストです。
    *   ViewModelの状態管理テスト
    *   データバインディングのテスト
    *   UI更新のテスト
    *   コマンドとアクションの検証

*   **シナリオテスト (Scenario Tests)**: ユースケースシナリオに基づいたエンドツーエンドのフロー検証テストです。
    *   ユーザーストーリーに沿ったフロー検証
    *   複数のユースケースを横断するシナリオ
    *   ビジネスプロセス全体の検証

*   **境界コンテキストテスト (Boundary Context Tests)**: DDDの境界コンテキスト間の連携をテストします。
    *   異なるドメイン間のデータ変換
    *   コンテキストマップに基づく統合テスト
    *   複数のドメインにまたがるユースケースの検証

*   **ゴールデンテスト (Golden Tests)**: UIコンポーネントの視覚的な外観をスナップショットで検証します。
    *   UIコンポーネントの外観テスト
    *   レイアウトの一貫性検証
    *   異なるデバイスサイズでのレスポンシブ検証

## テスト命名規則

テストファイルの命名規則は以下のとおりです。

*   ユニットテスト: `{テスト対象のクラス名}_test.dart`
*   統合テスト: `{テスト内容を表す名前}_integration_test.dart`
*   ウィジェットテスト: `{テスト対象のウィジェット名}_widget_test.dart`
*   MVVMテスト: `{テスト対象のViewModel名}_mvvm_test.dart`
*   シナリオテスト: `{シナリオ名}_scenario_test.dart`
*   境界コンテキストテスト: `{コンテキスト名}_context_test.dart`
*   ゴールデンテスト: `{テスト対象のUI名}_golden_test.dart`

## テスト実行方法

すべてのテストを実行するには、次のコマンドを実行します。

```bash
flutter test
```

特定のテストファイルを実行するには、次のコマンドを実行します。

```bash
flutter test test/unit/domain/usecases/get_user_usecase_test.dart
```

特定のディレクトリ内のすべてのテストを実行するには、次のコマンドを実行します。

```bash
flutter test test/widget/
```

## モックの使用

テストではmockitoとmock\_web\_serverパッケージを使用して依存関係をモック化することを推奨します。各テストファイルの先頭でモックオブジェクトを定義し、`setUp`ブロック内で初期化します。

## テスト戦略の全体像

```mermaid
graph TD
    A[開発フェーズ] --> B{ユニットテスト};
    B -- 合格 --> C{統合テスト};
    C -- 合格 --> D{UIテスト};
    D -- 合格 --> E{シナリオテスト};
    E -- 合格 --> F[リリース準備完了];
    B -- 不合格 --> G[修正];
    C -- 不合格 --> G;
    D -- 不合格 --> G;
    E -- 不合格 --> G;
    G --> A;
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style F fill:#f9f,stroke:#333,stroke-width:2px
```

## MVVMテストのシーケンス図

```mermaid
sequenceDiagram
    participant View
    participant ViewModel
    participant UseCase
    participant Repository
    participant DataSource

    View->>ViewModel: ユーザーアクション (例: ボタンクリック)
    activate ViewModel
    ViewModel->>UseCase: execute() を呼び出す
    activate UseCase
    UseCase->>Repository: データ要求
    activate Repository
    Repository->>DataSource: データ取得
    activate DataSource
    DataSource-->>Repository: データ応答
    deactivate DataSource
    Repository-->>UseCase: データ応答
    deactivate Repository
    UseCase-->>ViewModel: データ応答
    deactivate UseCase
    ViewModel->>View: UI更新通知
    deactivate ViewModel
    View->>View: UI更新
```

## 全体的なアーキテクチャとの統合

テスト戦略は、プロジェクトの全体的なアーキテクチャと密接に統合されています。各テストの種類は、アーキテクチャの特定の層やコンポーネントを対象としており、テストの結果は、アーキテクチャの改善や修正に役立てられます。

例えば、ユニットテストは、ドメイン層のユースケースやエンティティの動作を検証するために使用されます。統合テストは、プレゼンテーション層のビューモデルとドメイン層のユースケースが正しく連携していることを確認するために使用されます。ウィジェットテストは、プレゼンテーション層のUIコンポーネントが正しく表示され、ユーザー操作に正しく応答することを確認するために使用されます。

## まとめ

テスト戦略は、ソフトウェア開発プロジェクトの成功に不可欠な要素です。適切なテスト戦略を策定し、実施することで、ソフトウェアの品質を確保し、開発プロセスを効率化することができます。

<p>Sources: <a href="https://github.com/check5004/mason_project/blob/main/isd_clean_architecture/__brick__/test/README.md" target="_blank" rel="noopener noreferrer" class="mb-1 mr-1 inline-flex items-stretch font-mono text-xs !no-underline">SOURCE_DISPLAY</a></p>


---

<a id='page-6'></a>

## トラブルシューティングと既知の問題

### Related Files

- `README.md`

### Related Pages

Related topics: [プロジェクト概要とセットアップ](#page-1)

## トラブルシューティングと既知の問題

このページでは、`mason_project`リポジトリで発生する可能性のある問題とその解決策について説明します。この情報は、プロジェクトのセットアップ、使用、および開発中に遭遇する可能性のある一般的なエラーや課題に対処するのに役立ちます。

### Windowsでの既知の問題

Windows環境では、`mason make`コマンド実行時に`fvm use`コマンドで処理が停止する問題が確認されています。これは、Flutter SDKのバージョン管理ツールであるFVMがWindowsで正しく動作しないことが原因です。

#### 回避策

1.  通常通り`mason make`コマンドを実行して、テンプレートファイルを生成します。
    ```bash
    mason make isd_clean_architecture -o your_project_directory
    ```
2.  プロジェクト名などの情報を入力し、ファイル生成処理を開始します。
3.  `fvm use`コマンドで処理が止まったら、`Ctrl+C`を押して処理を中断します。
4.  以下のコマンドを手動で実行して、プロジェクトのセットアップを完了させます。
    ```bash
    cd your_project_directory
    flutter create --platforms=ios,android . --project-name=your_app_name
    flutter pub add hooks_riverpod flutter_hooks riverpod_annotation go_router freezed_annotation json_annotation dio retrofit connectivity_plus collection decimal shared_preferences sqflite path_provider flutter_localization intl
    flutter pub add --dev build_runner freezed json_serializable riverpod_generator retrofit_generator
    flutter pub run build_runner build --delete-conflicting-outputs
    ```

```mermaid
sequenceDiagram
  participant User
  participant MasonCLI
  participant FVM
  participant FlutterCLI

  User->>MasonCLI: mason make isd_clean_architecture
  activate MasonCLI
  MasonCLI->>FVM: fvm use
  activate FVM
  FVM--xMasonCLI: 処理が停止 (Windows)
  deactivate FVM
  deactivate MasonCLI
  User->>FlutterCLI: flutter create --platforms=ios,android . --project-name=your_app_name
  activate FlutterCLI
  FlutterCLI-->>User: プロジェクト作成完了
  deactivate FlutterCLI
  User->>FlutterCLI: flutter pub add ...
  activate FlutterCLI
  FlutterCLI-->>User: パッケージ追加完了
  deactivate FlutterCLI
  User->>FlutterCLI: flutter pub run build_runner build --delete-conflicting-outputs
  activate FlutterCLI
  FlutterCLI-->>User: コード生成完了
  deactivate FlutterCLI
```

### ブリックのインストールで競合が発生する場合

`mason add`コマンド実行時に、同名のブリックが既にインストールされている場合、以下のようなメッセージが表示されます。

```
conflict: /Users/.../isd_clean_architecture
Overwrite isd_clean_architecture? (y/N)
```

`y`を入力して上書きすることで最新バージョンのブリックを使用できます。

### プロジェクト生成時のファイル競合

`mason make`コマンド実行時に、出力先に既存のファイルがある場合、それらのファイルを上書きするかどうかの確認が表示されることがあります。新規プロジェクトの場合は、空のディレクトリを出力先として指定することをお勧めします。

### その他の問題

上記以外にも問題が発生した場合は、以下の点を確認してください。

*   必要な前提条件（Flutter、Dart、Mason CLI）が正しくインストールされているか。
*   コマンドのスペルミスがないか。
*   最新バージョンのMason CLIを使用しているか。
*   エラーメッセージをよく読み、指示に従っているか。

### サポート

上記の方法で解決しない場合は、リポジトリのIssue Trackerで問題を報告してください。

<p>Sources: <a href="https://github.com/check5004/mason_project/blob/main/README.md" target="_blank" rel="noopener noreferrer" class="mb-1 mr-1 inline-flex items-stretch font-mono text-xs !no-underline">README.md</a></p>


---

