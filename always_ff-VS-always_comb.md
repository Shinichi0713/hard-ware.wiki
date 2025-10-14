<html>
<body>
<!--StartFragment--><html><head></head><body><p>
SystemVerilog で <code inline="">always_ff</code> と <code inline="">always_comb</code> が「わざわざ分かれて導入された理由」は、<br>
<strong>従来の Verilog におけるバグ・曖昧さ・誤解を防ぐため</strong> です。</p>
<p>以下のように、<strong>設計者・ツール・合成結果</strong>のすべてに関係する重要な理由があります。</p>
<hr>
<h2>🧩 1. 背景：Verilog時代の問題点</h2>
<p>Verilog（SystemVerilog以前）では、<br>
回路の種類（組み合わせ or 順序）に関わらず、次のように書いていました：</p>
<pre><code class="language-verilog">always @(posedge clk)  // 順序回路
    q &lt;= d;

always @(*)           // 組み合わせ回路
    y = a &amp; b;
</code></pre>
<p>この書き方でも動くのですが、<strong>大きな落とし穴</strong>がありました。</p>
<hr>
<h3>⚠️ 問題1：感度リストの漏れによるバグ</h3>
<p>Verilog初期では <code inline="">@(*)</code> が使えず、<br>
手動で「感度リスト」を書く必要がありました。</p>
<pre><code class="language-verilog">always @(a or b)  // ←ここに抜けがあるとバグ！
    y = a &amp; b &amp; c; // c が変わっても更新されない
</code></pre>
<p>感度リストに <code inline="">c</code> を書き忘れると、<br>
<strong>シミュレーションでは動かないのに、合成では正しくゲート化される</strong> という<br>
「シミュレーション・合成不一致バグ」が頻発しました。</p>
<hr>
<h3>⚠️ 問題2：同じ <code inline="">always</code> 構文で順序・組み合わせの区別が曖昧</h3>
<p>次のようなコードは一見正しく見えますが、<br>
<strong>合成ツールによっては違う回路になる可能性</strong>がありました。</p>
<pre><code class="language-verilog">always @(posedge clk)
    q = d;  // ブロッキング代入 → 意図しない動作！

always @(*)
    y &lt;= a + b;  // ノンブロッキング代入 → 合成ツールが警告
</code></pre>
<p>つまり：</p>
<ul>
<li>
<p>「順序回路にしたいのか組み合わせ回路にしたいのか」<br>
が曖昧で、ツール側が判断する必要がありました。</p>
</li>
<li>
<p>その結果、<strong>意図しないレジスタやラッチが生成</strong>される事故が多発しました。</p>
</li>
</ul>
<hr>
<h2>✅ 2. SystemVerilogでの解決策</h2>
<p>SystemVerilogでは、この曖昧さを完全に排除するために<br>
<strong>「回路の種類ごとに専用構文」を導入</strong>しました👇</p>

用途 | SystemVerilog構文 | 意味
-- | -- | --
組み合わせ回路 | always_comb | 全入力を自動感知、ラッチ生成禁止
順序回路（FF） | always_ff @(posedge clk) | クロック同期レジスタ専用
ラッチ回路 | always_latch | レベル感知ラッチ専用


<hr>
</body></html><!--EndFragment-->
</body>
</html>