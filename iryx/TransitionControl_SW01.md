# vMix / ATEMコントローラー Iryx Transition Control SW-01 取扱説明書

## 目次

- [1. はじめに](#section-1)
- [2. 安全上のご注意](#section-2)
- [3. 動作環境](#section-3)
  - [3.1 本体の端子と電源](#section-3-1)
  - [3.2 動作モード（vMix / ATEM）](#section-3-2)
- [4. 使用方法](#section-4)
  - [4.1 接続方法](#section-4-1)
  - [4.2 メイン画面の表示内容](#section-4-2)
  - [4.3 メニュー内のボタン対応（共通）](#section-4-3)
  - [4.4 メニュー階層](#section-4-4)
    - [4.4.1 メインメニュー](#section-4-4-1)
    - [4.4.2 LAN 配下（vMix モード）](#section-4-4-2)
    - [4.4.3 USB 配下](#section-4-4-3)
    - [4.4.4 Link Mode](#section-4-4-4)
    - [4.4.5 Transition Settings](#section-4-4-5)
    - [4.4.6 Help / License](#section-4-4-6)
    - [4.4.7 ATEM モードのメニュー](#section-4-4-7)
  - [4.5 設定項目と vMix 側の対応](#section-4-5)
  - [4.6 ATEM モードの操作対応](#section-4-6)
  - [4.7 モードの切り替え（vMix / ATEM）](#section-4-7)
  - [4.8 キー LED](#section-4-8)
- [5. 免責事項](#section-5)
- [6. ライセンス表示について](#section-6)
- [7. よくある質問](#section-7)
- [8. お問い合わせ・フィードバック](#section-8)

<a id="section-1"></a>

## 1. はじめに

本製品は、vMix または Blackmagic ATEM のトランジション制御に特化したコントローラーです。  
1 台で **vMix モード**と **ATEM モード**のどちらか一方として動作し、起動時に保存されたモードが使われます。

- **vMix モード**: vMix をネットワーク経由で制御します。
- **ATEM モード**: Blackmagic ATEM をネットワーク経由で制御します。Cut / Auto / Preview / Program を操作できます。

開発者と合意があった企業・個人に限定して頒布しています。  
**本製品の転売・譲渡を固く禁止します。**

---

<a id="section-2"></a>

## 2. 安全上のご注意

本製品は小規模に製造しているため、保護機能は一般的な市販製品と同等ではありません。

* 電源: USB-CポートまたはPoE（LANポート経由）で給電します。USB-C端子はスクリューロック式のため、USB給電には付属のUSB-Cケーブルを使用してください。
* 環境: ライブ配信現場など機材が密集する場所では、排熱を妨げないように設置してください。
* 異常時: 本体が異常に熱くなる、焦げた臭いがする等の場合は直ちにUSBケーブルおよびLANケーブルを抜いてください。

---

<a id="section-3"></a>

## 3. 動作環境

- **vMix モード**
  - vMix 29以降  
    - v28以前のvMixでは、`Stinger5～8`、`OverlayInput5～8`、Mixの選択や一部のTransitionに対応していない可能性があります。
  - (USB接続) Windows 11
  - (USB接続) データ転送可能なUSB-Cケーブル(USB 1.1 Full-speed)
  - (LAN接続) 100BASE-TX（100Mbps）規格に対応したネットワーク
    - 10GBASE-T / 2.5GBASE-T のポートではリンクしないことがあります（[3.1](#section-3-1)）。
- **ATEM モード**
  - Blackmagic ATEM スイッチャー（Ethernet 接続に対応するもの）
  - 本機と ATEM を同一ネットワークに接続できること

<a id="section-3-1"></a>

### 3.1 本体の端子と電源

本機は有線LANポートと3つのUSBポートを備えており、USB給電のほか **PoE（Power over Ethernet）給電**にも対応しています。

| 端子 | 位置 | 用途 |
| :--- | :--- | :--- |
| LANポート | 背面 | 有線LAN通信（100BASE-TXまで）、および PoE 給電 |
| USB-Cポート（給電専用） | 本体上部（LANポートに近い側） | 電源供給専用（データ通信には非対応） |
| USB-Cポート（データ通信 & 給電用） | 本体上部（LANポートから2番目） | PCとのUSB接続（ネットワークアダプター / USBストレージ）および本体への給電 |
| USBポート（ハブパススルー） | 本体左側面 | PCに接続したときUSBハブとして機能 |

- PoE対応のスイッチングハブ等に接続する場合は、LANケーブル1本で通信と給電をまかなえます。
- PCとUSB接続する場合は「データ通信 & 給電用」ポートを使用します。
- 本体上部のUSB-C端子は**USB-Cロック機構**に対応しており、付属のUSB-Cケーブルでスクリューロックできます。**付属ケーブルの使用を推奨します。**

#### LAN の通信速度（100BASE-TXまで）

本機のLANポートは 100BASE-TX（100Mbps）までです。制御用の通信量は少ないため、100Mbps で十分です。

10GBASE-T（10G）や 2.5GBASE-T（2.5G）のポートに直接接続すると、速度の自動調整（オートネゴシエーション）が成立せずリンクしない、または接続が不安定になることがあります。次のいずれかで接続してください。

- 1000BASE-T（1Gbps）以下のポートに接続する
- スイッチ側のポート速度を 100Mbps 固定（オートネゴシエーション無効）に設定する
- 100BASE-TX 対応のスイッチングハブを経由して接続する

<a id="section-3-2"></a>

### 3.2 動作モード（vMix / ATEM）

1 つのファームウェアに vMix 用と ATEM 用の画面・操作があり、起動時は保存されたモードのみが動作します。

| モード | 制御対象 | 接続方法 | 主な用途 |
| :--- | :--- | :--- | :--- |
| vMix モード | vMix | 有線LAN または USB | vMix の Cut / Auto / Stinger / Overlay / Transition 操作 |
| ATEM モード | Blackmagic ATEM | 有線LAN のみ（USB は給電のみ） | 対象 M/E の Cut / Auto、入力 1～8 の Preview / Program 切り替え |

- モードはメインメニューの `[Cut]` 行から切り替えます（[4.7](#section-4-7)）。
- 選んだモードは保存され、次回起動時も同じモードで立ち上がります。初期状態は ATEM モードです。
- vMix と ATEM の同時操作はできません。
- vMix のトランジション設定と ATEM の設定（Target ME、C Keys）は別々に保存されます。

---

<a id="section-4"></a>

## 4. 使用方法

<a id="section-4-1"></a>

### 4.1 接続方法

<a id="section-4-1-1"></a>

#### 4.1.1 接続方法(vMix・USBモード)

PCと本機の「データ通信 & 給電用」USBポートを、データ転送対応のUSBケーブルで接続してください。  
イーサネットアダプターとして認識され、PC側のIPに `172.31.x.2`、本機に `172.31.x.1` が設定されます（第3オクテット `x` は設定で変更できます）。  
複数台を同一PCに接続する場合は、第3オクテット（`x`）を変更してIPの重複を避けてください。

<a id="section-4-1-2"></a>

#### 4.1.2 接続方法(vMix・LANモード)

本機にLANケーブルを接続してください（PoE非対応環境ではUSBでも給電）。DHCP対応環境では、IPが自動で設定されます。  
vMixのIPは `Settings → LAN → 1: vMix IP` で設定します。

DHCPの取得中は、IP行が `IP (DHCP...): ---.---.---.---`（黄色）になります。DHCPサーバが無い環境では約30秒後に `192.168.1.100/24`（ゲートウェイ `192.168.1.1`）へ切り替わり、`IP (DHCP failed): 192.168.1.100`（赤色）と表示されます。vMix用PCと同じサブネットで使う場合は、`Settings → LAN → 3: Static IP` で固定IPを設定してください。

<a id="section-4-1-3"></a>

#### 4.1.3 接続方法(ATEMモード)

ATEM と同じネットワークへLANケーブルを接続してください（PoE非対応環境ではUSBでも給電）。ATEM モードの USB は給電のみで、PC からは認識されません。

1. ATEM 本体の IP アドレスを確認します（ATEM Software Control などで確認できます）。
2. 本機の `Settings → LAN → 1: ATEM IP` で、接続先の ATEM IP を設定します。
3. 本機の LAN 側 IP は通常 DHCP で取得します。固定IPにする場合は `Settings → LAN → 2: IP` で `Static` を選び、`3: Static IP` で値を設定します。

ATEM IP の初期値は `192.168.1.10` です。

<a id="section-4-2"></a>

### 4.2 メイン画面の表示内容

<a id="section-4-2-1"></a>

#### 4.2.1 vMixモード

| 表示項目 | 内容 | 補足 |
| :--- | :--- | :--- |
| PRV / PGM | プレビュー・プログラムの入力番号 | 画面上部に大きく表示。番号は ACTS で即時更新 |
| Mix | `Main` または `Mix 2`～`Mix 16` | 操作対象のMix |
| Status | `connected` / `disconnected` | vMixとの接続状態（接続時は緑、切断時は赤） |
| Controller IP | 本機のIPv4 | DHCP取得中は黄字で `IP (DHCP...):`、失敗時は赤字で `IP (DHCP failed):` |
| vMix IP | 接続先vMixのIP | 設定値 |
| UP | 起動からの経過時間 | フッター右端に `UP 12m`、`UP 1h02m` のように表示 |

<a id="section-4-2-2"></a>

#### 4.2.2 ATEMモード

| 表示項目 | 内容 | 補足 |
| :--- | :--- | :--- |
| Status | `ready` / `connecting` / `disconnected` | `ready` は緑、`connecting` は黄、`disconnected` は赤（起動直後は `starting`） |
| Controller IP | 本機のIPv4 | DHCP取得中は黄字で `IP (DHCP...):`、失敗時は赤字で `IP (DHCP failed):` |
| ATEM IP | 接続先ATEMのIP | 設定値 |
| Next | 次に実行されるトランジション | `Next: Mix 25f` のように種別とレート（フレーム）を表示 |
| TARGET ME | 操作対象のM/E | `M/E: 2` のように設定中のM/Eを表示。接続台数に存在しない場合は `M/E: 2 (Unavailable)` と赤字で表示 |
| PRV / PGM | プレビュー・プログラムの入力名 | 選択中のM/Eの現在入力（左がPRV、右がPGM）。ATEMの `InPr` 名（例: `Camera 1`）を大きく表示し、下に `SRC 1` のように元番号を表示。名前が無い場合は番号のみ |
| UP | 起動からの経過時間 | フッター右端に `UP 12m`、`UP 1h02m` のように表示 |

<a id="section-4-3"></a>

### 4.3 メニュー内のボタン対応（共通）

| 物理ボタン | 意味 |
| :--- | :--- |
| Custom 1 | 1行目の項目を選ぶ。編集画面では上移動・桁を左へ |
| Custom 2 | 2行目の項目を選ぶ。編集画面では下移動・桁を右へ |
| Custom 3 | 3行目の項目を選ぶ。編集画面では値を減らす |
| Custom 4 | 4行目の項目を選ぶ。編集画面では値を増やす |
| Auto | 決定（確認画面では1秒長押し） |
| Cut | 5行目の項目を選ぶ（メインメニューでは `[Cut] Help (QR)`） |

<a id="section-4-4"></a>

### 4.4 メニュー階層

設定編集画面は `Auto` で確定します。再起動が不要な設定（ATEM Target ME、C Keys、Transition Settings など）は `Back` でも変更を保存して即時反映します。再起動が必要な設定（LAN Static IP、LAN IP Mode、Link Mode、USB DHCP、vMix IP、ATEM IP）は、画面のヒントに `save + reboot` と表示され、保存後に再起動します。

以下のツリーは vMix モードのものです。ATEM モードのメニューは [4.4.7](#section-4-4-7) を参照してください。

<a id="section-4-4-1"></a>

#### 4.4.1 メインメニュー

| 行 | 選択 | 遷移先 |
| :--- | :--- | :--- |
| [1] | Settings | Settings → System（システム設定の入口） |
| [2] | Developer | ファームウェア・ビルド情報（読み取り専用） |
| [3] | License | オープンソースソフトウェアのライセンス抜粋 |
| [4] | Switch to ATEM | モード切替の確認画面（`Auto` 1秒長押しで実行） |
| [Cut] | Help (QR) | マニュアルURLとQRコード。`Back` でメインメニューに戻る |

Developer 画面では `Back` 以外の操作はありません。Reboot はメインメニューから削除されています。

Settings（System）の入口は次のとおりです。

- `[1] LAN`: LAN 側の設定
- `[2] USB`: USB 側の設定
- `[3] Link Mode`: 接続方法（LAN / USB）の切替
- `[4] Transition Settings`: vMix トランジション設定
- `[Cut] Always-on: ON/OFF`: vMix モードのキー LED 常時点灯を切替

<a id="section-4-4-2"></a>

#### 4.4.2 LAN 配下（vMix モード）

- 1: vMix IP → vMix の IP を編集。保存すると再起動します
- 2: IP: DHCP または Static → LAN IP モードの切替と保存（再起動）。待機中は `(waiting)`、失敗時は `(failed)` が付きます
- 3: Static IP → 固定IPの編集と保存（再起動）

ATEM モードでは 1 行目が `1: ATEM IP` に変わります（[4.4.7](#section-4-4-7)）。

<a id="section-4-4-3"></a>

#### 4.4.3 USB 配下

- 1: vMix IP → USBテザー時のPC側アドレスを表示（読み取り専用）
- 2: USB DHCP → `172.31.x.0/30` の x を変更。保存すると再起動します

<a id="section-4-4-4"></a>

#### 4.4.4 Link Mode

LAN と USB を選択します。保存すると再起動します。

<a id="section-4-4-5"></a>

#### 4.4.5 Transition Settings

| 行 | 項目 | 内容 |
| :--- | :--- | :--- |
| 0 | Mix | Main または Mix 2～16 |
| 1 | Cut mode | `Cut` / `CutDirect` |
| 2 | Cut: when | `Press`（押下時） / `Release`（リリース時） |
| 3 | Auto: when | 同上 |
| 4 | Custom 1-4: when | 同上 |
| 5 | Custom button function | Main: `Stinger` / `Overlay` / `Transition Buttons` / `Preview Input` / `CutDirect`。Mix 2～16: `Stinger` / `Preview Input` |
| 6 | Auto type | Auto ボタン用のトランジション種別 |
| 7 | Auto type (Shift) | Shift+Auto 用 |
| 8 | Auto duration | Auto Transitionの時間（10ms単位） |
| 9 | Auto duration (Shift) | Shift 側の時間 |
| 10 | Factory reset | 初期値に戻す（`Auto` 1秒長押しで実行） |

<a id="section-4-4-6"></a>

#### 4.4.6 Help / License

Help はメインメニューの `[Cut] Help (QR)` から開き、マニュアルURLとQRコードを表示します。`Back` でメインメニューに戻ります。  
License はダークネイビー＋シアンの統一トーンで、プロジェクト名・著作権・MIT / Apache-2.0 バッジ・直接依存件数をまとめたヒーローカードと、色分けされたライセンスグループの一覧を表示します。グループ見出しは Apache-2.0（アンバー）、MIT（グリーン）、MIT OR Apache-2.0（シアン）で、その下にパッケージ名を折り返して表示します。右端にスクロールバー、フッターに `1-4 page  n/m` と `Back: Back` があります。`1`〜`4`（上下）で1ページずつスクロールし、`Back` でメインメニューに戻ります。

<a id="section-4-4-7"></a>

#### 4.4.7 ATEM モードのメニュー

メインメニュー

| 行 | 選択 | 内容 |
| :--- | :--- | :--- |
| [1] | Settings | ATEM の設定メニュー |
| [2] | Developer | ビルド情報 |
| [3] | License | オープンソースソフトウェアのライセンス一覧 |
| [4] | Switch to vMix | モード切替の確認画面（`Auto` 1秒長押しで実行） |
| [Cut] | Help (QR) | マニュアルURLとQRコード。`Back` でメインメニューに戻る |

Settings

| 行 | 項目 | 内容 |
| :--- | :--- | :--- |
| [1] | LAN | `1: ATEM IP` / `2: IP: DHCP / Static` / `3: Static IP` |
| [2] | Target ME | 操作対象の M/E |
| [3] | C Keys | Custom 1～4 の押下動作と Shift 併用時の動作（[4.6](#section-4-6)） |
| [4] | Restart | 再起動の確認（`Auto` 1秒長押しで実行） |
| [Cut] | Always-on: ON/OFF | ATEM モードのキー LED 常時点灯を切替 |

ATEM モードには USB メニュー、vMix IP、Link Mode、Transition Settings はありません。

<a id="section-4-5"></a>

### 4.5 設定項目と vMix 側の対応

| 項目 | 設定内容 | 備考 | 機能説明 |
| :--- | :--- | :--- | :--- |
| 対象Mix | Main Mix, Mix 2～16 | デフォルトは Main Mixを使用。 | Main以外の場合に一部の動作が変更 |
| Cut動作 | `Cut`, `CutDirect` | Main Mix のみ。Mix 2～16 は `Cut` 固定 | `Cut`はPreviewとProgramを入れ替え。`CutDirect`ではProgramのみ変更 |
| Auto | トランジション種別・継続時間 | 通常とShiftで別々に設定可能 | |
| Custom button function| カスタムボタンの動作内容 | `Stinger`で`Stinger1~8`, `Overlay`で`OverlayInput1~8`, `Transition buttons`で`Transition1~4`(Shift非対応)を起動。`Overlay`,`Transition buttons`,`CutDirect`はMix2~16指定時は使用不可能。`Preview Input`は`PreviewInput`、`CutDirect`は`CutDirect`をInput指定で起動。 | Transition1~4の際はvMixのUI上のトランジションボタンを起動 |

Mixによる制約や各Functionの詳細は、vMix公式の[Shortcut Function Reference](https://www.vmix.com/help29/ShortcutFunctionReference.html)を参照してください。

#### Preview Input / CutDirect

- `Preview Input`: Custom 1～4 は入力 1～4、Shift+Custom 1～4 は入力 5～8 を Preview に送ります。
- `CutDirect`: Custom 1～4 は入力 1～4、Shift+Custom 1～4 は入力 5～8 を `CutDirect` で Program に送ります。vMix へは `FUNCTION CutDirect Input=N` を送ります。Preview は変更しません。
- `Preview Input` は Mix 2～16 でも選択でき、末尾に `&Mix=M` が付きます。`CutDirect` は Mix パラメータ非対応のため Main Mix のみです。
- vMix へは `FUNCTION PreviewInput Input=N` / `FUNCTION CutDirect Input=N` を送ります。`Preview Input` の Mix 2～16 では末尾に `&Mix=M`（Mix 2 は `Mix=1`）が付きます。
- 全 Mix の Program / Preview は vMix の `ACTS` 購読と接続直後の取得でキャッシュされ、Mix を切り替えても問い合わせ直しは不要です。

<a id="section-4-6"></a>

### 4.6 ATEM モードの操作対応

操作対象は `Settings → [2] Target ME` で選んだ M/E です。

| 本機の操作 | ATEM 側の動作 |
| :--- | :--- |
| Custom 1～4 | 入力 1～4 を `Press` 設定のバスへ変更 |
| Shift + Custom 1～4 | `Shift` 設定に応じたバス・入力（1～4 または 5～8）へ変更 |
| Cut | 対象M/EのCut |
| Auto | 対象M/EのAutoトランジション（種別・時間はATEM側の設定） |

Custom 1～4 の割り当ては `Settings → [3] C Keys` で変更します（初期値は `Press = PRV`、`Shift = Follow`）。

| 設定 | 値 | 動作 |
| :--- | :--- | :--- |
| Press | `PRV` | 入力 1～4 を Preview バスで選択 |
| Press | `PGM` | 入力 1～4 を Program バスへ直接切り替え |
| Shift | `Follow` | 通常押下と同じ |
| Shift | `PGM 1-4` / `PRV 1-4` | 入力 1～4 を Program / Preview バスへ |
| Shift | `PRV 5-8` / `PGM 5-8` | 入力 5～8 を Preview / Program バスへ |

vMix モードの `Cut mode`、`Cut: when`、`Auto duration`、`Custom button function` は ATEM モードでは使いません。ATEM のトランジション種別・時間・Stinger は ATEM 本体または ATEM Software Control で設定してください。

<a id="section-4-7"></a>

### 4.7 モードの切り替え（vMix / ATEM）

| 現在のモード | メインメニュー | 切替後 |
| :--- | :--- | :--- |
| vMix | `[4] Switch to ATEM` | ATEM モードで再起動 |
| ATEM | `[4] Switch to vMix` | vMix モードで再起動 |

- 切り替えると本体が再起動し、現在のモードの接続は切れます。
- vMix の設定と ATEM の設定（Target ME、C Keys）は保存されたまま残ります。vMix と ATEM の接続先 IP もそれぞれ別に保存されます。

<a id="section-4-8"></a>

### 4.8 キー LED

| モード | キー・状態 | 点灯 |
| :--- | :--- | :--- |
| vMix | 押下中 | 白（64,64,64）。タリーより押下が優先 |
| vMix | Custom 1〜4（Preview Input / CutDirect 選択時・非押下） | 選択 Mix の PGM 入力 = 赤（96,0,0）、PRV 入力 = 緑（0,96,0）。Shift 押下中は入力 5〜8 のタリー |
| vMix | 上記以外の非押下 | Always-on ON なら淡い白（32,32,32）、OFF なら消灯 |
| ATEM | MENU / BACK / CUT | Always-on ON なら白（32,32,32）、OFF なら消灯 |
| ATEM | SHIFT | 非押下は消灯。押下中だけ明るい白（96,96,96） |
| ATEM | AUTO | 通常は Always-on に従う（ON で白32、OFF で消灯）。Target ME でトランジション実行中は赤（96,0,0）。押下では色を変えない |
| ATEM | Custom 1〜4 | 選択中の M/E で PGM 入力 = 赤（96,0,0）、PRV 入力 = 緑（0,96,0）。どちらでもなければ Always-on ON で白32、OFF で消灯 |
| 共通 | メニューの UI ヒント | ティール（0,96,96）を最優先で表示 |

- Always-on は `Settings → [Cut] Always-on: ON/OFF` でモードごとに別々に設定・保存します。既定値は vMix / ATEM とも ON です。
- ATEM の PGM / PRV の色は `Settings → [2] Target ME` で選んだ M/E に追従します。Target ME が接続台数の範囲外（Unavailable）のときはタリーを表示しません。
- `Settings → [3] C Keys` で Shift 側を `PRV 5-8` / `PGM 5-8` に設定している場合、Shift を押している間だけ Custom 1〜4 は入力 5〜8 のタリーを表示します。
- vMix の PGM / PRV タリーは、Custom button function が `Preview Input` / `CutDirect` のときだけ有効です。Stinger / Overlay / Transition Buttons では押下白＋Always-on の点灯のままです。
- vMix の入力タリーは、全 Mix の `ACTS` キャッシュを毎フレーム参照します。設定変更・Shift 押下・Mix 変更は次のフレームから追従します。
- LED の RGB 値は WS2812 へそのまま出力され、モードごとの輝度補正はありません。

---

<a id="section-5"></a>

## 5. 免責事項

本機を使用したことによる本番配信の停止、vMix や ATEM のフリーズ、接続PCの故障、その他一切の二次的損害について、開発者は責任を負いかねます。  
重要な現場で使用される際は、必ず事前の検証とバックアップ体制の確保をお願いいたします。

**本機の分解、解析、および内蔵ソフトウェアの抽出・転用、転売・譲渡を固く禁止します。**

---

<a id="section-6"></a>

## 6. ライセンス表示について

本機のソフトウェアは、多数のオープンソースソフトウェアを利用して構築されています。MITまたはApache 2.0等のライセンスに基づき、著作権表示を条件に利用を許可されています。  
画面上の License には、直接依存するOSSコンポーネントをライセンス条件ごとに正規化して表示します。`Apache-2.0`（3件）、`MIT`（5件）、`MIT OR Apache-2.0`（48件、`Apache-2.0 OR MIT` / `MIT/Apache-2.0` 表記も含む）の3グループ・合計56件です。詳細な一覧やライセンス全文が必要な場合は、下記の連絡先までご請求ください。

---

<a id="section-7"></a>

## 7. よくある質問

- Q1. vMix以外のソフトウェアには対応していますか？  
  A1. vMix と Blackmagic ATEM に対応しています。その他のソフトウェア・機器には対応していません。

- Q2. vMixに接続ができません。  
  A2. USBモードの場合、「データ通信 & 給電用」ポートに接続し、ネットワークアダプターとして認識されているか確認してください。LANモードの場合は Status 画面の vMix IP を確認してください。

- Q3. Mix 2~16で Cut や Custom の種別が変えられません。  
  A3. Mix 2～16 では Cut mode は `Cut` 固定です。Custom button function は `Stinger` / `Preview Input` が選択でき、`Overlay` / `Transition Buttons` / `CutDirect` は Main Mix のみです。

- Q4. ATEM に接続ができません。  
  A4. `Settings → LAN → 1: ATEM IP` が ATEM 本体の IP と一致しているか、メイン画面の `Status` が `ready` になるかを確認してください。

- Q5. ATEM モードで PC から USB 機器として見えません。  
  A5. ATEM モードの USB は給電のみです。ATEM とは LAN ケーブルで接続してください。

- Q6. vMix と ATEM を同時に操作できますか？  
  A6. できません。本機は vMix モードと ATEM モードのどちらか一方で動作します。

- Q7. モードを切り替えると設定は消えますか？  
  A7. vMix のトランジション設定と ATEM の設定（Target ME、C Keys）は保存されたまま残ります。

- Q8. ATEM モードで Cut / Auto の種別や時間を変えられますか？  
  A8. 本機からは変更できません。ATEM 本体または ATEM Software Control で設定してください。

- Q9. 10G / 2.5G 対応のスイッチに繋いでもリンクしません。  
  A9. 1000BASE-T 以下のポートに接続するか、スイッチ側のポート速度を 100Mbps 固定にしてください（[3.1](#section-3-1)）。

- Q10. 付属以外のUSB-Cケーブルを使えますか？  
  A10. 給電・通信としては使えますが、ロック機構が使えません。付属ケーブルを推奨します。

---

<a id="section-8"></a>

## 8. お問い合わせ・フィードバック

不具合報告、機能要望、または現場での使用感などのフィードバックを心よりお待ちしております。  
SNSでの投稿は #Iryx をご利用ください。

* 開発元: [未完成成果物研究所](https://mikanseilaboratory.github.io)
* ファームウェア開発: [Flowing](https://github.com/FlowingSPDG)
* 回路設計・基板筐体制作: [mizuyoukan](https://github.com/mizuyoukanao)
* Contact: [ruk1ium@gmail.com](mailto:ruk1ium@gmail.com)

---
