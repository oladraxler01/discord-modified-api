# Prompt: help me finish my TCP/UDP chat-app networking assignment

Copy everything below this line into your AI coding agent (Claude Code, etc.), then open your project folder.

---

You are helping me finish a university assignment (400 level, Data Communication and Networking):
**"Design, implementation and cloud deployment of a multi-user TCP chat application."**
I already have a chat app (frontend and backend). My lecturer approved **Render** for hosting. Work in my
existing project and language. Explain what you do, because **I must defend every part live**: the
lecturer asks questions, may make me change the listening port live, diagnose a failed connection,
explain a Wireshark capture, or show message framing.

Work in small steps. After each step, tell me exactly what to run, what I should see, and what to say
about it in the viva.

## 1. What the assignment requires (check each item off)

1. A **chat server** that accepts and manages **multiple TCP clients** (raw TCP sockets, not only HTTP).
2. A **client** that connects over TCP. A browser UI may use **WebSockets**, but I must explain that WebSockets run over TCP.
3. **Usernames** (validated and unique), real-time text between ≥2 users, group chat and/or DMs.
4. Handle **connect, normal disconnect (FIN) and abrupt termination (RST)**, with server-side cleanup and logging.
5. A **documented message format** and explicit **message framing** (newline-delimited JSON or length-prefix) that survives **messages split across TCP reads** and **several messages combined in one read**.
6. **Validate input**: malformed input must never crash the server. Keep connection and error logs.
7. Test **≥3 simultaneous clients**, including one **reconnecting** while the others stay connected.
8. **Four Wireshark experiments** (§5 below) with saved `.pcapng` files and annotated screenshots.
9. A **separate UDP sender/receiver** (not replacing the chat): **≥100 numbered messages** with UDP and with TCP, under **baseline** and **controlled-loss** conditions. Record counts, order, latency and recovery, and say what the results do and don't prove.
10. **Cloud deployment**: public URL, architecture diagram, step-by-step deploy instructions, evidence of 2 users chatting, firewall/ports, TLS, environment variables (no secrets in Git), start/restart/stop/cleanup, free-tier cost statement.
11. A **report** answering 7 questions: why TCP for chat; TCP guarantees; TCP vs UDP; which chat parts could use UDP; what happens when UDP is lost or reordered; how sockets and ports enable process-to-process communication; what happens when a client disconnects. Plus: why TCP needs application framing, what TCP can't guarantee after a failure, and how my captures support my conclusions.

## 2. The architecture to build (this design is proven to work)

### 2.1 Core: a raw TCP chat server
- Use the language's real socket API: Node `net.createServer`, Python `socket` or `asyncio.start_server`.
- Listen on **port 5000** (configurable with an env var such as `TCP_PORT`, so I can change it live).
- Keep one record per connection: `{ socket, username, buffer }`. Each client is one TCP connection, identified by the 4-tuple *(client IP, client port, server IP, server port)*.
- Per-socket options: disable Nagle (`TCP_NODELAY`), enable **keep-alive** (~30 s), idle timeout (~5 min).
- Lifecycle handlers:
  - **FIN received** (Node `'end'`, Python `recv` returns `b""`): polite close. Log `peer_fin_received`, then close our side.
  - **RST** (Node `'error'` with `ECONNRESET`, Python `ConnectionResetError`): abrupt close. Log `connection_reset`.
  - **Close** (one single place): remove the user from the map, broadcast `{"type":"left","reason":...}`, log `connection_closed` with the reason.
- Graceful shutdown on SIGINT/SIGTERM: tell clients, close each socket (FIN), close the listener.
- Wrap each message handler in try/catch so one bad client can't crash the server.

### 2.2 Message protocol: newline-delimited JSON (NDJSON)
- One JSON object per line, ending in `\n`. Write a `PROTOCOL.md`.
- Client → server: `hello{username}`, `msg{text}`, `dm{to,text}`, `list`, `ping{t}`, `bye`.
- Server → client: `welcome{username, client{ip,port}, server{ip,port}, users, history}`, `msg{seq,from,text,ts}`, `dm`, `joined`, `left{reason}`, `users`, `pong{t}`, `error{code,message}`.
- **Framing decoder**: append each received chunk to a buffer, split on `\n`, parse each complete line, and keep the leftover partial line for the next read. Use a UTF-8 stream decoder so an emoji split across reads isn't corrupted. Reject lines over ~16 KiB (and close the connection). Accept `\r\n` so `nc`/`telnet` work.
- Validation: username `^[A-Za-z0-9_-]{2,20}$`, unique ignoring case; text 1–1000 chars. On bad input, reply `error{code}` (`malformed`, `not_identified`, `invalid_username`, `username_taken`, `invalid_text`, `unknown_type`). After ~10 errors, close the connection.

