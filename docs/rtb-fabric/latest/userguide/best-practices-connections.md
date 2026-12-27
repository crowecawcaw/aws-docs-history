

# Connection management best practices

Every new Transmission Control Protocol (TCP) and Transport Layer Security (TLS) connection to RTB Fabric costs handshake time. It also counts toward the gateway's protective limits on new connections. Clients that reuse connections efficiently get lower latency and more consistent throughput.

Some clients open a new connection for each request, hold connections indefinitely, or reconnect in bursts. These clients cause connection resets and timeouts, and the failures compound.

This section covers practices for requester clients that send to RTB Fabric, and for responder servers that RTB Fabric forwards to.

## Protocol support
<a name="best-practices-connections-protocol"></a>

RTB Fabric supports HTTP/1.1 only. Follow these guidelines:
+ Expect HTTP/1.1. If a client offers HTTP/2 through ALPN, RTB Fabric negotiates HTTP/1.1 for the connection.
+ Plan throughput around pools of persistent HTTP/1.1 connections, not HTTP/2 multiplexing, and size your pools accordingly.
+ Don't rely on hop-by-hop headers such as `Connection` and `Keep-Alive` across RTB Fabric. These headers apply to each hop, and RTB Fabric doesn't carry them end to end.

## Requester clients
<a name="best-practices-connections-requesters"></a>

### Reuse connections (HTTP keep-alive)
<a name="best-practices-connections-reuse-connections-http-keep-alive"></a>
+ Send requests over persistent HTTP/1.1 connections from a pool shared across the process. Never open one connection per request.
+ Measure requests per connection. Healthy server-to-server traffic carries hundreds to thousands of requests per connection. A ratio near 1 means that your client isn't reusing connections.

**Why it matters** – Without reuse, every request pays for a TCP and TLS handshake. At scale, this can add tens to hundreds of milliseconds. Each new connection also counts toward the gateway's protective limits on new connections. When new connections arrive faster than the gateway completes TLS handshakes, the gateway resets the excess connections. This happens before the handshake completes. Each reset connection becomes a failed request, and the retries add more load. Disabling keep-alive also multiplies DNS lookups, which can exceed per-network-interface resolver limits in your VPC.

### Cap connection lifetime at 15 minutes, with jitter
<a name="best-practices-connections-max-age"></a>
+ Close and replace each pooled connection after no more than 15 minutes. This lets clients pick up new gateway addresses as the fleet scales, and lets traffic rebalance.
+ Randomize each connection's maximum age, choosing a random lifetime between 10 and 15 minutes for each connection.
+ Don't use one fixed lifetime for every connection in a service. If you do, all connections reconnect at the same moment and produce a periodic connection storm.
+ Re-resolve DNS when you open replacement connections. For more information about DNS resolution, see [DNS best practices for requesters](best-practices-dns.md).

### Honor `Connection: close`
<a name="best-practices-connections-honor-connection-close"></a>

RTB Fabric sends `Connection: close` on some responses to rotate connections across its fleet. When your client receives it, finish reading the response and close the socket. Don't send further requests on that connection, and don't hold it open. If a client hasn't closed the connection within 30 seconds, RTB Fabric drops it.

### Size pools per destination
<a name="best-practices-connections-size-pools-per-destination"></a>

Migrating to RTB Fabric can change the pool settings that you need. Many HTTP clients size connection pools per hostname. If your partners used separate domain names before, each one had its own pool, and per-hostname limits might have been enough. When those hostnames resolve to a single RTB Fabric endpoint, all of that traffic can share one pool, so a limit that worked before can now be too small.
+ Configure pool limits for each destination endpoint, not for each hostname string. If you consolidate many partner hostnames onto a single RTB Fabric endpoint, raise the pool size to match the combined traffic. Otherwise, one pool starves.
+ Set the maximum pool size to your peak concurrent requests plus headroom. Concurrent requests are roughly peak transactions per second (TPS) multiplied by p99 latency in seconds.

## Responder servers
<a name="best-practices-connections-responders"></a>

