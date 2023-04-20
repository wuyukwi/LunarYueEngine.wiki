# A. 序言

[LunarYueエンジンアーキテクチャドキュメント](./LunarYue%E3%82%A8%E3%83%B3%E3%82%B8%E3%83%B3%E3%82%A2%E3%83%BC%E3%82%AD%E3%83%86%E3%82%AF%E3%83%81%E3%83%A3%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88.md)を参照し、新機能がエンジンのどの層に属するべきかを決定してください。

例えば、jsonデータの読み込みが遅い問題を最適化する場合、ツール層にアセットのシリアル化ツールを追加し、元のアセットをバイナリアセットに変換する必要があります。また、リソース層には、バイナリアセットの読み込みおよびデシリアル化を行い、対応するデータオブジェクトを構築する機能が必要です。

機能層以外の新機能は、通常のソフトウェア開発と同様であり、開発プロセスはこれ以上述べません。

次に、LunarYueエンジンに新しいコンポーネントを追加する方法を詳細に説明します。

# B. コンポーネントアセットデータ
## 1. アセットデータ構造の定義

アセットデータ構造は複合構造であり、コード内ではC++のクラス/構造体に直接対応します。LunarYueエンジンでは、メタデータシステム `meta` のシリアル化/デシリアル化機能 `serializer` を使用して、データの保存/読み込みを実現します。現在、シリアル化されたデータはJSON形式であり、メタデータシステムは以下のC++データ型をサポートしています：
* `bool`
* `char`
* `int`
* `unsigned int`
* `float`
* `double`
* `std::string`
* `std::vector`
* `struct`
* `class`
* `T*`

資産データ構造の定義には、ヘッダーファイルでメタデータシステムのヘッダーファイル `runtime/core/meta/reflection/reflection.h` を含める必要があります。資産データ構造はクラスを直接記述し、`resource/res_type` にある他のデータ構造定義を参考にすることができます。コンポーネントの実行時データ構造はXXXXComponentと名付け、対応するコンポーネントの資産データ構造はXXXXComponentResと名付けることをお勧めします。

資産データ構造は、メタデータシステム関連のマクロを使用して、シリアライズ、デシリアライズ、リフレクション機能を提供します。これには以下が含まれます：
* `REFLECTION_TYPE`
* `CLASS`
* `REFLECTION_BODY`
* `META`

これらのマクロの具体的な実装原理は、後でメタデータシステム関連のドキュメントで説明されます。

以下は、物理衝突コンポーネントの `rigid_body.h` を例に、これらのマクロの使用方法を説明します。

`REFLECTION_TYPE` と `REFLECTION_BODY` マクロのパラメーターには、クラス名を追加します。

`CLASS` マクロは、元の `class` キーワードの代わりに使用され、カンマの後ろのパラメーターは、どの属性がリフレクションが必要かを示します。これには以下が含まれます：
* `Fields` は、このクラスがブラックリスト以外のすべての属性を反映する必要があることを示します。
* `WhiteListFields` は、このクラスがホワイトリストで指定された属性を反映する必要があることを示します。

`META`マクロは、属性の上に追加し、括弧内のパラメーターは、リフレクション時にその属性がどのように処理されるかを示します。これには以下が含まれます：
* `Enable` は、その属性をホワイトリストに追加することを示します。
* `Disable` は、その属性をブラックリストに追加することを示します。