### 2.3 A command-line client
`client --host H --port P --name N`. It prints its own and the server's IP:port on connect. Commands: text = group message, `/dm user text`, `/users`, `/ping` (prints RTT), `/quit` (graceful, FIN), `/crash` (abrupt, RST: Node `socket.resetAndDestroy()`, Python `SO_LINGER` with 0 then `close()`).

### 2.4 Automated tests
Framing tests (split, one byte at a time, combined, 1.5 frames, emoji split, invalid JSON, oversize). Integration tests against a real server on a random port: 3 clients, reconnect, RST detected, malformed input doesn't crash it, real split/combined TCP writes.

## 3. Hosting on Render: the rules and how to get around them

**Render facts (this is where most people get stuck):**
- A Render **Web Service exposes ONE public port: HTTPS 443** (HTTP 80 redirects). Traffic reaches your app on **`$PORT`**, which Render sets. You **must** listen on `0.0.0.0:$PORT`.
- **Raw TCP (e.g. 5000) and UDP can't be reached from the internet on Render.** A `dgram`/UDP server on Render never receives anything from outside.
- **Fix: a WebSocket gateway in the same service.**
  ```
  browser / CLI --WSS (TLS over TCP 443)--> Render edge --> gateway on $PORT --raw TCP--> chat server 127.0.0.1:5000
  ```
  - Start the TCP chat server on `127.0.0.1:5000` (internal only) **and** an HTTP + WebSocket server on `$PORT`, in **one process** (one start command).
  - For **each** WebSocket user, the gateway opens **its own TCP socket** to the chat server and relays messages: 1 WebSocket message = 1 NDJSON line on TCP, and back again. So every user is still a real TCP connection to my server.
  - Serve the chat web page at `/` and a health check at `/health`. Ping WebSockets every ~25 s so Render's proxy doesn't drop idle ones.
- Render settings: New → Web Service → repo → branch → Build `npm install` (or `pip install -r requirements.txt`) → Start (e.g. `node tcp-chat/gateway.js` / `python gateway.py`) → Instance **Free** → Health check `/health`. No secrets needed.
- **Common Render errors and fixes:**
  - "No open ports detected" / deploy timeout: you're not listening on `process.env.PORT` / `os.environ["PORT"]`, or not on `0.0.0.0`.
  - `EADDRINUSE`: two listeners on the same port (often the TCP server and HTTP server both on `$PORT`, or a second instance locally). Keep the TCP server on 5000 and HTTP/WS on `$PORT`.
  - Logs full of `malformed` / `Invalid JSON` from `127.0.0.1`: that's **Render's internal port scanner** probing the TCP port. Harmless, and it actually proves the validation works. Mention it in the report.
  - The free instance **sleeps after ~15 min idle**, and the first request takes ~50 s. Open the URL a minute before the demo.
  - A browser on HTTPS **must** use `wss://` (same host, path `/ws`), not `ws://`.
  - The microphone (voice notes and calls) only works on **HTTPS** or `localhost`.
  - In-memory state resets on every deploy, restart or sleep.

## 4. UDP: three parts (each one has a different purpose)

### 4.1 Separate UDP vs TCP comparison tool (required by the assignment)
- `receiver --proto udp|tcp --port 6001|6002 --label X` and `sender --proto udp|tcp --count 100 --interval 20 --label X`.
- Each message is `{"type":"data","seq":n,"sentAt":ms}`. UDP = one datagram per message (no framing needed); TCP uses the same NDJSON framing.
- The receiver echoes each message, so the sender measures RTT with **one clock**, and records received, unique, missing, duplicates and out-of-order. An `end` marker (sent several times for UDP) plus an idle timeout triggers the summary. Save JSON and CSV, and add a `summarize` script that prints a Markdown table.
- Add a `--pause N` option: connect first, then count down N seconds before sending. This lets you **switch packet loss on after the TCP handshake**. On Windows loopback, a lost SYN gives `ETIMEDOUT` instead of being retried.
- Expected result under 10% loss: **UDP ≈ 85–90/100 with missing sequence numbers and no recovery; TCP 100/100 in order, with higher max RTT** (retransmissions).

