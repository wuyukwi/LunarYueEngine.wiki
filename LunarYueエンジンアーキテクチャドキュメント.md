LunarYue Engineは、プラットフォームレイヤー`platform`、コアレイヤー`core`、リソースレイヤー`resource`、機能レイヤー`function`に分けられます。

# プラットフォームレイヤー `platform`
オペレーティングシステム/プラットフォームに関連する低レベルの機能を提供します。

現在、以下を含みます：
* ファイルシステム `file_service`
* パス `path`

# コアレイヤー `core`
ソフトウェアシステムでよく使用されるモジュールを提供します。

現在、以下を含みます：
* ベースライブラリ `base`（マクロ、ハッシュ）
* カラー `color`
* 数学ライブラリ `math`
* メタデータシステム `meta`
  * リフレクション `reflection`
  * シリアライズ/デシリアライズ `serializer`
* ログシステム `log`

# リソースレイヤー `resource`
アセットの読み込みと保存の機能、アセットの構造化データ定義および関連するパスの設定などを提供します。

現在、以下が含まれます。
* 資産システム `asset_manager`
* 設定システム `config_manager`
* 構造化されたデータ定義 `res_type`
  * グローバルデータ `global`
    * グローバルパーティクル設定 `global_particle`
    * グローバルレンダリング設定 `global_rendering`
  * 汎用データ `common`
    * ワールド `world`
    * レベル `level`
    * オブジェクト `object`
  * コンポーネントデータ `components`
    * アニメーション `animation`
    * カメラ `camera`
    * パーティクルエミッター `emitter`
    * メッシュ `mesh`
    * モーター `motor`
    * 剛体 `rigid_body`
  * その他のデータ `data`
    * アニメーションクリップ `animation_clip`
    * アニメーションスケルトンノードマップ `animation_skeleton_node_map`
    * 基本形状 `basic_shape`
    * アニメーションブレンドステート `blend_state`
    * カメラ設定 `camera_config`
    * マテリアル `material`
    * メッシュデータ `mesh_data`
    * スケルトン `skeleton_data`
    * スケルトンマスク `skeleton_mask`

# ファンクションレイヤー `function`
エンジンの機能モジュールを提供します。フレームワークとサブシステムの2つに分かれます。

## フレームワーク `framework`
ランタイム機能のコアフレームワークです。コアフレームワークは、世界 `world` - レベル `level` - GO `object` - コンポーネント `component` の階層構造を採用しています。

ワールドマネージャー `world_manager` は、世界のロード、アンロード、保存、および下位の現在のレベルをtickします。
レベル `level` は、レベルのロード、アンロード、保存を担当します。同時にレベルは、下位のGOのtick、作成、削除も管理します。
ゲームオブジェクト `object` は、GOのロード、保存を担当します。同時にGOは、下位のコンポーネントも管理します。

すべてのコンポーネントは、`component.h` の `Component` クラスから継承されます。現在のコンポーネントは以下のとおりです。
* アニメーション `animation`
* カメラ `camera`
* メッシュ `mesh`
* モーション `motor`
* パーティクル `particle`
* 剛体 `rigidbody`
* 変換 `transform`

## サブシステム
`function` フォルダー内の `framework` フォルダー以外のすべてです。具体的なGOコンポーネントの機能以外に、ランタイム機能層の他のサブシステムが含まれます。

現在のサブシステムは以下のとおりです。
* アニメーション `animation`
* キャラクター `character`
* コントローラー `controller`
* グローバルコンテキスト `global`
* 入力 `input`
* パーティクル `particle`
* 物理 `physics`
* レンダリング `render`
* UI `ui`