ファイル：`engine/source/runtime/resource/res_type/components/rigid_body.h`
``` cpp
#pragma once

#include "runtime/resource/res_type/data
#include "runtime/core/math/axis_aligned.h"
#include "runtime/core/math/transform.h"
#include "runtime/core/meta/reflection/reflection.h"

namespace LunarYue
{
// 剛体の形状を表す列挙型
enum class RigidBodyShapeType : unsigned char
{
box, // 直方体
sphere, // 球体
capsule, // カプセル
invalid // 無効な形状
};

// 剛体の形状を表すクラス
REFLECTION_TYPE(RigidBodyShape)
CLASS(RigidBodyShape, WhiteListFields) // 白名單に登録されたプロパティのみを反映する
{
    REFLECTION_BODY(RigidBodyShape);

public:
    Transform          m_global_transform; // グローバル変換行列
    AxisAlignedBox     m_bounding_box; // 境界ボックス
    // 列挙型をサポートしていないため、反射しない
    RigidBodyShapeType m_type {RigidBodyShapeType::invalid}; // 形状の種類

    META(Enable) // 反映されるプロパティ
    Transform m_local_transform; // ローカル変換行列
    META(Enable) // 反映されるプロパティ
    Reflection::ReflectionPtr<Geometry> m_geometry; // 反射ポインタ

    RigidBodyShape() = default;
    RigidBodyShape(const RigidBodyShape& res);

    ~RigidBodyShape();
};

// 剛体コンポーネントのリソースを表すクラス
REFLECTION_TYPE(RigidBodyComponentRes)
CLASS(RigidBodyComponentRes, Fields) // すべてのプロパティを反射する
{
    REFLECTION_BODY(RigidBodyComponentRes);

public:
    std::vector<RigidBodyShape> m_shapes; // 形状のリスト
    float                       m_inverse_mass; // 逆質量
    int                         m_actor_type; // アクタータイプ
};
} // namespace LunarYue
```

ファイル：`engine/source/runtime/resource/res_type/data/basic_shape.h`
``` cpp
#pragma once
#include "runtime/core/math/vector3.h"
#include "runtime/core/meta/reflection/reflection.h"

namespace LunarYue
{
// Geometryは幾何学的なオブジェクトを表す基底クラスです
REFLECTION_TYPE(Geometry)
CLASS(Geometry, Fields)
{
REFLECTION_BODY(Geometry);

public:
    virtual ~Geometry() {}
};

// Boxは長方形の衝突体を表します
REFLECTION_TYPE(Box)
CLASS(Box : public Geometry, Fields) // BoxはGeometryの子クラスです
{
    REFLECTION_BODY(Box);

public:
    ~Box() override {}

    Vector3 m_half_extents {0.5f, 0.5f, 0.5f}; // 半分のサイズを持つベクトル
};

// Sphereは球の衝突体を表します
REFLECTION_TYPE(Sphere)
CLASS(Sphere : public Geometry, Fields) // SphereはGeometryの子クラスです
{
    REFLECTION_BODY(Sphere);

public:
    ~Sphere() override {}
    float m_radius {0.5f}; // 半径
};

// Capsuleはカプセルの衝突体を表します
REFLECTION_TYPE(Capsule)
CLASS(Capsule : public Geometry, Fields) // CapsuleはGeometryの子クラスです
{
    REFLECTION_BODY(Capsule);

public:
    ~Capsule() override {}
    float m_radius {0.3f}; // 半径
    float m_half_height {0.7f}; // 半分の高さ
};
} // namespace LunarYue
```

`RigidBodyComponentRes`は`RigidBodyComponent`に対応するコア資産データ構造です。`Fields`パラメータを使用して、このクラスのすべてのプロパティを反映しています。その中で`m_shapes`は`RigidBodyShape`型の配列です。

`RigidBodyShape`型は資産データ構造であり、同時に実行時データ構造でもあります。したがって、`RigidBodyShape`は、資産データとしての局所変換`m_local_transform`と衝突ジオメトリ形状`m_geometry`の2つのプロパティの他、実行時データとしてのグローバル変換`m_global_transform`、軸整列バウンディングボックス`m_bounding_box`、および形状タイプの列挙型`m_type`も持っています。そこで、`WhiteListFields`パラメータを使用して、クラスのホワイトリスト内のプロパティのみを反映します。`META(Enable)`は`m_local_transform`と`m_geometry`をホワイトリストに追加します。理論的には、形状タイプの列挙型`m_type`も資産データに属するべきですが、現在のメタデータシステムが列挙型をサポートしていないため、実行時にデータを読み取る際に設定するしかありません。

