---
layout: archive
title: "Senior Design"
author_profile: true
excerpt: "Microarchitectural CTF Pack (microCTF)<br/><img style='height: 300px; width: auto' src='/images/uctf.png'>"
collection: projects
---

<!-- TODO: grab uctf.png from wherever it lives -->

## Description of project  

Exploits on memory caches and branch prediction, while niche, introduce a risk to all sensitive systems. We developed a computer architecture security CTF pack that teachers can deploy. The focuses of our work are Spectre and page-eviction attacks. We also looked a bit into frequency-analysis attacks, but that didn't pan out. 

## My role  

- I implemented all the backend systems that composes our CTF platform. By defining the responsibilities of out public-facing webserver and our private backend server, we provided an environment wehre many students could launch simulated attacks simulateously. I also wrote a substatial portion of our documentation.
- Abigail Gingerich was the other MVP of this project. Hats off to Abby.

## Problems

- Running hardware-level exploits as a service poses plenty of risks. We were not able to eliminate the possiilty that a malicious user could cripple our service, which is why the deployed environment should be local and heavily monitored. 
- It difficult for virtual machines and containerized applications to accurately and reliably execute hardware attacks, which makes hardware-agnostic deployments very difficult. Exploits can be unpredictable and dangerous; launching real exploits can cause servers to crash. A deployment must use a multi-server architecture to provide redundancy. The services on the server must fail gracefully in response to abrupt crashes. 
- We try to simulate as many attacks as possible to avoid the user-trust problem altogether. By analyzing each attack, profiling the exploit in our own environment, we can emulate the crucial elements of an exploit. 

## Impact of our project

I hope our contribution to hardware-level cybersecurity education will put more eyeballs on the subject and drive more research and innovation in this field. 

## Supporting documents and contacts  
- Client and Faculty Advisor: Berk Gulmezoglu
- Link to the project page: https://sdmay26-38.sd.ece.iastate.edu/