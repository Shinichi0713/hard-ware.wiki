<html>
<body>
<!--StartFragment--><html><head></head><body>
<p>結論から言うと：</p>
<blockquote>
<p>✅ <strong>Markdown単体では <code inline="">.mp4</code> 動画を直接埋め込むことはできません。</strong><br>
ただし、<strong>HTMLタグを併用すれば可能</strong>です。</p>
</blockquote>
<hr>
<h2>✅ 方法①：HTMLタグを使う（最も一般的）</h2>
<p>MarkdownはHTMLをそのまま埋め込めるため、次のように書けば動画を表示できます👇</p>
<pre><code class="language-markdown">&lt;video controls width="600"&gt;
  &lt;source src="video.mp4" type="video/mp4"&gt;
  Your browser does not support the video tag.
&lt;/video&gt;
</code></pre>
<h3>💡補足</h3>
<ul>
<li>
<p><code inline="">controls</code> は再生ボタンなどを表示する属性です。</p>
</li>
<li>
<p><code inline="">width</code> は動画の幅（px）。</p>
</li>
<li>
<p><code inline="">src="video.mp4"</code> の部分にローカルパスやURLを指定できます。</p>
</li>
<li>
<p>GitHubや一部のMarkdownビューアでは、セキュリティ制限で動画が再生されないことがあります。</p>
</li>
</ul>
<hr>
<h2>✅ 方法②：YouTubeなどの外部リンクを埋め込む</h2>
<p>動画ファイルを直接置けない場合は、YouTubeなどのURLを使う方法もあります。</p>
<pre><code class="language-markdown">[![Watch the video](https://img.youtube.com/vi/XXXXXXXX/0.jpg)](https://www.youtube.com/watch?v=XXXXXXXX)
</code></pre>
<p>クリックでYouTube動画を開く形式になります。<br>
（<code inline="">XXXXXXXX</code> は動画ID）</p>
<hr>
<h2>✅ 方法③：Jupyter Notebook / Google Colab の場合</h2>
<p>JupyterやColabでは、Pythonコードで動画を表示することも可能です👇</p>
<pre><code class="language-python">from IPython.display import HTML

HTML("""
&lt;video width="600" controls&gt;
  &lt;source src="video.mp4" type="video/mp4"&gt;
&lt;/video&gt;
""")
</code></pre>
<p>または、Google Driveや外部URL経由でも同様に表示できます。</p>
<hr>
<h2>⚠️ 注意点</h2>

環境 | .mp4再生 | 備考
-- | -- | --
VSCode Markdown Preview | ✅ | ローカルパスOK
GitHub README | ❌ | 動画タグ無効化される
GitHub Pages (静的HTML) | ✅ | 動作可能
Jupyter / Colab | ✅ | HTML埋め込み対応

<hr>
</body></html><!--EndFragment-->
</body>
</html>