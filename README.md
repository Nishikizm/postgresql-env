# postgresql-env

Javaアプリケーション開発用のPostgreSQL実行環境です。<br>

## 概要

Docker Composeを用いてコンテナを構築しました。<br>
以下リポジトリのプロジェクト用に初期化しています。<br>
**[db-access-practice]**（ https://github.com/Nishikizm/db-access-practice ）

## 構成

- *docker-compose.yml* : コンテナの設定を記述
- *sql/* : 初期化用SQLスクリプト
    - *01_schema.sql* : テーブル定義
    - *02_seed.sql* : 初期データ投入
- *.env.example* : 環境変数サンプル

## 起動方法
1. *.env.example* をコピーして *.env* を作成
2. 必要に応じて *.env* の設定値を変更
3. 以下コマンドを実行
```bash
docker compose up -d
```