### 4.2 Live UDP voice call in the web app (WebRTC)
- **Signalling over TCP**: `{"type":"call","to":X,"signal":{kind: offer|answer|candidate|hangup|decline|busy}}` relayed by the TCP chat server.
- **Voice over UDP**: `RTCPeerConnection` with STUN `stun:stun.l.google.com:19302`. Audio (Opus/RTP) goes **directly between the two devices**, not through Render.
- Show live `getStats()` in the call panel: transport (UDP host/srflx/relay), local and remote IP:port, packets sent/received/**lost**, loss %, jitter, RTT, kbps, codec.
- **Reality check**: phone hotspots, mobile data and Windows Firewall often **block direct UDP** (ICE "failed", or "connected" then 0 packets). Fixes:
  - (a) both devices on the same normal Wi-Fi, firewall allowed;
  - (b) a **TURN relay** (Metered/ExpressTURN free tiers) via env vars `TURN_URLS`, `TURN_USERNAME`, `TURN_CREDENTIAL`, served to the page from `/ice`;
  - (c) **automatic fallback**: if not connected within ~8 s, or the state is failed/disconnected for 5 s, stream 20 ms PCM frames (16 kHz, base64) through the TCP chat server as `signal.kind="audio"`. Show "Transport: TCP relay (fallback)". The call then always works, but that path is TCP.

### 4.3 Guaranteed-visible UDP voice demo (for Wireshark)
- A small program per person: `udp-call --name A --port 7001 --peer 127.0.0.1:7002 --web 8081` (and the mirror for B).
- The browser page at `http://localhost:8081` captures the mic (16 kHz, 20 ms = 320 samples) and sends it over WebSocket to the local process. That process sends **one UDP datagram per frame**: header `"VC" | seq u32 | timestamp u32 | sentAt f64` + 640 bytes PCM. The receiver computes lost, out-of-order, duplicates and RFC 3550 jitter, and plays the audio.
- It never "disconnects" (UDP is connectionless) and works between two laptops on the same Wi-Fi with `--peer <other IP>:7002`.

## 5. Wireshark experiments (Windows: install Npcap with "Support loopback traffic")

| Experiment | How | Filter | What to show |
|---|---|---|---|
| 1 Handshake | Capture on **Adapter for loopback traffic capture**, connect a client, send hello, `/quit` | `tcp.port == 5000` | SYN / SYN-ACK / ACK, client ephemeral port → 5000. Untick *Edit → Preferences → Protocols → TCP → Relative sequence numbers* to show real ISNs (ack = isn + 1). MSS, window scale, SACK. Hello frame length = JSON + 1 (`\n`). Keep-alive probes every 30 s |
| 2 Loss and retransmission | Linux: `tc qdisc add dev lo root netem loss 10%`. Windows: **clumsy** (run as admin), filter `outbound and ip.DstAddr >= 127.0.0.1 and ip.DstAddr <= 127.255.255.255 and (tcp.DstPort == 5000 or tcp.SrcPort == 5000)`, Drop 10%, started during the `--pause` countdown | `tcp.analysis.retransmission \|\| tcp.analysis.duplicate_ack` | Dup ACK, Fast Retransmission, RTO Retransmission (same seq number). All messages still arrive, but RTT max jumps (e.g. 0.9 ms → 166 ms avg, 8 s max) |
| 3 FIN vs RST | One client `/quit`, another `/crash` | `tcp.flags.fin == 1 \|\| tcp.flags.reset == 1` | FIN,ACK / ACK / FIN,ACK / ACK vs a single RST. Server log `peer_fin_received` vs `ECONNRESET` → `connection_reset`, with cleanup in both cases |
| 4 Flow control and performance | Bench: N sequential pings (RTT) + burst of 500 messages (throughput), normal vs 10% loss (or local vs cloud) | `tcp.port == 5000` | Window value × window scale = calculated window (e.g. 8371 × 256 ≈ 2 MB), shrinking during the burst. RTT dominates chat performance |
| UDP vs TCP | Comparison tool, clumsy filter adds `udp.DstPort == 6001 or udp.SrcPort == 6001 or tcp.DstPort == 6002 or tcp.SrcPort == 6002` | `udp.port == 6001 \|\| tcp.port == 6002` | UDP: no handshake, no ACKs, no retransmissions. TCP: SYN, ACKs, retransmissions |
| Live site | Capture on **Wi-Fi** | `tls.handshake.extensions_server_name contains "onrender"` → right-click Client Hello → Conversation Filter → TCP | Handshake to **443**, real internet RTT (SYN → SYN-ACK, ~200 ms), Client Hello (SNI), encrypted Application Data, FIN. Content is encrypted, which is why the detailed analysis is done on the local plaintext server |
| UDP voice | Loopback (same laptop) or Wi-Fi (two laptops) | `udp.port == 7001 \|\| udp.port == 7002` or `udp && !dns && !mdns && !ssdp && !quic` | ~50 packets/s each way, no ACKs. For WebRTC: *Analyze → Enabled Protocols → rtp_udp*, then *Telephony → RTP → RTP Streams* (lost, jitter) |

Gotchas:
- Port 6002 is shown as "X11". Untick X11 under *Analyze → Enabled Protocols*.
- UDP on port 443 from the browser is **QUIC** (HTTP/3), not my app.
- Always stop clumsy afterwards.

## 6. Viva / lecturer questions: make sure I can answer these

- **Transport layer:** delivers data **process to process** (ports), on top of the network layer's **host to host** delivery (IP). TCP and UDP are both transport-layer protocols.
- **TCP** (Transmission Control Protocol): connection-oriented (3-way handshake), reliable (sequence numbers, ACKs, retransmission), in-order, flow control (receive window), congestion control, orderly close (FIN). A **byte stream**, so it needs application framing.
- **UDP** (User Datagram Protocol): connectionless, no ACKs, no retransmission, no ordering, 8-byte header, keeps message boundaries. Good for voice/video, typing indicators and presence, where late data is useless.
- **SYN / ACK / FIN / RST / PSH**: Synchronize (start, with ISN), Acknowledgment, Finish (polite close), Reset (abort), Push (deliver now).
- **IP address vs port vs socket vs URL vs WebSocket URL:**
  - **IP address** finds the computer.
  - **Port** finds the program on that computer (16-bit, e.g. 5000).
  - A **socket** is the OS endpoint a program uses: (IP, port, protocol). A **TCP connection** is identified by the **4-tuple** (client IP, client port, server IP, server port), which is why many clients share server port 5000.
  - A **listening socket** accepts connections; each `accept` creates a new **connected socket** per client. The client's port is an **ephemeral port** chosen by the OS.
  - A **URL** (`https://app.onrender.com/path`) is an application-level address: scheme + host + optional port + path. The browser resolves the host with **DNS** to an IP and uses the default port (443 for https/wss, 80 for http/ws), then opens a TCP socket to it.
  - A **WebSocket URL** (`wss://app.onrender.com/ws`) starts as an HTTP request on a TCP (+ TLS) connection, gets `101 Switching Protocols`, then carries WebSocket frames (which have their own length-based framing) on that **same TCP connection**. So WebSocket = an application protocol **over TCP**, not a different transport.
- **Why framing:** TCP doesn't preserve `write()` boundaries. One read can hold half a message or several messages. Show the 34-byte hello (33 JSON + `\n`) in Wireshark, and a big segment holding many frames.
- **What TCP can't guarantee after a failure:** an ACK only means the peer's OS received the bytes, not that the app processed them. The sender can't know which of its last messages were handled. Silent failures are only detected by keep-alive or timeouts. A new connection is a new stream (no replay).
- **Errors to recognise:** `ECONNREFUSED` = nothing listening on that port. `EADDRINUSE` = port already used. `ETIMEDOUT` = packets not getting through (firewall, loss). `ECONNRESET` = peer sent RST.
- **Live port change:** `TCP_PORT=6000` (PowerShell: `$env:TCP_PORT=6000`), restart, and connect the client with `--port 6000`.
- **Why Render needed a gateway:** only 443 is public, so WebSocket over TLS carries users in, and the gateway turns each one into a real TCP connection to the chat server. TLS terminates at Render's edge. Render can't do UDP, so UDP is demonstrated locally (comparison tool, udp-call) and with WebRTC peer-to-peer in the app.

## 7. Report (keep it ~20–25 pages)
Title page; Introduction and objectives; Requirements table; Architecture (diagram); Implementation and protocol (framing, message table, validation); TCP vs UDP analysis (7 questions + 3 extras); Testing (automated test list, multi-user screenshots); the 4 experiments plus the UDP comparison (each: setup, screenshot, short table, 3–5 line explanation); Cloud deployment (diagram, steps, security, cost $0 on Render free, evidence of 2 users on different networks); Challenges and limitations; Conclusion; References (RFC 9293 TCP, RFC 768 UDP, RFC 6455 WebSocket, Kurose & Ross ch. 3). Appendix: commands, filters, list of `.pcapng` files.

Start by inspecting my project and telling me which items from §1 are already done, which are missing, and the order you'll do them in. Then build one item at a time.
