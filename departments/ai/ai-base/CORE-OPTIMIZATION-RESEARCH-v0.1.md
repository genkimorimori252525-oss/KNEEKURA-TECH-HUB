# AI BASE CORE — バニラAI欠点・最適化研究と共通仕様案 v0.1
日付: 2026-11-30 / DESIGN_CANDIDATE / PERFORMANCE_NOT_VERIFIED / NOT_RUN
初期適用: Minecraft Java 1.20.1 Forge 47.2.0。現行公開技術は別版の比較材料。これはAI担当者が対象MOD向けに再設計する仕様であり、強制ライブラリ・共通アドオン・全モブ一括パッチではない。

## エンジン方針との関係
[エンジンとしての設計原則](ENGINE-PRINCIPLES.md) が最上位。以下の最適化は、対象側が定義した行動・目的・選択規則を評価・実行する機構の効率化であり、COREが特定の行動や戦術を決めるための規則ではない。頻度・重要度・予算超過時の行動は対象の定義と許容範囲に従う。数値・手法は候補で、不要な機構は省略可能。

## 1. 既存の正確な研究を再利用
- [Mob登録・継承カタログ](../../minecraft/vanilla-ai/MOB-AI-CATALOG-RESEARCH-2026-10-05.md): 固定userdev artifactの79 concrete Mob、13直接Brain.tickサイト。実行時に全Mobが同じAIを通るとはいえない。
- [Goal/Brain](../../minecraft/vanilla-ai/GOAL-BRAIN-RESEARCH-2026-10-04.md): selectorの優先度・排他・full/reduced cadence、センサーの初期位相と更新間隔、記憶TTL、活動とBehaviorのライフサイクル。既存の対策を再発明しない。
- [Path/Terrain](../../minecraft/vanilla-ai/PATH-TERRAIN-RESEARCH-2026-10-05.md): bounded weighted search、再計算間隔、経路再利用、地形malus、異なるNavigation/NodeEvaluator。全Mobが地上A*ではない。
- [Movement controls](../../minecraft/vanilla-ai/MOVEMENT-CONTROLS.md): Ghast/Phantom/Slime/水中/飛行の独自制御。身体能力と知能の分離。
- [AI Improvements](../../minecraft/optimization/mods/ai-improvements/README.md): 1.20隣接版の固定ソース89c89590d8160f332bd2740acd0a67c96f37f00dから選択Goal削除、視線計算、重複イベント修正。1.20.1 binary parity未確認、性能未実測。AIを消すことでの高速化を知能改善と混同しない。
- [ServerCore](../../minecraft/optimization/mods/servercore/README.md): 1.20.1固定ソースd1d0a02d39d0739441419e3a20f46fbc88d98ec5。距離/種類別activation、例外、MSPT負荷制御。初期設定OFF。別版Issue #118鉄farmの挙動変化、非活動時の卵処理の歴史を参照。距離のみで重要度を決めない。
- [既存軽量化規則](../../minecraft/optimization/README.md): 機構、実測、互換性を区別する。

