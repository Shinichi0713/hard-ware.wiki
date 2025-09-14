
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


