# Intrinsic Security
Security is intrinsic to the XIA architecture with hash of a host's public key as its self-certifying address, hash of public key of a service as its identifier and hash of content chunk identifying the data chunk. In the following sections we explain how this intrinsic security is used in the implementation of the XIA prototype at various levels of the system. The current implementation covers usage of intrinsic security between hosts and routers, as well as between services.

## Host level
The host level intrinsic security implementation is based on the [Accountable Internet Protocol](https://www.cs.cmu.edu/~dga/papers/aip-sigcomm2008.pdf) (AIP) paper. When a router facing end hosts receives a packet for the first time from a host, it drops the packet and sends a challenge back to the host. The host in turn responds by signing the challenge with its private key and including its public key with the response. The router verifies the host's response and adds it to the whitelist of allowed hosts.
Challenge includes - srcHID, dstHID, interface, Hash_of_pkt, HMAC_using_router_secret
where,
* srcHID - HID of the host that sent the packet being challenged.
* dstHID - destination HID of the packet that was challenged.
* interface - Router's network interface on which the packet was received.
* HMAC_using_router_secret - Router generates HMAC using a secret known only to the router and includes it in the challenge. This allows the router to not maintain any state for challenges it sends.

The response includes - Challenge, Challenge_signature, Public_key
where,
* Challenge - the original challenge as sent by the router.
* Challenge_signature - sign the Challenge using the host's private key.
* Public_key - the host's public key. Must match its HID and usable to verify the signature.

On receiving the response, the router performs a number of checks including:
* Verify HMAC to ensure this response is in response to a challenge sent by this router.
* Verify Hash of public key in response matches the sending host's HID.
* Verify the Signature using the public key of the sender.

If all the checks are valid, the sending host's HID is added to a whitelist of senders allowed to send packets through this router.

Notes:
* There is no challenge-response between routers.
* The original packet that was challenged is dropped immediately by the router. It is the host's responsibility to retransmit that packet after the verification if needed.
* In practice, the packet that ends up being dropped is the registration message to the router notifying it that this host is now reachable through the router. This message is sent after the first XHCP beacon is detected by the XHCP Client running on the host and it tries to register on the new network.

## Session level
We have a limited session level intrinsic security implementation that was needed to allow for verification of session migration messages. The prototype currently (Nov 14) does not do a TLS like handshake between session/service endpoints to set up a secure session.

## Rendezvous level
Please see the section [Mobile service migration using rendezvous service](https://github.com/XIA-Project/xia-core/wiki/XIA-Mobility-and-Intrinsic-Security#mobile-service-migration-using-rendezvous-service) below for a description of intrinsic security as it pertains to the rendezvous service.
If a mobile host is providing a service, it utilizes a rendezvous service to help clients locate the mobile service. When the host moves to a new network, it notifies the rendezvous service of its new location with a control message signed by its HID private key. There is a timestamp included in the control message to discourage replay attacks. Once the control message has been received by the rendezvous service, it modifies the mobile service destination DAG for incoming SYN requests from clients, so the SYN can reach the mobile service. The mobile service in turn verifies the modified DAG for correctness and sends a signed SYNACK with the modified DAG. The client verifies the mobile service signature before accepting the new destination DAG. A detailed description of messages will be provided with the description of the Rendezvous service in the Mobility section below.

# Mobility

We implement support for mobility in the XIA prototype at two levels. First, active session migration supports migration of a session between two endpoints as a device/host hosting one of the sessions migrates to a new network. Our approach is fundamentally similar to that described in [An End-to-End Approach to Host Mobility](http://www.ai.mit.edu/projects/oxygen/oxygen-book2001/Section2-Network21/N21-05.pdf).
 Second, we provide a Rendezvous service for clients to reach a mobile service. This allows a client to reach a service that has moved to a different network after registering itself with the name service using its old address.

## Active session migration
For active stream sessions, if a host running the client or the service moves to a new network, the following actions take place:
* XHCP client on the moved host receives an XHCP beacon from the router in the new network.
* The XHCP client reconfigures routes in the local routing table to reflect the new router.
* The XHCP client also registers with the new router by sending it a registration request.
* Finally, the XHCP client calls XupdateAD() to update the transport about this change.
* The transport updates the local host DAG.
* Then the transport sends a MIGRATE message to each remote endpoint for each active stream session and temporarily disables retransmission of DATA messages. MIGRATE messages will be retransmitted using the same reliable stream protocol that is used for data packets. MIGRATEACK messages are not re-transmitted.
* The remote ends respond with MIGRATEACK messages indicating receipt of the MIGRATE message.
* The DATA retransmission is resumed on receiving the MIGRATEACK messages for each of the sessions.

The MIGRATE message contains - newSrcDAG, dstDAG, timestamp, signature, SID_public_key
where,
* newSrcDAG - updated source DAG with the new AD that was joined.
* dstDAG - DAG of the remote endpoint.
* timestamp - current timestamp to discourage replay attacks.
* signature - Signature using the SID private key for each stream session.
* SID_public_key - Public key matching the SID that can be used to verify the signature.

The MIGRATEACK message contains - migratedDAG, timestamp, signature, Fixed_host_SID_public_key
* migratedDAG - same as newSrcDAG in the migrate message.
* timestamp - same as in the migrate message.
* signature - Signature using the SID private key at the fixed host that did not move.
* Fixed_host_SID_public_key - public key of the SID that did not move.

Notes:
* Only the MIGRATE messages are retransmitted, MIGRATEACK messages are not.
* DATA transmission is only suspended on the migrated host. The other end can start sending DATA packets to the migrated host as soon as it receives and verifies the MIGRATE message.
* If both ends moved, they would have to use the rendezvous service to maintain active connection. See below.

### Differences from An End-to-End Approach to Host Mobility paper
Here are the key differences in our implementation from the Snoeren paper on which this work is based:
* Key registration is optional in the paper but our keys are a result of intrinsic security in XIA and are always used to verify migration messages.
* A special Migrate-OK flag is set in SYN and SYNACK messages for negotiation of migration capability. We allow migration as a default with separate MIGRATE messages.
* Sequence number in migrate SYN messages is used for supporting migration in the paper, but we have separate MIGRATE and MIGRATEACK transport headers with a message payload that include signatures and timestamp for verification.

## Mobile service migration using Rendezvous service

We use a rendezvous service to allow migration of hosts running mobile services. The mobile service registers a DAG with a fallback to a rendezvous service. The name service then presents the registered DAG to any clients that wish to connect with the mobile service. If the mobile service is not in its home network, SYN packets take a fallback and reach the rendezvous service. The rendezvous service rewrites the primary path in the SYN packet's destination DAG to reflect the latest known location of the mobile service. The "last" pointer is reset and the packet is sent on the network like a new SYN packet. The mobile service receives the SYN request and notices that it went through a rendezvous service. It verifies the changes in the DAG and returns a SYNACK with a signature confirming that the corresponding client can use this modified new DAG for future packets to the mobile service.

Here is a more detailed, step by step description of the rendezvous process:
* Mobile host is configured with a resolv.conf with rendezvous service control and data port DAGs.
* The mobile service receives a DAG with the rendezvous service as a fallback on calling Xgetaddrinfo().
* It registers this DAG with the name service.
* At this point, the mobile service is free to migrate to a new AD as long as the rendezvous service is available.
* On migration to a new AD, the XHCP client on the mobile host notices the change.
* The XHCP client calls XupdateRV() to notify the rendezvous service of the new AD via a control message signed by the HID private key - HID, newMobileHostDAG, timestamp. This control message is currently a datagram message that is transmitted once. It should be sent periodically instead. (TODO)

On receiving the control message, the rendezvous service:
* Verifies the sender's public key included in control message matches the sender's HID.
* Verifies that the signature is valid, using the public key in the message.
* Verifies that the timestamp is newer than the last seen timestamp from that sender.
* Record the new AD that the mobile host has migrated to.

At this point, if a client tries to connect to a mobile service on the migrated host:
* It looks up the mobile service DAG from the name service.
* The name service returns the DAG with the rendezvous fallback.
* The client sends a SYN packet to the mobile service with this DAG as the destination.
* Since the mobile service is not at its home network, the packet takes the fallback path to rendezvous.

The SYN packet now arrives at the host running the rendezvous service:
* The transport on the rendezvous service host delivers the raw packet to the rendezvous service.
* The rendezvous service looks up the destination HID from the mobile service destination DAG.
* It then finds the latest AD known for that mobile host.
* It replaces the original AD in the destination DAG with the latest known AD for the mobile host.
* The "last" pointer that indicates the last node traversed in the DAG is reset to start from the beginning.
* The modified raw packet is then sent back on the network.

On the mobile host:
* The modified SYN packet arrives at the mobile host and is destined to the mobile service.
* The transport notices that the destination DAG in the packet is different from the one the service bound to.
* The transport knows the current AD and the AD used for binding().
* If the only change between SYN dest DAG and the bound DAG is the current AD vs. bound AD, the DAG is accepted.
* A new DAGinfo state is created for the connection pair and a signed SYNACK message is generated.
* The SYNACK contains, the modified DAG, timestamp, signature and public key of the mobile service SID. This is essentially the same as Active Service Migration described in the section above.
* This special SYNACK with the signed payload is then sent to the client.

On the client:
* A SYNACK is received from a DAG different from the one that the SYN was sent to.
* The client looks for the signed payload and retrieves its contents for verification.
* It verifies that the public key matches the mobile service SID.
* That the signature is valid using the public key included in the SYNACK.
* If the signature is valid, the new DAG is accepted as the remote destination.
* All future packets for this connection go to the new AD where the mobile host is residing.
Note: The SYNACK is essentially a MIGRATE message in this case and is processed as such.

Notes:
* If the mobile service host moves before a SYN packet reaches it after rendezvous service modification, the SYN packet will return to the rendezvous service for another modification as long as the TTL doesn't expire.
* If the TTL does expire the SYN retransmissions on the client may still allow for connection to mobile services that are offline for a short duration of time.
* The rendezvous service can modify any transport packet, not just SYN. It just turns out that is the only packet that goes through the rendezvous service in practice.
* In the unlikely event that both the host and service are mobile AND both migrate to a new network at the same time, the active session migration messages won't work but the rendezvous service may be able to help sustain the connection. This has not been tested but should be possible.

## Migration using name service updates - deprecated

The earlier prototype implementation has allowed for mobile service migration to a new network by actively updating the name service when a network change is detected by the XHCP client. Although this approach works well for the prototype, it is not scalable. If the name service is of a global scale, it is not easy to update it quickly, and the rendezvous approach seems like a much better fit to solve this problem.

This functionality was implemented using the XHCP client updates. When the XHCP client notices a new router and registers with a new network, it notifies the name service of the change. The name service would then look for all DAGs using the moved host's HID and update the AD in them to reflect the new network. This involved walking down all the entries in the name service lookup table. This code is now disabled in the intrinsic_security branch that is slated for merge into "develop" branch in early 2015.