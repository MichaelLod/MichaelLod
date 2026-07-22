# Michael Lodzik

**Senior Full-Stack Engineer · Security & Distributed Systems**
Graz, Austria

7 years as a cybercrime investigator at Austria's federal Cybercrime Competence Center (C4). Then 8+ years building production platforms in TypeScript and NestJS, in founder and senior engineering roles across fintech, crypto, and consumer products.

## What I'm building now

**[Byoky](https://byoky.com)** — open-source encrypted credential vault and key-isolating proxy for LLM providers (Anthropic, OpenAI, Google Gemini, and more). Apps use delegated credentials without ever seeing them. AES-256-GCM vault with PBKDF2 key derivation via the Web Crypto API: encryption on device in the extension, encrypted at rest in the hosted vault, decryption per request in memory only. TypeScript monorepo: browser extension (MV3, Chrome/Firefox/Safari), SDK, proxy, WebSocket relay, hosted vault service, and native iOS/Android apps. CI runs automated security invariant checks on every change.
→ [github.com/MichaelLod/byoky](https://github.com/MichaelLod/byoky)

**[CRA-AuditFlow](https://github.com/MichaelLod/CRA-AuditFlow)** — offline-first Rust CLI for EU Cyber Resilience Act compliance. CycloneDX/SPDX SBOM ingest, offline OSV vulnerability matching, and Annex III/IV risk classification by product category. Apache-2.0, zero telemetry.

**APEX38** — co-founder & lead engineer. AI-driven WhatsApp automation for real-estate agents. Event-driven NestJS monorepo in TypeScript with type-safe message contracts, multi-user persistent WhatsApp session management on MongoDB, and group identification using Google Gemini. Production on Fly.io with MongoDB Atlas + PostgreSQL, JWT session auth (email + password + Google OAuth).

## Before that

**Cybercrime Competence Center (C4) · Bundeskriminalamt · Republic of Austria** (Jan 2011 – Dec 2017)
IT researcher & cybercrime investigator in the federal cybercrime specialist unit: money laundering, cryptocurrency tracing, banking trojans, and organised cybercrime. IT researcher on the Austria-led Joint Investigation Team "Mozart", with member authorities from Belgium, Finland, the Netherlands, Norway, and the United Kingdom, facilitated by Europol's European Cybercrime Centre (EC3) and Eurojust, with periods on-site at EC3 in The Hague. The JIT targeted a Ukrainian organised cybercrime group running the Zeus and SpyEye banking trojans, including the ICE IX and Citadel variants. Deployed on the ground in Ukraine for the June 2015 joint operation with the Ukrainian Cybercrime Unit and Europol. Reverse-engineered malware, analysed command-and-control botnet infrastructure, ran OSINT operations on hacker forums and dark-web marketplaces, and authored expert technical reports admitted as evidence in federal criminal proceedings.

**Pizzataxi (PB Gastro e.U.) · Graz** (Jul 2019 – Jul 2025)
Lead engineer & founder. Inherited the family pizza-delivery business, built the full e-commerce platform alone (NestJS GraphQL API, Next.js + Tailwind, MongoDB, Stripe + PayPal, Lerna monorepo), ran the business for 6 years, and sold it in 2025.

**Soundverse · Vienna** (Jul 2021 – Dec 2023)
Founding engineer at a music-NFT platform (no relation to soundverse.ai). Same 3-person team as Limufy, pivoted after Limufy wound down. TypeScript monorepo across a GraphQL backend, React frontend, and Solidity contracts on Ethereum: ERC-721 and ERC-1155 with on-chain royalties and auctions, SVJ token vesting dashboard, Kubernetes provisioned via Pulumi. Wound down in 2023.

**Refinable · Remote** (Jan 2021 – Dec 2022)
Senior full-stack engineer at an NFT marketplace on BNB Chain, seed-funded by Binance among others. Operated the JSON-RPC indexing and ownership-verification layer against EVM nodes, serving thousands of RPC calls per minute. Next.js, NestJS, MongoDB, Redis, Solidity and ethers.js, Pulumi-provisioned Kubernetes on AWS.

**Limufy** (Sep 2017 – Jun 2021)
Founding engineer in a 3-person team. Custom Raspberry Pi audio appliance sitting on club DJs' mixers, streaming the live mix to online audiences: WebRTC for low-latency playback on a forked Icecast server modified for live DJ sets. Ran in several German clubs; wound down during COVID.

## Tech

**Security:** digital forensics · malware analysis · YARA · network traffic analysis · OSINT · MITRE ATT&CK · vulnerability management (SBOM/OSV) · CRA / NIS2 / DORA · applied cryptography (AES-256-GCM, Web Crypto API)
**Backend:** TypeScript · Node.js · NestJS · Rust · GraphQL · REST · WebSocket · event-driven architectures
**Data & Cloud:** PostgreSQL · MongoDB · Redis · AWS · Docker · Kubernetes · Pulumi · GitHub Actions
**AI:** Anthropic / OpenAI SDKs · Google Gemini · multi-provider LLM integration
**Also:** Solidity · ethers.js · React · Next.js

## Contact

michael.lodzik@gmail.com · [byoky.com](https://byoky.com)

Open to senior security engineering and backend roles: DACH on-site or remote EU. German native, English fluent.