衝突ジオメトリ形状`m_geometry`では、リフレクションポインタ`Reflection::ReflectionPtr`が使用されています。`rigid_body.h`に含まれる`basic_shape.h`から、衝突ジオメトリ形状は、立方体、球体、カプセル型などの複数のタイプがサポートされていることがわかります。ここでは、`Geometry`の基本クラスポインタがデータの多態性を実現する必要があります。`Box`、`Sphere`、`Capsule`クラスは、メタデータマクロを使用して継承されたサブクラスを注釈する方法を示しています。

注意：リフレクションポインタ`Reflection::ReflectionPtr`は、`new`/`delete`時に専用のマクロ`LunarYue_REFLECTION_NEW`/`LunarYue_REFLECTION_DELETE`を使用します。現在、serilizerがデータを読み取るときには自動的に`LunarYue_REFLECTION_NEW`が呼び出されますが、リフレクションポインタを使用した資産データ構造は、デストラクタで自分で`LunarYue_REFLECTION_DELETE`を呼び出してメモリリークを避ける必要があります。

## 2. 資産データの「生成」
### a. 資産データの組織
資産データは `engine/asset` ディレクトリにあり、新しい資産は既存の資産のディレクトリ構成を参考に追加できます。現在のディレクトリ構造は以下の通りです：
* `asset` 資産のルートディレクトリ
  * `global` グローバル資産。現在はグローバルレンダリング資産のみ
  * `level` レベル
  * `objects` GO
    * `_textures` 一般的なGO素材に使用されるテクスチャ
    * `basic` 基本形状モデル
    * `character` ロボットキャラクター
      * `components` ロボットキャラクターのコンポーネント関連データ
    * `environment` 環境シーンオブジェクト
      * `_textures` 環境シーンオブジェクトのマテリアルに使用されるテクスチャ
      * `fence` シーンの最外周壁
        * `components` 壁オブジェクトのコンポーネント関連データ
      * `floor` 床
        * `components` 床オブジェクトのコンポーネント関連データ
      * ...
  * `texture` GOに属さないテクスチャ
    * `default` デフォルトのGOマテリアルテクスチャ
    * `global` レンダリングのグローバルに使用されるテクスチャ（例：BRDF積分テクスチャ）
    * `lut` カラーグラデーションルックアップテーブルテクスチャ
    * `sky` スカイボックステクスチャ
  * `world` 世界

[LunarYueエンジンアーキテクチャドキュメント](./LunarYue%E3%82%A8%E3%83%B3%E3%82%B8%E3%83%B3%E3%82%A2%E3%83%BC%E3%82%AD%E3%83%86%E3%82%AF%E3%83%81%E3%83%A3%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88.md)に記載されているように、LunarYueエンジンのランタイム機能層のコアフレームワークは、世界 `world` - レベル `level` - GO `object` - コンポーネント `component` の階層構造を採用しており、資産データの組織も同様の階層関係になっています。

`world` ディレクトリには世界資産ファイルが格納されており、世界資産ファイルは下位のレベル資産ファイルを参照しています。

`level` ディレクトリにはレベル資産ファイルが格納されており、レベル資産ファイルは下位のGO定義資産ファイルとレベル内のGOインスタンスが上書きするコンポーネント資産（つまり、レベル内のGOインスタンスがGO定義とは異なるコンポーネントを持つことができる）を参照しています。

`objects` ディレクトリにはGO定義資産ファイルが格納されており、GO定義資産ファイルには各コンポーネントの定義データが含まれています。コンポーネントが参照するデータファイルは、そのGOカテゴリフォルダの `components` フォルダ内にあり、コンポーネントタイプ別にフォルダが整理されています。GOのコンポーネント定義は、多態性のあるリフレクションポインタによって実装されており、各コンポーネントタイプを区別するために、`$typeName` JSONデータ値はコンポーネントのランタイムデータ構造の識別子となります。`$context` JSONデータ値には、具体的なコンポーネントのランタイムデータが保存されます。推奨されるパラダイムは、ランタイムデータ構造に定義データ構造のメンバーがある場合、それをリフレクションが必要とされるようにマークすることです。