### Keep idle connections open long enough to be reused
<a name="best-practices-connections-keep-idle-connections-open-long-enough-to-be-reused"></a>
+ Set your bidder's or load balancer's keep-alive idle timeout to more than 60 seconds, for example 75 seconds. This keeps it longer than the RTB Fabric connection idle timeout. The same applies to external demand-side platform (DSP) endpoints that you reach through outbound external links. Idle timeouts of a few seconds close connections that RTB Fabric is about to reuse. Each request then opens a new connection, and failures follow when the accept path saturates.
+ Don't set a low cap on requests per connection. For example, raise NGINX `keepalive_requests` to 10,000 or more.
+ Size the server's listen backlog (`somaxconn`, `tcp_max_syn_backlog`, and the application's accept backlog) for reconnection bursts. Bursts occur when the gateway scales or replaces hosts.

### Set write timeouts close to the request deadline
<a name="best-practices-connections-set-write-and-idle-timeouts-close-to-the-request-deadline"></a>

RTB Fabric abandons a forwarded request when it reaches the 1.5-second deadline, or when the original caller cancels it. Cancellations are often far more frequent than timeouts. Use the following guidelines:
+ Configure write, send, and response timeouts on your HTTP server close to the deadline, for example 2 seconds, not tens of seconds.
+ When RTB Fabric closes a connection, release the socket promptly. Don't block on writing a response that nobody will read.
+ Monitor sockets in `CLOSE_WAIT` and file descriptor usage on your bidders, and set file-descriptor limits with headroom.

**Why it matters** – A server with a long write timeout holds a socket and file descriptor for every abandoned request. Under sustained load, `CLOSE_WAIT` sockets build up until the process reaches its file-descriptor limit and stops accepting connections.

## Downstream proxies and connection limits
<a name="best-practices-connections-proxies"></a>

If you put Envoy, HAProxy, NGINX, or a service mesh in front of your bidders, size its limits for the number of connections that a scaled RTB Fabric gateway opens to you:
+ Expect this number to grow as RTB Fabric scales to meet your traffic. For an estimate for your gateways, contact AWS Support or your account team.
+ Raise maximum connections and circuit-breaker thresholds above their defaults. In Envoy, `max_connections` defaults to 1,024, which is too low for most production bid traffic.
+ When you ask AWS to pre-warm a gateway, include your proxy's connection limits. AWS can then size the gateway fleet to fit your downstream capacity.

## Configure TLS for performance
<a name="best-practices-connections-tls"></a>

For the best latency and throughput, configure requester clients that connect to RTB Fabric to support TLS 1.3, session resumption, and ECDSA certificates. Each one reduces handshake cost, and together they make reconnections much cheaper.
+ **TLS 1.3** – TLS 1.3 completes a full handshake in 1 round trip. TLS 1.2 needs 2. Enable TLS 1.3 in your client's TLS library, and make sure that your client negotiates it. RTB Fabric also supports TLS 1.2 for clients that can't use TLS 1.3.
+ **Session resumption** – RTB Fabric supports session resumption across gateway hosts. A reconnecting client can skip the full handshake, even when it reaches a different host. Enable session tickets and keep the client's session cache enabled. For TLS 1.3, this is pre-shared key (PSK) resumption. Some HTTP clients and proxies disable resumption by default, or lose it when they recreate a connection pool. Make sure that resumption works, for example by checking resumed-session counts in your proxy statistics, or by running `openssl s_client -reconnect`.
+ **ECDSA certificates** – ECDSA handshakes need less computation than RSA handshakes, which lowers tail handshake latency for both the client and the gateway. Make sure that your client accepts ECDSA certificates and offers ECDHE-ECDSA cipher suites. For inbound external links with custom domains, use an ECDSA certificate (for example, P-256) for your domain. If some partners can use only RSA, see [Manage TLS certificates](manage-tls-certificates.md) for how RTB Fabric chooses between ECDSA and RSA certificates.
+ **Handshake capacity** – Treat the TLS handshake rate as a capacity dimension. Reconnection storms, and clients far from the AWS Region, use more handshake capacity for each request. Persistent connections are the most effective way to reduce handshake load.