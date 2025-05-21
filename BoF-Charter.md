# Background and Motivation

Remote attestation ([RFC9334](https://datatracker.ietf.org/doc/rfc9334/)) enables an entity to produce Evidence about itself for another party to evaluate its trustworthiness. This is widely used with various technologies like TPM 1.2, TPM 2.0, and proprietary cloud provider trusted execution environments.

A standard method for secure communication into and from these environments would foster the growth of the application ecosystem, independent of the specific remote attestation technology.

Given that TLS is a natural underlying technology for secure application-to-application protocols, this group will focus on enabling securely attested applications to communicate using TLS. Extending the TLS protocol is explicitly out of scope.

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