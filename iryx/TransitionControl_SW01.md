# Iryx Transition Control SW-01 取扱説明書

<p align="center">
  <img src="./assets/sw01/product-top.jpg" alt="Iryx Transition Control SW-01 本体" width="460">
</p>

**vMix / Blackmagic ATEM 対応 トランジションコントローラー**

本機は、ライブ配信や映像制作の現場で **vMix** または **Blackmagic ATEM** のスイッチング操作を行う専用コントローラーです。1台で両モードを切り替えて使え、専用ドライバーのインストールなしですぐに運用を始められます。

- **1台2役（vMix / ATEM 両対応）**: 画面メニューからモードを切り替えるだけで、vMix と ATEM のどちらにも対応します。
- **USB 接続・有線 LAN・PoE 給電**: PC への USB 直結はもちろん、PoE 対応スイッチに繋げば LAN ケーブル1本で通信と給電をまかなえます。
- **ひと目で分かるステータス表示**: 本体ディスプレイで、放送中（PGM）・待機中（PRV）・接続状態を確認できます。

**クイックリンク**: [はじめての接続](#section-4) ｜ [画面の見かた](#section-5) ｜ [困ったときは](#section-7) ｜ [サポート窓口](#section-10)

---

## 目次

- [1. はじめに・同梱物](#section-1)
- [2. 安全上のご注意](#section-2)
- [3. 各部の名称と端子](#section-3)
  - [3.1 端子一覧と給電方法](#section-3-1)
  - [3.2 内蔵 USB ハブ機能](#section-3-2)
  - [3.3 LAN ポートの通信速度について（100BASE-TX）](#section-3-3)
- [4. クイックスタート（はじめての接続）](#section-4)
  - [4.1 vMix × USB 接続（PC 直結）](#section-4-1)
  - [4.2 vMix × 有線 LAN 接続](#section-4-2)
  - [4.3 Blackmagic ATEM × 有線 LAN 接続](#section-4-3)
- [5. 画面の見かたと基本操作](#section-5)
  - [5.1 メイン画面の表示内容](#section-5-1)
  - [5.2 基本キーとメニュー操作](#section-5-2)
- [6. モード別の操作と設定](#section-6)
  - [6.1 vMix モード](#section-6-1)
  - [6.2 Blackmagic ATEM モード](#section-6-2)
  - [6.3 モードの切り替え（vMix ⇔ ATEM）](#section-6-3)
  - [6.4 付属データ（内蔵 USB ストレージ）](#section-6-4)
- [7. トラブルシューティング・よくある質問](#section-7)
- [8. 主な仕様](#section-8)
- [9. 保証・アフターサービス・免責事項](#section-9)
- [10. カスタマーサポート・お問い合わせ](#section-10)

---

<a id="section-1"></a>

## 1. はじめに・同梱物

お買い上げいただきありがとうございます。安全に正しくお使いいただくため、ご使用前に本書をお読みください。

### 本機でできること

本機には **vMix モード** と **ATEM モード** の2つの動作モードがあります。電源を入れると、最後に設定したモードで起動します（出荷時は **ATEM モード** です）。

| モード | 操作できる機器・ソフト | 接続方法 | 主な操作 |
| :--- | :--- | :--- | :--- |
| **vMix モード** | vMix（v29 以降推奨）および互換 API 対応ソフト | 有線 LAN または USB | Cut / Auto、入力の Preview・CutDirect、Stinger、Overlay、Transition Buttons |
| **ATEM モード** | Blackmagic ATEM スイッチャー | 有線 LAN のみ（USB は給電専用） | 指定 M/E の Cut / Auto、入力 1〜8 の Preview / Program 切り替え |

> [!NOTE]
> vMix と ATEM を同時に操作することはできません。モードを切り替えると本体が再起動します。各モードの設定と接続先 IP は別々に保存されるため、切り替えのたびに設定し直す必要はありません。

### 同梱物の確認

| 品名 | 数量 | 備考 |
| :--- | :---: | :--- |
| Iryx Transition Control SW-01 本体 | 1 | — |

> [!NOTE]
> USB-C ケーブルおよび LAN ケーブルは付属しません。PC との USB 接続にはデータ転送対応の USB-C ケーブルを別途ご用意ください。

### 本書で使っている記号

> [!WARNING]
> **警告**: 誤った取り扱いをすると、火災・感電・けがなどの原因になるおそれがある内容です。

> [!CAUTION]
> **注意**: 本機や接続機器の故障・破損、データ消失の原因になるおそれがある内容です。

> [!IMPORTANT]
> **重要**: 正しく動作させるために必ず守っていただきたい仕様や手順です。

> [!TIP]
> **ヒント**: 現場での運用に役立つ設定や使い方のポイントです。

---

<a id="section-2"></a>

## 2. 安全上のご注意

本機は小規模生産の業務用周辺機器です。一般的な家電製品と同等の保護回路を備えていない場合があります。以下の事項を必ずお守りください。

> [!WARNING]
> - **異常を感じたらすぐにケーブルを抜く**: 本体から煙が出る、焦げた臭いがする、異常に熱いなどの場合は、直ちに USB ケーブルと LAN ケーブルをすべて抜いてください。そのまま使用を続けると火災や故障の原因になります。
> - **水気・湿気を避ける**: 屋外の雨天現場や飲み物の近くなど、水がかかるおそれのある場所では使用しないでください。内部に液体が入った場合は、ケーブルを抜いて使用を中止してください。
> - **分解・改造をしない**: 本体の分解、改造、内部回路への接触は感電・故障の原因となるほか、保証の対象外となります。

> [!CAUTION]
> - **排熱を妨げない**: 配信卓やラック周辺など機材が密集する場所では、本体の上に物を載せたり通気をふさいだりしないでください。
> - **端子に過度な負荷をかけない**: ケーブルを強く引っ張ったり、斜めに差し込んだりしないでください。端子破損の原因になります。
> - **強い衝撃・静電気を避ける**: 運搬時は緩衝材で保護し、落下や強い圧迫を避けてください。

### お手入れと保管

- 汚れを落とすときはケーブルをすべて抜き、乾いた柔らかい布で軽く拭いてください。アルコール・シンナー・ベンジンなどの溶剤は筐体やキートップを傷めるため使用しないでください。
- 高温多湿や直射日光の当たる場所、ほこりの多い場所を避けて保管してください。

---

<a id="section-3"></a>

## 3. 各部の名称と端子

![Iryx Transition Control SW-01 各部の名称と端子配置](./assets/sw01/ports-and-layout.svg)

<a id="section-3-1"></a>

### 3.1 端子一覧と給電方法

本機は有線 LAN ポート1口と、用途の異なる USB-C ポート3口を備えています。給電方法は **USB 給電** と **PoE（LAN ケーブル経由の給電）** の2種類です。

#### LAN ポート側の側面（左から順）

| 番号 | 端子 | 用途・注意点 |
| :---: | :--- | :--- |
| ⑤ | **LAN ポート（PoE 対応）** | 有線 LAN 通信（100BASE-TX まで）と PoE 給電に対応します。 |
| ⑥ | **給電 USB（USB-C）** | 電源供給専用です。PC とのデータ通信には使えません。 |
| ⑦ | **データ USB（USB-C）** | PC との USB 接続（ネットワークアダプター／USB ストレージ）と給電の両方に使います。 |
| ⑧ | **保守用** | 保守用端子です。通常は使用しません。 |

#### 左側面（左から順）

| 番号 | 端子 | 用途・注意点 |
| :---: | :--- | :--- |
| ⑨ | **USB ハブアウト（USB-C）** | ⑦「データ USB」で PC と接続しているとき、周辺機器用の USB ハブ出力として使えます。 |
| ⑩ | **保守用** | 保守用端子です。通常は使用しません。 |

- **PoE 対応スイッチングハブを使う場合**: LAN ケーブル1本だけで通信と給電ができます。USB ケーブルの接続は不要です。
- **PC と USB 接続する場合（vMix モード）**: 必ず **「データ USB」（左から3番目）** をお使いください。「給電 USB」（左から2番目）では PC に認識されません。

<a id="section-3-2"></a>

### 3.2 内蔵 USB ハブ機能

本機の筐体内部には **USB ハブ回路** を内蔵しています。PC と「データ USB」ポートを接続すると、内部の USB ハブ経由で Iryx 本体へ接続されると同時に、左側面の **「USB ハブアウト」ポート** も外部機器用の USB ハブとして利用できます。

```mermaid
flowchart LR
    PC["PC<br/>(Windows 11)"] <-->|"USB-C"| DataUSB["データ USB<br/>(LAN 側・左から3番目)"]
    subgraph SW01["Iryx SW-01 内部"]
        DataUSB <--> Hub["内蔵 USB ハブ回路"]
        Hub <--> Core["Iryx 本体<br/>(制御 / 内蔵USBストレージ)"]
        Hub <--> HubOut["USB ハブアウト<br/>(左側面)"]
    end
    HubOut <-->|"USB-C"| Periph["周辺 USB 機器<br/>(コントロールパネル等)"]
```

- PC 側の USB ポートが限られる現場でも、本機を経由して他の USB 機器を1台増設できます。
- 消費電力の大きい周辺機器（外付け SSD やバスパワー駆動の高負荷機器など）を接続すると動作が不安定になる場合があります。必要に応じてセルフパワー機器や別途給電をご利用ください。

<a id="section-3-3"></a>

### 3.3 LAN ポートの通信速度について（100BASE-TX）

> [!IMPORTANT]
> **10G / 2.5G 対応スイッチへの直結にご注意ください**
> 本機の LAN ポートは **100BASE-TX（100Mbps）** まで対応しています。制御通信のデータ量はごくわずかなため、100Mbps で十分に安定動作します。
>
> ただし、**10GBASE-T（10G）や 2.5GBASE-T（2.5G）ポートに直接接続すると、リンクしない・接続が不安定になる**場合があります。次のいずれかの方法で接続してください。
> 1. **1000BASE-T（1Gbps）以下** のポートに接続する
> 2. スイッチ側の管理画面で、対象ポートの速度を **100Mbps 固定**（オートネゴシエーション無効）に設定する
> 3. **100BASE-TX 対応のスイッチングハブ** を経由して接続する

---

<a id="section-4"></a>

## 4. クイックスタート（はじめての接続）

お使いの環境に合わせて、次の3通りから接続方法を選んでください。

```mermaid
flowchart TB
    subgraph PatternA["A. vMix × USB 接続（PC 直結）"]
        direction LR
        PC_A["vMix PC<br/>(Windows 11)<br/>172.31.x.2"] <-->|"USB-C<br/>(データ通信 & 給電ポート)"| SW_A["SW-01<br/>172.31.x.1"]
    end

    subgraph PatternB["B. vMix × 有線 LAN 接続"]
        direction LR
        PC_B["vMix PC"] <-->|"LAN"| HUB_B["スイッチングハブ<br/>(1Gbps 以下 / PoE 推奨)"]
        HUB_B <-->|"LAN (通信 + PoE給電)"| SW_B["SW-01<br/>(vMix モード)"]
    end

    subgraph PatternC["C. ATEM × 有線 LAN 接続（出荷時モード）"]
        direction LR
        ATEM_C["Blackmagic ATEM<br/>(例: 192.168.1.10)"] <-->|"LAN"| HUB_C["スイッチングハブ<br/>(1Gbps 以下 / PoE 推奨)"]
        HUB_C <-->|"LAN (通信 + PoE給電)"| SW_C["SW-01<br/>(ATEM モード)"]
    end
```

<a id="section-4-1"></a>

### 4.1 vMix × USB 接続（PC 直結）

Windows 11 PC と本機を USB-C ケーブル1本で繋ぐ、もっとも手軽な接続方法です。ネットワーク設定の手間なくすぐ使い始められます。

1. データ転送対応の USB-C ケーブルで、PC と本機の **「データ USB」ポート（LAN ポート側から3番目）** を接続します。
2. 出荷時は ATEM モードのため、画面が ATEM 表示になっている場合は **vMix モード** へ切り替えます（[6.3 モードの切り替え](#section-6-3)）。
3. `MENU` → `[1] Settings` → `[3] Link Mode` を開き、**`USB`** を選んで保存します（本体が自動で再起動します）。
4. 再起動後、PC 側で本機がネットワークアダプターとして自動認識され、IP アドレスが自動で割り当てられます（本機：`172.31.x.1`、PC：`172.31.x.2`）。
5. PC で vMix を起動し、本機画面の `Status` が緑色で **`connected`** になれば接続完了です。

> [!TIP]
> **同じ PC に本機を複数台接続するとき**
> IP アドレスの重複を防ぐため、2台目以降は `Settings` → `[2] USB` → `2: USB DHCP` でサブネット番号（`172.31.x.0/30` の `x`）を別の値に変更して保存してください。

<a id="section-4-2"></a>

### 4.2 vMix × 有線 LAN 接続

配信卓から離れた PC の vMix を操作したい場合や、PoE 給電で配線をすっきりさせたい場合におすすめです。

1. 本機奥側面の **LAN ポート** を、vMix 用 PC と同じネットワークのスイッチングハブに接続します。PoE 非対応のハブを使う場合は、USB-C ポートからも給電してください。
2. vMix モードで起動し、`MENU` → `[1] Settings` → `[3] Link Mode` が **`LAN`** になっていることを確認します。
3. `Settings` → `[1] LAN` → `1: vMix IP` を開き、vMix を起動している PC の IP アドレスを入力して `Auto` で保存します（再起動します）。
4. 本機の IP アドレスは、ルーターなど DHCP サーバーがある環境では自動取得されます。画面の `Status` が緑色の **`connected`** になれば接続完了です。

> [!NOTE]
> **DHCP サーバーがない現場ネットワークで使う場合**
> 起動直後は `IP (DHCP...): ---.---.---.---`（黄字）と表示され、約30秒経っても取得できないと **`IP (DHCP failed): 192.168.1.100`**（赤字、サブネット `/24`・ゲートウェイ `192.168.1.1`）に切り替わります。
> 固定 IP で運用する場合は、`Settings` → `[1] LAN` → `2: IP` を **`Static`** に変更し、`3: Static IP` で vMix 用 PC と同じサブネットの IP アドレスを設定してください。

<a id="section-4-3"></a>

### 4.3 Blackmagic ATEM × 有線 LAN 接続

出荷時の初期モードは **ATEM モード** です。ATEM とは有線 LAN で接続します。

> [!IMPORTANT]
> ATEM モードでは、USB ポートは **給電専用** として動作します。PC に USB 接続しても機器としては認識されません。

1. ATEM 本体と同じネットワークのスイッチングハブに、本機奥側面の **LAN ポート** を接続します（PoE 非対応環境では USB でも給電します）。
2. ATEM Software Control などで、ATEM 本体の IP アドレスを確認します。
3. 本機の `MENU` → `[1] Settings` → `[1] LAN` → `1: ATEM IP` を開き、確認した ATEM の IP アドレスを入力して `Auto` で保存します（出荷時の初期値は `192.168.1.10` です）。
4. 固定 IP が必要な環境では、`Settings` → `[1] LAN` → `2: IP` で `Static` を選び、`3: Static IP` を設定します。
5. 再起動後、メイン画面の `Status` が緑色の **`ready`** になれば操作できます。

---

<a id="section-5"></a>

## 5. 画面の見かたと基本操作

<a id="section-5-1"></a>

### 5.1 メイン画面の表示内容

電源を入れると、通常は接続状態や現在の入力を表示するメイン画面が表示されます。vMix モード・ATEM モードとも共通のヘッダー／フッター枠と大型 PRV / PGM タイルで構成されています。

![メイン画面の見かた（vMix モード / ATEM モード）](./assets/sw01/screen-overview.svg)

#### vMix モードのメイン画面

| 表示項目 | 表示内容 | 見かた・補足 |
| :--- | :--- | :--- |
| **PRV / PGM** | プレビュー・プログラムの入力番号 | 画面上部の共通タイルに大きく表示され、切り替えに合わせて即時更新されます。 |
| **Mix** | 操作対象の Mix | `Main` または `Mix 2`〜`Mix 16` を表示します。vMix 側に存在しない Mix を選んでいる場合は赤字で `no such mix` と表示されます。 |
| **Status** | vMix との接続状態 | **緑**：`connected`（接続中）／**赤**：`disconnected`（切断） |
| **Controller IP** | 本機の IP アドレス | DHCP 取得中は黄字 `IP (DHCP...):`、失敗時は赤字 `IP (DHCP failed):` |
| **vMix IP** | 接続先 vMix の IP アドレス | 設定している接続先を表示します。 |
| **UP** | 起動からの経過時間 | フッター右端に `UP 12m`、`UP 1h02m` のように表示されます。 |

#### ATEM モードのメイン画面

| 表示項目 | 表示内容 | 見かた・補足 |
| :--- | :--- | :--- |
| **Status** | ATEM との接続状態 | **緑**：`ready`／**黄**：`connecting`／**赤**：`disconnected`（起動直後は `starting`） |
| **Controller IP** | 本機の IP アドレス | DHCP 取得中は黄字 `IP (DHCP...):`、失敗時は赤字 `IP (DHCP failed):` |
| **ATEM IP** | 接続先 ATEM の IP アドレス | 設定している接続先を表示します。 |
| **M/E** | 操作対象の M/E | `M/E: 1` のように表示します。接続中の ATEM に存在しない M/E を選んでいる場合は赤字で `M/E: 2 (Unavailable)` と表示され、誤操作防止のため操作は無効になります。 |
| **Next** | 次のトランジション設定 | `Next: Mix 25f` のように、ATEM 側で設定中の種別とフレーム数を表示します。 |
| **PRV / PGM** | プレビュー・プログラムの入力名 | 画面下部の共通タイルに表示します（左が PRV、右が PGM）。ATEM に設定された入力名（例：`Camera 1`）を大きく表示し、下に元番号（例：`SRC 1`）を表示します。入力名がない場合は番号のみ表示します。 |
| **UP** | 起動からの経過時間 | フッター右端に `UP 12m`、`UP 1h02m` のように表示されます。 |

<a id="section-5-2"></a>

### 5.2 基本キーとメニュー操作

メイン画面で `MENU` キーを押すとメインメニュー（`[1] Settings`、`[2] Developer`、`[3] License`、`[4] Switch to ATEM / vMix`、`[Cut] Help (QR)`）が開きます。

| キー | 通常画面での役割 | メニュー・設定画面での役割 |
| :--- | :--- | :--- |
| **MENU** | メインメニューを開く | — |
| **BACK** | — | 前の画面に戻る（再起動不要な設定は保存して反映） |
| **SHIFT** | 他のキーと同時押しで拡張操作 | — |
| **Custom 1** | 割り当て機能の実行 | 1行目の項目を選ぶ ／ 編集画面では上移動・桁を左へ移動 |
| **Custom 2** | 割り当て機能の実行 | 2行目の項目を選ぶ ／ 編集画面では下移動・桁を右へ移動 |
| **Custom 3** | 割り当て機能の実行 | 3行目の項目を選ぶ ／ 編集画面では値を減らす |
| **Custom 4** | 割り当て機能の実行 | 4行目の項目を選ぶ ／ 編集画面では値を増やす |
| **AUTO** | Auto トランジションを実行 | 決定・保存（確認画面では **1秒長押し** で実行） |
| **CUT** | Cut を実行 | 5行目の項目を選ぶ（メインメニューでは `Help (QR)`、Settings では `Always-on`） |

#### 設定の保存と再起動のルール

- **即時反映される設定**: `Auto` で確定するほか、`Back` で戻った場合も自動で保存・反映されます（対象：Transition Settings、ATEM C Keys、Always-on など）。※ATEM の `Target ME` は `Auto` で保存したときのみ確定します。
- **再起動が必要な設定**: 画面下部に `save + reboot` と案内が表示されます。保存すると本体が自動で再起動します（対象：vMix IP、ATEM IP、LAN IP Mode、Static IP、Link Mode、USB DHCP）。

---

<a id="section-6"></a>

## 6. モード別の操作と設定

<a id="section-6-1"></a>

### 6.1 vMix モード

#### Custom 1〜4 ボタンの機能（Custom button function）

`Settings` → `[4] Transition Settings` → `Custom button function` で、`Custom 1〜4` の動作を5種類から選べます。

| 設定値 | Custom 1〜4 の動作 | Shift + Custom 1〜4 の動作 | Mix 2〜16 での対応 |
| :--- | :--- | :--- | :---: |
| **Stinger** | Stinger 1〜4 を実行 | Stinger 5〜8 を実行 | 対応 |
| **Overlay** | Overlay 1〜4 の ON/OFF | Overlay 5〜8 の ON/OFF | Main Mix のみ |
| **Transition Buttons** | vMix 画面の Transition 1〜4 を実行 | （Shift 非対応） | Main Mix のみ |
| **Preview Input** | 入力 1〜4 をプレビュー（PRV）に選択 | 入力 5〜8 をプレビュー（PRV）に選択 | 対応 |
| **CutDirect** | 入力 1〜4 を直接プログラム（PGM）へ切替（PRV は維持） | 入力 5〜8 を直接プログラム（PGM）へ切替（PRV は維持） | Main Mix のみ |

#### Transition Settings の設定項目一覧

| 番号 | 項目 | 設定できる内容 |
| :---: | :--- | :--- |
| 0 | **Mix** | 操作対象の Mix（`Main` または `Mix 2`〜`Mix 16`、初期値 `Main`） |
| 1 | **Cut mode** | `Cut`（PRV と PGM を入れ替え）／`CutDirect`（PGM のみ切替）。※Mix 2〜16 は `Cut` 固定 |
| 2 | **Cut: when** | `Cut` を実行するタイミング：`Press`（押した瞬間）／`Release`（離した瞬間） |
| 3 | **Auto: when** | `Auto` を実行するタイミング：`Press` ／ `Release` |
| 4 | **Custom 1-4: when** | `Custom 1〜4` を実行するタイミング：`Press` ／ `Release` |
| 5 | **Custom button function** | 上表の5種類から選択（Mix 2〜16 では `Stinger` / `Preview Input` のみ） |
| 6 | **Auto type** | `Auto` キーで実行するトランジション種別 |
| 7 | **Auto type (Shift)** | `Shift + Auto` で実行するトランジション種別 |
| 8 | **Auto duration** | `Auto` のトランジション時間（10ms 単位） |
| 9 | **Auto duration (Shift)** | `Shift + Auto` のトランジション時間（10ms 単位） |
| 10 | **Factory reset** | Transition Settings を初期値に戻す（`Auto` を1秒長押し） |

<details>
<summary>詳細：Auto で選べるトランジション種別・vMix 内部コマンド対応表（上級者向け）</summary>

**選択できるトランジション種別の例**
`Fade` / `Merge` / `Zoom` / `Wipe` / `Slide` / `Fly` / `CrossZoom` / `FlyRotate` / `Cube` / `CubeZoom` / `VerticalWipe` / `VerticalSlide` / `WipeReverse` / `SlideReverse` / `VerticalWipeReverse` / `VerticalSlideReverse` / `BarnDoor` / `RollerDoor` / `AlphaFade`

**vMix ショートカット機能との対応**

| 本機の設定 | vMix 側で実行される Function | 備考 |
| :--- | :--- | :--- |
| Cut (`Cut` / `CutDirect`) | `Cut` / `CutDirect` | Mix 2〜16 では `Cut` 固定 |
| Custom: `Stinger` | `Stinger1`〜`Stinger8` | Shift で 5〜8 |
| Custom: `Overlay` | `OverlayInput1`〜`OverlayInput8` | Main Mix のみ、Shift で 5〜8 |
| Custom: `Transition Buttons` | `Transition1`〜`Transition4` | Main Mix のみ、Shift 非対応 |
| Custom: `Preview Input` | `PreviewInput`（`Input=1..8`） | Mix 2〜16 では対応する `Mix` パラメータを付与（Mix 2 は `Mix=1`） |
| Custom: `CutDirect` | `CutDirect`（`Input=1..8`） | Main Mix のみ（vMix の仕様上 Mix 指定非対応） |

各機能の制約や詳細は、vMix 公式の [Shortcut Function Reference](https://www.vmix.com/help29/ShortcutFunctionReference.html) をご参照ください。

</details>

<a id="section-6-2"></a>

### 6.2 Blackmagic ATEM モード

ATEM モードでは、`Settings` → `[2] Target ME` で選択した M/E を操作します。

| キー操作 | ATEM 側の動作 |
| :--- | :--- |
| **Custom 1〜4** | 入力 1〜4 を `C Keys` の `Press` で設定したバスへ切り替え |
| **Shift + Custom 1〜4** | `C Keys` の `Shift` で設定したバス・入力（1〜4 または 5〜8）へ切り替え |
| **CUT** | 対象 M/E の Cut を実行 |
| **AUTO** | 対象 M/E の Auto トランジションを実行（種別と時間は ATEM 側の設定に従います） |

#### C Keys の割り当て設定（`Settings` → `[3] C Keys`）

初期値は **`Press = PRV`**、**`Shift = Follow`** です。

| 項目 | 設定値 | 動作 |
| :--- | :--- | :--- |
| **Press** | `PRV` | 入力 1〜4 をプレビュー（PRV）バスで選択 |
| **Press** | `PGM` | 入力 1〜4 をプログラム（PGM）バスへ直接切り替え |
| **Shift** | `Follow` | 通常押下（Press）と同じ動作 |
| **Shift** | `PGM 1-4` / `PRV 1-4` | 入力 1〜4 を PGM / PRV バスへ切り替え |
| **Shift** | `PRV 5-8` / `PGM 5-8` | 入力 5〜8 を PRV / PGM バスへ切り替え |

> [!NOTE]
> ATEM のトランジション種別（Mix / Dip / Wipe / Stinger 等）やフレーム数は本機からは変更できません。ATEM 本体または ATEM Software Control で設定してください。

<a id="section-6-3"></a>

### 6.3 モードの切り替え（vMix ⇔ ATEM）

1. メイン画面で `MENU` を押してメインメニューを開きます。
2. `[4] Switch to ATEM`（ATEM モード中は `[4] Switch to vMix`）を選びます。
3. 確認画面が表示されたら、**`Auto` キーを1秒長押し** します。
4. 本機が再起動し、新しいモードで立ち上がります。

- 切り替え時に現在の接続は切断されます。本番配信中の操作はお控えください。
- vMix 用の設定（Transition Settings、vMix IP 等）と ATEM 用の設定（Target ME、C Keys、ATEM IP 等）はそれぞれ個別に保持されます。

<a id="section-6-4"></a>

### 6.4 付属データ（内蔵 USB ストレージ）

vMix モードで本機を PC に USB 接続（「データ USB」ポート）すると、ネットワークアダプターと同時に **USB ストレージ（外部ドライブ）** としても認識されます。ドライブ内には以下の付属データが収められています。

| パス | 内容 |
| :--- | :--- |
| `README.txt` | 製品概要、オンラインマニュアルおよび公式サイトへのリンク案内 |
| `Scripts/GetProgramInputNumberFromRemoteVmix.txt` | 別 PC の vMix から現在の Program 入力番号を取得し、ローカル vMix のテキスト入力へ反映するサンプルスクリプト |
| `Scripts/HostHttpServer.txt` | 指定したローカルフォルダを簡易 HTTP サーバーとして公開するサンプルスクリプト |
| `Scripts/RequestSpecificCommandToRemoteVmix.txt` | 別 PC の vMix へ HTTP API 経由で任意のコマンド（例：`ReplayPlay`）を送信するサンプルスクリプト |

#### サンプルスクリプトの使い方

1. 本機の USB ストレージを開き、`Scripts` フォルダ内の必要な `.txt` ファイルを PC へコピーします。
2. ファイル内の IP アドレスや Input Key などを、ご自身の環境に合わせて書き換えます。
3. vMix の `Settings` → `Scripting` から新規スクリプトを作成し、内容を貼り付けて登録します。

> [!NOTE]
> ATEM モードでは USB が給電専用となるため、USB ストレージとしては認識されません。付属データを参照する際は vMix モードに切り替えてから PC と USB 接続してください。

---

<a id="section-7"></a>

## 7. トラブルシューティング・よくある質問

### 症状別の確認チェックリスト

| 症状 | 主な原因と対処方法 |
| :--- | :--- |
| **電源が入らない** | PoE 非対応のスイッチに繋いでいる場合は、本体奥側面の USB-C ポートからも給電してください。ケーブルの抜け・緩みも確認してください。 |
| **LAN ケーブルを繋いでもリンクしない** | 10G / 2.5G ポートに直結している可能性があります。1Gbps 以下のポートへ繋ぎ直すか、スイッチ側のポート速度を 100Mbps 固定にしてください（[3.3](#section-3-3)）。 |
| **vMix に接続できない（USB）** | **「データ USB」ポート（LAN ポート側から3番目）** に繋いでいるか確認してください（左から2番目は給電専用です）。また `Settings → Link Mode` が `USB` になっているか、Windows でネットワークアダプターとして認識されているか確認してください。 |
| **vMix に接続できない（LAN）** | メイン画面の `IP` と `vMix IP` が同じネットワーク（サブネット）にあるか確認してください。DHCP が失敗（赤字表示）している場合は、固定 IP（`Static IP`）を設定してください。 |
| **ATEM に接続できない** | `Settings → LAN → 1: ATEM IP` が ATEM 本体の IP と一致しているか確認し、メイン画面の `Status` が緑色の `ready` になるか確認してください。 |
| **ATEM モードで PC から USB 機器として見えない** | 仕様です。ATEM モードの USB ポートは給電専用のため、ATEM とは LAN ケーブルで接続してください。 |
| **ATEM で `M/E: X (Unavailable)` と赤字表示される** | 接続中の ATEM が持っていない M/E 番号が選ばれています。`Settings → [2] Target ME` で対応する M/E（例：M/E 1）へ変更し、`Auto` で保存してください。 |

### よくある質問（FAQ）

**Q1. vMix や Blackmagic ATEM 以外のソフト・機材にも使えますか？**  
A. vMix 互換の API を備えたソフトウェア（**eiviz** など）であれば、vMix モードで使用できます。それ以外のソフトウェア・機器には対応していません。

**Q2. vMix と ATEM を同時に操作できますか？**  
A. できません。1台につき vMix モードと ATEM モードのどちらか一方で動作します。

**Q3. モードを切り替えると、これまで設定した内容は消えますか？**  
A. 消えません。vMix のトランジション設定・vMix IP と、ATEM の設定（Target ME、C Keys、ATEM IP）はそれぞれ本体内に保持されます。

**Q4. vMix で Mix 2〜16 を選ぶと、Cut や Custom の一部が選べません。**  
A. vMix 側の仕様に合わせ、Mix 2〜16 では `Cut mode` は `Cut` 固定、`Custom button function` は `Stinger` と `Preview Input` のみ選択できます。`Overlay`、`Transition Buttons`、`CutDirect` は Main Mix 専用です。

**Q5. ATEM モードで、Cut / Auto のトランジション種別や長さを本機から変えられますか？**  
A. 本機からは変更できません。ATEM 本体または ATEM Software Control で設定してください。

**Q6. 動作が不安定になった・画面が固まった場合はどうすればよいですか？**  
A. 接続している USB ケーブルと LAN ケーブルを一度すべて抜き、数秒待ってから再接続して再起動してください。設定を初期状態に戻したい場合は、`Transition Settings → Factory reset` を実行してください（vMix モード）。

---

<a id="section-8"></a>

## 8. 主な仕様

| 項目 | 仕様 |
| :--- | :--- |
| **製品名 / 型番** | Iryx Transition Control SW-01 |
| **対応ソフト・機器（vMix モード）** | vMix 29 以降推奨（※v28 以前は一部機能に制限あり）、および vMix 互換 API 対応ソフト（eiviz 等） |
| **対応ソフト・機器（ATEM モード）** | Ethernet 接続対応の Blackmagic ATEM スイッチャー |
| **対応 OS（USB 接続時）** | Windows 11 |
| **LAN インターフェース** | RJ45 × 1（100BASE-TX / 100Mbps まで、PoE 給電対応） |
| **USB インターフェース** | LAN 側側面：給電 USB（USB-C）× 1、データ USB（USB-C / USB 1.1 Full-speed）× 1<br>左側面：USB ハブアウト（USB-C、内蔵 USB ハブ経由）× 1 |
| **電源方式** | USB-C 給電 または PoE 給電 |
| **操作キー・表示** | LED 内蔵キー × 9、ステータス表示ディスプレイ（240×240）× 1 |
| **外形寸法** | `[要確認: 約 ___ × ___ × ___ mm（突起物含まず）]` |
| **質量** | `[要確認: 約 ___ g（本体のみ）]` |
| **消費電力** | `[要確認: 最大 ___ W]` |
| **動作環境温度・湿度** | `[要確認: 0〜40℃ / 結露なきこと]` |

<sub>※製品の仕様および外観は、改良のため予告なく変更することがあります。</sub>

---

<a id="section-9"></a>

## 9. 保証・アフターサービス・免責事項

> [!NOTE]
> **［レビュー確認用注記］** 本章の保証期間・初期不良期限・送料負担等の数値条件は正式製品版向けの標準案（ドラフト）です。販売形態に合わせて確定のうえ、本注記を削除してください。

### 保証および初期不良対応

1. **初期不良対応（商品到着後 14 日以内）**  
   万一、開封時の破損・通常使用での動作不良など初期不良が確認された場合は、商品到着後 **14 日以内** に[カスタマーサポート](#section-10)までご連絡ください。内容確認のうえ、無償で交換または修理にて対応します（初期不良時の往復送料は当方にて負担します）。
2. **無償保証期間（ご購入日より 6 ヶ月間）**  
   本書に従った正常な使用状態で故障が発生した場合は、ご購入日より **6 ヶ月間** 無償で修理または同等品との交換を行います。保証の適用には、購入履歴（注文番号・領収書等）のご提示が必要です。
3. **保証の対象外となる場合**  
   保証期間内であっても、次のいずれかに該当する場合は無償保証の対象外（有償修理または対応不可）となります。
   - 落下、衝撃、水濡れ、結露、異常な電源電圧など、お取り扱い上の不注意による故障・破損
   - 本機の分解、改造、ファームウェアの不正な書き換えが行われた場合
   - ケーブルの強い引っ張りなど、過度な負荷による端子破損
   - 火災、地震、落雷その他の天災地変による故障・損傷
   - 譲渡品・転売品・中古購入品など、正規の購入履歴が確認できない場合
   - キートップや外装の経年摩耗・変色など、動作に支障のない外観変化
4. **返品・キャンセルについて**  
   初期不良を除き、お客様都合による開封後の返品・返金はお受けしておりません。あらかじめ動作環境をご確認のうえご使用ください。
5. **修理・交換のご依頼方法**  
   事前に[お問い合わせ窓口](#section-10)へ症状と購入情報をご連絡ください。確認後、返送先と手順をご案内します（事前連絡のない着払い発送はお受けできません）。

### 免責事項

- 本機の使用または使用不能によって生じた本番配信の停止、vMix や ATEM の動作停止、接続 PC・周辺機器の故障、逸失利益その他一切の二次的損害について、開発元は責任を負いかねます。重要な本番現場で使用される際は、必ず事前の動作確認とバックアップ体制をご準備ください。
- 本機の分解、解析（リバースエンジニアリング）、および内蔵ソフトウェアの抽出・転用を禁止します。

### オープンソースライセンスと商標

- 本機のソフトウェアには、MIT ライセンスや Apache License 2.0 などのオープンソースソフトウェアが含まれています。本体メニューの `License` から主要なライブラリとライセンス種別を確認できます。詳細な一覧やライセンス全文が必要な場合は、下記サポート窓口までご請求ください。
- 「vMix」は StudioCoast Pty Ltd の商標または登録商標です。「Blackmagic Design」「ATEM」は Blackmagic Design Pty. Ltd. の商標または登録商標です。「Windows」は Microsoft Corporation の米国およびその他の国における登録商標または商標です。「USB Type-C」「USB-C」は USB Implementers Forum の商標です。その他、本書に記載の会社名・製品名は各社の商標または登録商標です。

---

<a id="section-10"></a>

## 10. カスタマーサポート・お問い合わせ

不具合のご相談、修理・交換のご依頼、使い方の質問、法人導入・複数台発注のご相談は、内容に応じて以下の窓口をご利用ください。

| ご用件 | 窓口 | 案内先 |
| :--- | :--- | :--- |
| **製品サポート・初期不良・修理・法人導入** | 公式お問い合わせフォーム | [mikansei.dev/contact](https://mikansei.dev/contact) |
| **メールでのお問い合わせ** | サポートメール | [ruk1ium@gmail.com](mailto:ruk1ium@gmail.com) |
| **使い方の質問・ユーザー同士の情報交換** | 公式 Discord コミュニティ | [Discord に参加する](https://discord.gg/YUbmg9Hq37) |
| **本マニュアルの誤記・改善要望** | GitHub Issues | [MikanseiLaboratory/manuals/issues](https://github.com/MikanseiLaboratory/manuals/issues) |
| **最新情報・ファームウェアのお知らせ** | 公式サイト / 公式 X | [mikansei.dev](https://mikansei.dev) ／ [@MikanseiDev](https://x.com/MikanseiDev)（ハッシュタグ：`#Iryx`） |

### お問い合わせ時にお知らせいただきたい情報

不具合や接続トラブルのお問い合わせの際は、次の内容を添えていただくと原因の確認がスムーズです。

```text
・製品名 / 型番：Iryx Transition Control SW-01
・購入元 / 注文番号：（初期不良・保証対応の場合）
・ファームウェア情報：（メインメニュー → [2] Developer に表示される文字列）
・使用モードと接続方法：（例：vMix モード / USB 接続、ATEM モード / LAN 接続 など）
・接続先の環境：（例：Windows 11 + vMix 29 / eiviz / ATEM Mini Extreme ISO など）
・発生している症状と再現手順：
```

### 開発・制作

- **開発元**: [未完成成果物研究所（Mikansei Laboratory）](https://mikansei.dev)
- **ファームウェア開発**: [Flowing](https://github.com/FlowingSPDG)
- **回路設計・基板筐体制作**: [mizuyoukan](https://github.com/mizuyoukanao)
