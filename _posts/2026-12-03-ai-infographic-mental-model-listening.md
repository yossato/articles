---
layout: default
title: "AIでメンタルモデルを作る：SVGインフォグラフィックと読み上げで、未知の分野を耳から理解する"
date: 2026-12-03
description: "全く知らない分野の全体像をつかむのが、AIのおかげで手軽になった。AIにSVGのインフォグラフィックと番号ごとの解説文を作ってもらい、読み上げで耳から聞く方法を紹介する。"
---

2026/12/03

---

## はじめに：「知っている」とは、全体像がわかっていること

何かを知っている状態とは、その分野の**メンタルモデル**がある状態だと思う。メンタルモデルとは、全体の概要を見通せている知識のことだ。

たとえばサッカーなら、こんな理解である。

> 2つのチームが対決する球技で、1チームは11人。キーパーだけは手を使えるが、他の選手は手を使えず、足でボールを蹴る。相手のゴールにボールを入れて、点を取り合うゲームである。

細かいルールやオフサイドの判定までは抜けていてもいい。**ざっくりとでも全体像がわかっていれば、メンタルモデルがある**と言えると思う。

AIが発達したことで、**全く知らない分野のメンタルモデルを作るのが、とても手軽になった**。その方法を紹介する。

## 方法：インフォグラフィックと「耳で聞く文章」を作ってもらう

AIエージェントに、次の2つを作ってもらう。

1. メンタルモデルを作るための**インフォグラフィック**
2. インフォグラフィックの番号ごとの、**連続した段落の日本語の文章**

そして、その文章をブラウザーなどの読み上げ機能で**耳から聞く**。

### インフォグラフィックの頼み方

プロンプトでこう頼むだけだ。

> ○○について、初心者でも理解できるように、メンタルモデルを構築するためのインフォグラフィックを作ってください。

### ポイント：SVG画像で作ってもらう

画像生成モデルでも作れるが、今はまだ内容が浅くなりがちで、日本語の文字が崩れることもある。しかも後から直しにくい。

そこで**SVG画像**で作ってもらう。SVGはテキストベースの画像なので、**あとから自然言語で頼むだけで簡単に修正できる**。

### 番号ごとの解説文を作ってもらう

インフォグラフィックに**番号を振ってもらい**、各番号の解説を、**続けて聞いて意味が通る段落の文章**にしてもらう。あとは読み上げ機能で聞きながら、インフォグラフィックを眺めればよい。

## 実例：「メンタルモデル」のメンタルモデルを作ってみた

少しメタな話だが、この方法で「メンタルモデル」そのものについてのインフォグラフィックを作ってみた。右側の「▶ 再生」ボタンを押すと、ブラウザーの読み上げ機能が解説文を読み上げる。読んでいる段落に合わせて、左の画像も該当する番号の場所まで自動でスクロールする。目で図を眺めながら、耳で解説を聞いてみてほしい。

