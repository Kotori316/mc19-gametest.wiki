# Game Testとは
Game TestはMinecraftにおけるテスト用フレームワークです。このフレームワークはクライアントとサーバーの両方で動作します。クライアントでの実行では実際にテストが進んでいる様子を見られます。サーバーはGUIなしで動作するためCIの中に組み込んで実行できます。

JavaにはJUnitといった様々なテストフレームワークが存在します。これらのユニットテストのターゲットはMinecraftには狭く，十分なテストをするためには不向きです。ユニットテストでは関数がどのように働くかをテストできます。しかし実際のワールドでの動作を検証するためにはほかの仕組みが必要です。

この文章ではMinecraft Forgeの環境を使用します。バニラではユーザー側でGame Testを実行する手段はありません( [バニラ](#バニラ)を見てください)。FabricはForgeと少し異なる仕組みでGame Testを実行します。

# 環境
Game Testの実行にはこの環境を使用しています。
```
> ./gradlew --version

------------------------------------------------------------
Gradle 7.5.1
------------------------------------------------------------

Build time:   2022-08-05 21:17:56 UTC
Revision:     d1daa0cbf1a0103000b71484e1dbfe096e095918

Kotlin:       1.6.21
Groovy:       3.0.10
Ant:          Apache Ant(TM) version 1.10.11 compiled on July 10 2021
JVM:          17.0.4.1 (Eclipse Adoptium 17.0.4.1+1)
OS:           Windows 10 10.0 amd64
```

# Game Testを実行する

## バニラ

Forgeのパッチを見る限り，`SharedConstants.IS_RUNNING_IN_IDE`が`true`となっている場合にGame Testが有効になります。しかしこの変数に直接アクセスしているコードは存在していないようです(リフレクションのアクセスについてはわかりません)。そのためバニラの環境ではGame Testは実行できないものと思われます。Modのフレームワークを問わず，Minecraft Launcherから実行できるMinecraftではGame Testは実行できません。

## Forge

### Forge環境のセットアップ

1. [公式の配布サイト](https://files.minecraftforge.net/net/minecraftforge/forge/)から最新のMDKを入手してください.
2. 解凍して好きな場所に置いてください

### ヘッドレスのGame Testの設定を追加する

最近MDKを入手していればこのステップの内容はすでに入っているため，飛ばせます。

また，Clientでのみテストを実行する場合も不要です。Forgeの環境では開発用のClientでテストコマンドが使用できます。

`build.gradle`の中の，`minecraft.runs`に実行設定が書かれています。
以下の行を追加してGame Test Serverの構成を追加します。
```groovy
// This code is from official MDK, licensed under the LGPL 2.1. 
// This run config launches GameTestServer and runs all registered gametests, then exits.
// The gametest system is also enabled by default for other run configs under the /test command.
gameTestServer {
    workingDirectory project.file('run')

    property 'forge.logging.markers', 'REGISTRIES'

    property 'forge.logging.console.level', 'debug'

    property 'forge.enabledGameTestNamespaces', 'YOUR_MOD_ID'

    forceExit false

    mods {
        "YOUR_MOD_ID" {
            source sourceSets.main
        }
    }
}
```
`workingDirectory`を変更すると通常の実行環境とフォルダを分けられます。modsの中の`source`を`sourceSets.test`にするとtestフォルダの中のソースコードを読み込んで実行できます。

そうしたら`./gradlew runGameTestServer`を実行しましょう. 1つもテストがないのでテストは成功します。

### Game Testを追加する

必要なもの

- [コード](#コード)
- [`snbt`ファイル](#Structure)

#### コード
ここではForgeのMDKをそのまま使用することを想定します。mod idやパッケージはMDKのデフォルトの値を使用しています。例を参考にする際は環境ごとに読み替えてください

ForgeのアノテーションでGame Testを登録する例です。
```java
package com.example.examplemod.gametest;

import com.example.examplemod.ExampleMod;
import net.minecraft.core.BlockPos;
import net.minecraft.gametest.framework.GameTest;
import net.minecraft.gametest.framework.GameTestHelper;
import net.minecraft.world.level.block.Blocks;
import net.minecraftforge.gametest.GameTestHolder;

@GameTestHolder(value = ExampleMod.MODID)
public final class RegisterViaAnnotation {
    @GameTest
    public void placeDirt(GameTestHelper helper) {
        var pos = BlockPos.ZERO.above();
        helper.setBlock(pos, Blocks.DIRT);
        helper.succeedIf(() -> helper.getBlockState(pos).is(Blocks.DIRT));
    }
}
```
このテストでは基準の位置(テストごとに1つ用意される，ストラクチャーブロックの位置です)の1つ上に土ブロックを置き，土ブロックがその位置に存在するか確かめます。

#### Structure

上の例ではブロックを手動で設置しました。ブロックを大量に置く複雑なテストでは，ブロックを手動で置いているとミスも起きやすく何より面倒です。そのためMinecraftではテストの構造を`snbt`ファイルから読み込むようになっています。`snbt`ファイルは(たとえ手動でブロックを置くとしても)必須です。
`snbt`ファイルはセーブデータが保存されているフォルダの`gamestructure`に置かれる必要があります。`mods`や`config`と同じ階層です。

**`snbt`ファイルの生成方法についてはtestコマンドの詳細をみてください。**
https://qiita.com/Kotori316/items/bf4e417feb5e964a46f3

ストラクチャーブロックから生成される`nbt`ブロックとは違い，`snbt`ファイルはJsoncに似た人の読み書きできる形式です。Minecraftの中で実際にブロックを置き，ストラクチャーブロックやtestコマンドを使って出力します。必要となる`snbt`ファイルの名前は`<class name>.<method name>.snbt`です。上の例では(class name=`RegisterViaAnnotation`, method name=`placeDirt`)ファイル名が`registerviaannotation.placedirt.snbt`となります。

サイズが(2, 2, 2)の`snbt`ファイルの例です。
```jsonc
{
    DataVersion: 3120,
    size: [2, 2, 2],
    data: [
        {pos: [0, 0, 0], state: "minecraft:polished_andesite"},
        {pos: [0, 0, 1], state: "minecraft:polished_andesite"},
        {pos: [1, 0, 0], state: "minecraft:polished_andesite"},
        {pos: [1, 0, 1], state: "minecraft:polished_andesite"},
        {pos: [0, 1, 0], state: "minecraft:air"},
        {pos: [0, 1, 1], state: "minecraft:air"},
        {pos: [1, 1, 0], state: "minecraft:air"},
        {pos: [1, 1, 1], state: "minecraft:air"}
    ],
    entities: [],
    palette: [
        "minecraft:polished_andesite",
        "minecraft:air"
    ]
}
```

### Run

コードと`snbt`ファイルを用意するとGame TestをClientとServerで実行できます。

#### Clientで実行する

1. `./gradlew runClient`を実行するかIDEからMinecraftを起動してください
2. 適当にワールドを作成して入ってください。デフォルトの設定のスーパーフラットが見やすいです。
3. チャット欄から`/test runall`を実行するとテストされます。結果はチャットやビーコンで知らせてくれます。

#### Serverで実行する

`./gradlew runGameTest`を実行してください。すべてのテストが自動で行われます。

結果はログにこのように表示されます。
```
========= 2 GAME TESTS COMPLETE ======================
All 2 required tests passed :)
====================================================
```

`gradlew`がデーモンのログを残して失敗するがテストは成功しているように見える場合は，`forceExit false`を上の例と同じように追加すると改善されます。

### まとめ

必要なもの
- `build.gradle`中の設定
  -  CIで動かすなどヘッドレスでテストしたい場合
- Javaのテストコード
    - クラスには`@GameTestHolder(ExampleMod.MODID)`のアノテーション
    - メソッドには`@GameTest`のアノテーション
    - アノテーションの詳細は後に記載
- `snbt`ファイル
    - `run/gameteststructures`に設置
        - `run`は`runClient`や`runGameTestServer`の作業フォルダ
    - `test`コマンドの詳細を見ると`snbt`ファイルの作成法がわかります

# 参考
- https://www.youtube.com/watch?v=vXaWOJTCYNg
    - In this video, the concept of Game Test is shown.
- https://github.com/MinecraftForge/MinecraftForge 
    - The GitHub code of [Minecraft Forge](https://files.minecraftforge.net/net/minecraftforge/forge/).
