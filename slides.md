---
marp: true
theme: matsuura
size: 16:9
paginate: false
---

<!-- _class: title -->

<!-- Hello, My name is Tomoya Matsuura. This is the last session of the ADC Japan 2026 and thank you for choosing my talk among the other wonderful talk.
my presentation is about my programming language mimium, which is mainly for signal processing. My talk is gonna be a little bit theoritical rather than practical content for product development but I hope my talk may contribute to some fundamental knowledge in DSP development and audio production.-->

![bg width:700px opacity:.5](assets/mimium_logo_slant.svg)

# mimium

## Multi-purpose Functional DSP Programming Language

<div class="meta">

ADC Japan — June 3, 2026

Tomoya Matsuura　[me@matsuuratomoya.com](mailto:me@matsuuratomoya.com)

</div>

<img src="./assets/license.svg" style="position:absolute;bottom:60px;right:80px;height:2em;width:auto;opacity:0.7">

---

## About Me

<!-- This is me, I am now independent researcher, until last year I was working in University and teaching programming and doing my research stuff, and now I am just unemployed person. I sometimes perform improvisation stuff with my self-made instrument as a musician, aslo keep doing my own research about programming language. I'm calling my research area as civil engineering of music, which is an imaginary research field that explores the infrastructural layer of music technology with recreate them with critical gaze of practitioner. -->

<div class="columns">

<div>

- {Tomoya|松浦} {Matsuura|知也}
- 2019–2022: Kyushu University Graduate School of Design, Master's & Doctoral program
- 2022–2025: Tokyo University of the Arts, Art Media Center (AMC), Project Assistant Professor
- 2026–: Independent
- Research area: **{Civil Engineering of Music|音楽土木工学}**

</div>

<div>


![Photo](./assets/profile.jpg)

</div>
</div>

---

<!-- _class: divider -->

<div class="label">Overview</div>

# mimium (2020–)

---

## What is mimium?

<!-- so, what is mimium? mimium is a functional programming language for signal processing, implementing minimum music-oriented features on top of a general-purpose language. It's developed with Rust language and the language itself has a rust-like syntax though actual semantics is more functional.
It runs on multiple backends. Usually it runs with native runtime through VSCode extension or CLI. It also runs on Web browser. mimium has a webcomponent widget and web editor to make sound in realtime on browser utilizing webassembly.
I recently added even more backends. One is Rust transpiler to convert entire mimium source code to Rust source code to use in production-level software like VST plugin, for instance,
Also I am making audio plugin version of mimium editor
-->


