---
marp: true
theme: matsuura
size: 16:9
paginate: false
---

<!-- _class: title -->

# mimium: a Music Programming Language
## Theory and Implementation

<div class="meta">

ADC Japan — June 3, 2026

Tomoya Matsuura　[me@matsuuratomoya.com](mailto:me@matsuuratomoya.com)

</div>

---

## About Me

<div class="columns">

<div>

- {Tomoya|松浦} {Matsuura|知也}
- 2019–2022: Kyushu University Graduate School of Design, Master's & Doctoral program
- 2022–2025: Tokyo University of the Arts, Art Media Center (AMC), Project Assistant Professor
- 2026–: Independent
- Research area: **{Civil Engineering of Music|音楽土木工学}**

</div>

<div>

<!-- Place your photo here -->
![Photo](./assets/profile.jpg)

</div>
</div>

---

<!-- _class: divider -->

<div class="label">Overview</div>

# mimium (2020–)

---

## What is mimium?

- A functional programming language for signal processing, implementing minimum music-oriented features on top of a general-purpose language
- Developed in Rust
- Rust-like syntax
- Multiple Backends
    - Native Execution via JIT compilation through WASM
    - VST/CLAP plugin
    - Runs in the browser ([https://mimium-org.github.io/mimium-web-editor/](https://mimium-org.github.io/mimium-web-editor/))
    - Transpilation to Rust


---

## mimium in VS Code

![screenshot VS Code extension](./assets/vscode.png)

<div class="caption">Search "mimium" in the VS Code Marketplace. The extension automatically downloads the runtime.</div>

---

<!-- _class: divider -->

<div class="label">Design Philosophy</div>

# Music programming languages <br> should be simpler?

---

## History of Computer Music Languages

<!-- Insert the timeline diagram image here -->
![History timeline](./assets/history-timeline.png)

<div class="caption">Background: "Languages for Computer Music, Roger B. Dannenberg", Frontiers in Digital Humanities, 30 Nov. 2018</div>

---

<!-- _class: quote -->

> "Is a specialized computer music language even necessary? In theory at least, I think not. The set of abstractions available in computer languages today are sufficient to build frameworks for conveniently expressing computer music.
>
> Unfortunately, in practice, some pieces are missing in the implementations of languages available today. Often, the garbage collection is not performed in real time, and often argument passing is not very flexible. If lazy evaluation is not included, then implementing Patterns and Streams becomes more complicated."

<div class="citation">

McCartney, James. "Rethinking the computer music language: SuperCollider." *Computer Music Journal* 26, no. 4 (2002): 61–68. [https://doi.org/10.1162/014892602320991383](https://doi.org/10.1162/014892602320991383)

</div>

---

## Why Not Just Use an Existing General-Purpose Language?

- Unfortunately, as of the 2020s, no general-purpose language satisfies all of:
  - GC timing controllable by the user
  - Hot-swap of running code (live coding)
  - Concise description of audio signal processing
- The closest approaches: LuaAV (c. 2004), Elementary (audio graph in JS)

---

## Frustrations with Existing Languages

| | SuperCollider | ChucK | Faust |
|---|---|---|---|
| **Strength** | Notation flexibility | Sample-accurate control | Strict formal semantics |
| | Dynamic Typing | UGens not First-class | Notation too specialized |
| **Issue** | Huge Codebase | Delay/reverb breaks on live-coding | Can't escape from signal processing world|
| | Less Portable | | |

---

## Goal: A More Ordinary Programming Language

- Semantics as rigorous as Faust
- Readable syntax similar to JS or Rust
- No special treatment of Unit Generators; no dedicated signal primitive type

---

<!-- _class: divider -->

<div class="label">Language Design</div>

# λmmm — Core Calculus

---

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

## 1-Pole Filter (Integrator) Example

```rust
fn onepole(x, ratio){
    x*(1.0-ratio) + self*ratio
}
```

- `self` is initialized to 0 and retrieves the return value of that function 1 sample ago
- Explicitly handles feedback connections — essential and often complex in signal processing
- This makes signal processing a **tree** rather than a cyclic graph

---

## Biquad Filter Example

```rust
fn biquad_inner (x,a1,a2){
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

---

## Feedback Delay Example

```rust
fn fbdelay(input, time, fb, mix){
  input * mix + 1.0 - mix * delay(40001.0, input + self * fb, time)
}
```

- `delay` is a built-in function. Three arguments: maximum delay size, input signal, delay length
- max delay size must be compile-time constant

---

## Sinewave Oscillator Example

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

<!-- _class: divider -->

<div class="label">Key Insight</div>

# UGen = Function, <br >so higher-order functions <br > enable meta-operation to the processors

---

<!-- _class: shrink -->

## Using Higher-Order Functions

<div class="code-cols">
<div>

```rust
fn cascade(n,gen){
    let g = gen()
    if (n>0){
        let c = cascade(n - 1.0 ,gen)
        let multiplier = 1.0-(1.0/(n*2.0))
        |rate| { rate + g(rate/2.0)* 0.5 * rate * multiplier
                |> c }
    }else{
        |rate| g(rate)
    }
}
```

</div>
<div>

```rust
let myosc = cascade(20, | | osc)
fn dsp(){
    let f = 200
    let r = f |> myosc
    (r,r)
}
```

</div>
</div>


---

<!-- _class: divider -->

<div class="label">Implementation</div>

# Runtime Representation

---


<!-- Insert VM diagram here -->
![bg fit](./assets/lambdammm_vm_structure.svg)

<div class="callout callout-float" id="rt-callout">

**Delay and `self` memory** is represented as a 1D array in global space and a pointer indicating the read/write position.

VM instructions move the pointer appropriately, interpreting the segment at the current position as a ring buffer or memory.

</div>



---


---

## Summary

- mimium is a **functional music programming language** based on λmmm
- Key innovation: `self` keyword makes feedback explicit, treating signal graphs as **trees**
- UGens are first-class functions — enabling higher-order composition
- Implemented in Rust, compiles via Wasm JIT
- Available at [https://mimium.org/](https://mimium.org/) · [https://github.com/tomoyanonymous/mimium-rs](https://github.com/tomoyanonymous/mimium-rs)

---

<!-- _class: title -->

# Thank You

<div class="meta">

Tomoya Matsuura　[me@matsuuratomoya.com](mailto:me@matsuuratomoya.com)

[https://mimium.org/](https://mimium.org/)

[https://github.com/tomoyanonymous/mimium-rs](https://github.com/tomoyanonymous/mimium-rs)

</div>