## 2. 外部資料（公開資料閲覧 / 一次コードの追加監査は未実施）
閲覧日2026-11-30。外部コードを取得・コピーせず、設計候補へ抽象化する。版・ライセンス・実コードを固定できるまで外部資料をVALIDATEDにしない。
- [Yarn GoalSelector 1.20.1+build.10](https://maven.fabricmc.net/docs/yarn-1.20.1%2Bbuild.10/net/minecraft/entity/ai/goal/GoalSelector.html)、[Mojmap PathNavigation 1.20.1](https://mappings.dev/1.20.1/net/minecraft/world/entity/ai/navigation/PathNavigation.html): class/memberの存在を確認、実装詳細は既存bytecode研究を優先。
- [Lithium固定Wiki revision](https://github.com/CaffeineMC/lithium/wiki/Configuration-File/8aa578362757acb68e3ad8662889b8bab47a5b28): 一部Goalのpollingをイベント通知へ変換、経路ノード・chunk cache、POIの二次索引、Brainのstream迂回、GoalSelector高速化。古いwikiの記述でありForge1.20.1実装同一性は未確認。[現行NeoForge設定](https://github.com/CaffeineMC/lithium/blob/develop/lithium-neoforge-mixin-config.md)にはmemory change counting、不要sensor等の候補。可変branchであり追跡用。
- [Pufferfish DAB](https://docs.pufferfish.host/setup/pufferfish-fork-configuration/): 距離に基づくBrain/Goal更新間隔。非活動Goal停止でfarmが変わる可能性。Paper系・古い公開文書。コード未固定。
- [SmartBrainLib](https://github.com/Tslat/SmartBrainLib) / [開発者Wiki](https://github.com/Tslat/SmartBrainLib/wiki): Brainを再構成しやすくするライブラリ。1.20.1版のSensor/Behavior/Memory管理は追加調査候補。必須依存にしない。
- [PathWeaver](https://github.com/zimdin12/PathWeaver): 開発者によるread-only region、独立finder、thread-local cacheでの非同期A*、互換性限界と開発中の共有cache退行の記載。Fabricの比較候補、性能は独立検証なし。workerでWorldを触らせないという設計への参考。初期COREは同期・有界を優先。
- [MC-306589](https://mojira.dev/MC-306589): 村人が短時間に何度もpathfindingを呼ぶとのOpen報告。再現/影響範囲/1.20.1への帰属は未検証。
- [MC-265474](https://bugs.mojang.com/browse/MC/issues/MC-265474): 地形と経路失敗の報告、検索抜粋のみ。本文取得不可。

## 3. Reddit: ユーザー経験（原因確定ではない）
- [r/Minecraft 村人AI](https://www.reddit.com/r/Minecraft/comments/1ul0m62/villager_ai_is_unacceptably_bad/): ベッド/職場を指定したい、意図に反する徘徊や割当への不満。対策候補: 明示任務と優先順位、予約/所有、失敗理由。
- [r/MinecraftCommands タワーディフェンス](https://www.reddit.com/r/MinecraftCommands/comments/1lyw7hi): 旧版では通れた長いマップをゾンビが進めないとの経験。対策候補: 到達可能性、探索範囲/長距離経路の分割、再現マップ。版差未確認。
- [r/technicalminecraft ドアを開けた後の経路](https://www.reddit.com/r/technicalminecraft/comments/1wt2plq/why_do_the_villagers_pathfinding_change_after/): ブロック更新と再経路に関する議論。検索抜粋のみ。対策候補: 影響範囲だけinvalidate。
- [r/feedthebeast Homestead TPS](https://www.reddit.com/r/feedthebeast/comments/1xixr2d/major_tps_lag_on_homestead_modpack_how_can_i_read/): Sparkの読み方、経路探索負荷とのコメント。検索抜粋のみ、プロファイル未取得。
- [r/minecraftsuggestions AI改善](https://www.reddit.com/r/minecraftsuggestions/comments/1y55uop/can_we_improve_the_general_ai_in_the_game/): AI強化と性能、既存farm・ゲーム性とのトレードオフ。検索抜粋。
代表性・頻度・因果関係を主張しない。ゲームが意図した制約や難易度と真の不具合を分ける。

## 4. 共通設計仕様（全型が参照、必要な箇所だけ実装）
MUST は新設AIの設計受入原則、SHOULD は適用対象に応じた候補。固定頻度・数値やアルゴリズムを全型へ強制しない。
CORE-01 認知の重複防止: MUST 同一観測を複数行動が再計算する理由を明示。個体の時刻・鮮度・観測条件付きblackboardを再利用。SHOULD 空間索引/イベント通知、安価な距離等で絞ってから視線判定。共有するのは環境候補、同陣営が伝達できる情報に限定し、個体固有の視界・サイズ・陣営・能力は個別評価。候補数上限と公平な繰り越し。
CORE-02 経路検索: MUST 有界なノード/時間/要求数、直進の安全確認、経路の有効性と進捗判定、同じ失敗の再試行backoff。SHOULD 既存経路再利用、目標移動閾値、経路影響領域・能力・world/dimension・地形revision付きinvalidate、短距離と長距離の分離、群体の粗い経路/目的地共有。身体サイズ・移動方式・地形コストの違うMobで完成経路を共有しない。到達不能と未探索/打切りを区別し、地形や状況変化でbackoff解除。強制chunk loadなし。
CORE-03 多周期: MUST 物理・制御・クールダウン等の時間進行と判断周期を分離。即時の被弾・危険・命令・対象消失などはwake up。すでに始まった技・移動・中断・完了はその意味を維持。遠距離でも護衛・戦争・任務は高優先。プレイヤー距離は一因子のみ。
CORE-04 スケジューリング: MUST 個体ごとの安定したphase offset、世界/regionの通常判断と経路探索のbudget、deadline/ageによる公平性、待機時間上限、過負荷時のcheap fallback。安全性や既定の即時反応は別枠・有界、過負荷は記録し保証不能を隠さない。budgetは全server tickの50ms以内の配分として測定から決める。SHOULD 負荷制御にhysteresisと回復遅延。無制限queue、無制限wake storm禁止。
CORE-05 意思決定: MUST 行動の有効性と目標適合、既存意図の継続、中断理由を分離。SHOULD dirty-bit/依存記憶のversionによる選択的再評価、hysteresis/最短継続時間（緊急は例外）、安価な候補→必要な上位候補のみ精査。FSM/Utility/BT/GOAP等は型に従う。認知にない敵位置を勝手に取得しない。
CORE-06 制御: MUST MOVE/LOOK/TARGET/ATTACK等の責任と所有、開始・中断・終了、技の硬直、アニメーションとダメージの同期を定義。Goal/Brain/独自controllerを同時に競合させない。制御要求が出たことと実行結果を区別する。
CORE-07 記憶/割当: MUST TTL・容量・世代・dimensionを定義し、死亡/消失/ロード時に無効化。必要最小限を永続化。SHOULD 有界な失敗履歴・仲間共有、ホットパスで不要なStream/boxing/一時Listを減らす。計測前の微細最適化や危険なpoolingを義務化しない。
CORE-08 同期/非同期: MUST world/entity mutable stateと実行のthread ownershipを守る。初期同期・小分けを優先。非同期が必要ならread-only immutable snapshot、worker独立state、bounded queue・cancel・timeout、world/target/version/age検証、main/owner thread commit、stale result discard。未知mod hookをworkerで呼ばない。スレッド数は実測で決め、GPU/LLMは必須にしない。
CORE-09 知能品質: MUST 正しい行動の継続、失敗からの回復、到達可能性、必要な反応deadlineを検証。SHOULD 目的と手段分離、探索と確定の区別、キャラクター個性・遊びやすさ・難易度を保持。万能に勝つことを要件にしない。
CORE-10 観測: MUST AI判断時間、p95/p99 tick、探索回数/expanded nodes、sensor回数、cache hit、queue age、反応遅延、行動成功率を必要な範囲で計測。記録はOFF/サンプリング/有限captureを基本。判断理由の観測で再度AIを実行しない。

## 5. 初期スケジューリング仮説（20TPS時; 実測で調整）
緊急イベント: 即時wake/必要な制御tick。戦闘判断 2–5 tick、探索/通常 5–10 tick、低活動 10–40 tick。戦略 10–40 tick以上でも任務期限内。物理、アニメーション、攻撃時刻、記憶期限をこの数値で一律に間引かない。弾幕/飛行等では高速な局所予測を毎tick必要とする場合がある。すでにバニラが行う周期制御と二重に間引かない。
実装AIは対象別に必要なdeadline・最大頻度・割当コスト・失敗条件を記す。

## 6. 検証計画
同じ版・装備/能力・地形・敵・seedで A元AI / B新AI（CORE最適化なし） / C新AI（COREあり）を比較。A vs Cは総合比較、B vs Cは最適化のみの効果と振る舞い退行。必要に応じ各変更のablation。
- 1/10/50/100/200体の候補workload（実行可能な範囲で）、待機/分散/密集/戦闘/移動障害/一斉命令・地形更新/プレイヤー遠方のMob同士の戦闘。
- AとCで目的達成率、被弾・誤動作、進捗、反応遅延、同じ失敗の反復、意図の振動、個体差。BとCで同一品質の維持と負荷改善。MSPT p50/p95/p99、tick遅延、CPU、allocation/GC、探索回数/ノード、cache hit・stale率、queueの公平性と遅延。
- JVM warmup、同一環境、固定seed複数回、観測コスト別計測。既存LAB/水槽のauthorityとexact artifactを遵守。優越基準は型別に事前設定。ゲーム動作/性能/互換性を独立評価。
- 複数AIが同時に独立検索するモデルは初期仮説。バニラの既存cache/phase/探索上限を測定し、差がない変更は採用しない。
- 状態: 既存研究の参照、外部資料の調査、仕様案のみ。追加一次コード監査・全現行版網羅・ベンチマーク・実装はNOT_RUN。数値は仮説。次はLithium対象版の具体的な差分、SmartBrainLibのSensor/Memory/Behavior、ServerCoreの例外、pathfindingとschedulingの比較実験。研究と実装は各部門の既存境界に従う。
