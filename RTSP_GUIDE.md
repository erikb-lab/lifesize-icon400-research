# Lifesize Icon 400 (`topamino`) — RTSP Streaming Implementation Guide

This guide documents how to implement a live **H.264 RTSP stream** on the **Lifesize Icon 400** (`TI DM8168`, Linux `2.6.37`, firmware `LS_RM3_4.5.7`), based on analysis of the full flash dump (`mtd0`–`mtd8`).

---

## 1. Environment & Firmware Architecture

### Storage & Active Partition Layout
From `mtd2` (`u-boot_env` at `0x70000` in `full_flash`):
- `mtd0`–`mtd2` (`0x00000000`–`0x00080000`) are SPI flash (`u-boot`, `u-boot_env_bak`, `u-boot_env`).
- NAND flash starts at `0x00080000`:
  - `mtd3` `scratch`: `0x00080000` (4 MB)
  - `mtd4` `boot1`: `0x00480000` (20 MB)
  - `mtd5` `root1`: `0x01880000` (458 MiB, `yaffs2`)
  - `mtd6` `boot2`: `0x1e280000` (20 MB)
  - `mtd7` `root2`: `0x1f680000` (458 MiB, `yaffs2`)
  - `mtd8` `data`: `0x3c080000` (64 MiB, `yaffs2`, mounted r/w at `/data`)
- `active_part=2` and `rw=ro`: **`root2` (`mtd7`) is the active read-only rootfs**. Persistent custom scripts/binaries should be stored under **`/data`** unless remounting rootfs.

### On-Device Runtimes & Tools (`/usr/bin`)
- **Available**: `ruby` (**Ruby 1.8.7** with `sblib`, `socket`, `webrick`), `gst-launch-0.10`, `nc`, `v4l2-ctl`, `arm-angstrom-linux-gnueabi-{nm,objcopy,objdump,readelf,size,strings}`.
- **Not installed**: `python`, `gcc`/`g++`, `ffmpeg`, and `gst-rtsp-server` (`libgstrtspserver`).

### Installed GStreamer 0.10 Plugins (`/usr/lib/gstreamer-0.10/`)
- `libgstcoreelements.so`, `libgstcoreindexers.so`, `libgstisomp4.so`, `libgstrtp.so`, `libgstrtpmanager.so`, `libgstrtsp.so`, `libgsttcp.so`, `libgstudp.so`.
- Available elements include `udpsrc`, `udpsink`, `fdsrc`, `appsrc`, `tcpserversink`, `rtph264pay`, `rtph264depay`, `gstrtpbin`, `rtpmp4gpay`.
- Note: `/usr/local/lifesize/comm/gstrtsp` (launched by `/etc/init.d/gstrtsp.init`) is an **RTSP playback client** (`rtspsrc`, listening on `rtsp_gstreamer_socket`), **not** an RTSP server.

### Built-in RTSP Push Client (`SignalingServer`)
- `/usr/local/lifesize/comm/SignalingServer` (`StreamingAdapter.c` / `RtspClient.c`) contains an RTSP `ANNOUNCE` -> `SETUP` -> `RECORD` -> `TEARDOWN` push client targeting `/main-feed.mov` (`H264/90000` + `MP4A-LATM`), configured via `Comm_setStreamingRecordingDetails` (`bIsStreamingEnabled`, `recorderHostName`, `recorderPort`, `recorderKey`, `eRecordingLayout`).
- **Limitation**: Before negotiating RTSP, `StreamingAdapter.c` queries a Lifesize UVC Video Center HTTP(S) endpoint (`"Couldn't get conference properties "`, `"HttpError Code: %d"`), so it does not push to a plain RTSP server directly without emulating that HTTP response.

---

## 2. Hardware H.264 Pipeline & RTP Output Format

```
Camera (vdirect0: 0x00800000 / hdmi0: 0x00020000)
   │
   ▼  VRM.videoRouteManager (/usr/local/lifesize/daemons/videoRouteManager)
VPSS Compositor (Dev_out_enc0: 0x01000000)
   │
   ▼  VENC.Video (/usr/local/lifesize/daemons/vencManager) -> /dev/lsvicp-codec-cmd-XX
VICP M3 Hardware H.264 Encoder (lsvicp.ko)
   │  Produces already-packetized RFC 6184 H.264 RTP packets (<= 1458 bytes)
   ├──► /dev/lsvicp-codec-data-echo-00  (echo tap, used by lsvicpEcho)
   ├──► /dev/lsvicp                     (consumed by MediaServer or vencEncodeTest)
   └──► /dev/lsrtp (commrtp.ko)         (kernel-mode UDP send on connected socket)
```

### Verified Packet Format (`/usr/local/lifesize/bin/lsvicpEcho`)
Disassembly of `lsvicpEcho` (6,704 bytes) confirms:
- Opens `/dev/lsvicp-codec-data-echo-%02d` (e.g., `/dev/lsvicp-codec-data-echo-00`).
- Calls `read(fd, buf, 1458)` (`0x5b2` bytes) and writes each packet directly into a `.pcap` file after a 16-byte pcap packet header and a dummy 42-byte Ethernet/IPv4/UDP header.
- Each `read()` returns **one complete raw RTP packet** (RFC 3550 + RFC 6184 H.264) with no custom framing header.

