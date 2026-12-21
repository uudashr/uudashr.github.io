+++
title = "About"
description = "Nuruddin Ashr (uudashr) — 22 years of building software and distributed systems, exploring agent harnesses and what verification looks like when agents write the code."
date = "2026-09-02T16:00:00+07:00"
draft = false
hideMeta = true
+++

## Hi, I'm Nuruddin Ashr (`uudashr`)

I've been building software for 22 years — most recently two years at Careem (Uber) in the Middle
East, before that five at Grab, Kudo included, and before that Yahoo. Earlier still, a telecom
company where I built the SMS gateway that grew from 7 million subscribers to 31 million.

I live in Indonesia, where it rains most afternoons, and I write mostly Go — lately with an agent
open in the window beside it. Twenty-two years is also long enough to be a beginner again, which
I've now been twice, both times on purpose.

> I care about the whole system — from architecture and design down to code and automation — and I
> want it **beautiful** the way a good physical product is: form, function, and every detail well
> crafted. I care about learning, sharing knowledge, and experimenting to find better solutions.

## What I'm exploring now

Not a roadmap and not a promise — this is what I read, test, and use daily, and why.

- **Agent harnesses.** How an agent reaches tools, keeps memory of a codebase that keeps moving, and
  proves what it actually did. I use Claude Code and Pi every day and read harness internals the way
  I used to read frameworks. I've built exactly one useful thing myself — an on-call workspace agent
  at Careem — and that taught me more than the reading did.
- **Verification and evals.** My working conviction: once agents write the code, writing stops being
  the bottleneck and proof becomes it. Property-based tests, differential tests against the old
  system, static analysis as a gate the generated code cannot edit. I'm testing that on my own
  projects; it's an argument I'm making, not a product I'm selling.
- **Rust.** Learning it properly — ownership, concurrency, the standard library — small tools first.
  I think a good share of the next round of agent and systems infrastructure will be written in it,
  and I'd rather be able to read that code than guess at it.
- **The software factory.** How a team goes from "an agent helped me" to "the pipeline produces,
  verifies, and ships". I'm studying it, not building one yet — and I'd rather say that plainly than
  sound like I have a company in a drawer.

## The idea I keep coming back to

The work I value most has the same shape: **turning a judgement humans make by feel into
something a machine can check.** "This function is too clever to maintain" became
[`gocognit`](https://github.com/uudashr/gocognit). "This interface is doing too much" became
[`iface`](https://github.com/uudashr/iface). An unreliable telecom protocol became
[`jsmpp`](https://jsmpp.org/), a client that holds 3,000–5,000 messages a second.

I didn't set out with that theory. I noticed it about fifteen years in, when I realised the tools I
kept writing were all attempts to move a standard out of my head and into something that runs
without me.

Which is why agents interest me so much. They write code faster than any team can review it, so the
old question — *how do we know this is correct without a human reading every line?* — stopped being
a craft preference and became the whole problem.

## Works

- [`gocognit`](https://github.com/uudashr/gocognit) — cognitive complexity for Go, so that "too clever
to maintain" becomes a number a build can check.
- [`iface`](https://github.com/uudashr/iface) — finds interfaces that are too large, sitting in the
wrong layer, or simply unnecessary.
- [`jsmpp`](https://jsmpp.org/) — an SMPP stack I started in 2007; today it is what Apache Camel's
messaging component is built on.
- [`jquery-linkify`](https://github.com/uudashr/jquery-linkify) — 2011, made URLs and hashtags
clickable. Someone once sent me an XSS fix I hadn't thought of, which is still my favourite kind of
pull request.
- **Contributions** — [golangci-lint](https://github.com/golangci/golangci-lint) has shipped gocognit
and iface as first-class linters since 2019 and 2024; 21 commits to the VS Code Go extension while it
lived in Microsoft's repo; and fixes to [rest.nvim](https://github.com/rest-nvim/rest.nvim) and
[Square's picasso](https://github.com/square/picasso).

## How I work

- **Small teams that own their decisions.** Engineers who write the spec also choose the stack, and
  the team sets its own targets. I've watched that beat a bigger team taking orders more than once.
- **Quality has to be enforced by automation, not memory.** If a rule matters, it should fail a
  build, not live in a wiki nobody reads.
- **Design it in the open, then argue about it.** Written specs and design reviews are how I've
  watched the bar move up; heroics move it the other way.
- **Raise the bar, then hand it over.** The best thing I've done as a lead is make myself less
  necessary.
- **Boring choices, obvious names, checks that run themselves.** Cleverness is a cost paid by
  whoever reads the code next.

## What's next

I'm looking for what comes next, in one of two shapes.

**On a team.** Senior or staff engineer, or an architect — backend and distributed systems,
infrastructure, developer tooling, platform work, or an AI product where correctness actually
matters. I'm at my best owning a hard problem end to end, or being the technical bar for a team that
wants one.

**From the start.** Founding engineer, first technical hire, or co-founder — early is where I've
done my best work. I bring systems depth at real scale, five years of building and running teams,
and a verification instinct that most AI products are still missing. If you're working on agent
infrastructure, developer tooling, or the software factory, tell me what you're building and where
it's stuck.

## Find me

Dates, employers, and numbers live on [LinkedIn](https://www.linkedin.com/in/uudashr/) and
[GitHub](https://github.com/uudashr).

- [LinkedIn](https://www.linkedin.com/in/uudashr/) · [GitHub](https://github.com/uudashr) ·
  [X](https://x.com/uudashr) · [the blog](/posts/)