衝突体コンポーネントの場合、まず衝突体コンポーネントのランタイムデータ構造にコンポーネント定義データ構造のメンバーが必要です。シーン内の壁のGO定義アセットファイル `asset/objects/environment/wall/wall.object.json` にある物理衝突コンポーネント。`$typeName` JSONデータ値は、コンポーネントのランタイムデータ構造の識別子であり、例えば物理衝突コンポーネントに対応するコンポーネントのランタイムデータ構造は `RigidBodyComponent`。`$context` JSONデータ値は、具体的なコンポーネントのランタイムデータのシリアライズデータです。

ファイル：`engine/source/runtime/function/framework/component/rigidbody/rigidbody_component.h`
``` cpp
#pragma once
#include "runtime/core/math/vector3.h"
#include "runtime/core/meta/reflection/reflection.h"

namespace LunarYue
{
REFLECTION_TYPE(RigidBodyComponent) // ランタイム用の剛体コンポーネントデータ構造
CLASS(RigidBodyComponent : public Component, WhiteListFields) // ホワイトリストフィールドを持つコンポーネントクラス
{
REFLECTION_BODY(RigidBodyComponent)
public:
RigidBodyComponent() = default;
~RigidBodyComponent() override;

arduino
Copy code
    void postLoadResource(std::weak_ptr<GObject> parent_object) override; // リソースの読み込み完了後の処理

    void tick(float delta_time) override {}
    void updateGlobalTransform(const Transform& transform); // グローバルトランスフォームを更新する

protected:
    META(Enable)
    RigidBodyComponentRes m_rigidbody_res; // リフレクションが必要な剛体コンポーネントの定義データ構造

    PhysicsActor* m_physics_actor {nullptr}; // 物理演算アクター
};
} // namespace LunarYue
```
「asset」ディレクトリーから始まる相対パスを使用して、アセット内で他のアセットファイルを参照することに注意してください。

例えば、シーン内の壁GO定義のモデルメッシュコンポーネントで参照されているメッシュobjファイルとマテリアルアセットです。

ファイル：`engine/asset/objects/environment/wall/wall.object.json`
``` json
{
  "components": [
    ...
    {
      "$typeName": "MeshComponent",
      "$context": {
        "mesh_res": {
          "sub_meshes": [
            {
              "material": "asset/objects/environment/_material/gold.material.json",
              "obj_file_ref": "asset/objects/environment/wall/components/mesh/wall.obj",
              ...
            }
          ]
        }
      }
    }
  ]
}
```

### b. アセットデータを入力する
現在、LunarYueにはリソースパイプラインがないため、アセットデータを手動で入力する必要があります。データ形式は標準のJSON形式です。

以下に物理衝突コンポーネントを例にして、コンポーネントアセットのデータ構造を説明します。上記の `rigid_body.h` ヘッダファイルと対応していることに注意してください。

ファイル：engine/asset/objects/environment/wall/wall.object.json
``` json
{
  "components": [
    ...
    {
      "$typeName": "RigidBodyComponent",
      "$context": {
        "rigidbody_res": {
          "actor_type": 1,
          "inverse_mass": 0,
          // 衝突ジオメトリ形状の配列 std::vector<RigidBodyShape> m_shapes;
          // 配列データ型
          "shapes": [
            {
              // 衝突ジオメトリ形状（ポリモーフィズム） Reflection::ReflectionPtr<Geometry> m_geometry;
              // ポインタデータ型
              "geometry": {
                "$context": {
                  "half_extents": {
                    "x": 0.15,
                    "y": 5,
                    "z": 3.5
                  }
                },
                "$typeName": "Box"
              },
              // 変換 Transform m_local_transform;
              // 複合データ型
              "local_transform": {
                "position": {
                  // 三次元ベクトル成分 float x;
                  // 基本データ型
                  "x": 0,
                  "y": 0,
                  "z": 3.5
                },
                "rotate": {},
                "scale": {
                  "x": 1,
                  "y": 1,
                  "z": 1
                }
              }
            }
          ]
        }
      }
    }
  ]
}
```