---

## 3. Recommended Strategy: Lightweight On-Device RTSP 1.0 Server

Because the hardware encoder (`lsvicp`) **already outputs RFC 6184 H.264 RTP packets**, there is **no need** for `ffmpeg`, `gst-rtsp-server`, or software re-encoding. You only need to:
1. Keep the hardware H.264 encoder active.
2. Run a small RTSP 1.0 TCP server (in Ruby 1.8.7 or a cross-compiled static/EABI C binary) on port `8554` (or `554`) that handles `OPTIONS`, `DESCRIBE`, `SETUP`, `PLAY`, and `TEARDOWN`, and forwards the raw RTP packets over **RTSP-over-TCP interleaved (`$`)** or **UDP**.

### Step 1: Choose & Verify the RTP Feed on the Live Device

#### Option A — SIP Self-Call Feed (Already Confirmed Working)
Per existing device findings:
1. Pre-bind UDP `127.0.0.1:50000` (RTP) and `127.0.0.1:50001` (RTCP) **before** initiating the SIP self-call `INVITE` (prevents ICMP port-unreachable teardown).
2. `commrtp.ko` (`/dev/lsrtp`) sends H.264 RTP packets over loopback (`lo`) to `127.0.0.1:50000`.
3. Your RTSP server reads RTP packets from the `UDPSocket` bound to `127.0.0.1:50000`.

#### Option B — Direct Switchboard `VRM` + `VENC` (No SIP Call)
You can drive the video router and hardware encoder directly over Switchboard (`sblib.rb` / `rbshell`), without placing a SIP call:

1. **Inspect live VRM configuration during a normal call** to grab the exact `compositorId` and enum integers used on `topamino`:
   ```sh
   /usr/local/lifesize/bin/dumpvrmconfig.sh /tmp/vrm.cfg
   /usr/local/lifesize/bin/dumpvrmgraph.sh /tmp/vrm.dot
   ```
2. **Route camera input (`Dev_in_vdirect0 = 0x00800000`, or `Dev_in_hdmi0 = 0x00020000`) to `VRM.videoRouteManager`** (`VRM_client.rb` / `VRM_specs.rb`):
   - `VRM_InputActive(transId, 0x00800000, 1)`
   - `r = VRM_StyleTemplateCreate(w, h, 0, [[0, 0, w, h, 0, 0, 0]])` -> `r.outStyleId`
   - `VRM_StyleDisplay(transId, compositorId, styleId, 0, 0, [0x00800000])`
3. **Open & configure H.264 encoder via `VENC.Video`** (`VENC_client.rb` / `VENC_specs.rb`):
   - `VENC_AddChannel_new(transID, confID, callID, syncKey, confRes, videoCodec)` (or `VENC_AddChannelTest(transID, encoderID, confRes, videoCodec)`) -> wait for `VENC_AddChannelDone(transID, handle)`
   - `VENC_ConfigureH264Channel(transID, handle, venc_common_caps, h264Params)`:
     - `venc_common_caps = [bitRate, is_auto, mtuSize, channelType]`
     - `h264Params = [eProfile, eLevel, uiCustomMaxMBPS, uiCustomMaxFS, uiCustomMaxDPB, uiCustomMaxBRandCPB, uiStaticMaxMBPS, width, height, frame_rate, max_fps, aspect_ratio, rtsp_stream, iframe_interval]`
     - Notice `rtsp_stream` and `iframe_interval` are native fields in `H264Parameters_t`.
   - Call `VENC_GenerateIntraFrame(transID, handle)` whenever a new RTSP client sends `PLAY`.
4. **Capture the RTP stream on-device and verify which tap works without `MediaServer`**:
   - Test `/dev/lsvicp-codec-data-echo-00` first:
     ```sh
     /usr/local/lifesize/bin/lsvicpEcho 0 /tmp/test.pcap
     ```
   - **Important check**: Confirm on the live unit whether `lsvicp.ko` populates `/dev/lsvicp-codec-data-echo-00` when nothing is draining `/dev/lsvicp` / `commrtp.ko`. If the echo ring only populates when packets are popped from `/dev/lsvicp`, stop `MediaServer` and `SignalingServer` (as `vencEncodeTest` instructs: `"Note: Kill SignalingServer and MediaServer first"`) and read directly from `/dev/lsvicp` instead.

---

### Step 2: Inspect Live RTP Packets & Extract SPS/PPS

