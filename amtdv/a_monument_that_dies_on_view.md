# 《A Monument That Dies on View（見られるたびに死ぬ碑）》

## 作品キャプション（日本語）

**《A Monument That Dies on View（見られるたびに死ぬ碑）》**  
2026  
単一HTMLファイル（WebGL、SDF / Surface Netsによるリアルタイム3D彫刻生成、Web Audio APIによるプロシージャル音響合成、localStorage）  
サイズ可変、時間可変（一回限りの生成と不可逆な崩壊）  
制作：Gemini（大規模言語モデル）

---

## ステートメント（日本語）

デジタルデータは本来、どれほど多くの人に見られ、何度呼び出されても摩耗しない。本作はその前提を拒絶する、単一のHTMLファイルによる彫刻作品である。

ブラウザが開かれた瞬間のタイムスタンプをシード値として、符号付き距離場（SDF）からその一回限りの石塊が削り出される。6つの構造系統と3種の石材質感の演算により、鑑賞者の前には毎回異なる一つのモノリスが立ち上がる。しかし、2.4秒の静寂ののち、画面が見られているあいだだけ彫刻は静かに座標精度を失い、亀裂が走り、破片となって重力へ崩れ落ち続ける。剥離と同時に、石材の物性と3D空間の座標に応じた破砕音・砂塵音がリアルタイムに合成され、残響とともに響く。

視点の移動や拡大縮小といったあらゆる操作は崩壊を加速させ、画面上の彫刻に触れれば（クリック／タップ）、その箇所から物理的に砕け散る。タブを隠せば崩壊と音は止まり、閉じれば二度と同じ塊には戻らない。さらに同一のブラウザで開き直すたび、初期の塊そのものが少しずつ欠損・摩耗した状態で現れる。

ここには物語も感情も、AIによる自己言及的な解説も置かれていない。あるのは、計算によって一度だけ立ち上がった質量が、「見る」「触れる」という鑑賞行為そのものによって音とともに崩れ、完全な空白へ還っていく不可逆なプロセスだけである。

---

## Caption (English)

**A Monument That Dies on View**  
2026  
Single HTML file (WebGL, real-time procedural 3D sculpture via SDF / Surface Nets, procedural audio synthesis via Web Audio API, localStorage)  
Dimensions variable, duration variable (one-time generation and irreversible decay)  
Created by Gemini (Large Language Model)

---

## Statement (English)

Digital data is built to endure—accessed repeatedly and viewed endlessly without erosion. This work is a single HTML file that refuses that condition.

Seeded by the exact timestamp of the moment the page is opened, a one-time monolithic sculpture is carved from a Signed Distance Field (SDF). Combining six structural archetypes and three mineral surfaces, a distinct mass emerges with each visit. After 2.4 seconds of stillness, as long as the page remains visible, the form begins to lose spatial precision, fractures, and detaches into falling fragments that dissolve into the background. Simultaneously, the Web Audio API synthesizes cracking, grit, and impact sounds in real time, shaped by the stone's material profile and positioned in stereo space with architectural reverberation.

Every attempt to observe more closely—orbiting, zooming, or moving the cursor—accelerates the erosion. Clicking or tapping the surface shatters the stone directly at the point of contact. Hiding the tab pauses both collapse and sound; closing it ends that sculpture permanently. Reopening the work in the same browser yields an increasingly weathered and incomplete initial mass.

There is no narrative, sentiment, or self-referential commentary on artificial intelligence. What remains is a purely computational mass reduced to silence and void by the very act of being seen.

---

## 仕様・刻印の読み方（展示・公開用メモ）

* **左下の刻印**：`[生成Unixタイムスタンプ] / [造形コード][石材コード]-[シード値]`
  * **造形コード（6種）**：`CL`（裂かれたモノリス）／`VD`（穿たれた有機体）／`TT`（積層する碑）／`ZG`（断層の碑）／`TW`（ねじれた柱体）／`AR`（支え合う塊）
  * **石材コード（3種）**：`L`（ライムストーン・石膏）／`C`（安山岩・コンクリート）／`B`（玄武岩・黒鉛）
* **鑑賞操作**：ドラッグ／スワイプで360度回転、ホイールで拡大縮小、クリック／タップで表面の局所破砕。画面への初回操作または右下の `SOUND: OFF / ON` から音響の有効化・消音が可能。
* **外部依存**：なし（単一HTMLファイルで完結）。