JSON内の各データは `名前: 値` のペアです。JSONデータ名は、ヘッダーファイル内の属性メンバ変数の識別子に対応し、JSONデータ名は属性メンバ変数識別子の `m_` プレフィックスを削除できます。

基本データ型 `bool`、`char`、`int`、`unsigned int`、`float`、`double`、`std::string` の場合、JSONデータ値は直接リテラルを書くだけです。

配列データ型 `std::vector` の場合、JSONデータ値はJSON配列 `[... ， ...]` で表現されます。

複合データ型 `struct` および `class` の場合、JSONデータ値は複合JSONデータ値 `{... , ...}` で表現されます。

ポインタデータ型のネイティブポインタ `T*` およびリフレクションポインタ `Reflection::ReflectionPtr<T>` の場合、JSONデータ値は複合データ値を使用し、固定フォーマットでポインタのデータ型を説明します。例えば、上記の例の衝突ジオメトリ `"geometry"` で、この複合データ値には2つのデータがあり、名前が `"$context"` のデータ値は実際のデータ値であり、名前が `"$typeName"` のデータ値はサブクラスポインタデータ型識別子です。

## 3. 使用資産データ
### a. 資産データを読み込む
エンジンでアセットファイルにアクセスするには、まずファイルを読み込む必要があります。アセットファイルの相対パスを設定ファイルやアセット参照関係から取得した後、次のコードを使用して読み込むことができます：

``` cpp
std::string resource_url;
Resource resource;
g_runtime_global_context.m_asset_manager->loadAsset(resource_url, resource);
```

GO定義のデータはすでに統一されているため、読み込みロジックを追加する必要はありません。

現在、アセットの読み込みは同期的にのみ行われ、読み込みが完了するまでエンジンは実行を続けません。

### b. 資産データにアクセスする
アセットデータを読み込んだら、C ++で構造体にアクセスする方法と同じようにデータにアクセスできます。

反射ポインタを使用する場合は、まず `getTypeName()` を使用してサブクラスのタイプをチェックし、サブクラスポインタに静的に変換してアクセスする必要があります。実行時の列挙型を維持して、文字列比較でサブクラスのタイプをチェックすることをお勧めします。また、エンジンでは、C ++コンパイラが提供する実行時型推論（RTTI）を使用することは推奨されません。性能が低下するためです。

現在、LunarYueエンジンのアセットデータは、レベルの読み込み時に統一的に読み込まれ、メタデータシステムが逆シリアル化するときに反射ポインタに自動的にメモリが割り当てられます。対応するアセット定義データ構造のデストラクターでメモリ解放に注意する必要があります。読み込まれたデータに後処理が必要な場合（データに基づいてenumプロパティを初期化する、特定のロジックを処理するなど）、コンポーネントの実行時データ構造の `postLoadResource` 関数を実装する必要があります。

例は、 `engine/source/runtime/resource/res_type/components/motor.cpp` の `MotorComponentRes` のデストラクターと、 `engine/source/runtime/function/framework/component/motor/motor_component.cpp` の `MotorComponent` の `postLoadResource` 関数を参照してください。

