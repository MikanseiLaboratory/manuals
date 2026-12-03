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
vMix と ATEM の制御を検証するための評価用試作機です。  
1 台で **vMix モード**と **ATEM モード**のどちらか一方として動作し、起動時に保存されたモードが使われます。

- **vMix モード**: vMix の状態取得および操作を TCP API 経由で行います。
- **ATEM モード**: Blackmagic ATEM をネットワーク経由で操作します。ATEM 本体の操作パネルや Software Control を使わずに、Cut / Auto / Preview / Program を操作できます。

本製品は、開発者と合意があった企業・個人にのみ限定し頒布しています。  
**本製品の転売・譲渡を固く禁止します。**

---

<a id="section-2"></a>

## 2. 安全上のご注意

本製品は開発中の試作品であり、一般的な市販製品と同等の保護機能を備えていない場合があります。

* 電源: USB-Cポートからの給電、またはPoE（LANポート経由）での給電に対応しています。USB-C端子はスクリューロック式のため、付属のUSB-Cケーブルを使用してください（[3.1](#section-3-1)）。
* 環境: ライブ配信現場などの機材密集地で使用する場合、排熱を妨げないように設置してください。
* 異常時: 本体が異常に熱くなる、焦げた臭いがする等の場合は直ちにUSBケーブルおよびLANケーブルを抜いてください。

---

<a id="section-3"></a>

## 3. 動作環境

- **vMix モード**
  - vMix 29以降  
    - v28以前のvMixでは、`Stinger5～8`、`OverlayInput5～8`、Mixの選択や一部のTransitionに対応していない可能性があります。
  - (USB接続) USB CDC-NCMに対応したWindows（Windows 10 Version 1903以降、Windows 11）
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
| USB-Cポート（データ通信 & 給電用） | 本体上部（LANポートから2番目） | PCとのUSB接続（CDC-NCM / ストレージ）および本体への給電 |
| USBポート（ハブパススルー） | 本体左側面 | USBハブパススルー（データ通信 & 給電用ポートでPCに接続した際、USBハブとして機能） |

- PoE対応スイッチングハブ等に接続する場合は、LANケーブル1本で通信と給電をまかなえます（USBケーブルの接続は不要です）。
- PCとUSB接続してvMixを操作する場合や、ハブパススルーを使う場合は、LANポートから2番目の「データ通信 & 給電用」ポートをPCに接続してください。LANポートに一番近いUSBポートは給電専用のため、PCに繋いでも認識されません。
- 本体上部のUSB-C端子には**USB-Cロック機構**があり、付属のUSB-Cケーブルでスクリューロックできます。給電が抜けると本体が停止するため、**付属ケーブルの使用を推奨します**。市販のUSB-Cケーブルはロックできず、引っ張られると抜ける場合があります。
- vMix モードでは起動時に有線LAN側を既定とし、`Settings → Link Mode` で `LAN` と `USB` を切り替えられます（保存後に自動で再起動します）。
- 接続方法が `USB` のとき、LAN 用の vMix IP 画面は保存済みの値の確認のみで、ここからは編集できません。有線LANに戻してから編集してください。

#### LAN の通信速度（100BASE-TXまで）

本機のLANポートは 100BASE-TX（100Mbps）までの対応です。vMix / ATEM の制御は通信量が少ないため、100Mbps でも実用上は問題ありません。

10GBASE-T（10G）や 2.5GBASE-T（2.5G）に対応したルーター・スイッチのポートに直接接続すると、速度の自動調整（オートネゴシエーション）が成立せずリンクしない、または接続が不安定になることがあります。次のいずれかの方法で接続してください。

- 1000BASE-T（1Gbps）以下のポートに接続する
- スイッチ側のポート速度を 100Mbps 固定（オートネゴシエーション無効）に設定する
- 100BASE-TX 対応のスイッチングハブを経由して接続する

<a id="section-3-2"></a>

### 3.2 動作モード（vMix / ATEM）

SW-01 は 1 つのファームウェアで vMix 用と ATEM 用の両方の画面・操作を持ち、起動時に選ばれたどちらか一方だけを動かします。vMix と ATEM を同時に操作はできません。

| モード | 制御対象 | 接続方法 | 主な用途 |
| :--- | :--- | :--- | :--- |
| vMix モード | vMix | 有線LAN または USB | vMix の Cut / Auto / Stinger / Overlay / Transition 操作 |
| ATEM モード | Blackmagic ATEM | 有線LAN のみ（USB は給電のみ） | 対象 M/E の Cut / Auto、入力 1～8 の Preview / Program 切り替え |

- モードはメインメニューの `[Cut]` 行から切り替えます。確認画面で `Auto` を **1 秒長押し**すると保存して再起動します（[4.7](#section-4-7)）。
- 選んだモードは本体に保存され、次回起動時も同じモードで立ち上がります。
- ATEM 設定がまだ保存されていない本体（新品時など）は、ATEM モードで起動します。vMix で使用する場合は vMix モードへ切り替えてください。
- vMix のトランジション設定と ATEM の設定（Target ME、C Keys）は別々に保存されます。モードを切り替えても失われません。
- 接続先 IP は vMix / ATEM で共通の保存値です。モードを切り替えたときは、ATEM の IP を LAN メニューで確認してください（[4.4.7](#section-4-4-7)）。

---

<a id="section-4"></a>

## 4. 使用方法

<a id="section-4-1"></a>

### 4.1 接続方法

<a id="section-4-1-1"></a>

#### 4.1.1 接続方法(vMix・USBモード)

PCと本機の「データ通信 & 給電用」USBポート（LANポートから2番目）を、データ転送対応のUSBケーブルで接続してください。  
イーサネットアダプターとして認識され、PC側のIPに `172.31.x.2`、本機に `172.31.x.1` が設定されます（サブネットの第3オクテット `x` は設定で変更可能です）。  
複数台を同一PCに接続する場合はIPの重複を避けるため、設定画面で第3オクテット（`x`）を変更してください。

<a id="section-4-1-2"></a>

#### 4.1.2 接続方法(vMix・LANモード)

本機にLANケーブルを接続してください（PoE非対応環境ではUSBでも給電してください）。DHCP対応環境の場合、自動的にIPが設定されます。  
本機のLANは 100BASE-TX までの対応です。10GBASE-T / 2.5GBASE-T のポートに直接接続するとリンクしないことがあるため、[3.1](#section-3-1) の注意を確認してください。  
設定画面からvMixのIPを設定し、接続してください。  
DHCPの取得中はメイン画面のIP行が `IP (DHCP...): ---.---.---.---`（黄色）で表示されます。DHCPサーバが無い環境では、約30秒待ったあと自動的に `192.168.1.100/24`（ゲートウェイ `192.168.1.1`）にフォールバックし、画面には `IP (DHCP failed): 192.168.1.100`（赤色）と表示されます。起動自体は待たされません。DHCPの再試行は起動時のみ行われるため、後からケーブルやルーターを繋いだ場合は本体を再起動してください。  
vMix用PCと同じサブネットで使いたい場合は、`Settings → LAN → 3: Static IP` で固定IPを設定してください。  
詳しくは[4.4.2 LAN 配下（vMix モード）](#section-4-4-2) をご確認ください。

<a id="section-4-1-3"></a>

#### 4.1.3 接続方法(ATEMモード)

ATEM と同じネットワークへLANケーブルで接続してください（PoE非対応環境ではUSBでも給電してください）。本機のLANポートは 100BASE-TX までの対応です（[3.1](#section-3-1)）。  
ATEM モードは有線LAN専用です。USB は給電のみとなり、PC にはネットワークアダプターやストレージとして認識されません。

1. ATEM 本体の IP アドレスを確認します（ATEM Software Control などで確認できます）。
2. 本機の `Settings → LAN → 1: ATEM IP` で、接続先の ATEM IP を設定します。
3. 本機の LAN 側 IP は、通常は DHCP で自動取得されます。固定IPにする場合は `Settings → LAN → 2: IP` で `Static` を選び、`3: Static IP` で値を設定します。
4. 接続できると、メイン画面の `Status` が `ready` になります。

ATEM IP の初期値は `192.168.1.10` です。  
vMix モードから切り替えた場合、vMix モードで設定していた接続先 IP がそのまま ATEM IP として使われます。ATEM に接続する前に、必ず LAN メニューで ATEM IP を確認してください。  
DHCP サーバが無い環境では、約 30 秒後に本機の IP が `192.168.1.100/24` に自動で設定され、画面には `IP (DHCP failed): 192.168.1.100`（赤色）と表示されます。ATEM の初期値 `192.168.1.10` と同じサブネットなので、そのまま接続できます。別のサブネットで運用する場合は `Settings → LAN → 3: Static IP` で固定 IP を設定してください。

<a id="section-4-2"></a>

### 4.2 メイン画面の表示内容

<a id="section-4-2-1"></a>

#### 4.2.1 vMixモード

電源投入後、通常は Status 画面が表示されます。

| 表示項目 | 内容 | 補足 |
| :--- | :--- | :--- |
| PRV / PGM | プレビュー・プログラムの入力番号 | 画面上部に大きく表示されます。選択Mixが使えないときは `N/A`、未取得時は `-` |
| Mix | `Main` または `Mix 2`～`Mix 16` | 操作対象のMix。選択したMixがvMix上に存在しない場合は赤字で `no such mix` が添えられます |
| Status | `connected` / `disconnected` | vMixとの接続状態（接続時は緑、切断時は赤） |
| Controller IP | 本機のIPv4 | DHCP取得中は黄字で `IP (DHCP...): ---.---.---.---`、DHCP失敗（固定IPへフォールバック）時は赤字で `IP (DHCP failed): 192.168.1.100` と表示されます |
| vMix IP | 接続先vMixのIP | 設定値 |
| UP | 起動からの経過時間 | フッター右端に `UP 12m`、`UP 1h02m` のように分単位で表示されます |

Status 画面での操作:

- Cut、Auto、Custom 1～4 は vMix へコマンドを送ります。
  - Custom 1~4 の動作は、[4.4.5 Transition Settings](#section-4-4-5) をご確認ください。
  - ShiftとCustomを同時押しすると、Stinger／Overlay の5～8番など、Shift対応の割り当てになります。
- Menu でメインメニューに入れます。
- Back はメニューから戻るときや、オーバーレイを閉じるときに使います。

<a id="section-4-2-2"></a>

#### 4.2.2 ATEMモード

電源投入後、ATEM の状態画面が表示されます。画面左上のタイトルは `ATEM` です。

| 表示項目 | 内容 | 補足 |
| :--- | :--- | :--- |
| Status | `ready` / `connecting` / `disconnected` | `ready` は緑、`connecting` は黄、`disconnected` は赤で表示されます（起動直後の初期化中は `starting`） |
| Controller IP | 本機のIPv4 | DHCP取得中は黄字で `IP (DHCP...): ---.---.---.---`、DHCP失敗（固定IPへフォールバック）時は赤字で `IP (DHCP failed): 192.168.1.100` と表示されます |
| ATEM IP | 接続先ATEMのIP | 設定値 |
| Next | 次に実行されるトランジション | `Next: Mix 25f` のように種別とレート（フレーム）を表示します。未取得時は `Next: ---` |
| TARGET ME | 操作対象のM/E | `ME 1 / 2` のように、選択中のM/EとATEMが持つM/E数を大きく表示します。M/E数が未取得のときは `ME 1` のみ表示されます |
| PRV / PGM | プレビュー・プログラムの入力番号 | 選択中のM/Eの現在入力番号（左がPRV、右がPGM）。未取得時は `---` |
| UP | 起動からの経過時間 | フッター右端に `UP 12m`、`UP 1h02m` のように分単位で表示されます |

Status画面での操作:

- Custom 1～4 は、選択中のM/Eに対して入力 1～4（Shift併用時は設定により入力 5～8）のPreviewまたはProgram切り替えを送ります。`Status` が `ready` のときだけ動作します。
  - 押下時の送り先（`PRV` / `PGM`）と Shift 併用時の動作は `Settings → [3] C Keys` で変更できます（[4.6](#section-4-6)）。
- Cut は選択中のM/EでCut、Auto は選択中のM/EでAutoトランジションを実行します。
- Menu でメインメニューに入れます。Back はメニューから戻るときに使います。
- トランジションの種別と時間はATEM側の設定が使われます。本機からは変更できません。画面の `Next` はATEMから取得した次回トランジションの表示です。

Menuボタンでメインメニューが開きます。

<a id="section-4-3"></a>

### 4.3 メニュー内のボタン対応（共通）

メニューや設定画面では、画面下のヒントに合わせて次のように割り当てられます。値の増減（Custom 3/4）は押し続けると連続して変化します。また、編集画面や確認画面では操作対象のボタンのLEDが水色に点灯します。

| 物理ボタン | おおよその意味 |
| :--- | :--- |
| Custom 1 | Input1（選択1、カーソル上、オクテット左移動など） |
| Custom 2 | Input2（選択2、カーソル下、オクテット右移動など） |
| Custom 3 | Input3（選択3、値を減らす、切り替えなど。長押しで連続変化） |
| Custom 4 | Input4（選択4、値を増やす、次の選択など。長押しで連続変化） |
| Auto | 確定・適用・Yes など（再起動・初期化・モード切替の確認画面では **1秒長押し**で確定） |
| Cut | 5行目の項目を選ぶ（メインメニューの `[Cut] Switch to ...`） |

<a id="section-4-4"></a>

### 4.4 メニュー階層

以下のツリーは、vMix モードを基準にしています。ATEM モードのメニューは [4.4.7](#section-4-4-7) を参照してください。

<a id="section-4-4-1"></a>

#### 4.4.1 メインメニュー

| 行 | 選択 | 遷移先 |
| :--- | :--- | :--- |
| [1] | Settings | Settings → System（システム設定の入口） |
| [2] | Help (URL) | マニュアルURLとQR |
| [3] | License | 利用しているオープンソースソフトウェアのライセンス抜粋 |
| [4] | Reboot | 再起動の確認（`Auto` 1秒長押しで実行） |
| [Cut] | Switch to ATEM | モード切替の確認画面。`Auto` を1秒長押しすると ATEM モードに切り替わり、再起動します |

Settings（System）の入口は次のとおりです。

- `[1] LAN`: LAN 側の設定
- `[2] USB`: USB 側の設定
- `[3] Link Mode`: 接続方法（LAN / USB）の切替
- `[4] Transition Settings`: vMix トランジション設定

<a id="section-4-4-2"></a>

#### 4.4.2 LAN 配下（vMix モード）

vMix モードの LAN メニュー

- 1: vMix IP → LAN 経由の vMix IP 編集（接続がLANのときはオクテット編集と Auto で保存・再接続）
- 2: IP: DHCP または Static → LAN IP モードの切替と適用。DHCP待機中は `2: IP: DHCP (waiting)`、DHCP失敗時は `2: IP: DHCP (failed)` と表示されます
- 3: Static IP → 固定IPの編集と Auto で適用

ATEM モードでは 1 行目が `1: ATEM IP` に変わります（[4.4.7](#section-4-4-7) 参照）。

<a id="section-4-4-3"></a>

#### 4.4.3 USB 配下

USB メニュー

- 1: vMix IP → USBテザー時のPC側アドレスを表示（読み取り専用）
- 2: USB DHCP → `172.31.x.0/30` の x を変更。`Auto:save+reboot`で保存し再起動

<a id="section-4-4-4"></a>

#### 4.4.4 Link Mode

LAN と USB を選択し、`Auto+reboot`で保存して再起動。Backでキャンセル。

<a id="section-4-4-5"></a>

#### 4.4.5 Transition Settings

Settings / Transition Settingsで設定可能な項目の一覧です。変更した内容は Back で一覧を閉じたときにまとめて保存されます。

| 行 | 項目 | 内容 |
| :--- | :--- | :--- | 
| 0 | Mix | Main または Mix 2～16
| 1 | Cut mode | `Cut`/`CutDirect`の選択
| 2 | Cut: when | Cutを実行するタイミングです。Press(押下時) / Release(リリース時) |
| 3 | Auto: when | 同上 | 
| 4 | Custom 1-4: when | 同上 | 
| 5 | Custom button function | `Stinger`/`Overlay`/`Transition Buttons`の選択。Main Mixのみ対応 | 
| 6 | Auto type | Auto ボタン用のトランジション種別 |
| 7 | Auto type (Shift) | Shift+Auto 用 |
| 8 | Auto duration | Auto Transitionの時間（10ms単位。Autoで拡大編集画面を開けます）|
| 9 | Auto duration (Shift) | Shift 側の時間（同上） | 
| 10 | Factory reset | 初期値に戻す（確認画面で `Auto` 1秒長押しで実行） | 

Autoで選べるトランジション名の例: `Fade`, `Merge`, `Zoom`, `Wipe`, `Slide`, `Fly`, `CrossZoom`, `FlyRotate`, `Cube`, `CubeZoom`, `VerticalWipe`, `VerticalSlide`, `WipeReverse`, `SlideReverse`, `VerticalWipeReverse`, `VerticalSlideReverse`, `BarnDoor`, `RollerDoor`, `AlphaFade`

<a id="section-4-4-6"></a>

#### 4.4.6 Help / License

Help はマニュアルURLとQRコードを表示します。  
License は主要なOSS名とライセンス種別を抜粋して表示します（Custom 1～4 でページスクロール）。

<a id="section-4-4-7"></a>

#### 4.4.7 ATEM モードのメニュー

ATEM モードのメニューは次のとおりです。項目の選択は Custom 1～4、5行目は Cut、確定は Auto です。

メインメニュー

| 行 | 選択 | 内容 |
| :--- | :--- | :--- |
| [1] | Settings | ATEM の設定メニュー |
| [2] | Developer | ビルド情報。Auto でライセンス一覧を開きます |
| [3] | License | 利用しているオープンソースソフトウェアのライセンス一覧（Custom 1～4 でページスクロール） |
| [4] | Reboot | 再起動の確認（`Auto` 1秒長押しで実行） |
| [Cut] | Switch to vMix | モード切替の確認画面。`Auto` を1秒長押しすると vMix モードに切り替わり、再起動します |

Settings

- `[1] LAN` → LAN メニュー
  - `1: ATEM IP` → 接続先 ATEM IP の編集。Custom 1/2 で桁を移動、Custom 3/4 で値を変更、Auto で保存して再接続します。
  - `2: IP: DHCP / Static` → LAN 側 IP の切替。Custom 1 で DHCP／Static を切り替え、Custom 2 で適用します（適用すると再起動します）。DHCP待機中は `(waiting)`、失敗時は `(failed)` が添えられます。
  - `3: Static IP` → 固定IPの編集。Custom 1/2 で桁を移動、Custom 3/4 で値を変更、Auto で適用して再起動します。
- `[2] Target ME` → 操作対象の M/E を選択。Custom 3/4 で変更し、Auto で保存します。ATEM から M/E 数が取得できている場合は、その範囲内でのみ選択できます。
- `[3] C Keys` → Custom 1～4 の押下動作（`Press`）と Shift 併用時の動作（`Shift`）を設定します。Custom 1/2 で `Press`（`PRV` / `PGM`）、Custom 3/4 で `Shift`（`Follow` / `PGM 1-4` / `PRV 1-4` / `PRV 5-8` / `PGM 5-8`）を切り替え、Auto で保存します（Back で破棄）。
- `[4] Restart` → 再起動の確認（`Auto` 1秒長押しで実行）

ATEM モードには USB メニュー、vMix IP、Link Mode、Transition Settings はありません。LAN IP（`2: IP` / `3: Static IP`）の適用とモード切替では本体が再起動します。**ATEM IP、Target ME、C Keys の変更では再起動しません**（ATEM IP 変更時は ATEM とのセッションを張り直します）。

<a id="section-4-5"></a>

### 4.5 設定項目と vMix 側の対応

| 項目 | 設定内容 | 備考 | 機能説明 |
| :--- | :--- | :--- | :--- |
| 対象Mix | Main Mix, Mix 2～16 | デフォルトは Main Mixを使用。 | Main以外の場合に一部の動作が変更 |
| Cut動作 | `Cut`, `CutDirect` | Main Mix のみ。Mix 2～16 は `Cut` 固定 | `Cut`はPreviewとProgramを入れ替え。`CutDirect`ではProgramのみ変更 |
| Auto | トランジション種別・継続時間 | 通常とShiftで別々に設定可能 | 
| Custom button function| カスタムボタンの動作内容 | `Stinger`で`Stinger1~8`, `Overlay`で`OverlayInput1~8`, `Transition buttons`で`Transition1~4`(Shift非対応)を起動。`Overlay`,`Transition buttons`はMix2~16指定時は使用不可能。| Transition1~4の際はvMixのUI上のトランジションボタンを起動 | 

Mixによる制約や各Functionの詳細は、vMix公式の[Shortcut Function Reference](https://www.vmix.com/help29/ShortcutFunctionReference.html)を参照してください。

<a id="section-4-6"></a>

### 4.6 ATEM モードの操作対応

ATEM モードで本機のボタンが行う操作は次のとおりです。操作対象は `Settings → [2] Target ME` で選んだ M/E です。

| 本機の操作 | ATEM 側の動作 | 備考 |
| :--- | :--- | :--- |
| Custom 1～4 | 対象M/Eの入力 1～4 を `Press` 設定のバス（既定は Preview）へ変更 | `Status` が `ready` のときのみ動作 |
| Shift + Custom 1～4 | `Shift` 設定に応じたバス・入力（1～4 または 5～8）へ変更 | `Status` が `ready` のときのみ動作 |
| Cut | 対象M/EのCut | `Status` が `ready` のときのみ動作 |
| Auto | 対象M/EのAutoトランジション | 種別・時間はATEM側の設定が使われます |
| Menu | メインメニューを開く | |
| Back | メニューから戻る | |

#### Custom 1～4 の割り当て（`Settings → [3] C Keys`）

Custom 1～4 は、通常押下時の送り先（`1/2 Press`）と Shift を押しながら操作したときの動作（`3/4 Shift`）を別々に設定できます。初期値は `Press = PRV`、`Shift = Follow` です。

- **`1/2 Press`（通常押下時）**
  - `PRV`（初期値）: 入力 1～4 を Preview バスで選択します。
  - `PGM`: 入力 1～4 を Program バスへ直接切り替えます（ハードカット。Preview バスは変化しません）。
- **`3/4 Shift`（Shift + Custom 1～4）**
  - `Follow`（初期値）: 通常押下と同じ動作になります（Shift による変化なし）。
  - `PGM 1-4`: 入力 1～4 を Program バスへ直接切り替えます（`Press = PRV` と組み合わせると、通常押下で Preview 選択、Shift 併用で直接 Program 切替になります）。
  - `PRV 1-4`: 入力 1～4 を Preview バスで選択します（`Press = PGM` と組み合わせると、通常押下で直接 Program 切替、Shift 併用で Preview 選択になります）。
  - `PRV 5-8`: 入力 5～8 を Preview バスで選択します（Custom 1→入力5、Custom 2→入力6、Custom 3→入力7、Custom 4→入力8）。
  - `PGM 5-8`: 入力 5～8 を Program バスへ直接切り替えます。

- vMix モードの `Cut mode`、`Cut: when`、`Auto duration`、`Custom button function` は、ATEM モードには適用されません。
- ATEM のトランジション種別・時間・Stinger などは、ATEM 本体または ATEM Software Control で設定してください。
- 画面の `Next` は、ATEM から取得した次回トランジションの種別とレートです。

<a id="section-4-7"></a>

### 4.7 モードの切り替え（vMix / ATEM）

モードはメインメニューの `[Cut]` 行から切り替えます。確認画面で `Auto` を **1 秒長押し**すると本体が再起動し、選んだモードの画面になります（単押しでは切り替わりません）。

| 現在のモード | メインメニューの操作 | 確認画面 | 切替後 |
| :--- | :--- | :--- | :--- |
| vMix | `[Cut] Switch to ATEM` | `Switch to ATEM?` → `Auto: hold 1s = Yes` / `Back: No` | ATEM モードで再起動 |
| ATEM | `[Cut] Switch to vMix` | `Switch to vMix?` → `Auto: hold 1s = Yes` / `Back: No` | vMix モードで再起動 |

- 切り替え中は、現在のモードの接続（vMix または ATEM）が切れます。本番中はモードを切り替えないでください。
- vMix モードの設定（Transition Settings など）と ATEM モードの設定（Target ME、C Keys）は、それぞれ保存されたまま残ります。
- 接続先 IP は vMix / ATEM で共通です。ATEM モードへ切り替えたあとは、`Settings → LAN → ATEM IP` を確認してください。
- モードは本体に保存されるため、次回起動時も同じモードで立ち上がります。

<a id="section-4-8"></a>

### 4.8 キー LED

ボタンの裏には WS2812 LED が 9 個入っています。

| モード | キー | 点灯 |
| :--- | :--- | :--- |
| vMix | すべて | 押している間だけ白く点灯。離すと消灯します |
| ATEM | MENU / BACK / CUT / AUTO | 常時白く点灯します |
| ATEM | SHIFT | 常時白く点灯し、押している間だけ明るい白に変わります |
| ATEM | Custom 1〜4 | 選択中の M/E で PGM の入力 = 赤、PRV の入力 = 緑。どちらでもなければ白 |
| 共通（メニュー内） | 操作対象のキー | 値の編集画面では Custom 1〜4 のうち操作対象のキーが水色、確認画面では Auto が水色に点灯します |

- ATEM の PGM / PRV の色は、`Settings → [2] Target ME` で選んだ M/E に追従します（PGM と PRV が同じ入力のときは赤が優先されます）。
- `Settings → [3] C Keys` で Shift 側を `PRV 5-8` または `PGM 5-8` に設定している場合、**Shift を押している間だけ** Custom 1〜4 の LED は入力 5〜8 のタリー（赤／緑）を表示し、離すと入力 1〜4 に戻ります。
- ATEM に接続していないときは、Custom 1〜4 も白く点灯します。
- ボタンの物理的な並びと LED のデイジーチェーン順は異なります。

---

<a id="section-5"></a>

## 5. 免責事項

本機は将来的な製品化に向けたデータ収集を目的とした評価試験機です。  
本機を使用したことによる本番配信の停止、vMix や ATEM のフリーズ、接続PCの故障、その他一切の二次的損害について、開発者は責任を負いかねます。  
重要な現場で使用される際は、必ず事前の検証とバックアップ体制の確保をお願いいたします。

**本機の分解、解析、および内蔵ソフトウェアの抽出・転用、転売・譲渡を固く禁止します。**

---

<a id="section-6"></a>

## 6. ライセンス表示について

本機のソフトウェアは、多数のオープンソースソフトウェアを利用して構築されています。MITまたはApache 2.0等のライセンスに基づき、著作権表示を条件に利用を許可されています。  
画面上の License に主要名の抜粋が表示されます。詳細な一覧やライセンス全文が必要な場合は、下記の連絡先までご請求ください。

---

<a id="section-7"></a>

## 7. よくある質問

- Q1. vMix以外のソフトウェアには対応していますか？  
  A1. vMix と Blackmagic ATEM に対応しています。その他のソフトウェア・機器には対応していません。

- Q2. vMixに接続ができません。  
  A2. USBモードの場合、「データ通信 & 給電用」ポート（LANポートから2番目）に接続されており、ネットワークアダプターとして認識されているかご確認ください（LANポートのすぐ隣のUSBポートは給電専用です）。LANモードの場合は Status 画面の vMix IP が正しいか、また本機の IP 行が `IP (DHCP failed)` になっていないかを確認してください。

- Q3. Mix 2~16で Cut や Custom の種別が変えられません。  
  A3. Main Mix以外では一部の設定が変更できないようロックを実施しています。

- Q4. ATEM に接続ができません。  
  A4. LANケーブルが ATEM と同じネットワークに接続されていること、`Settings → LAN → 1: ATEM IP` が ATEM 本体の IP と一致していること、メイン画面の `Status` が `ready` になることを確認してください。また、DHCP が無い環境で ATEM を初期値（`192.168.1.10`）以外のサブネットで運用している場合は、`Settings → LAN → 3: Static IP` で本機を同じサブネットの固定 IP に設定してください。

- Q5. ATEM モードで PC から USB 機器として見えません。  
  A5. ATEM モードの USB は給電のみです。ネットワークアダプターやストレージとしては認識されません。ATEM とは LAN ケーブルで接続してください。

- Q6. vMix と ATEM を同時に操作できますか？  
  A6. できません。本機は vMix モードと ATEM モードのどちらか一方で動作します。モードを切り替えると再起動します。

- Q7. モードを切り替えると設定は消えますか？  
  A7. vMix のトランジション設定と ATEM の設定（Target ME、C Keys）は、それぞれ保存されたまま残ります。接続先 IP は vMix / ATEM で共通のため、ATEM モードでは LAN メニューで ATEM IP を確認してください。

- Q8. ATEM モードで Cut / Auto の種別や時間を変えられますか？  
  A8. 本機からは変更できません。ATEM 本体または ATEM Software Control で設定してください。本機は次回トランジションの種別とレートを表示します。

- Q9. 10G / 2.5G 対応のスイッチに繋いでもリンクしません。  
  A9. 1000BASE-T 以下のポートに接続するか、スイッチ側のポート速度を 100Mbps 固定にしてください。原因と対処は [3.1](#section-3-1) にまとめています。

- Q10. 付属以外のUSB-Cケーブルを使えますか？  
  A10. 給電・通信としては使えますが、ロック機構が使えません。ケーブルが引っ張られると抜けて本体が停止するため、付属ケーブルを推奨します（[3.1](#section-3-1)）。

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
