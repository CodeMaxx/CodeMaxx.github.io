---
title: Windows Runtime Attestation Report
description: "How to use the Windows Runtime Attestation API, what its signed reports cover, and how to verify them without trusting the normal kernel."
links:
  - title: Companion sample on GitHub
    url: https://github.com/CodeMaxx/windows-runtime-attestation-report
    icon: fab fa-github
planned:
  - series_part: 1
    title: An Intro to Windows Runtime Attestation
    blurb: The problem, why existing attestation doesn't solve it, and a first look at the report.
  - series_part: 2
    title: The API and the Package
    blurb: How to call the API, and what's in the package that comes back, field by field.
  - series_part: 3
    title: The Chain of Trust
    blurb: How your server gets the public half of the signing key from the machine's boot logs, verifies that those logs came from a genuine TPM, and then verifies the signature, the nonce and the report digests.
  - series_part: 5
    title: The Secure Driver Report
    blurb: The drivers the machine has loaded, with the image hash and signer of each one.
---

This series is about the Windows Runtime Attestation Report. It's a feature I worked on, and one of my favourite things we've shipped. It gives your server a signed set of facts about a Windows machine's kernel, like which drivers are loaded and what has been hotpatched. The signature comes from a part of Windows that the normal kernel can't reach, so even a fully compromised kernel can't forge it.

I'm writing it for people who build anti-cheat and security software. The posts start with why you'd need this at all, then get into the API and each report, with code you can run from the companion sample.