ファイル：`engine/source/runtime/function/framework/component/motor/motor_component.cpp`
``` cpp
void MotorComponent::postLoadResource(std::weak_ptr<GObject> parent_object)
{
    m_parent_object = parent_object;

    // m_motor_res.m_controller_configの型がPhysicsControllerConfigであれば、
    // m_controller_typeのenumをControllerType::physicsに設定し、
    // m_controllerにはCharacterController(controller_config->m_capsule_shape)を設定する。
    if (m_motor_res.m_controller_config.getTypeName() == "PhysicsControllerConfig")
    {
        m_controller_type = ControllerType::physics;
        PhysicsControllerConfig* controller_config =
            static_cast<PhysicsControllerConfig*>(m_motor_res.m_controller_config);
        m_controller = new CharacterController(controller_config->m_capsule_shape);
    }
    // m_motor_res.m_controller_configがnullptrでなければ、m_controller_typeをControllerType::invalidに設定する。
    else if (m_motor_res.m_controller_config != nullptr)
    {
        m_controller_type = ControllerType::invalid;
        LOG_ERROR("invalid controller type, not able to move");
    }

    ...
}
```
ファイル：`engine/source/runtime/resource/res_type/components/motor.cpp`
``` cpp
MotorComponentRes::~MotorComponentRes()
{
    LunarYue_REFLECTION_DELETE(m_controller_config);
}
```
# C. コンポーネントのエンジン内での登録
エディターモード下で `tick` ロジックを実行するためには、 `LunarYueEditor::LunarYueEditor()` でコンポーネントを登録する必要があります。以下のコード例を参考にしてください。

``` cpp
LunarYueEditor::LunarYueEditor()
{
    registerEdtorTickComponent("TransformComponent");
    registerEdtorTickComponent("MeshComponent");
}
```

例えば、メッシュコンポーネントはエディターモード下でも、毎フレーム最新のメッシュ情報を `SceneManager` に提出する必要があります。そうしないと、オブジェクトの姿勢を変更できません。一方で、アニメーションコンポーネントはエディターモード下で `tick` 計算を無効にする必要があります。そうしないと、エディターでのアニメーション変更がピック操作に影響を与えてしまいます。

# D. コンポーネント実装
## 1. インターフェースの実装
すべてのコンポーネントのランタイムデータ型は、以下のコードで示されるように、 `Component` クラスを継承する必要があります。

ファイル：`engine/source/runtime/function/framework/component/component.h`
``` cpp
#pragma once
#include "runtime/core/meta/reflection/reflection.h"

namespace LunarYue
{
    class GObject;
    // Component

    // Componentクラスは、すべてのコンポーネントデータ型が継承する基本クラスです。
    // このクラスには、コンポーネントインスタンスを識別するための親オブジェクトへの参照、
    // フラグ変数の「is_dirty」、そしてコンポーネントのupdate関数を制御する「m_tick_in_editor_mode」が含まれています。
    // このクラスは、postLoadResource関数とtick関数を実装する必要があります。
    // postLoadResourceは、インスタンスを生成した後に呼び出され、m_parent_object変数を設定します。
    // tick関数は、フレームごとに呼び出され、フレームごとに処理するコードを実装する必要があります。
    REFLECTION_TYPE(Component)
    CLASS(Component, WhiteListFields)
    {
        REFLECTION_BODY(Component)
    protected:
        std::weak_ptr<GObject> m_parent_object;
        bool                   m_is_dirty {false};

    public:
        Component() = default;
        virtual ~Component() {}

        // 定義がロードされた後、コンポーネントをインスタンス化する
        virtual void postLoadResource(std::weak_ptr<GObject> parent_object) { m_parent_object = parent_object;}

        // コンポーネントを更新する
        virtual void tick(float delta_time) {};

        // 変更があるかどうかを返す
        bool isDirty() const { return m_is_dirty; }

        // 変更があるかどうかを設定する
        void setDirtyFlag(bool is_dirty) { m_is_dirty = is_dirty; }

        // エディターモード下で更新されるかどうかを示すフラグ
        bool m_tick_in_editor_mode {false};
    };

} // namespace LunarYue
```
[LunarYueエンジンアーキテクチャドキュメント](./LunarYue%E3%82%A8%E3%83%B3%E3%82%B8%E3%83%B3%E3%82%A2%E3%83%BC%E3%82%AD%E3%83%86%E3%82%AF%E3%83%81%E3%83%A3%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88.md)によれば、LunarYue引擎の実行時機能層のコアフレームワークは、世界 `world` -- レベル `level` -- オブジェクト `object` -- コンポーネント `component` の階層構造を採用しています。そのため、エンジン実行時のメインループは現在の世界を `tick` し、現在の世界はその世界の現在のレベルを `tick` し、現在のレベルはレベル内のすべてのオブジェクトを `tick` し、すべてのオブジェクトは各コンポーネントを `tick` します。コンポーネント基底クラス `Component` の `tick` 関数は、オブジェクトの `tick` によってコンポーネントの入り口になります。

