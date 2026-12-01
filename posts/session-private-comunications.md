---
title: "Session: Privacy Beyond End-to-End Encryption"
date: 2026-11-26
---

Messaging apps have become a fundamental part of how we communicate. WhatsApp alone has more than 3 billion monthly active users. For much of the population, communicating over the internet means relying on platforms controlled by a handful of private companies.

This creates a problem. Companies like Meta operate under economic incentives that do not always align with their users' interests. Their business models rely heavily on advertising and the information they can collect about the people using their services. They don't need to read our conversations to learn a great deal about us.

[End-to-end encryption](https://en.wikipedia.org/wiki/End-to-end_encryption) (E2EE) has been a major step forward. Apps like WhatsApp and Signal use it to prevent intermediaries, including the platforms themselves, from reading the contents of private conversations. But protecting the content of a conversation is not the same as protecting all the information surrounding it. Who talks to whom, when, and from where can reveal just as much as the messages themselves.

Meanwhile, governments continue pushing to expand their surveillance capabilities over private communications, with the clear intention of extending mass surveillance over citizens and political dissidents. In Europe, proposals commonly known as [Chat Control](https://fightchatcontrol.eu/) have raised the possibility of introducing mechanisms to scan private communications under the pretext of combating child sexual abuse.

> It was never about the children.

There are more than just political interests behind these proposals. Organizations developing surveillance and content-scanning technologies have been actively lobbying for them, alongside major tech companies like Meta, which has also been a major advocate of age verification.

Privacy should not depend on trusting a company or a government to respect it. It should be a property of the system itself.

Fortunately, there are alternatives designed to address this problem at the architectural level. Signal, SimpleX, and Session take different approaches to minimizing the information that intermediaries can collect about their users.

In this post, I'll focus on **Session**, an open-source messenger that combines end-to-end encryption, a decentralized network of nodes, and onion routing to minimize metadata exposure.

I hadn't used Session myself, so I decided to read its [whitepaper](https://arxiv.org/pdf/2002.04609) and look into how its infrastructure works.

## How Session works

![session-architecture](/img/posts/session-private-communications/session-architecture.webp)

Unlike WhatsApp and Signal, Session does not require a phone number, email address, or any other personal information to create an account. Instead, accounts are identified by public keys, with no central authority responsible for registering or managing identities.

Account generation is deterministic. The client generates 16 bytes (128 bits) of cryptographically secure randomness, which are encoded into a 13-word recovery phrase. This phrase allows users to recover their identity on another device without relying on a central server.

From this seed, Session derives an [Ed25519](https://en.wikipedia.org/wiki/EdDSA#Ed25519) key pair for digital signatures. The Ed25519 keys are then converted into an X25519 key pair, which is used for Diffie-Hellman key agreement. Both pairs are derived from the same original seed, but serve different purposes: Ed25519 authenticates messages, while X25519 allows the parties to establish the cryptographic secrets needed for encryption.

The final component is the **Account ID**, the public identifier used to identify an account on the Session network. It consists of a one-byte prefix (`0x05`) followed by the user's 32-byte X25519 public key:

`Account ID = 0x05 || pk_X25519`

The result is a 66-character hexadecimal identifier. Anyone who knows your Account ID also knows your X25519 public key, but cannot derive your private key from it.

### How messages are encrypted

To understand how these keys are used, consider a simple example: Alice wants to send an encrypted message to Bob.

Alice first needs Bob's Account ID, from which she extracts his X25519 public key. She then generates a fresh, ephemeral X25519 key pair for the message and performs an Elliptic-Curve Diffie-Hellman (ECDH) operation using her ephemeral private key and Bob's public key.

This produces a shared secret:

`S = X25519(sk_A_ephemeral, pk_B)`

The secret is used to derive the symmetric key needed to encrypt the message. Before encryption, Alice also signs the message and the relevant identity information using her Ed25519 private key. The signature, her signing public key, and the message are then encrypted using authenticated symmetric encryption.

Alice sends the resulting ciphertext together with her ephemeral X25519 public key. Her ephemeral private key is never transmitted.

When Bob receives the message, he performs the corresponding Diffie-Hellman operation using his own private X25519 key and Alice's ephemeral public key:

`S = X25519(sk_B, pk_A_ephemeral)`

Both operations produce the same shared secret. Bob can therefore derive the same symmetric encryption key, decrypt the message, and verify Alice's Ed25519 signature.

Neither Alice nor Bob needs to exchange private keys, and Bob does not even need to be online when Alice encrypts the message.

There is, however, an important limitation. In Session Protocol V1, Bob's long-term private key is involved in decrypting every message sent to his account. If that key is compromised, an attacker who has stored previous ciphertexts can potentially decrypt them. **Session V1 does not provide Perfect Forward Secrecy**, a limitation that Session Protocol V2 is designed to address.

This explains how Session protects message content, but not how those messages reach their recipients. For that, Session relies on a decentralized network of servers responsible for routing and temporarily storing encrypted messages.

### Nodes

Bob's Account ID gives Alice the public key she needs to encrypt a message, but it does not tell her where Bob is on the network. A public key is not a network address.

A direct peer-to-peer implementation would require some mechanism for discovering Bob's IP address and establishing a connection to his device. Without an intermediary capable of storing messages, Alice and Bob would also need to be online at the same time. More importantly, establishing a direct connection would expose network-level information to the other participant.

Session addresses both problems with a network of publicly accessible servers, called [Session Nodes](https://docs.getsession.org/session-network/session-nodes), operated by different entities. A node is a full participant in the Session Network, not simply a relay. Its main responsibilities are:

- Maintaining the network state and participating in its consensus protocol.
- Routing client requests through other nodes.
- Storing and replicating encrypted messages for a subset of accounts.

The first of these responsibilities is particularly important. For clients to route requests, they need a consistent view of which nodes are registered and active, their public keys, their network addresses and the distribution of storage responsibilities across the network.

On first launch, the client obtains a list of Session Nodes from one of several hardcoded seed nodes. Once it has a usable list, it can establish onion paths and obtain updated network information from existing nodes. The seed nodes serve as bootstrap infrastructure; they are not the servers through which all subsequent messages must pass.

There are two distinct types of state in this system. The first is network state (node registration, consensus and economic incentives). The second is application data (encrypted messages and configuration). Session uses a dedicated blockchain, the Session Appchain, to coordinate parts of the former, while the latter is handled by the nodes' storage services. **Sending a Session message does not involve publishing it on a blockchain.**

Unlike creating a messaging account, registering a Session Node requires capital. This is where Session's economic model becomes relevant.

### Tokenomics

The economic layer of Session is built around [Session Token (SESH)](https://docs.getsession.org/session-token-sesh). The token is issued on Ethereum, while the staking and reward contracts operate on [Arbitrum One](https://arbitrum.io/), an optimistic rollup that provides cheaper execution than Ethereum mainnet. The Session Appchain handles network-specific coordination rather than requiring every such operation to be executed on Arbitrum.

To register a node, an operator needs to associate its public key with a deposit of **25,000 SESH** in the staking contract. The deposit can be provided by one participant or split between up to ten participants, with the operator contributing at least 6,250 SESH (25% of the total).

In a multi-contributor node, the operator can charge a percentage of the node's reward for maintaining the server. The remaining rewards are allocated according to each participant's share of the stake. The contribution of capital and the operation of the server are therefore two different roles.

#### Why require a stake?

A permissionless network needs some mechanism to limit the number of identities a single entity can introduce. Otherwise, an adversary could create a large number of apparently independent nodes and increase its probability of being selected by clients. This is a [Sybil attack](https://en.wikipedia.org/wiki/Sybil_attack).

Session makes node registration conditional on a scarce resource. If the stake requirement is `s = 25,000 SESH`, registering `n` additional nodes requires a total collateral of:

```text
Collateral(n) = n * s
```

Registering 500 additional nodes, for example, requires 12.5 million SESH in collateral. This is in addition to the cost of operating the servers.

The whitepaper argues that acquiring and locking a substantial amount of the token can increase the marginal cost of acquiring more. This is a plausible market effect, not a guarantee of the protocol: it depends on liquidity, token distribution and how much capital the adversary already controls.

The stake is also not necessarily a sunk cost. Some or all of it may be recoverable when a node exits, subject to the applicable rules. What the system imposes is a capital requirement and economic exposure, not a guaranteed financial loss of 25,000 SESH for every malicious node.

#### Incentivizing network growth

The second purpose of SESH is to pay operators for providing infrastructure. Active, eligible nodes share rewards released from the Staking Reward Pool. The [genesis distribution](https://github.com/session-foundation/session-docs/blob/main/session-token-sesh/tokenomics/genesis-tokenomics.md) allocated 63,177,550 SESH to this pool, out of an initial allocation of 240 million tokens.

The emission rate is designed to release 14% of the remaining pool per year, with the rate recalculated per block. Ignoring new deposits and rounding, the balance after `t` years would be approximately:

```text
P(t) = P(0) * 0.86^t
```

The 14% figure describes the release of tokens from the pool, not the annual return on a node's stake. For a given emission rate, increasing the number of eligible nodes reduces the average reward per node.

This produces an economic constraint on network growth: an operator will generally be willing to maintain a node while the expected rewards justify the operating costs and the opportunity cost of the locked capital. Nodes that fail network service requirements can lose reward eligibility and eventually be removed. Detecting poor availability is, however, a different problem from detecting a node that silently records metadata.

The details of registration and reward distribution are described in [Staking and collateralization](https://docs.getsession.org/session-network/session-nodes/staking-and-collateralization) and [Incentivization](https://github.com/session-foundation/session-docs/blob/main/session-network/session-nodes/incentivization.md).

### Onion requests

We now have a network of servers to which Alice can send her encrypted message. However, if Alice sends it directly to the node responsible for Bob's account, that node can observe both her source IP address and Bob's Account ID.

There is nothing wrong with the end-to-end encryption in this scenario. The problem is that the information necessary to deliver the message is sufficient to establish a potential relationship between a network connection and a pseudonymous identity.

Session uses [Onion Requests](https://docs.getsession.org/session-network/session-protocol/onion-requests-and-message-routing) to separate these two pieces of information.

#### Constructing an onion request

Consider a request from Alice to a storage server `D`. Alice constructs a logical path using three Session Nodes (`G`, `M` and `E`):

```text
Alice ---> G ---> M ---> E ---> D
         Guard  Middle  Exit   Destination
```

Notice that `D` is not the third relay. It is the endpoint that processes the actual application request, which could be another Session Node or a service such as a file server.

The client first encrypts the application request for `D`. It then constructs the remaining layers in reverse order, encrypting both the next-hop information and the enclosed payload for each relay.

The [whitepaper, section 3.2](https://arxiv.org/abs/2002.04609), describes the use of ephemeral X25519 keys to establish symmetric encryption keys with the recipients of the layers. For a node `i`, the underlying key agreement can be represented as:

```text
S_i = X25519(esk_i, pk_i)
```

Here, `esk_i` is an ephemeral private key generated by the client and `pk_i` is the node's X25519 public key. The node can reconstruct the shared secret using its private key and the corresponding ephemeral public key supplied in the request. The secret is used to establish a symmetric key; the layer itself is protected using authenticated encryption. The documented protocol supports AES-GCM and XChaCha20-Poly1305.

Using `Enc_i` to represent this complete encryption operation, the construction is conceptually:

```text
C_D = Enc_D(request)
C_E = Enc_E(D || C_D)
C_M = Enc_M(E || C_E)
C_G = Enc_G(M || C_M)
```

This notation omits the framing, ephemeral public keys and other parameters required by the wire protocol. Alice sends the outermost layer, `C_G`, to the guard node.

When `G` decrypts its layer, it obtains the routing information for `M` and an encrypted payload that it cannot decrypt. `M` repeats the operation and forwards the next layer to `E`. Finally, `E` obtains the destination and passes `C_D` to it.

| Node | Source visible to the node | Next hop or operation visible to the node |
| --- | --- | --- |
| G | Alice's IP address | M |
| M | G | E |
| E | M | D |
| D | E | The application request |

Once `D` processes the request, its encrypted response is relayed back to Alice through the reverse path. The intermediate nodes do not need to decrypt that response.

This is different from the message encryption described earlier. `D` can decrypt the request addressed to it, including the recipient's Account ID and the parameters of the storage operation. The message embedded inside that request remains encrypted for Bob under Session Protocol.

#### Path selection

Session does not select a completely new entry node for each request. The [desktop client's networking architecture](https://github.com/session-foundation/session-desktop/blob/dev/ARCHITECTURE.md#7-networking-and-messaging) documents the use of two to four persistent guard nodes, stored locally across restarts. The client also tries to avoid placing nodes from the same subnet on a path, and rebuilds paths when they repeatedly fail.

Why persist guards? If a client repeatedly samples new entry nodes, each sample is another opportunity to disclose its IP address to an adversarial operator. Restricting the set of guards limits that exposure, at the cost of potentially using a compromised guard for a longer period.

The current Onion Requests design is primarily a request/response transport for applications. It is not a general-purpose anonymous IP network like the separate [Session Router](https://github.com/session-foundation/session-router). The distinction matters for features such as voice and video calls, which have different transport requirements.

### Storage

If Alice stores her message on a single Session Node, that server becomes a single point of failure for the delivery of the message. Economic incentives improve availability but cannot prevent hardware failures, connectivity problems or deliberate message suppression.

Replicating every message to every node would solve some availability problems but would make the storage requirements of each node proportional to the traffic of the entire network. Session instead partitions its storage layer into smaller groups of nodes called **swarms**.

#### Swarm assignment

Two different assignments take place: the network assigns nodes to swarms, and accounts are mapped to the swarms responsible for their data.

The mapping described in section 4.4 of the [whitepaper](https://arxiv.org/abs/2002.04609) uses a 64-bit identifier space. Each swarm has an identifier in that space. The Account ID is reduced to a 64-bit value and assigned to the closest swarm identifier according to the network's distance rule.

```text
Account ID -> 64-bit value -> responsible swarm
```

For a fixed network state, all nodes applying the same mapping obtain the same result. This means we can resolve Bob's storage location without maintaining a central directory of user accounts.

A swarm is not dedicated to a single user. It stores records for multiple accounts, and an account's mapping may change when the network creates or dissolves swarms. The whitepaper's rebalancing algorithm specifies five nodes as the minimum, seven as the target and ten as the upper threshold. These are design parameters, not a fixed number of nodes for every swarm at all times.

New nodes receive data from existing members of their assigned swarm. If a swarm loses too many members, the network can redistribute nodes or dissolve the swarm and move its records to the appropriate destinations.

#### Storing a message

Alice's client first obtains the current mapping for Bob's Account ID (the `get_swarm` operation). It chooses a member of that swarm and prepares a `store` request. In simplified form, the request contains:

```text
store
    pubkey:    Bob's Account ID
    namespace: 0
    timestamp: T
    ttl:       1209600000 ms
    data:      E2EE ciphertext
```

The TTL shown here corresponds to the default 14-day lifetime of a direct message. The example represents the logical request rather than an exact serialized packet.

Alice sends this operation through an onion path to the selected storage node. The server validates the operation, stores the ciphertext and forwards the data to other members of the swarm. Each member maintains a full encrypted copy rather than a fragment of the message. The storage layer returns information about the result of the operation, including signed confirmations where applicable.

An important distinction: a successful storage operation is not a delivery receipt from Bob. It only concerns the infrastructure's acceptance of the message.

The mapping is not permanent either. If a client sends a request to a node that no longer serves the relevant swarm, the network can return a `421` response. The client's swarm-selection layer can use this condition to refresh the mapping and retry the request. This behavior is documented in the [Android networking architecture](https://github.com/session-foundation/session-android/blob/dev/ARCHITECTURE.md).

#### Namespaces and authentication

The storage API does not treat every record associated with an Account ID in the same way. It uses numeric namespaces to distinguish different classes of data and apply different authorization and expiration rules.

| Namespace | Data | Default TTL |
| --- | --- | --- |
| `0` | Direct messages | 14 days |
| `2` | Profile configuration | 30 days |
| `3` | Contact configuration | 30 days |
| `4` | Conversation state | 30 days |
| `5` | Group configuration for a user | 30 days |
| `11` | Private group messages | 14 days |

Anyone who knows Bob's Account ID must be able to submit an ordinary message to him, so a `store` in namespace `0` does not require Bob's signature. Writing Bob's contact list, on the other hand, requires authorization from Bob's account. Private groups introduce separate identities and delegated authorization mechanisms for group members.

This is why Ed25519 keys are relevant beyond the encryption of conversations: they are also used to authenticate requests to the storage infrastructure. The namespace-specific rules are documented in the [client architecture](https://github.com/session-foundation/session-desktop/blob/dev/ARCHITECTURE.md#8-snode-namespaces).

#### Retrieving messages

Bob's client periodically sends a `retrieve` request to a member of his swarm through its own onion path. For ordinary private messages, retrieval requires account authentication. Bob does not need Alice's device to be reachable.

The client maintains a retrieval cursor (`last_hash`) so that each poll does not need to download the entire set of messages again. Session Desktop tracks this value separately for each `(node, account, namespace)` combination. It also tracks processed message hashes to avoid displaying duplicates when it receives the same ciphertext from multiple replicas.

A cursor is not a cryptographic commitment to the entire conversation. A server may omit a record, and the ordering of records on different replicas need not be identical. Replication improves the likelihood of successful delivery without establishing a globally agreed message history.

The normal storage lifetime is fourteen days. After that, honest nodes remove expired message records. Downloaded messages can remain in the client's local history, and some configuration records can have their expiry extended to support synchronization between devices.

We can now reconstruct the entire exchange:

```text
Alice ---> G1 ---> M1 ---> E1 ---> S2
                                  |
                           Replication
                                  |
                          [ S1 S2 S3 S4 S5 ]
                                  |
Bob   ---> G2 ---> M2 ---> E2 ---> S4
          retrieve request -------->
          <--------- encrypted response
```

Alice writes to Bob's swarm; Bob later reads from it. Neither needs to connect to the other, and the servers do not need the plaintext to perform either operation.

## Security trade-offs and limitations

There are several distinct properties to consider when evaluating this architecture: the confidentiality of messages, the exposure of metadata, and the availability and authenticity of delivered data. Improving one does not necessarily improve the others.

#### Traffic analysis

An entry relay can observe a client's IP address. A storage server can observe the pseudonymous account targeted by a request, along with operational metadata. Onion routing separates these observations, but an adversary capable of observing both ends may correlate them using traffic timing and volume.

Section 2.3.2 of the whitepaper explicitly places a global passive adversary outside the protections offered by the low-latency routing design. Session's use of onion routing should therefore not be confused with a guarantee against global network surveillance.

The same applies to account identity. An Account ID does not contain a phone number, but it is a persistent pseudonym. Publishing that identifier alongside a real-world identity makes the association available to anyone who can observe it.

#### Session Protocol V1

Session V1's stateless encryption simplifies asynchronous delivery and multi-device operation. It also means the recipient's long-term encryption key is enough to reconstruct message decryption secrets from previously recorded ciphertexts. There is no Perfect Forward Secrecy for ordinary one-to-one messages.

Message expiry does not solve this problem. A malicious storage node can retain ciphertext beyond its TTL. If the corresponding private key is obtained later, those retained records may become readable.

Another issue is that authenticating an individual ciphertext is not equivalent to authenticating the complete sequence of a conversation. A valid ciphertext can be suppressed, repeated or delivered in a misleading order without necessarily violating the security of its encryption primitive.

The paper [Practical Attacks on a Decentralized Secure Messenger Session](https://www.usenix.org/conference/woot26/presentation/urushigaki), presented at USENIX WOOT 2026, examines this distinction in the actual V1 implementation. The authors report weaknesses in mutual public-key authentication and message sequencing, with attacks involving impersonation, timestamp forgery and suppression or replay. The results describe particular adversary capabilities and tested implementations; they should not be read as evidence that all conversations are compromised or that every reported issue remains exploitable in the latest release.

#### Centralized dependencies

The storage model described above applies to ordinary messages and private groups. Large file attachments are handled differently: the client encrypts the file, uploads it to a file server and includes the reference and decryption material inside the encrypted message. Communities also use separate servers. These services introduce availability and trust assumptions that differ from those of swarm storage.

Session's current peer-to-peer voice and video calls can disclose network addresses to the other participant. Mobile push notifications and initial network discovery also have infrastructure dependencies. These exceptions matter when evaluating the privacy of the application as a whole, rather than only its text-messaging protocol.

#### Economic sustainability

There is an interesting economic problem with paying operators from a finite reserve. If there are no new deposits, the reward pool decreases continuously, as does its emission in token terms. A network that remains technically capable of serving its users still needs enough economically motivated operators to do so.

Session intends to replenish the pool through fees from services built on the network. Its [August 2026 proposal for Session Pro](https://getsession.org/blog/session-pro-tokenomics-proposal) distinguishes payments that finance development of the application from the fees that compensate nodes for the resources consumed by premium features. It is a proposal, not proof that the resulting revenue will cover the costs of either layer.

These are two different funding problems. A decentralized network can continue to operate while the organization maintaining its client software lacks sufficient resources to develop or audit that software.

The other economic question concerns concentration. The number of registered nodes is not a measure of the number of independent operators, and collateral does not make passive metadata collection observable to the consensus protocol. Session raises the cost of introducing new node identities, but it does not remove the need to consider who controls existing nodes and where they are hosted.

## Session Protocol V2

V2 addresses one of the most significant limitations of V1: the use of a permanent decryption key for direct messages. The project is also introducing post-quantum encryption and changing the way devices are linked to an account.

The [V2 design specification](https://github.com/session-foundation/libsession/blob/dev/docs/protocol-v2.md) describes an additional set of account encryption keys that are generated independently of the account's root secret. Clients publish signed public-key records in a public storage namespace so that a sender can obtain and authenticate the recipient's current encryption keys without a centralized key directory.

A particularly interesting part of the design is the relationship between key rotation and offline message storage. Account keys are rotated at intervals of roughly twelve hours, with old keys retained for sixteen days after rotation. Deleting a key immediately would make some messages still held by the swarm impossible to decrypt. Retaining it indefinitely would defeat the purpose of rotating it.

The new encryption construction combines X25519 with [ML-KEM-768](https://csrc.nist.gov/pubs/fips/203/final), a post-quantum key encapsulation mechanism. The two mechanisms produce independent shared secrets, which are combined to derive the key and nonce for XChaCha20-Poly1305 encryption. The objective is to protect message confidentiality against both conventional and future quantum adversaries, assuming the hybrid construction and its authentication are secure. This does not make every cryptographic component of Session post-quantum secure.

The linked-device design introduces per-device encryption keys and a mechanism for authorizing and removing devices. Rotating account secrets are distributed to authorized devices in encrypted configuration records rather than being recoverable from the account's permanent seed alone.

The specification still includes a fallback for accounts without usable temporary public keys. Such a message relies on the recipient's long-term key and does not receive the full forward-secrecy or post-quantum protection. This is an explicit trade-off between maintaining asynchronous reachability and enforcing stronger encryption guarantees.

V2 remains under development according to the [official protocol documentation](https://docs.getsession.org/session-network/session-protocol). The properties described here are those of the proposed design, not guarantees that can be assumed for all currently deployed clients.

