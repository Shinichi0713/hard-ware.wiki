
上で書いたテキスト（ネットリスト）をそのまま **LTspiceに読み込ませる方法** と、**GUI（回路図エディタ）から組む方法** の2つがあります。

---

## 方法① ネットリストを直接使う場合

1. メモ帳などで上記テキストをコピーして保存

   * ファイル名例: `switching_noise.cir`
   * 拡張子は **.cir** か **.net** にします。
2. LTspiceを起動して、

   * メニュー → **File → Open** からその `.cir` を開く
3. 開くとネットリストが表示されるので、

   * **Simulate → Run** を押す
   * `.tran` が走り、波形ビューアで `sw2` ノードをプロットするとリンギングが見えます。

---

## 方法② GUIで回路図（.ascファイル）として組む場合

1. LTspiceで新規回路図を作成（`File → New Schematic`）
2. 以下の部品を配置

   * **Voltage Source**（電源 Vin, Vgate）
   * **Vswitch**（理想スイッチ）
   * **Inductor**（Lpar）
   * **Capacitor**（Cds）
   * **Resistor**（Rload）
3. 各部品のプロパティを編集

   * Vin → `PULSE(0 12 0 1n 1n 50n 100n)`
   * Vgate → `PULSE(0 5 0 1n 1n 50n 100n)`
   * Vswitch → `SW` にして、モデル名を `SW` に設定
   * スイッチのモデル定義を追加

     * 回路図上で右クリック → **Edit Simulation Cmd** → Spice directive に

       ```
       .model SW VSWITCH (RON=0.05 ROFF=1Meg VON=2 VOFF=0.5)
       ```

       と書いて貼り付ける
4. `.tran` コマンドを追加

   * **Simulate → Edit Simulation Cmd → Transient** に

     * Stop time = `1u`
     * Max step = `0.1n`
   * これで `.tran 0 1u 0 0.1n` が貼り付けられる
5. Run して、`sw2` ノードの波形を見ればOKです。

---

⚡ まとめると：

* 手っ取り早いのは **方法①（.cirファイルとして直接実行）**
* GUIで部品を並べたいなら **方法②**



# Spice directive
LTspice の **Spice directive（スパイス・ディレクティブ）** は、回路図上に **テキスト命令** を直接書き込む機能です。

---

## 🔹 何のための機能？

* SPICE は回路シミュレータで、部品の配置だけではなく **解析条件・モデル定義・パラメータ指定** などをテキストで記述する必要があります。
* LTspice ではそれを GUI でやる代わりに、**「.○○○」で始まる命令（SPICE コマンド）を回路図に直接置ける**ようになっています。

---

## 🔹 主な使い道

### 1. 解析コマンド

シミュレーションの実行条件を指示します。

* `.tran 0 1m` → 過渡解析（0〜1ms）
* `.ac dec 10 1 1Meg` → 周波数応答解析
* `.dc V1 0 5 0.1` → DCスイープ

### 2. モデル定義

素子の特性を定義します。

* `.model D1 D(Is=1n Rs=0.5)` → ダイオードモデル
* `.model SW VSWITCH(Ron=0.05 Roff=1Meg Vt=2 Vh=0.5)` → 電圧制御スイッチモデル

### 3. サブサーキット定義

外部モデルを組み込む場合などに使用。

* ```
  .subckt myopamp in+ in- out VCC VEE
   * 内部回路記述
  .ends myopamp
  ```

### 4. パラメータ設定

変数を使って柔軟に回路条件を変えられる。

* `.param Rval=1k`
* 抵抗の値を `{Rval}` と書くと 1kΩ が適用される

### 5. 初期条件や制御

* `.ic V(node)=5` → あるノードの初期電圧を5Vに設定
* `.options plotwinsize=0` → プロット制御
* `.step param Rval 1k 10k 1k` → パラメータスイープ

---

## 🔹 実際の使い方

1. LTspice で回路図を開く
2. キーボードの **Sキー** を押すか、メニューから **Spice directive** を選択
3. 出てきたボックスに `.tran 0 1m` や `.model SW ...` などを書いて OK
4. 回路図上にテキストが配置されるので、適当な位置に置く
5. 実行すればシミュレーションに反映される

---

## ✅ まとめ

* **Spice directive は LTspice に「解析条件・部品モデル・パラメータ」を指示するための機能**
* 部品の配置だけでは表現できないシミュレーション条件を、テキストで追加できる
* `.tran`, `.ac`, `.dc`, `.model`, `.param`, `.step` などがよく使われる