Before building the RTSP server, inspect a few incoming RTP packets (from `127.0.0.1:50000` or `/dev/lsvicp-codec-data-echo-00`):
1. **Payload Type (PT)**: Byte `1` masked with `0x7f` (`pkt[1] & 0x7f`). Either advertise this exact PT in the SDP or rewrite `pkt[1] = (pkt[1] & 0x80) | 96` in the forwarder so PT is always `96`.
2. **H.264 NAL Units (RFC 6184)** starting at byte `12` (assuming `CC = pkt[0] & 0x0f == 0` and no extension bit `X = pkt[0] & 0x10 == 0`; handle CSRC/ext offset cleanly as `12 + 4*cc + ext_len`):
   - `nal_type = payload[0] & 0x1f`
   - `7`: SPS (Single NAL)
   - `8`: PPS (Single NAL)
   - `24` (STAP-A): multiple length-prefixed NALs inside one RTP packet (often carries SPS + PPS together)
   - `28` (FU-A): fragmented NAL (e.g., IDR slice)
3. Base64-encode the captured SPS and PPS NALs for SDP `sprop-parameter-sets=<sps_b64>,<pps_b64>`, and derive `profile-level-id` from `SPS[1..3]` as 6 hex digits (e.g. `42802a`).

---

### Step 3: Implement the RTSP 1.0 Server (`/data/rtsp_server.rb`)

Ruby 1.8.7 (`TCPServer`, `UDPSocket`, `Thread`, `Queue`) is pre-installed and fast enough to forward ~300–600 RTP packets/sec with minimal CPU since no encoding/decoding happens on the ARM core.

#### Protocol Behavior to Implement
Listen on `0.0.0.0:8554` (avoiding privileged port `554` unless running as root, which is fine too) and handle per-client RTSP requests (`\r\n\r\n` terminated, echo `CSeq` in every response):

1. **`OPTIONS`**:
   ```http
   RTSP/1.0 200 OK
   CSeq: <cseq>
   Public: OPTIONS, DESCRIBE, SETUP, PLAY, TEARDOWN
   ```
2. **`DESCRIBE`**:
   Return `Content-Type: application/sdp` and `Content-Length: <bytes>`:
   ```sdp
   v=0
   o=- 0 0 IN IP4 <local_ip>
   s=Lifesize Icon 400
   c=IN IP4 <local_ip>
   t=0 0
   m=video 0 RTP/AVP 96
   a=rtpmap:96 H264/90000
   a=fmtp:96 packetization-mode=1;profile-level-id=<hex>;sprop-parameter-sets=<sps_b64>,<pps_b64>
   a=control:trackID=0
   ```
   *(If SPS/PPS aren't cached yet when `DESCRIBE` arrives, wait briefly for an intra frame or omit `sprop-parameter-sets` and trigger an IDR on `PLAY` so in-band SPS/PPS initializes the decoder.)*
3. **`SETUP`**:
   Parse the `Transport:` request header:
   - **TCP interleaved** (`RTP/AVP/TCP` with `interleaved=0-1`):
     - Reply `Transport: RTP/AVP/TCP;unicast;interleaved=0-1` and `Session: <session_id>`.
     - Send each RTP packet over the client's TCP socket prefixed by 4 bytes:
       `["$", 0, pkt.length].pack("CCn") + pkt`
   - **UDP** (`client_port=<rtp_port>-<rtcp_port>`):
     - Reply `Transport: RTP/AVP;unicast;client_port=<rtp_port>-<rtcp_port>;server_port=50002-50003` and `Session: <session_id>`.
     - Send each RTP packet via `UDPSocket#send(pkt, 0, client_ip, rtp_port)`.
4. **`PLAY`**:
   - Add the client's outbound queue to the broadcaster list.
   - Optionally call `VENC_GenerateIntraFrame(transID, handle)` (if controlling `VENC` directly) or inject cached SPS/PPS packets first so decoders lock immediately.
   - Reply `200 OK` with `Session: <session_id>` and `RTP-Info: url=rtsp://<host>:8554/stream/trackID=0;seq=<seq>;rtptime=<ts>`.
5. **`TEARDOWN` / Socket EOF / Write Error**:
   - Remove the client from the broadcaster list and close its socket.

> **Important RTSP-over-TCP Tip**: When streaming TCP-interleaved (`$`), clients may still send `GET_PARAMETER` or RTCP receiver reports (`$` on channel `1`) while `PLAY` is active. Run a non-blocking read loop (or separate reader thread per client) so incoming TCP data doesn't stall the socket buffer, and guard TCP writes with a mutex per client.

---

### Step 4: Test & Deploy

1. Copy `/data/rtsp_server.rb` onto the Icon 400 and run it:
   ```sh
   ruby /data/rtsp_server.rb
   ```
2. Test from a LAN machine with both TCP and UDP transports:
   ```sh
   ffplay -rtsp_transport tcp rtsp://<icon400-ip>:8554/stream
   ffplay -rtsp_transport udp rtsp://<icon400-ip>:8554/stream
   ```
3. Once stable, optionally integrate:
   - **GStreamer fallback/muxing** (if you ever want to re-serve via `gst-launch-0.10` or add audio via `arecord`/ALSA + `rtpmp4gpay`).
   - **VISCA PTZ** control (`/dev/ttyS2` / `vdirect_camera` or Switchboard `Camera.control`) alongside the RTSP endpoint.
