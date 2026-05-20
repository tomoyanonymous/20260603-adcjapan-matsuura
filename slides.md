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

<div class="columns" style="display:grid;grid-template-columns:1fr 1fr;gap:60px;margin-top:0.5em">

<div>

- Tomoya Matsuura
- 2019–2022: Kyushu University Graduate School of Design, Master's & Doctoral program
- 2022–2025: Tokyo University of the Arts, Art Media Center (AMC), Project Assistant Professor
- 2026–: Independent
- Research area: **Civil Engineering of Music**

</div>

<div>

<!-- Place your photo here -->
![Photo](./assets/photo.jpg)

</div>
</div>

---

<!-- _class: divider -->

<div class="label">Overview</div>

# mimium (2020–)

---

## What is mimium?

- A functional programming language for signal processing, implementing minimum music-oriented features on top of a general-purpose language
- Developed in Rust, with Rust-like syntax
- Execution via JIT compilation through WebAssembly
- Runs in the browser ([https://mimium-org.github.io/mimium-web-editor/](https://mimium-org.github.io/mimium-web-editor/))
- High modularity: MIDI and GUI integration via plugin system

---

## mimium in VS Code

![screenshot VS Code extension](./assets/vscode-extension.png)

<div class="caption">Search "mimium" in the VS Code Marketplace. The extension automatically downloads the runtime.</div>

---

<!-- _class: divider -->

<div class="label">Design Philosophy</div>

# Music programming languages
# should be simpler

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
| **Issue** | Dynamic typing | UGens not first-class | Notation too specialized |
| | Huge codebase | Delay/reverb breaks on live-coding | Can't escape signal processing |
| | Poor portability | | |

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

<!-- Insert the type theory diagram image here -->
![Lambda calculus rules](./assets/lambda-calculus.png)

---

## 1-Pole Filter (Integrator) Example

```
fn onepole(x, ratio){
    x*(1.0-ratio) + self*ratio
}
```

- `self` is initialized to 0 and retrieves the return value of that function 1 sample ago
- Explicitly handles feedback connections — essential and often complex in signal processing
- This makes signal processing a **tree** rather than a cyclic graph

---

## Biquad Filter Example

```
fn _biquad_inner (x,a1,a2){
    let (ws, wss, _wsss) = self
    let w = x - a1*ws - a2*wss
    (w, ws, wss)
}
pub fn biquad(x,coeffs){
    let (a1,a2,b0,b1,b2) = coeffs;
    let (w,ws,wss) = _biquad_inner(x,a1,a2);
    b0*w + b1*ws + b2*wss
}
```

---

## Feedback Delay Example

```
fn fbdelay(input, time, fb, mix){
  input * mix + 1.0 - mix * delay(40001.0, input + self * fb, time)
}
```

- `delay` is a built-in function. Three arguments: buffer size, input signal, delay length

---

## Sinewave Oscillator Example

```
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

# UGen = Function,
# so higher-order functions
# enable duplication

---

## Using Higher-Order Functions

```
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
let myosc = cascade(20, | | osc)
fn dsp(){
    let f = 200
    let r = f |> myosc
    (r,r)
}
```

---

<!-- _class: divider -->

<div class="label">Implementation</div>

# Runtime Representation

---

## Runtime Representation

<!-- Insert VM diagram here -->
![VM diagram](./assets/vm-diagram.png)

<div class="callout">

**Delay and `self` memory** is represented as a 1D array in global space and a pointer indicating the read/write position.

VM instructions move the pointer appropriately, interpreting the segment at the current position as a ring buffer or memory.

</div>

---

<!-- Add more slides here following the same patterns -->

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
