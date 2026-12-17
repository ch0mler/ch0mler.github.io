---
layout: post
title: Play Broken Games, Win Broken Prizes
permalink: /posts/broken-games
tags: [deception]
---

Tracebit has been putting out some really [interesting](https://tracebit.com/blog/agents-play-games)
[research]((https://tracebit.com/blog/agents-play-games)) lately for its deception product.
They call these "Context Bombs", and they sound like obstinate honeypots that take attacks personally.

The idea is to slow down agent attackers by introducing delays, rabbit holes, and intentionally broken systems.
Personally, I think this is a brilliant strategy to take deception further, and to address the current problem of
"script kiddies++", where anybody with a few hundred dollars and access to a cloud LLM can compromise an enterprise
with a security budget north of 7 figures.

This is absolutely where the future is going; we have spent well over a decade under an "assume breach" mindset and
prioritizing detection. Detection, detection, detection. Our detection focus has created a lot of incredible tools,
frameworks, and threat intelligence, but we haven't given the same attention to the next phase: response.

Even if you have the best detection in the business with sub-5 minute MTTD, if you can't confidently revoke an access token
or contain a host within a few minutes, the attacker is going to be able to run through your environment. Building that
confidence can come from several methods: practice, trust with other departments (finance, IT, HR, etc.), and clear process documents.
In my opinion, these deception techniques give us yet a new form of trust building - the longer an agent interacts
with a set of context bombs, the more confident we can be about an attacker attempting to compromise our environment.

"Building confidence" is much easier said than done here, however. Imagine we have a network as Tracebit has described;
internal servers serving fake requests to an internal IP, Kubernetes clusters creating fake containers on an Internet-facing node,
cloud environments logging requests from a deceptive access token, and workstations with fake documents we can track to a source.
All of these pieces *may* look like they come from roughly the same source, but an attacker with some amount of tradecraft
is likely to use a network of residential IPs, commercial VPNs, and/or proxies, and to rotate their behavioral signatures
at least a little bit. This makes the process of identifying one attacker or many attackers at once difficult.

In this world, deception is going to have to become much more sophisticated; we've already solved single-use items, but
connecting them together to properly scope the attack and begin our response is going to be another challenge entirely.