- A functional programming language for signal processing, implementing minimum music-oriented features on top of a general-purpose language
- Developed in Rust
- Rust-like syntax
- Multiple Backends
    - Native Execution via JIT compilation through WASM
    - Runs in the browser ([https://mimium-org.github.io/mimium-web-editor/](https://mimium-org.github.io/mimium-web-editor/))
    - Transpilation to Rust
    - VST/CLAP plugin (in progress)


---

<!-- so, what is mimium? mimium is a functional programming language for signal processing, implementing minimum music-oriented features on top of a general-purpose language. It's developed with Rust language and the language itself has a rust-like syntax though actual semantics is more functional.
It runs on multiple backends. Usually it runs with native runtime through VSCode extension or CLI. It also runs on Web browser. mimium has a webcomponent widget and web editor to make sound in realtime on browser utilizing webassembly.
I recently added even more backends. One is Rust transpiler to convert entire mimium source code to Rust source code to use in production-level software like VST plugin, for instance,
Also I am making audio plugin version of mimium editor
-->

## mimium in VS Code

![screenshot VS Code extension](./assets/vscode.png)

<div class="caption"><a href = "https://marketplace.visualstudio.com/items?itemName=mimium-org.mimium-language">Search "mimium" in the VS Code Marketplace.</a> The extension automatically downloads the runtime.</div>

---

<!-- so, what is mimium? mimium is a functional programming language for signal processing, implementing minimum music-oriented features on top of a general-purpose language. It's developed with Rust language and the language itself has a rust-like syntax though actual semantics is more functional.
It runs on multiple backends. Usually it runs with native runtime through VSCode extension or CLI. It also runs on Web browser. mimium has a webcomponent widget and web editor to make sound in realtime on browser utilizing webassembly.
I recently added even more backends. One is Rust transpiler to convert entire mimium source code to Rust source code to use in production-level software like VST plugin, for instance,
Also I am making audio plugin version of mimium editor
-->

## mimium on Web browser

![](./assets/mimium-web-editor.png)

<div class="caption"> <https://mimium-org.github.io/mimium-web-editor/> </div>

---

<!-- so, what is mimium? mimium is a functional programming language for signal processing, implementing minimum music-oriented features on top of a general-purpose language. It's developed with Rust language and the language itself has a rust-like syntax though actual semantics is more functional.
It runs on multiple backends. Usually it runs with native runtime through VSCode extension or CLI. It also runs on Web browser. mimium has a webcomponent widget and web editor to make sound in realtime on browser utilizing webassembly.
I recently added even more backends. One is Rust transpiler to convert entire mimium source code to Rust source code to use in production-level software like VST plugin, for instance,
Also I am making audio plugin version of mimium editor
-->

## mimium on VST/CLAP plugin(WIP)

![](./assets/mimium-plugin.png)

---

<!-- _class: divider -->

<!-- So, when I started designing mimium language, what I was thinking is like, Sound Programming languages are too much complicated. For instance, when we start learning some audio languages, Max, or Supercollider or ChucK, we need to know hundreds of builtin primitive functions and bunch of unit generators. Most of them are not built on their language but implemented in C or C++ and its internal structure is black box. Why are they so complicated? -->

<div class="label">Design Concept</div>

# Sound programming languages <br> should be simpler? <br><br>

---

<!-- 言い方を変えてみると、なぜ音楽用のプログラミング言語は、もっと普通のプログラミング言語のようでなく、パッチワーク的に作られているのでしょうか？これは多少なり矛盾した疑問でもあります。私たちはドメイン固有言語を作ろうとしているのに、一方でgeneralityを求めてもいる。とはいえ、これはすべてのドメイン固有言語が潜在的に持ちうる矛盾です。 -->

<!-- _class: divider -->

<div class="label">Design Concept</div>

# Sound programming languages <br> should be ~~simpler~~ more like general programming language?

---

## History of Computer Music Languages

<!-- Musical programming languages, or computer music languages have a long history, but as their primary purpose was to play music on electronic calculators, since the 1980s they have been developed for systems capable of executing them in real time. In particular, as the early languages emerged in an era before displays and mice existed, it could be said that, in a sense, the choice of a programming language as an interface was simply the only option available. In that sense, we could view the languages developed from the 1990s onwards as having deliberately chosen the less conventional interface of a programming language. The pursuit of unique forms of expression that can only be achieved through programming languages may well have only begun relatively recently.-->


![History timeline](./assets/history-timeline.png)

<div class="caption">Background: "Languages for Computer Music, Roger B. Dannenberg", Frontiers in Digital Humanities, 30 Nov. 2018, Matsuura added newer projects</div>

---

## Why You Make a New Domain Specific Language?

<!-- 音楽用の言語は、リアルタイムセーフに実行をするために動的なメモリ確保をせずに実行をしたり、クロススレッドセーフティを保証して実行をしなければならないという要件があります。それでは、モダンな汎用プログラミング言語であればそもそもこうした要件を満たしてライブラリとして実行してしまえるのではないでしょうか？ -->

- Because general-purpose language requires additional description in addition to essential audio processing content
    - Memory Management
    - Thread Management
    - Hardware Encapsulation
- But wait, if the language is expressive enough, can it hide those details as a library?


---

<!-- In fact, James McCartney, the creator of SuperCollider, has made an interesting comment. (Read) He goes on to mention that client-side languages such as Sonic Pi, which use SuperCollider as their backend, are actually implemented in the form of Ruby libraries. However, there are currently no examples of a general-purpose programming language library replacing the sound synthesis engine itself—such as SuperCollider—as a library.-->

<!-- _class: quote -->

> "Is a specialized computer music language even necessary? In theory at least, I think not. The set of abstractions available in computer languages today are sufficient to build frameworks for conveniently expressing computer music.
>
> Unfortunately, in practice, some pieces are missing in the implementations of languages available today. Often, the garbage collection is not performed in real time, and often argument passing is not very flexible. If lazy evaluation is not included, then implementing Patterns and Streams becomes more complicated."

<div class="citation">

McCartney, James. "Rethinking the computer music language: SuperCollider." *Computer Music Journal* 26, no. 4 (2002): 61–68. [https://doi.org/10.1162/014892602320991383](https://doi.org/10.1162/014892602320991383)

</div>

---

<!-- So, how is the situation of 2026? Unfortunately, there is still no genral purpose languages to satisfy the requirement for building audio domain specific languages as a library. C, C++ and Rust requires special care for handling memory management but the language with Garbage Collection like Go, is not really usable for realtime-use like audio processing as the garbage collection may randomly blocks process. Also, such a compiler languages are not really good at hot swapping of the codes, but the interpreter based interactive languages always rely on Garbage collection.そこで私が考えたのが、オーディオで使うことを第1の目的においた、汎用プログラミング言語を作るのはどうだろうというアプローチです。 -->

## Why Not Just Use an Existing General-Purpose Language?

- Unfortunately, as of the 2020s, no general-purpose language satisfies all of:
  - Detailed & Concise description of audio signal processing without care of hardware management
  - Controllable GC timing by the user
  - Hot-swap of running code for live coding

So, what if we design **general programming language but primarily designed for audio processing?**

---

## What About Existing Languages

<table style="width:auto;margin:0 auto">
<thead>
<tr><th></th><th><img src="./assets/SuperCollider.png" alt="">SuperCollider</th><th><img src="./assets/ChucK.png" alt="">ChucK</th><th><img src="./assets/faust.png" alt="">Faust</th></tr>
</thead>
<tbody>
<tr>
  <td><strong>Strength</strong></td>
  <td>Notation flexibility</td>
  <td>Sample-accurate control</td>
  <td>Strict formal semantics</td>
</tr>
<tr class="section-break">
  <td rowspan="2" style="vertical-align:middle"><strong>Issue</strong></td>
  <td>Less Portable</td>
  <td>UGens not First-class</td>
  <td>Exotic Notation</td>
</tr>
<tr>
  <td>Huge Codebase</td>
  <td>Delay/reverb breaks on live-coding</td>
  <td>Can't go out of signal processing world</td>
</tr>
</tbody>
</table>

---

## Goal: A More Ordinary Programming Language

- Readable syntax similar to JS or Rust
- No special treatment of Unit Generators; no dedicated signal primitive type
    - With a set of primitive stateful operations, UGens can simply be function, not class
    - primitive operations: **Delay and Feedback**
- Mostly no GC for realtime safety

---

<!-- というわけで、言語の詳細な設計について話します。mimiumは、ラムダ計算と呼ばれる、ほぼすべての関数型言語の理論的基盤を拡張した、ラムダmmmという計算体系をもとにしています。 -->

<!-- _class: divider -->


<div class="label">Language Design</div>

# λmmm — Core Calculus

---

<!-- この言語設計屋さんにしか伝わらないスライドは退屈だと思うので詳細はスキップしますが、mimium固有の部分はfeed、これはフィードバックを表す式ですね、それとディレイがプリミティブとして組み込まれているという点です。より具体的なコードを使って説明していきましょう。 -->

## λmmm: Simply Typed, Call-by-Value Lambda Calculus

<!-- Some Presenter note here. -->
<div style="display:grid;grid-template-columns:1fr 1fr;gap:20px;flex:1;min-height:0">
<div style="display:flex;flex-direction:column;justify-content:space-between">

$$
\begin{align}
\tau ::=
        & \quad unit &\\
      |&\quad R \quad &\\
      |&\quad I_n \quad &n \in \mathbb{N} \\
      |&\quad \tau → \tau &\\
\end{align}
$$
<div class="caption">Types</div>

$$
\begin{align}
v ::=
      &\quad unit & \\
      |&\quad R & R \in \mathbb{R} \\
      |&\quad \lambda x.e \\
\end{align}
$$
<div class="caption">Values</div>


</div>
<div style="display:flex;flex-direction:column;justify-content:center;border-left:2px solid rgba(13,96,104,0.2);padding-left:20px">

$$
\begin{align}
e_p ::=
      &\quad unit & \\
      |&\quad R & R \in \mathbb{R} \\

e ::=
      &\quad e_p & \\
      |&\quad x\quad &[var]\\
      |&\quad \lambda x.e &[abs]\\
      |&\quad let\; x\; =\; e\; in\; e &[let]\\
      |&\quad e\; e &[app]\\
      |&\quad delay(n,e_{time},e_{bound}) &[delay]\\
      |&\quad feed\; x.e &[feed]
\end{align}
$$
<div class="caption" style="margin-top:auto">Terms</div>

</div>
</div>


---

<!-- 最もmimiumの動作を単純かつわかりやすく表したコードが、1ポールローパスフィルタ、つまり積分器ですね。自身の計算結果を任意の割合でインプットとミックスするというコードです。mimiumはこのような、rustに近いシンタックスを持っていますが、selfキーワードの意味が大きく異なります。関数ないでselfを参照すると、その関数の1サンプル前の計算結果を取得することができます。これが信号処理におけるフィードバック接続の記述に相当します。つまり、この関数は関数でありながら毎サンプル異なる計算結果を返す、ステートフルな関数です。ただし、毎回違うと言っても、0サンプル目は0に初期化され毎回決定的に計算されるため、毎回同じシーケンスを返すということが重要ですね。 -->

## 1-Pole Filter (Integrator)

```rust
fn onepole(x, ratio){
    x*(1.0-ratio) + self*ratio
}
```

- `self` is initialized to 0 and retrieves the return value of that function 1 sample ago
- Explicitly handles feedback connections — essential and often complex in signal processing
- Function is stateful: every samples returns different value, but its sequence is deterministic

---

<!-- より拡張して一般的なイコライザで使われるbiquadフィルタを書いてみるとこのような形になります。実装の詳細は省きますが、selfのデータ型は関数の返り値の型と一致するのでポリモーフィックに扱えるということがわかります。 -->

## Biquad Filter

```rust
fn biquad_inner(x,a1,a2){
    let (ws, wss, _wsss) = self
    let w = x - a1*ws - a2*wss
    (w, ws, wss)
}
pub fn biquad(x,coeffs){
    let (a1,a2,b0,b1,b2) = coeffs;
    let (w,ws,wss) = biquad_inner(x,a1,a2);
    b0*w + b1*ws + b2*wss
}
```

- `self` is polymorphic (becomes as same as return type)

---

<!-- selfがプリミティブとしてフィードバック接続を記述するものだったのと同様、delayも組み込み関数です。ディレイは、最大ディレイタイム、インプットシグナル、遅延時間の3つの引数を取ります。ここではフィードバックと組み合わせることでシンプルなモノラルフィードバックディレイを記述しています。 -->

## Feedback Delay

```rust
fn fbdelay(input, time, fb, mix){
  input * mix + 1.0 - mix * delay(40001.0, input + self * fb, time)
}
```

- `delay` is a built-in function. Three arguments: maximum delay size, input signal, delay length
- max delay size must be compile-time constant

---

<!-- エフェクトの例をいくつかみてきたので、オシレーターも作ってみましょう。selfを使えば、サンプルレートで動作する数値カウンターを作ることができます。それにモジュロを適用すれば、ノコギリ波のphasorが作れます。あとはそれをスケールして、sin関数に入れれば完成です。最後の関数で、パイプオペレーターと呼ばれる関数型特有の記法を使いました。これは単にlefthandの値をrighthandの関数に適用するという記法で、関数型言語ではポピュラーなものです。これはエフェクトのシグナルフローを、従来の言語ではメソッドチェーンで書いていたようなものを、mimiumでは単に関数へのパイプで書けることからmimiumでは頻繁に使用されます。 -->

## Sinewave Oscillator

```rust
use math::*
fn phasor_zero(freq){
    (self + freq/samplerate)%1.0
}
pub fn phasor(freq,phase_shift=0){
    (phasor_zero(freq) + phase_shift)%1.0
}
pub fn sinwave(freq,phase=0){
    phasor(freq,phase)*2.0*PI() |> sin
}
```

- `samplerate` is a runtime-defined environment variable
- Pipe `|>` is notation for writing `a(b)` as `b |> a` — pairs well with functional signal dataflow

---

<!-- さて、ここまでは信号処理記述言語としての基本的な機能を見てきました。ここからは、mimiumがラムダ計算をもとにして、信号処理プロセッサを関数で記述しているからこそできる、より高度な抽象化を見ていきましょう。重要なのは、信号処理の基礎単位を関数としていることで、高階関数を使えば複雑な関数を合成できるということです。 -->

<!-- _class: divider -->

<div class="label">Key Insight</div>

# UGen = Function, <br >so higher-order functions <br > enable meta-operation to the processors

---

<!-- 高階関数というと、難しく聞こえますが、我々は音声合成で常にこのような問題を扱っています。例えばSupersawオシレーターは、複数のノコギリ波を抽象化して複製するようなものです。これをmimiumで、mapとfold関数を使うとこのように簡潔に記述することができます。ここでは、新しくバッククオーとと$マークを利用していますが、これは次に説明するmimiumの型安全なマクロ機能です。mimiumにはforループのような制御構造は、if文以外に存在しませんが、関数の定義と適用だけで十分に複雑なアルゴリズムを記述することができます。 -->

<!-- _class: shrink -->

## Using Higher-Order Functions: SuperSaw


```rust
#stage(macro)
let detune_table = [128,-128,408,-417,704,720]
let numbers = detune_table |> len |> lift
let detunepitches = map(|x| x /(2^7),detune_table)
fn supersaw(){
    let init = `|freq,detune|{ saw(freq,0) / $numbers}
    foldl(detunepitches,init,|elem,acc|{
        `|freq,detune|{
            let f = freq + $(elem|>lift) * detune
            ($acc)(freq,detune)+saw(f,0) / $numbers
        }
    })
}
```

---

<!-- このマクロ機能は、ラムダ計算のバリエーションの中でもMultiStage Computationと呼ばれるものを採用していて、これは、Lispにおけるquoteとspliceのような、バッククオートで囲った式の中に$マークで別の式を埋め込むことができるというものです。特徴的な点は、マクロが展開されるよりも先に型のチェックと推論が完了しているという点です。これにより、マクロでありがちな、展開後の式が構文エラーを引き起こして、エラーの原因が分かりにくいという問題を防いでくれます。この問題は、類似する言語では特にFaustで顕著な問題のため、mimiumの一つ優れた点だと考えています。
さらに、このマクロはコンパイル時に複雑な計算をあらかじめ済ませてしまうものだとも言えるので、例えばマクロとしてテキスト解析プログラムを実行することができれば、mimiumの上にさらに別のDSLを埋め込むことができるのです。 -->

## Multi-stage Computation (Typed Macro)

- Quote(`` ` ``) and Splice(`$`) in lisp, with type safety
    - Type checking & inference is done before the macro is expanded
- Compile time computation can be extended in various way
- For instance, if text parsing program is executed in compile-time computation?
    - **DSL on mimium**!

---

<!-- 実際、DSLとして、uzulangと呼ばれるTidalCyclesやStrudelといった言語で用いられる、リズムパターンの抽象化に特化した言語をmimium上で実装してみた例がこちらです。mini関数というものの中で呼ばれているのは、mini-notationと呼ばれるリズムパターンを短く記述するための特殊記法で、この言語のパーサーはRustではなくmimiumで書かれています。 -->

## mini-notation DSL on mimium

```rust
use core::*
use mininotation::*
use osc::*
use env::adsr
use delay::stereo_delay
use filter::lowpass
fn dsp(){
    let note = run_note!(mini("60 <62 72> <[64 [74 72] 65] [65 62]> ~ 69") 
    ||> legato(0.2,_), 1) 
    saw(note.val-12 |> midi_to_hz, 0.0)
     * adsr({attack = 0.001,release=0.1,sustain=0.9,gate=note.gate}) 
    ||> lowpass(_,((sinwave(0.1,0)+1)*500+400),4)
}   
```

---

<!-- _class: divider -->

<!-- ここまで、mimiumではどのようにDSPアルゴリズムを記述できるかをみてきました。マクロ機能は特にユニークではありますが、概ね言語のカバーしている範囲としては、例えばFaustや他にはCMajorといった言語の機能に近しいものといえます。次にmimiumがそれらの言語と比較してもう一つユニークな点として、 ライブコーディング機能について話していきます。-->

<div class="label">Design</div>

# Live Coding

---

## Live coding in mimium

<!-- mimiumのライブコーディング機能は、非常に単純なものです。VSCodeやCLIでファイルを実行中に、ファイルの内容を変更して、上書き保存する。それだけで音声が自然に引き継がれます。デモンストレーションをしてみましょう。このコードでは、ループするメロディにフィードバックディレイがかかっています。試しにフレーズの速度を変えてみましょう。ディレイの音が途切れないまま新しいメロディがなっていることがわかりますか？他にもディレイのフィードバック量を変えてみたり・・・ディレイのインプットを0にしたまま、フィードバックレートを1にしてみましょう。これは非常に奇妙なコードです。インプットに何も入れていないのに音が鳴り続けています。これがmimiumのライブコーディング機能です。実のところ、このライブコーディング機能はある種の副産物として生まれたものなのですが、結果として他の言語とは大きく異なるユニークな機能となっています。このライブコーディング機能では、ランタイムをmodifyするのではなく、新しいバーチャルマシンを毎回作り直して丸ごとスワップするということを上書き保存のたびに繰り返しているのです。マシンを変更しないので私はこれをStatic Live Codingという、これまた矛盾しているように聞こえる呼び方をしていますが、この仕組みはランタイムの構造の説明の最後に行うとしましょう。　-->

- In mimium native CLI, when user update the code and save, the sound are automatically updated to newer code
- The tail of feedback delay or reverbration are kept naturally on update
- However, it does not modify existing runtime. Instead it compile new source code from zero and **swap entire virtual machine** while copying state variable as it can
- "Static"  Live Coding


---

```rust
use ... 
let notes = [60,62,64,67,72]
fn melody(cps){
    let len = len(notes)
    let phase = phasor(cps/(len-1),0)
    let i = phase*len |> floor
    let freq = notes[i] |> midi_to_hz
    let gate = adsr({gate= (phase*len%1) < 0.2})
    let ff = (sinwave(1,0)+1)*1000+200
    (saw(freq,0) ||> lowpass(_,ff,4)) * gate
}
let cps = 2
fn dsp(){	
    melody(cps)
    |> tostereo
    ||> pingpong_delay(_,0.5,0.3,1.0,0.5) 
    |> Probe!("out")
}
```
<div class="caption">
examples/livecoding-demo.mmm
</div>


---

<!-- _class: divider -->

<!-- ここまで、mimiumがどのような機能を持っているかを見てきました。ここからは、これらの機能がどのように実装されているかを見ていきましょう。 -->

<div class="label">Implementation</div>

# Runtime Representation

---

<!-- これは、mimiumのバーチャルマシンランタイムの構造を簡単に表したものです。VMバックエンドでも、WASMバックエンドでも、Rustトランスパイラであっても、概ねこのモデルに沿った動作をしています。少し複雑に見えますが、基本的には、一般的なレジスタマシンの構造に沿ったものになっています。プログラムカウンタとコールスタックといったものですね。プログラムは静的変数のコレクションと、関数プロトタイプの列があり、関数プロトタイプはバイトコードの命令列を保持しています。ランタイムでは、ほとんどの値は、ヒープメモリではなくスタック上でやりとりされます。mimiumは値呼びラムダ計算を元にしていますから、関数の呼び出し時にほとんどの引数はコピーされることになります。ヒープ管理されるのは、クロージャと呼ばれる一部の関数のインスタンスと、配列、文字列といったデータだけです。これらのデータは参照カウントを用いてガベージコレクションされます。mimiumに固有のデータ構造は、State Storageと呼ばれる部分です。これはこれからより詳しく解説しましょう。-->

![bg fit](./assets/lambdammm_vm_structure.svg)


---

## Relatively Moving Pointer Model

<!-- コードexampleで説明した通り、mimiumでは単なる関数として、ディレイやフィードバックといった状態を変化させる操作を表現するため、ランタイムではこれらを適切に取り扱う必要があります。こうした状態操作のカプセル化は、通常の言語では例えばクラスやクロージャ、あるいは状態モナドといった概念を通じて行われます。しかしmimiumではいずれとも異なるモデルを採用しています。これを私はrelatively moving pointer modelと呼んでいます。具体的なコード例で考えてみましょう。先ほどコードの例で見せた、フィードバックディレイを異なるディレイタイム、フィードバック量で3回適用するようなコードを考えましょう。このコードでは少し特殊な表記を使っていますがこれはmimiumのマクロパイプと呼ばれる部分適用のための機能で、lefthand operandをrighthandのunderscoreに置き換えるという意味合いです。このコードで、それぞれのフィードバックディレイは異なるインスタンスとして解釈されるべきです。このコードはランタイム上でどのように表現されるでしょうか？-->

```rust
fn fbdelay(input, time, fb, mix){
  input * mix + 1.0 - mix * delay(40001.0, input + self * fb, time)
}
fn dsp(input){
    input 
    ||> fbdelay(_, 2000, 0.9, 0.5)
    ||> fbdelay(_, 3000, 0.7, 0.5)
    ||> fbdelay(_, 5000, 0.5, 0.2)
}
```



- `a ||> foo(_,b,c)` is equivalent to `foo(a,b,c)`
- Three `fbdelay` should be intepreted as different instances

---

<!-- 先ほどのコードを、低レベルマシンやトランスパイルされたRustコードでの擬似コードとして表現するとこのような形になります。まず、このコードで管理されるDSPの内部状態は、すべて1次元の単純な配列として管理されています。それに加えて、配列のどの部分からデータを取り出すのかを指す単一のポインタの組み合わせでデータを管理します。 fbdelay関数を見てみましょう。feedbackを実行するときには、関数の開始時点でポインタ一から一つデータを取り出してスタックに移します。そのあとディレイを実行する必要があるわけですが、そのときにまずポインタ位置を一つシフトする命令を実行し、その位置から任意の長さをディレイ用のリングバッファとして解釈してデータをアップデートします。最後に、もう一度selfの返り値を書き込む必要があるので、ポインタ位置を戻してからデータ書き込みをします。さて、dsp関数ではこれらはどうなっているでしょうか。fbdelay関数を一回呼び出すたびに、dsp関数ではポインタ位置をselfとリングバッファ分オフセットしてから繰り返し実行しています。これにより、fbdelayは毎回同じコードを実行しながらも、異なるデータに対してアップデートを実行することが可能になります。キーポイントは、ポインタの移動が絶対一ではなく、相対オフセットとして表現されている点です。これにより、fbdelay関数は同じオペレーションでも異なるインスタンスのように振る舞うことができるのです。これはとても重要なことで、トランスパイラを実装する際にも、mimium上の関数をクラスなどに変換することなく、そのまま関数としてマップすることが可能なため、実装の単純さに大きく貢献しています。-->

## Relative Moving Pointer Model

<div class="code-cols">

<div>

```rust
fn fbdelay(input, time, fb, mix){
    ...
    let s = get_self();
    shift_state_position(1);
    ...
    update_ringbuffer(...);
    shift_state_position(-1);
    ...
    let ret_value = ...
    set_self(ret_value);
    ret_value
}
```
</div>

<div>

```rust
fn dsp(input){
    let a = fbdelay(input,2000,0.9,0.5);
    shift_state_position(40004);
    let b = fbdelay(a, 3000,0.7,0.5);
    shift_state_position(40004);
    let c = fbdelay(b,5000,0.5,0.2);
    shift_state_position(-80008);
    c
}
```

</div>

</div>

- *This is pseudo-code of the lower-level representation*
- Function in mimium can be mapped into function in the other language

---

<!-- さて、この状態データが1次元に並んでいるということが、ライブコーディング機能にとっても実は重要です。なぜなら、この状態データは、ルートのdsp関数のコールツリーに従って配置されているため、コールツリー同士の構造の比較をもとにして、共通部分を抽出することができるからです。Web技術に詳しい人は、ReactがVirtual DOMで似たようなことをやっていることをイメージしてください。アルゴリズムとしては、Longest Common Subsequence(LCS)という、一般的なテキストや木構造データの比較に使われるものをストレートに使用しています。この構造比較から、2バージョンのVM間で共通している枝を取り出し、古いマシンから新しいマシンへデータをコピーするパッチのシーケンスを生成しています。 -->

## RMP model and Live Coding

- States are aligned to the order of function call tree
- **Tree data can be structurally compared**
    - Longest Common Subsequence (LCS) algorithm (similar to React)
- Take the diff of root `dsp` function call tree between 2 version
- Generate "Patches" for copying available state data into newer state storage


---

<!-- 例えばこんなコードを考えてみましょう。 fmosc関数という、オシレータの周期をまた別のオシレーターで変化させる関数があります。fmoscはosc関数というのに依存していて、osc関数ははじめは単なるサイン波です。dsp関数は最初、2つのfmoscと1つのoscを利用しています。ここから、osc関数の定義を変化させてphasor関数と2回使うものにします。またdsp関数からはosc関数を1つ削除します。この時、fmoscでもともと利用されていたphasorの位相の蓄積は、コードをアップデートしたときにもそのまま自然に引き継げそうに見えます。この直感を実現するのがmimiumのライブコーディングです。-->

```diff
fn phasor(freq){
 (self+(1/freq))%1.0
}
fn osc(freq){
-  phasor(freq                   )* 2 * PI |> sin //case a
+  phasor(freq+(phasor(freq/10))) * 2 * PI |> sin //case b
}
fn fmosc(freq,rate){
   osc(freq + osc(rate))
}
fn dsp(){
-  fmosc(440,10) + osc(880) + fmosc(1320,10)//case 1
+  fmosc(440,10)            + fmosc(1320,10)//case 2
}
```

---

<!-- コードのアップデートの過程を図にしました。ルートdsp関数のツリーは上から下のように変化します。osc関数の定義が変更されて新たにノードが増えているので、これらの新規追加ノードの状態は０初期化され、他のデータは引き継げます。 コンパイラは、LCSアルゴリズムを実行してパッチを生成します。このパッチは、1つ1つが単純なmemcpyオペレーションのようなものだと考えてください。コピー元のアドレス、コピー先のアドレス、コピーするデータのサイズの3つですね。これを、VMをスワップする瞬間に適用することでデータをコピーします。-->

![](assets/livecoding-workflow.svg)

---

<!-- このシステムの良いところは、どんなにコードのサイズが大きくても、パッチを生成するまでの計算はオーディオスレッドをブロックすることなく行える点です。オーディオスレッドの停止時間はあくまでコードの構造的な差分にのみ依存します。そしてライブコーディングにおいては、一気にコードを書き換えることはあまり多くなく、少量の書き換えとアップデートを繰り返すことが普通です。このシステムにより、ランタイム側には複雑なスレッドを跨ぐ同期システムを実装することなく、オーディオを途切れさせないことが可能になるのです。 またライブコーダーは、現在のランタイムの状態がどうなっているかを頭に入れてそれを破壊的に変更していくのではなく、現在テキスト上で記述しているアルゴリズムを変更していくことに集中できるという、メンタルモデルの違いも大きなものです。-->

## Static Live coding

- Does not block audio thread until applying patch
- Block duration depends on **structural difference of the code**, not the entire code size
- Keep simplicity of the runtime implementation
- User can focus on **current algorithm, not the runtime state**

---
<!-- _class: divider -->

<div class="label">Measurement</div>

# What about Performance?

---

<!-- このベンチマークでは、4つのプラットフォームを比較しました。Rustトランスパイラの性能を測るために、Rustで利用可能なプラットフォームを選んでいます。1つは、PuredataのライブラリlibpdのRustバインディング。 2つ目はFaustのRustバックエンド。コンパイルオプションは特に指定していません。3つ目は、RustのネイティブDSPライブラリとして代表的な、fundspライブラリ。それからmimiumです。VMインタプリタ、Wasm、Rustトランスパイラの3つを比較しています。比較内容は、サイン波オシレーターの加算合成を、10オシレータで比較したものが左、100オシレータが右です。縦軸は、1024サンプルを実行するのにかかった時間を表しているので、lower is betterです。wasmやVMの速度が遅いため、対数軸で表示していることに注意してください。結果としては、正直なところ、Puredataが如何に速くチューニングされているかに驚きました。まあただ、信号処理の記述の粒度の細かさではFaustやmimiumには劣るという点には留意する必要があります。mimiumのRustトランスパイラは、10オシレーターではRustネイティブライブラリであるfundspと同等のスピードが出せていることがわかります。ただし、100オシレーターになった時には掛かる時間が10倍より少し遅くなっていることがわかります。この傾向はFaustでも同じため、計算をバッファ単位で行うプラットフォームか、サンプルバイサンプルで行うものかの違いであることが推測されます。Faustよりも依然やや遅いという点では、Relative Moving Pointer Modelが理論的に持ちうる実行時コストからくるものだと私は推測しています。とはいえ、VMバックエンドが無駄かというと、そうでもありません。この程度でも基本的なDSPコードであればリアルタイム実行するには十分な程度のスピードは出ています。オシレーターを100個作るくらいであればオーディオドロップアウトをせずに動作させることが可能です。またVMインタプリタは、マクロの実行時にはすべてのプラットフォームで使用されているために依然必要なものです。mininotationパーサーのような、複雑なマクロコードを十分速く実行するにはVMでの実行が必要です。-->

![bg fit](assets/benchmark.png)

---

<!--  -->

![bg fit](assets/tradeoff_graph.svg)

---

<!-- _class: divider -->

<div class="label">Conclusion</div>

# Future Directions

---

## Reflection on the Language Design

- Multi-purpose: Programming language as a exploration tools without pre-determined role, not just a problem-solving tool
- It's becoming useful tool, at lease for me
- There are more spaces to explore in the intersection of the PL theory and DSP theory
- No unified evaluation criteria of the language

---

## Future development

- More development of Rust & other transpilers (including microcontroller target)
- Improving module system, and package manager?
- Development of smantics for more macro temporal structure (composition)


---

## Summary

- mimium is a **functional music programming language** based on λmmm
- UGens are first-class functions — enabling higher-order composition
- Through type-safe macro, user can create another DSL on top of it
- Static live coding through a structural comparison of the codes
- Available at [https://mimium.org/](https://mimium.org/) · [https://github.com/tomoyanonymous/mimium-rs](https://github.com/tomoyanonymous/mimium-rs)

---

<!-- _class: title -->

![bg width:700px opacity:.5](assets/mimium_logo_slant.svg)

# Thank You

<div class="meta">

Tomoya Matsuura/松浦知也

[me@matsuuratomoya.com](mailto:me@matsuuratomoya.com) 

https://matsuuratomoya.com

[https://mimium.org/](https://mimium.org/)

[https://github.com/tomoyanonymous/mimium-rs](https://github.com/tomoyanonymous/mimium-rs)

</div>
