# Background and Motivation

Traditional TLS handshakes authenticate peers primarily based on static, long-term credentials like X.509 certificates. 

However, in many scenarios, particularly with the rise of Trusted Execution Environments (TEEs) and the increasing  security demands for IoT devices and confidential workloads, it's crucial also to ensure the runtime integrity of the peer.

Remote attestation ([RFC9334](https://datatracker.ietf.org/doc/rfc9334/)) addresses this by allowing an entity to produce verifiable Evidence about its current state - such as proving that its software and firmware haven't been tampered with, that secure boot is enabled, or that cryptographic keys are securely stored within a hardware-protected environment.

This provides a much stronger assurance of trustworthiness, helping to prevent attacks that might compromise a system even if its traditional credentials remain valid, and enables authorization policies based on richer security signals.

To address this need for enhanced, verifiable trustworthiness, this BOF proposes to standardize a post-handshake exchange for TLS that enables the attestation of one or both TLS endpoints.

Such a mechanism would allow an entity to produce Evidence about itself for another party to evaluate.

A standard method for secure communication incorporating attestation into and from these environments using TLS would foster the growth of the application ecosystem, independent of the specific remote attestation technology.

This effort will focus on leveraging TLS 1.3 as-is and will not extend the TLS protocol itself or create new remote attestation technologies.

The goal is to produce a single specification for this post-handshake attestation exchange. The Internet Draft [Remote Attestation with Exported Authenticators](https://datatracker.ietf.org/doc/draft-fossati-tls-exported-attestation/) will serve as the starting point for this work.

# Goals

This working group has a narrow focus: to produce a single document specifying a post-handshake exchange for TLS that provides attestation of one or both TLS endpoints.

More specifically:
* The protocol should be agnostic to remote attestation technologies.
* TLS 1.3 should be used as-is, leveraging its existing deployment and security guarantees, including formal validation.
* The document should address Evidence freshness and state management at the TLS and/or application level.

The working group will not extend TLS or create new remote attestation technologies or cryptographic protocol mechanisms.

The Internet Draft [Remote Attestation with Exported Authenticators](https://datatracker.ietf.org/doc/draft-fossati-tls-exported-attestation/) will serve as the starting point.

# Dependencies and Liaisons

* The working group will keep the TLS working group informed and engaged in its activities.
* The RATS working group, as the IETF's main forum on remote attestation, will be kept informed of the work's progress.

# Program of Work

TBD.