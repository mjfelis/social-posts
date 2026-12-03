---
title: "Outsource the work, not the role"
date: 2026-12-03
tag: Opinion
excerpt: Verifiable credentials were designed to remove intermediaries, and the industry is busy putting them back in. Who should issue a credential, who should verify it, and the one rule that tells a real role from a toll.
author: Fabrice Rochette
authorAvatar: https://2060.io/assets/illustrations/fabrice.jpeg
authorSocial: https://www.linkedin.com/in/fabricerochette/
---

![Diagram titled Outsource the work, not the role. The paper habit: registrar, re-certifier who signs a copy, holder, intermediary who says trust me I checked, relying party. The verifiable model: the registrar is the issuer and issues the original to the holder, who presents it to the relying party, which is the verifier. The party that needs the data pays the party that maintains it](https://raw.githubusercontent.com/verana-labs/social-posts/main/veranafoundation.org/blog/2026-12-03-outsource-the-work-not-the-role-001.png)

Verifiable credentials were designed to remove intermediaries. Much of the industry is busy putting them back in, at both ends of the exchange. Two patterns keep coming up, and both miss what the technology is for.

## Pattern one: re-certifying someone else's data

A registrar produces and maintains a piece of data: a company record, a diploma, a licence, a civil status. A third party then takes that data, checks it against the registrar, and issues a credential about it under its own signature.

The trouble is in what a signature does. It proves who said something. It does not prove that it is true. A credential is worth exactly the authority its signer has over the fact, and only the party that produces and maintains the data has that authority.

- **The copy is a snapshot.** Only the source knows when the data changes, so only the source can update or revoke in time.
- **The chain gets longer.** A verifier now has to trust the registrar, the re-certifier, and the pipe between them. When the copy is wrong, it is unclear who answers for it.
- **It is the paper model carried over.** Certified copies existed because originals could not travel and could not be checked. A verifiable credential is an original that travels and checks itself.

So issuers should be registrars: the organizations that produce the data and manage its life cycle.

## Pattern two: verifying on someone else's behalf

At the other end, a relying party needs a piece of data to make a decision. Instead of verifying the credential, it asks an intermediary to do it and report the result.

Verifying a credential is local work: check the signature, check that the issuer is authorized for this kind of credential, check its status. It was designed so that no third party is needed.

- **The intermediary sees data meant for someone else**, and it sees it for every one of its clients. It becomes an observation point over everything.
- **The holder no longer knows who is really asking, or why.** Consent given to an unknown requester is not consent.
- **The relying party receives "trust me, I checked" in place of a proof.** That is federated identity again, under a new name.

So verifiers should be the parties that need the data.

## The rule: outsource the work, not the role

None of this means that every registrar must run its own infrastructure, or that every relying party must operate verification software.

A provider can operate issuance for a registrar. A provider can operate verification for a relying party. What cannot move is the role: the identity under which a credential is signed or requested, and the accountability that comes with it. The holder must see the registrar as the issuer and the real requester as the verifier, whoever runs the servers.

Two other cases are legitimate, and the same rule settles them. An auditor, an assessor or an identity-proofing service that attests its own act ("we verified this person on this date, at this level") is the registrar of its own judgment. And an agent acting for a principal under an explicit, verifiable mandate is that principal's delegate, not an intermediary.

The test is short. Are you signing a fact you produced, or a fact you copied? Are you asking for yourself, or for someone the holder cannot see?

## The business model follows

Once the roles are right, the economics are simple: the party that needs the data pays the party that maintains it. Registrars are rewarded for keeping data accurate. Relying parties pay for what they actually use. Operators are paid for operating. Nobody is paid for standing in the middle.

This is not the end of the road for the companies that built their business on certifying copies or relaying verifications. Registrars and relying parties need operators, and running someone's issuance or verification under their name is real work. It is a different job, though: infrastructure, not authority.
