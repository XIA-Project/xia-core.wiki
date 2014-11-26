# Intrinsic Security
## Host level
The host level intrinsic security implementation is based on the Accountable Internet Protocol (AIP) paper. When a router facing end hosts receives a packet for the first time from a host, it drops the packet and sends a challenge back to the host. The host in turn responds by signing the challenge with its private key and including its public key with the response. The router verifies the host's response and adds it to the whitelist of allowed hosts.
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
If a mobile host is providing a service, it utilizes a rendezvous service to help clients locate the mobile service. When the host moves to a new network, it notifies the rendezvous service of its new location with a control message signed by its HID private key. There is a timestamp included in the control message to discourage replay attacks. Once the control message has been received by the rendezvous service, it modifies the mobile service destination DAG for incoming SYN requests from clients, so the SYN can reach the mobile service. The mobile service in turn verifies the modified DAG for correctness and sends a signed SYNACK with the modified DAG. The client verifies the mobile service signature before accepting the new destination DAG. A detailed description of messages will be provided with the description of the Rendezvous service in the Mobility section below.

# Mobility

## Active session migration
For active stream sessions, if a host running the client or the service moves to a new network, the following actions take place:
* XHCP client on the moved host receives an XHCP beacon from the router in the new network.
* The XHCP client reconfigures routes in the local routing table to reflect the new router.
* The XHCP client also registers with the new router by sending it a registration request.
* Finally, the XHCP client calls XupdateAD() to update the transport about this change.
* The transport updates the local host DAG.
* Then the transport sends a MIGRATE message to each remote endpoint for each active stream session and temporarily disables retransmission of DATA messages. Only MIGRATE messages will be retransmitted.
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

## Mobile service migration using Rendezvous service