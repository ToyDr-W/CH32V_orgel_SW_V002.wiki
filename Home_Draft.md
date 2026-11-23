Welcome to the CH32V_orgel_SW_V002 wiki!

# 🧸 CH32Vマイコン搭載 電子オルゴール基板 (SW_V002)

本プロジェクトは、名張市つつじが丘おもちゃ病院 院長Dr.大泉さま をはじめとする先達の修理事例やノウハウをリサーチし、その成果を共有・発展させる精神に基づき、糸魚川で活動する私（おもちゃクリニックゆりかご 代表ToyDr.わたなべ）の責任で公開しています。
安価なマイコン **CH32V002** を使用し、IMA-ADPCMによる高音質な音声再生とおもちゃ修理への応用を目指した電子オルゴールプロジェクトです。
各地のおもちゃ病院で活動するドクターの皆様が、各自で基板を発注・製作して修理やカスタマイズに活用できるよう、回路図・基板レイアウト・ソースコードを公開しています。

---

## 🌟 プロジェクトの概要と特徴
おもちゃの仕様に合わせて、ソースコード内のコメントアウトや設定値を調整して使用します。

> 💬 **オリジナル [開発元のブログ ↗](https://tutujith.blog.fc2.com/blog-entry-91.html) から引用**  
> 「おもちゃに使われているＩＣやマイコンが壊れている場合は修理を諦めてしまうことが多いと思うが、つつじが丘おもちゃ病院ではＰＩＣ、ＡＶＲ、ＳＴＭ３２、Ｒ８Ｃ、ＣＨ３２Ｖ等の廉価な１チップマイコンを使って、その代替品を作っている。」

- **豊かな音楽表現力**: オルゴール演奏は、約180曲の楽曲とエフェクト制御による豊かな音楽表現。
- **ADPCMで音声再生**: SPI接続のフラッシュメモリ（または内蔵）から、IMA-ADPCM形式の音声をコンカレントに再生可能。
- **楽しく遊べる設計**：多点SW、CdS光センサ、複数CVDタッチセンス、LED点滅をサポート。
- **おもちゃ修理に最適**: 8ピン/16/20ピンの回路をベースに、各種スイッチ（SW、CdS、CVD）による制御に対応。
- **省エネ・省スペース**：電力消費効率に優れた`BTL=3`出力で、狭小なおもちゃ内部に収まる省スペース設計。
<p align="center">
<img width="30%" alt="231120_kitty" src="https://github.com/user-attachments/assets/810be3ef-2e6a-45f4-9f3b-bd850fc3205d" />
<img width="25%" alt="240401_Minnie" src="https://github.com/user-attachments/assets/4ca02377-3968-4ec9-8993-47ff92a22376" />
<img width="25%" alt="241213_TOHMAS (0)" src="https://github.com/user-attachments/assets/abe6f792-50db-4320-bf66-75c55349ef76" />
  <br>
  <em>▲ 過去には CH32V003を使っていたが、電池2本での運用には無理があった。</em>
</p>

---

### 🛠️ 現役ドクターの皆様へ：修理報告・カルテ募集中！
本プログラム（CH32_orgelシリーズ）を活用し、おもちゃのマイコン換装やオルゴール化による修理（蘇生）に成功しましたら、ぜひ知見をご共有ください！
皆様が残した1つのカルテが、全国の同志の「次の臨床」を支える大きな力になります。

#### 👉 **[おもちゃ修理・マイコン換装 報告フォームからカルテを投稿する](https://github.com/ToyDr-W/CH32_orgel_SW_V002/issues)**
（Issues画面右上の「New issue」ボタンをクリックし、報告フォームを選択）
<p align="center">
  <br>
  <a href="https://youtu.be/pcVJL7qO2WE">
<img width="45%" alt="SW_J4M6_CdS231018 (3)" src="https://github.com/user-attachments/assets/e878d739-6cdb-4d0c-9479-32af6f0cf8c2" />
  <br>
       <em>▶️ YouTubeで動作確認動画を再生する</em>
  </a>
</p>

---

### 🛠️ 対象プロジェクト（3モデル）

マイコンのPWM出力を活用したBTL駆動に対応する3つのモデルを同梱しています。

* **`orgel_SW_V002J4M6`**: 省スペースな8ピンパッケージ、スイッチ切り替えとBTL駆動を両立した小型おもちゃ向け。
* **`orgel_SW_V002A4M6`**: 16ピンパッケージ、複数スイッチやセンサー制御、LEDなどを追加しやすく拡張性が高い。
* **`orgel_SW_V002F4P6`**: 20ピンパッケージ、複数スイッチやセンサー制御、多数ポートでさらに拡張性が高い。


> [!NOTE]
> ### 📥 最新データのダウンロードについて（v1.2.0正式リリースまで）
> 開発元（名張市つつじが丘おもちゃ病院様）の公開ダウンロードファイルは随時更新されます。次のアップデートがあったときは、本リポジトリへの反映は 2週間ほど様子を見て、安定後に **v1.2.0（安定版）** としてリリース予定です。
> 
>> それまでの間、最新の回路図およびプログラム一式をダウンロードするには、 リポジトリTOPページ右上にある緑色の [ <> Code ] ボタンをクリックし、メニューの一番下にある Download ZIP から一括ダウンロードできます。 
> 若しくは、[ここをクリックしてください。 ⬇️](https://github.com/ToyDr-W/CH32V_orgel_SW_V002/archive/refs/heads/main.zip)
> ダウンロード（52.0 MBのZIPファイル）が直ちに開始されます。
>
> ---
>
> ### 📥 Downloading the Latest Data (Prior to v1.2.0 Official Release)
> The file made available for download by the developer (Nabari City Tsutsujigaoka Toy Hospital) is updated periodically. When a new update is released, it will not be immediately incorporated into this repository; instead, we will monitor it for a while, and once it has proven stable, we plan to release it as **v1.2.0 (stable version)**.
> 
> In the meantime, [please click here to download ⬇️](https://github.com/ToyDr-W/CH32V_orgel_SW_V002/archive/refs/heads/main.zip) the latest circuit diagrams and the complete set of programs. The download (a 52.0 MB ZIP file) will begin immediately.
> 

---

## 📂 リポジトリの構成 (格納ファイル案内)

本リポジトリには、開発元である `orgel1_4` パッケージをベースとした以下のプログラムおよび設計データが格納されています。

| フォルダ・ファイル名 | 内容説明 | 主要な格納ファイル・要素 |
| :---- | :--- | :--- |
| **orgel1_4_261121** | CH32V電子オルゴール Ver1.4 プロジェクトロケーション | 開発環境ルートフォルダ（新）、共通ファイルはビルド中に自動インクルードされるファイルあり要注意 |
| ├── **orgel_SW_V002J4M6/** | 8ピン仕様マイコン用のプロジェクト環境 | `PY32F002.uvprojx`、`main.c`、`conf.bat` など |
| ├── **orgel_SW_V002A4M6/** | 16ピン仕様マイコン用のプロジェクト環境 | `PY32F002.uvprojx`、`main.c`、`conf.bat` など |
| ├── **orgel_SW_V002F4P6/** | 20ピン仕様マイコン用のプロジェクト環境 | `PY32F002.uvprojx`、`main.c`、`conf.bat` など |
| ├── **Include/** | 共通のインクルード定義ファイル群 | 各種ヘッダーファイル（`.h`） |
| └── **tool_song/** | 曲データのインデックス処理用ツール | `sss.bat`、`ttt.bat` など |
| └── **tool_voice/** | 音声データの変換・処理用ツール群 | `txt2asm`、`txt2c`、`wav2hex`、`wav2txt` 等と出力（Release） |
| └── **voice_xxxx/** | 音源データの書込み用ファイル | `xxxx.wav`、`wav2hex.bat`、`wavlist.txt` など |
| **apl_xxxx.c** | プロジェクト共通のアプリ機能ソースコード | アプリ機能別の処理ロジック |
| **common.c** | プロジェクト共通のコア処理ソースコード | 各ピン仕様共通の処理ロジック |
| **dev_xxxx.c** | 共通化のためのデバイス設定ソースコード | デバイス別の処理ロジック |
| **effect_XXXX.asm** | 内蔵効果音のソースコード | `effect_BLINKER.asm`、`effect_KANE.asm` など |
| **enve_XXXX.asm** | オルゴール曲の減衰波形データ | `enve_EXP.asm`、`enve_TREMOLO.asm`、`enve_VIB.asm` など |
| **func_xxxx.c** | プロジェクト共通の操作処理ソースコード | 操作別の処理ロジック |
| **onpu_XXXX.asm** | オルゴール曲の音符データ群 | `onpu_ANPANMAN.asm` 〜 `onpu_FURUSATO.asm` など多数の楽曲データ |
| **orgel.?** | オルゴールエンジン部 | `orgel.h`、`orgel.inc`、`orgel.c` |
| **pitch_XXXX.asm** | ピッチ制御のソースコード | `song_ANPANMAN.asm` 〜 `song_FURUSATO.asm` など多数の楽曲データ |
| **song_XXXX.asm** | オルゴール曲の設定ファイル群 | `song_ANPANMAN.asm` 〜 `song_FURUSATO.asm` など多数の楽曲データ |
| **voice_XXXX.c** | 内蔵音声のソースコード | `voice_WAN.c`、`voice_DAME.c`、`voice_CHIKO.c` などの短い音声データ |
| **wave_XXXX.asm** | オルゴール曲の音源波形データ | `wave_SIN14.asm`、`wave_RING3.asm`、`wave_SHEPARD.asm` など |
| ---- | --- | --- |
| **orgel1_4_260914** | CH32V電子オルゴール Ver1.4 プロジェクトロケーション | 開発環境ルートフォルダ（旧）、フォルダ構成は上記と同じ

---

## 📊 回路図・基板レイアウト・プロトタイプ

マイコン換装の技術も次世代への承継を考えて、簡単に新しい部品を使った回路が作れる「EasyEDA STD」と、連動して基板発注まで出来る「JLCPCB」で、オリジナル基板を作成しました。

回路図と基板レイアウトは、8ピンパッケージのデバイス用を例示しています。


### ⚙ 回路図 (Circuit Schematic)
<p align="center">
<img width="80%" alt="orgel_V002J4M6_CONF5" src="https://github.com/user-attachments/assets/5077b0ae-d3c7-4fb7-b599-94d7235b52d9" />
  <br>
  <em>▲ orgel_SW_V002J4M6_CONF5 回路図</em>
  <br>
</p>
<br>

### 🗺 基板レイアウト (PCB Layout)

<p align="center">
<!-- 表面と裏面の画像を横に並べたい場合は、2つのimgタグを連続して書きます -->
<img width="60%" alt="orgel_V002J4M6_CONF5 (1)" src="https://github.com/user-attachments/assets/a79aa2c7-5619-46aa-b284-82275ac0e94e" />
  <br>
<img width="60%" alt="orgel_V002J4M6_CONF5 (2)" src="https://github.com/user-attachments/assets/5d7504c2-24db-4223-86c6-167a37946e67" />
  <br>
  <em>▲ 基板レイアウト表面（上：EasyEDAの画面 / 下：3Dイメージ）</em>
  <br>
  <br>
<img width="60%" alt="orgel_V002J4M6_CONF5 (3)" src="https://github.com/user-attachments/assets/3b2775dc-2b27-4b8e-a23d-046fd101463d" />
  <br>
  <em>▲ 基板レイアウト裏面（メッシュGND仕様）</em>
  <br>
</p>
  <br>

### 💡 プロトタイプで面実装（SMD）の練習
1. **手はんだ付けの練習**: 表面実装IC（CH32V等）のはんだ付けには、フラックスを活用するのがコツです。
2. **低コスト**: 10cm角の基板に6〜9枚を面付け可能（1枚あたり数十円の超低コスト）。
<p align="center">

<br>
</p>

---

## 🔄 改訂履歴 (Change Log)

<details>
<summary>クリックして詳細を展開 / Click to view details</summary>

### 📄 本リポジトリの更新情報
- **2026/11/26**: v1.1.3 （評価版を暫定公開） 専用の `wiki/v1.1.3_Proto` を追加、`wiki/Home` を更新
- **2026/11/26**: v1.1.2 16ピン用の回路図・基板レイアウト例を `wiki/Home_draft` に追加更新
- **2026/11/25**: v1.1.1 8ピン用の回路図・基板レイアウト例を `wiki/Home_draft` に追加更新
- **2026/11/22**: v1.1.0 改版作業用フォルダ `orgel1_4_261121/`を追加、`wiki/Home_draft` に下書き

- **2026/10/27**: v1.0.2 `README` と `wiki` に、**おもちゃ修理・マイコン換装 報告フォーム** を追加
- **2026/10/21**: v1.0.1 基板レイアウト修正更新 GND配線の見直し
- **2026/10/14**: v1.0.0 （GitHub開始時、安定版）

</details>

---

## 📄 参考文献・リンク
*※外部サイトは Ctrl（MacはCmd）キーを押しながらクリックすると別タブで開けます。*

- **開発者ブログ**: [ＣＨ３２Ｖ電子オルゴールVer1_4 - 名張市つつじが丘おもちゃ病院 ↗](https://tutujith.blog.fc2.com/blog-entry-1094.html)
- **解説ブログ**: [おもちゃ修理「電子カルテ」（ToyDr.わたなべ個人ブログ） ↗](https://blog.canpan.info/charts/archive/423)
- **開発環境・基板設計ツール**: MounRiverStudio v1.92 / EasyEDA STD / JLCPCB
