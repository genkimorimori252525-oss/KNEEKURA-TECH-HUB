# AI BASE ENGINE — 外部エンジン・最適化技術比較
2026-11-30 / DESIGN_CANDIDATE / 選択ソース確認＋公開文書調査 / 実機 NOT_RUN
上位方針: [ENGINE-PRINCIPLES](ENGINE-PRINCIPLES.md)・[CORE最適化研究](CORE-OPTIMIZATION-RESEARCH-v0.1.md)。エンジンは行動方針を決めない。下記は研究・採用候補であり依存追加や完全移植ではない。

## A. AzureCortex — 最優先のMinecraftエンジン比較
[GitHub](https://github.com/AzureDoom/AzureCortex) / [1.20.1 branch](https://github.com/AzureDoom/AzureCortex/tree/1.20.1) / [Core Concepts](https://github.com/AzureDoom/AzureCortex/wiki/Core-Concepts) / [GOAP](https://github.com/AzureDoom/AzureCortex/wiki/GOAP-Planning) / [Navigation](https://github.com/AzureDoom/AzureCortex/wiki/Navigation-and-Pathfinding)
MIT表記。1.20.1 branchのREADMEとgradle.properties実ファイルを確認。Java17、MC1.20.1、mod version 0.1.8、47.4.0記載。Forge47.2.0とのビルド・binary parity未検証。README blob e9fd16204019ba228a2951d82312f438f28dfa36、gradle.properties blob 5ae63f472be39a068da90d6ac08b182243770b2e。branch可変、blobは確認時の識別子。全tree/commit固定は次段階。
選択ソース（1.20.1 branch, common/src/main/java/com/azure/azurecortex/）:
- runtime/CortexRuntime.java blob 3bb887dfbfbb8c990582f13e9b89177449b3a2d4: 127-195行付近、cooldown、sensor、現行action、root評価、優先割込み。例外時の回復あり。個体runtimeに責任を集約する利点。root評価の頻度は状態で異なり、イベント駆動・ワールド全体の予算制御が完成済みとは判断しない。
- navigation/astar/IncrementalPathSession.java blob 5c646a6c338139589af1b3faafe9582dad168f68: 245行step(int nodeBudget)、252行以降のループ、354行以降の展開数診断。A*の探索状態を維持し、複数tickへ分割する。個別上限だけではN体合計の上限にならない。全体budget、deadline、公平性、総探索上限、地形revision、キャンセルを設計する。
- navigation/astar/PathNodeCache.java blob aece7a80b3412121b85ec51682122c5e3058b9d7: 34-48行のprimitive long-byte maps、51行clear、69行invalidate、個々の分類キャッシュ。server thread限定。位置だけをkeyにする際は身体能力・対象world・キャッシュ寿命の境界を明示。実際のブロック変更通知の呼出し網羅は未確認。キャッシュ範囲と影響半径を監査する。
研究判断: 直接競合・最も近い先行設計。任意のBT/GOAP、黒板、行動ライフサイクル、再計画、custom navigation、失敗フィードバックを参考にする。COREへ固定のBT/GOAPや標的取得方針は入れない。既存コードの採用・fork・自作は未決定。

## B. SmartBrainLib — バニラ接続・定義しやすさ
[GitHub](https://github.com/Tslat/SmartBrainLib) / [Wiki](https://github.com/Tslat/SmartBrainLib/wiki) / [配布](https://modrinth.com/mod/smartbrainlib)
公式WikiのBrain拡張、sensor/memory/behavior、コールバック・条件・cooldown等を確認。現行code searchでは SmartBrainOwner/SmartBrainProvider を発見（commit deb015003801ee6bc4de02b0e936e5abd124f93d、現行版の抜粋で1.20.1に帰属させない）。1.20.1という名前のbranchは検索で確認できず、対象release/tag/ライセンスを次に確定する。バニラBrainと互換なadapterの設計に有用。必須依存はしない。

## C. gdx-ai — Java汎用実行機構
[GitHub](https://github.com/libgdx/gdx-ai) / [Scheduler API 1.8.2](https://javadoc.io/static/com.badlogicgames.gdx/gdx-ai/1.8.2/com/badlogic/gdx/ai/sched/Scheduler.html) / [Pathfinding Wiki](https://github.com/libgdx/gdx-ai/wiki/Pathfinding-API)
Apache-2.0ソースヘッダー確認。masterの gdx-ai/src/com/badlogic/gdx/ai/sched/LoadBalancingScheduler.java blob b933c73cda313694c21d5d5db8aab5d8cbf6aa1f、SchedulerBase.java blob 30e2793e6f1ba89c2586cef7c9e78c2ef498ea30 を取得。
実装はfrequency/phaseで対象タスクを分散し、自動phaseは将来frameを試算する。残り時間を再計算して後続タスクへ割当。run内では全タスクを毎frame走査し、処理の予算遵守はtask側に依存（強制プリエンプトなし）。大量Mobではdue bucket/期限キュー、上限付き分割、負予算を渡さない、登録時試算コスト等を比較。アルゴリズムを直接移植する必然なし。

## D. NPBehave・Unreal・LimboAI — イベントと定義/状態分離
[NPBehave](https://github.com/meniku/NPBehave) MIT表記。監視可能なblackboard、変更時の条件再評価、中断規則、個別clock、共有blackboard。READMEは通常Conditionのpollingとイベント条件を区別。observer解除・停止後コールバック再入の注意を明記。コード検索でBlackboard.cs/BlackboardQuery.cs/BlackboardCondition.csを確認（commit a1bc9673823610ea19198fc3e7268f8da8910cd4、全本体未監査）。
[Unreal公式BT概要](https://dev.epicgames.com/documentation/ja-jp/unreal-engine/behavior-tree-in-unreal-engine---overview): イベント駆動BT、observer abort、Services。設計思想のみ。
[LimboAI](https://github.com/limbonaut/limboai) / [公式docs](https://limboai.readthedocs.io/en/stable/): Godot4のBT/FSM、Blackboard plan、エディタ・デバッガ。定義assetと個体実行状態、型と上書きの分離・可視化が研究候補。ソースとライセンスの追加監査未実施。
エンジン側では依存キーの変更だけ再評価、外部状態は必要なsensor周期で観測。購読解除、イベント合流、再入防止、最大待ち時間、緊急wakeと過負荷の扱いを定義する。すべてイベント化しない。

## E. Lithium — Hot pathの削減
[1.20.1-0.11.4 config](https://github.com/CaffeineMC/lithium/blob/mc1.20.1-0.11.4/lithium-mixin-config.md) blob 395476dd7188181c7e532ea542271711dc1ead27 を実際に取得。Fabric比較版。
- nearby_entity_tracking: イベント式近隣追跡。親設定はfalseがdefault、子goals trueだけで有効とはいえない。
- ai.pathing: ブロックnode分類、chunk cache。
- ai.poi: POI検索。ai.task.launch: 実行中/実行可能タスク追跡。
- ai.task.memory_change_counting: memory変更の追跡で前提条件の再検査を省略。
- ai.task.replace_streams: hot pathの通常ループ化。useless_sensors: 不使用sensorの省略。
[FRONTIER config](https://github.com/CaffeineMC/lithium/blob/develop/lithium-neoforge-mixin-config.md): frog visibility判定の順序変更でcache更新時点がずれる等の微小な非vanilla差を明記。版混同なし。具体的Mixin本体は追加監査対象。
AI BASEは互換性を保った機構を自ら設計できる。対象の定義に使われないセンサーを登録しない、型付きkeyのrevision、依存グラフとキャッシュのscopeを候補とする。単に全sensorを削除しない。

## F. ServerCore / AI Improvements / Pufferfish / PathWeaver
[ServerCore既存研究](../../minecraft/optimization/mods/servercore/README.md): 1.20.1 source固定。活動判定・MSPT予算と例外の研究。プレイヤー距離のみで戦闘を休眠させない。
[AI Improvements既存研究](../../minecraft/optimization/mods/ai-improvements/README.md): 1.20隣接source固定、不要Goal除去・視線計算。機構の高速化と機能削除を区別する。
[Pufferfish config](https://docs.pufferfish.host/setup/pufferfish-fork-configuration/): DABの周期制御（Paper比較、既存CORE研究）。単純な距離依存は避ける。
[PathWeaver](https://github.com/zimdin12/PathWeaver) MIT表記、Fabric比較。作者READMEによると読み取り専用領域＋独立finder＋thread-local cache、A*のみ非同期化。多数MODがpath-adjacent codeを変更するpackで互換性ガードにより対象全停止になる場合を著者自身が記載。性能・互換性を独立確認していない。最初は同期の分割探索を優先し、非同期は実測とsnapshot契約が必要。

## G. 設計へ反映する優先候補（設計原則を変更しない）
1. 定義とインスタンスの分離: immutableな共有定義、個体ごとのmutable state/乱数/記憶/進行中action。未使用機構は作成しない。型や戦術を固定しない。
2. 拡張契約: Sensor/Memory/Condition/Action/Selector/Navigation/Clock/Observerのうち最小限から。入出力・ライフサイクル・失敗・取消、対象adapter、安全な所有権。単一の判断法は強制しない。設定とコード両方の拡張候補。
3. 変更駆動: key versionと依存情報を使い必要部分だけ再評価。未宣言の外部依存は周期/明示invalidate、dirty coalescing、購読の寿命。
4. 実行予算: region/world単位でphase/期限/コストを考慮、due taskのみ取り出す機構を単純走査と比較。公平性・最大遅延・緊急枠・過負荷時のfallbackは定義側との契約。処理を強制的に止められると仮定しない。
5. 経路: 既存Navigation adapterを先に比較、再開可能な探索をオプションにする。primitive cache、世界変化によるinvalidate、個体能力の差、セッション総上限、global budget。非同期は後。
6. 観測: 行動内容とエンジン処理を分離したtrace、負荷/queue/記憶差分/選択理由を有界に記録。既存LABに接続、新しい観測基盤を重複構築しない。
7. 最小の比較: 同一engine上に異なる2つの利用者定義（戦術の違い）を実装、変更駆動ON/OFF、分割探索ON/OFF、同一観測・結果・期限・個体数別コストを比較。Forgeでの同一版・実機検証は別ゲート。

## Status / 次の作業
調査は選択ソース＋文書の範囲。未確認の上流機構の全体・ライセンス適用・commit/binary parity・性能は確定しない。優先順位は AzureCortex実コード（正確なcommitでruntime/blackboard/selector/interrupt/planner/経路/例外を追う）→ Lithium 1.20.1 AI差分 → gdx-ai/NPBehave scheduling・observer → SmartBrainLib対象版。全リポのfork/導入、API確定、ベンチマーク、実装は行っていない。既存研究棚への重複コピー禁止。