同様に、世界がアンロードされると、すべてのレベルがアンロードされ、すべてのオブジェクトが破棄され、すべてのコンポーネントが破棄されます。コンポーネント基底クラス `Component` のデストラクタは仮想関数であり、正しいサブクラスのデストラクタを呼び出すことが保証されます。メモリリークを防ぐために、サブクラスのデストラクタを正しく実装する必要があります。

## 2. 他のコンポーネントへのアクセスインタフェース
すべてのコンポーネントは、親オブジェクトのポインタを基底クラスから継承しています。親オブジェクトのポインタを介して、同じオブジェクト内の他のコンポーネントのポインタを取得できます。LunarYueエンジンでは、2つのマクロ関数 `tryGetComponent` および `tryGetComponentConst` が提供されており、それぞれコンポーネントの非定数ポインタと定数ポインタを取得できます。次のコード例を参照してください。

``` cpp
// AnimationComponentのconstポインタを取得する
if (!m_parent_object.lock()) return;

const AnimationComponent* animation_component = m_parent_object.lock()->tryGetComponentConst(AnimationComponent);

// TransformComponentの非constポインタを取得する
if (!m_parent_object.lock()) return;
TransformComponent* transform_component = m_parent_object.lock()->tryGetComponent(TransformComponent);
```

「データを読み取るだけの場合は定数ポインタを使用し、データを変更する必要がある場合は非定数ポインタを使用することをお勧めします。これにより、コンポーネント間のデータ依存関係が明確になります。

## 3. エディターのロジック
コンポーネントにエディターモードで特別なロジックがある場合、 `runtime/engine.h` を含めることで、その中のグローバル変数 `g_is_editor_mode` を使用して、現在のフレームがエディターモードであるかどうかを判断できます。」

## 4. フレームバッファ
LunarYueエンジンはシングルスレッドアーキテクチャであるため、GOとコンポーネントのtickには順序関係があり、コンポーネントtickのときに他のコンポーネントから取得したデータが一致しない場合があります。GO間のコンポーネント依存関係の問題は複雑であり、他のアーキテクチャを使用することが望ましい解決策です。A、B、C、Dの4つのコンポーネントが依存するGOの内部の依存関係の例では、B、Dの2つのコンポーネントは両方ともAコンポーネントの状態を読み取り、CコンポーネントはAコンポーネントの状態（例えば、MotorコンポーネントがGOの変換を更新した場合）を変更すると、ロジックバグが発生します。何も対処しない場合、Bコンポーネントが使用するAコンポーネントの状態は、更新前のこのフレームのものであり、Dコンポーネントが使用するAコンポーネントの状態は、更新後のこのフレームのものであり、ロジックバグが発生します。

LunarYueエンジンでこの問題を解決するための解決策は、Aコンポーネントの状態に2つのフレームバッファを提供するフレームバッファです。フレームごとに1つのバッファが当該フレームの入力バッファとして、もう1つのバッファが当該フレームの出力バッファとして機能し、Dコンポーネントに依存するすべての他のコンポーネントがこのフレームで取得する入力データが同じであることを保証します。 Aコンポーネントがtickされるときに、2つのバッファを交換し、前のフレームの入力バッファを次のフレームの出力バッファにコピーして、Aコンポーネントが1つのフレームで更新を停止したときに、次のフレームで前のフレームの状態に戻らないようにします。同時に、依存するコンポーネントを先頭に配置し、フレーム中にバッファを交換しないようにします。

フレームバッファの具体的な実装は、TransformComponentの中の実装を参照してください。