<style>
.mm-wrap{display:flex;gap:16px;align-items:flex-start;margin:1.5em 0}
.mm-img{flex:1 1 55%;height:80vh;overflow-y:auto;border:1px solid #ddd;border-radius:8px;background:#FAF7F0}
main .mm-img img{max-width:100%;width:100%;margin:0}
.mm-side{flex:1 1 45%;height:80vh;display:flex;flex-direction:column;border:1px solid #ddd;border-radius:8px;overflow:hidden}
.mm-ctrl{padding:10px;background:#1F2A44;color:#fff;display:flex;flex-wrap:wrap;gap:8px;align-items:center}
.mm-ctrl button{font-size:1em;padding:6px 14px;border:none;border-radius:6px;background:#F2B84B;color:#1F2A44;font-weight:700;cursor:pointer}
.mm-ctrl button.sub{background:#D6DCE8}
.mm-ctrl select{font-size:.95em}
.mm-msg{width:100%;font-size:.85em;color:#F2B84B}
.mm-text{position:relative;overflow-y:auto;padding:4px 14px;font-size:.95em;line-height:1.8}
.mm-text p{padding:6px 8px;border-radius:6px;cursor:pointer;margin:.6em 0}
.mm-text p:hover{background:#f3f3f3}
.mm-text p.on{background:#FFF1E6;outline:2px solid #E07A3F}
@media (max-width:760px){.mm-wrap{flex-direction:column}.mm-img,.mm-side{width:100%;flex:none;height:60vh}}
</style>

<div class="mm-wrap">
<div class="mm-img" id="mm-img"><img src="{{ '/assets/images/mental-model-infographic.svg' | relative_url }}" alt="メンタルモデルのインフォグラフィック"></div>
<div class="mm-side">
<div class="mm-ctrl">
<button id="mm-play" type="button">▶ 再生</button>
<button id="mm-stop" class="sub" type="button">■ 停止</button>
<label>速度 <select id="mm-rate"><option value="1">1.0倍</option><option value="1.25">1.25倍</option><option value="1.5">1.5倍</option><option value="1.75">1.75倍</option><option value="2">2.0倍</option></select></label>
<div class="mm-msg" id="mm-msg">段落をタップすると、そこから読み上げます。</div>
</div>
<div class="mm-text" id="mm-text">
<p data-y="0">メンタルモデルとは、頭の中にある「世界の小さな模型」のことです。人はこの模型を頭の中で動かすことで、物事を説明したり、次に起きることを予測したり、どうするかを判断したりしています。</p>
<p data-y="270">まず、この言葉がいつ、誰によって生まれたのかについてです。前史としては、1896年ごろに哲学者のチャールズ・サンダース・パースが、推論とは頭の中の図を操作することだと考えていました。メンタルモデルという考え方の生みの親とされるのは、イギリスの心理学者ケネス・クレイクです。クレイクは1943年の著書『説明の本質』の中で、人は頭の中に現実を小さくした模型を持っていて、実際に行動する前にその模型の上で先を試している、と提唱しました。その後、1983年に心理学者のフィリップ・ジョンソン＝レアードが同名の著書『メンタルモデル』を出し、人がどう推論するかを説明する理論として確立させました。同じ1983年には、デドラ・ゲントナーとアルバート・スティーブンスが編集した同名の論文集も出ています。こちらは、人が物理現象や機械をどう理解しているかを研究したものです。1988年には、認知科学者のドナルド・ノーマンが『誰のためのデザイン？』でこの考え方を取り上げ、デザインやユーザー体験の世界に広めました。1990年には経営学者のピーター・センゲが『学習する組織』で、組織が学ぶための五つの柱の一つに位置づけました。さらに1994年、投資家のチャーリー・マンガーが講演で「メンタルモデルの格子」という考え方を語り、より良く考えるための思考法として一般の人にも広まりました。</p>
<p data-y="1040">次に、どの分野の言葉なのかについてです。出発点は心理学、特に認知心理学と認知科学です。そこから四つの方向に広がりました。一つ目はヒューマン・コンピューター・インタラクションやユーザー体験のデザインです。この分野では、使う人が頭の中で思い描いている仕組みに製品を合わせることが大切にされています。二つ目はシステム思考や経営で、組織が当たり前だと思っている前提を見直すために使われます。三つ目は意思決定や投資で、複数のモデルを組み合わせて判断するために使われます。四つ目は教育や学習科学で、学ぶ人の誤った思い込みを見つけて直すために使われています。</p>
<p data-y="1370">三つ目のテーマは、メンタルモデルが「できた状態」とはどういう状態か、です。それは知識をただ覚えた状態ではなく、頭の中でその知識を動かせる状態です。具体的には五つのことができるようになります。一つ目は、なぜそうなるのかを原因と結果のつながりで説明できること。二つ目は、次に何が起きるかを予測できること。三つ目は、もしこうしたらどうなるか、という実験を頭の中でできること。四つ目は、予想とのずれ、つまり異常にすぐ気づけること。五つ目は、初めての状況にもその理解を当てはめて考えられることです。ただし、メンタルモデルは完全である必要はありません。ノーマンによれば、メンタルモデルはそもそも不完全で、変わりやすく、簡略化されたものです。大切なのは、正確かどうかよりも実際に使えるかどうかです。</p>
<p data-y="1940">四つ目のテーマは、メンタルモデルが作られる過程です。ここでは六つのステップに分けて説明します。第一のステップは、実際に触ったり、見たり、やってみたりして経験し、観察することです。第二のステップは、そこに登場する部品や要素は何かを見分けて、要素に分けることです。第三のステップは、何が何に影響しているのか、原因と結果のつながりを仮定することです。第四のステップは、その仮定をもとに頭の中でモデルを動かして、結果を予測してから実際にやってみることです。第五のステップは、予測と現実を照らし合わせることです。予測が当たればモデルが強まり、外れればモデルを修正します。ずれがあったときは第三のステップに戻り、つながりの仮定を見直します。第六のステップは、くり返し使い込むことで、考えなくても使える型にすることです。この中で一番大切なのは、第三から第五のステップ、つまり仮定して、予測して、確かめて、直すというくり返しです。発達心理学者のジャン・ピアジェは、今あるモデルで物事を理解することを「同化」、モデルそのものを作り替えることを「調節」と呼びました。この二つを何度も行き来することで、モデルの精度は上がっていきます。</p>
<p data-y="2500">五つ目のテーマは、メンタルモデルを作るのにかかる時間です。決まった時間はなく、対象がどれだけ複雑か、そして予測と修正を何回くり返したかによって変わります。目安としては、単純な道具やアプリなら数分から数時間、新しい仕事や業務なら数週間から数か月、ある専門分野で一人前になるには一年から数年、その分野の達人と呼ばれるレベルになるにはおよそ十年以上かかるといわれています。この「十年ルール」は、1973年のハーバート・サイモンとウィリアム・チェイスのチェス研究や、心理学者アンダース・エリクソンの熟達研究から導かれた経験則です。また、1980年にドレイファス兄弟が示した熟達の五段階モデルでは、人は初心者、中級者、一人前、上級者、エキスパートの順に成長していくとされます。初心者のうちは決められたルールに頼って動きますが、段階が上がるにつれて、状況の全体を直感的につかめるようになります。</p>
<p data-y="3000">最後に、メンタルモデルを速く作るためのコツを三つ紹介します。一つ目は、やってみる前に必ず予測を立ててから確かめることです。予測が外れたところこそ、一番の学びになります。二つ目は、人に説明してみることです。うまく説明できないところが、自分のモデルの穴だとわかります。三つ目は、理解したことを図に描いてみること、そして一つのモデルに頼らず複数のモデルを持つことです。</p>
</div>
</div>
</div>

<script>
(function(){
  var ss = window.speechSynthesis;
  var paras = Array.prototype.slice.call(document.querySelectorAll('#mm-text p'));
  var imgBox = document.getElementById('mm-img');
  var textBox = document.getElementById('mm-text');
  var msg = document.getElementById('mm-msg');
  var rateSel = document.getElementById('mm-rate');
  var playBtn = document.getElementById('mm-play');
  var SVG_H = 3220;
  var queue = [], qi = 0, playing = false, paused = false, voice = null, runId = 0;

  if (!ss) { msg.textContent = 'このブラウザーは読み上げに対応していません。'; playBtn.disabled = true; return; }

  function pickVoice(){
    var vs = ss.getVoices().filter(function(v){ return /^ja/i.test(v.lang); });
    voice = vs.find(function(v){ return /Kyoko|Nanami|Google/.test(v.name); }) || vs[0] || null;
  }
  pickVoice();
  if (ss.onvoiceschanged !== undefined) ss.onvoiceschanged = pickVoice;

  // 長い発話は途中で止まるブラウザーがあるため、文単位に分けて読む
  function build(from){
    queue = [];
    for (var i = from; i < paras.length; i++) {
      var s = paras[i].textContent.match(/[^。]+。?/g) || [];
      s.forEach(function(t){ queue.push({p: i, t: t}); });
    }
    qi = 0;
  }
  function mark(i){
    paras.forEach(function(p, k){ p.classList.toggle('on', k === i); });
    var p = paras[i];
    textBox.scrollTo({top: p.offsetTop - 8, behavior: 'smooth'});
    var img = imgBox.querySelector('img');
    var y = Number(p.dataset.y) / SVG_H * img.clientHeight;
    imgBox.scrollTo({top: y, behavior: 'smooth'});
  }
  function next(id){
    if (id !== runId) return;
    if (qi >= queue.length) { stop(); return; }
    var item = queue[qi];
    if (qi === 0 || queue[qi - 1].p !== item.p) mark(item.p);
    var u = new SpeechSynthesisUtterance(item.t);
    u.lang = 'ja-JP';
    if (voice) u.voice = voice;
    u.rate = Number(rateSel.value);
    u.onend = function(){ qi++; next(id); };
    u.onerror = function(e){ if (e.error !== 'interrupted' && e.error !== 'canceled') { qi++; next(id); } };
    ss.speak(u);
  }
  function start(from){
    ss.cancel(); runId++;
    build(from); playing = true; paused = false;
    playBtn.textContent = '❚❚ 一時停止';
    next(runId);
  }
  function stop(){
    runId++; ss.cancel(); playing = false; paused = false;
    playBtn.textContent = '▶ 再生';
    paras.forEach(function(p){ p.classList.remove('on'); });
  }
  playBtn.addEventListener('click', function(){
    if (!playing) { start(0); }
    else if (!paused) { ss.pause(); paused = true; playBtn.textContent = '▶ 再開'; }
    else { ss.resume(); paused = false; playBtn.textContent = '❚❚ 一時停止'; }
  });
  document.getElementById('mm-stop').addEventListener('click', stop);
  paras.forEach(function(p, i){ p.addEventListener('click', function(){ start(i); }); });
  rateSel.addEventListener('change', function(){
    if (playing && !paused) { var p = queue[qi] ? queue[qi].p : 0; start(p); }
  });
})();
</script>

## 目と耳の両方で理解する

テレビの解説番組を思い浮かべてほしい。イラストが映り、アナウンサーがそれをもとに話してくれる。あの形式は、**イラストと音声の両方で届くので、とても理解しやすい**。

これまで、あのようなコンテンツは、制作する人たちだけが作れるものだった。しかしAIのおかげで、**自分の好きなこと、知りたいことについて、手軽に作れる**ようになった。これがこの記事でいちばん伝えたいことだ。

しかも、文字を目で追う必要がほとんどないので、目が疲れにくい。

## わからないところは、あとから掘り下げる

聞いていてわからないところは、あとからチャットでAIに質問して掘り下げればいい。まず全体像をつかみ、そのうえで細部に入る。これは、先日読んだ『部下としてのAI』に出てくる**ディープコードリーディング**にも通じる考え方だ。

## この方法で得られること

- **全く知らない分野**でも、偏りの少ない一般的な解説で全体像をつかめる
- **ある程度知っている分野**でも、詳しくない部分を補える
- **間違って理解している部分**があれば、修正するきっかけになる

## まとめ

- メンタルモデルとは、ざっくりでも全体像がわかっている状態
- AIにSVGのインフォグラフィックと、番号ごとの解説文を作ってもらう
- 読み上げで耳から聞けば、イラストと音声で理解できる。テレビの解説番組のようなコンテンツを、自分の好きなことで手軽に作れる
- わからないところは、あとからチャットで掘り下げる
- AIが賢くなる恩恵を受けて、人間もAIと共に成長していけると実感している
