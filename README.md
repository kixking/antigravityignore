# antigravityignore Collection

[English](#english) | [日本語](#japanese)

Antigravity エージェントシステムで使用する `.antigravityignore` 設定ファイルのコレクションです。
[github/gitignore](https://github.com/github/gitignore) リポジトリをベースに、主要な言語、フレームワーク、開発環境向けの除外設定を提供します。

<a name="english"></a>
## English

### Overview

A collection of `.antigravityignore` configuration files for the Antigravity agent system.
Based on the [github/gitignore](https://github.com/github/gitignore) repository, it provides ignore settings for major languages, frameworks, and development environments.

**Note:** These templates are optimized for AI context. Commonly, lock files (e.g., `package-lock.json`, `Gemfile.lock`) and binary media/archive files are **excluded** to reduce noise for the AI agent, even though they are usually tracked in Git.

This configuration can also be used as **`.cursorignore`** for Cursor Editor to optimize AI interactions.

### Directory Structure

- `templates/`: Contains template files (`.ignore`) for various configurations.
- `generate_files.sh`: Script to generate and combine configuration files.
- `LICENSE`: The license file for this project.

### Usage

#### 1. Generate All (Default)

Generates individual `.antigravityignore` files for all templates in the current directory.

```bash
chmod +x generate_files.sh
./generate_files.sh
# or
./generate_files.sh all
```

#### 2. Mix Mode

Combines multiple templates into a single `Combined.antigravityignore` file.
This is useful for generating a consolidated ignore file tailored to your specific project environment.

**Syntax:**
```bash
./generate_files.sh mix [TemplateName1] [TemplateName2] ...
```

**Example:** For a Node.js project using macOS and VSCode
```bash
./generate_files.sh mix Node macOS VisualStudioCode
```
Output: `Combined.antigravityignore`

### Available Templates

You can check the available templates by looking into the `templates` directory, or by running the script without valid arguments.

**Main Templates:**
- **Languages**: `Node`, `Python`, `Go`, `Java`, `Ruby`, `PHP`, `Swift`, `Rust`, `Cpp` ...
- **Frameworks**: `Rails`, `Laravel`, `Flutter`, `Unity`, `UnrealEngine` ...
- **Environments & Tools**: `macOS`, `Windows`, `VisualStudioCode`, `JetBrains`, `Terraform`, `Firebase`, `Media` (Images/Videos/PDFs) ...

### License

This project is licensed under the **MIT License**.
Ideally, this repository should be used in compliance with the licenses of the original [github/gitignore](https://github.com/github/gitignore) repository (CC0-1.0).

---

<a name="japanese"></a>
## 日本語

### 概要

Antigravity エージェントシステムで使用する `.antigravityignore` 設定ファイルのコレクションです。
[github/gitignore](https://github.com/github/gitignore) リポジトリをベースに、主要な言語、フレームワーク、開発環境向けの除外設定を提供します。

**注意:** これらのテンプレートは AI コンテキスト向けに最適化されています。通常 Git で管理されるロックファイル（`package-lock.json` や `Gemfile.lock` など）や画像などのバイナリファイルは、AI にとってノイズとなるため**除外**設定に含まれています。

この設定は、Cursor Editor の **`.cursorignore`** としても利用可能です。AI との対話を最適化するために役立ちます。

### ディレクトリ構成

- `templates/`: 各種設定のテンプレートファイル（`.ignore`）が格納されています。
- `generate_files.sh`: 設定ファイルを生成・結合するためのスクリプトです。
- `LICENSE`: 本プロジェクトのライセンスファイルです。

### 使用方法

#### 1. 全設定ファイルの生成（デフォルト）

すべてのテンプレートを個別の `.antigravityignore` ファイルとしてカレントディレクトリに生成します。

```bash
chmod +x generate_files.sh
./generate_files.sh
# または
./generate_files.sh all
```

#### 2. 組み合わせ生成（Mixモード）

複数のテンプレートを結合して、一つの `Combined.antigravityignore` ファイルを生成します。
プロジェクト環境に合わせて必要な設定をまとめて出力する場合に便利です。

**構文:**
```bash
./generate_files.sh mix [TemplateName1] [TemplateName2] ...
```

**例:** Node.js プロジェクトで macOS と VSCode を使用する場合
```bash
./generate_files.sh mix Node macOS VisualStudioCode
```
出力: `Combined.antigravityignore`

### 利用可能なテンプレート一覧

`./generate_files.sh` を引数なし（またはヘルプのみ）で実行するか、`templates` ディレクトリを確認してください。

**主なテンプレート:**
- **言語**: `Node`, `Python`, `Go`, `Java`, `Ruby`, `PHP`, `Swift`, `Rust`, `Cpp` ...
- **フレームワーク**: `Rails`, `Laravel`, `Flutter`, `Unity`, `UnrealEngine` ...
- **環境・ツール**: `macOS`, `Windows`, `VisualStudioCode`, `JetBrains`, `Terraform`, `Firebase`, `Media` (画像/動画/PDF等) ...

### ライセンス

本プロジェクトは **MIT License** の下で提供されています。
また、ベースとなっている [github/gitignore](https://github.com/github/gitignore) (CC0-1.0) のライセンスも尊重して利用してください。

## 活用方法

生成された `Combined.antigravityignore` の内容を、プロジェクトルートの `.antigravityignore` にコピーするか、リネームして使用してください。
Cursor Editor で使用する場合は `.cursorignore` にリネームして配置してください。
