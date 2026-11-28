# AGENTS.md — AllOverTheWorld

Context and engineering reference for AI coding agents working in this repository.

## Project Overview

**AllOverTheWorld** is a multithreaded, low-latency remote desktop application written in Python. It streams a Host desktop (Windows via `dxcam`/DXGI, or macOS/Linux fallback via `mss`) to a cross-platform **PyQt6** Client over two raw TCP sockets, using a custom "Dirty Rectangles" raw-`zlib` delta pipeline for video and length-prefixed JSON for input events. Authentication uses TOTP (Google Authenticator / Base32) with asynchronous SMTP login alerts.

## Repository Layout

```text
AllOverTheWorld/
├── host/
│   ├── main.py              # Entry point: TOTP handshake, dual TCP listeners (5050/5051), SMTP alerts
│   ├── video_thread.py      # Screen capture (dxcam/mss), dirty-rectangle diffing (cv2.boundingRect), zlib compression & binary framing
│   ├── input_thread.py      # Input socket reader, OS modifier translation (Mac <-> Win), pynput execution
│   ├── setup_auth.py        # One-time Base32 TOTP secret & QR code generator (outputs authenticator_qr.png)
│   ├── email_template.txt   # Plain-text template for SMTP connection alerts ({client_ip}, {client_os}, {timestamp})
│   ├── .env.example         # Template for required host environment variables
│   └── .env                 # Local secrets (gitignored — NEVER commit)
├── client/
│   └── client.py            # PyQt6 GUI client: AuthDialog, VideoReceiverThread (QThread), RemoteDesktopClient
├── requirements.txt         # Python dependencies (note: dxcam is win32-only via environment marker)
├── README.md                # Project documentation
├── .gitignore               # Ignores .DS_Store, */__pycache__, authenticator_qr.png, host/.env
└── env/                     # Local Python virtual environment (do not stage or commit)
```

## Architecture & Wire Protocols

### Dual-Socket Model
- **Port 5050 — Video Stream (`host/video_thread.py` <-> `VideoReceiverThread` in `client/client.py`)**
  - **Auth Handshake:** Client sends `struct.pack(">L", len(payload)) + payload`, where `payload` is UTF-8 JSON `{"token": "<6-digit TOTP>", "client_os": "mac"|"windows"}` (max 1024 bytes). Server closes the socket immediately on failure.
  - **Video Frames:** Host streams variable-size delta patches prefixed with a fixed **12-byte big-endian header**:
    `struct.pack(">LHHHH", size, x, y, w, h)` (`size`: 4B unsigned int, `x, y, w, h`: 2B unsigned shorts) followed by `size` bytes of `zlib`-compressed (`level=1`) contiguous BGR `uint8` pixel data (`h * w * 3` bytes uncompressed). Client decompresses via `zlib.decompress` and reshapes to `(h, w, 3)`.
  - **First Frame Contract:** The first frame sent after connection is always the full screen (`x=0, y=0, w=host_w, h=host_h`). The client uses this first patch's `w, h` to initialize `self.master_canvas`, `self.host_width`, and `self.host_height`.
  - **Delta Pipeline:** Subsequent frames compute `cv2.absdiff(curr_frame, prev_frame)` -> grayscale -> `cv2.threshold(..., 15, 255, THRESH_BINARY)` -> `cv2.boundingRect(thresh)`. If `bw == 0 or bh == 0`, nothing is sent. Otherwise, the bounding box is padded by 2px on each side (clamped to frame bounds) to preserve anti-aliased text edges.

- **Port 5051 — Input Stream (`host/input_thread.py` <-> `RemoteDesktopClient` in `client/client.py`)**
  - **Auth Handshake:** Same 4-byte length-prefixed JSON TOTP handshake. Only the Input Server triggers `send_alert_email` (in a daemon thread) to avoid duplicate emails per session.
  - **Input Commands:** Client sends `struct.pack(">L", len(payload)) + payload` (`MAX_COMMAND_SIZE = 2048` bytes on host). JSON payloads include `"client_os"` and `"action"`:
    - `{"action": "move", "x": int, "y": int}`
    - `{"action": "mouse_down" | "mouse_up", "button": "left" | "right", "x": int, "y": int}`
    - `{"action": "scroll", "dx": float, "dy": float}` (PyQt `angleDelta() / 120.0`)
    - `{"action": "key_down" | "key_up", "key": str}`

## Platform & Implementation Conventions

- **Windows DPI Awareness:** Both `host/video_thread.py` and `host/input_thread.py` call `SetProcessDpiAwarenessContext(-4)` (fallback `SetProcessDPIAware()`) at import time so screen capture coordinates and `pynput` mouse coordinates use native physical pixels.
- **DirectX / `dxcam` Cleanup:** On Windows, `video_stream_worker` must always `camera.stop()` and `del camera` inside `finally` before closing the socket to avoid DXGI/GPU deadlocks on subsequent client reconnects.
- **Socket Teardown:** Host workers explicitly catch `(ConnectionResetError, BrokenPipeError, ConnectionAbortedError, OSError)` (including Windows Error 10053) and call `client_socket.shutdown(socket.SHUT_RDWR)` followed by `client_socket.close()`. Listeners set `SO_REUSEADDR`.
- **Cross-Platform Key Translation:** `host/input_thread.py` maps modifiers bidirectionally via `MAC_TO_WIN_MAP` and `WIN_TO_MAC_MAP` (`cmd` <-> `ctrl`) using `client_os` from each command and `HOST_OS` detected at startup.
- **Coordinate Letterboxing:** `RemoteDesktopClient.translate_coordinates` subtracts centering offsets (`(lbl_w - pix_w) // 2`, `(lbl_h - pix_h) // 2`), drops clicks on black bars, and scales to `(host_width, host_height)`.
- **Environment Loading:** `host/main.py` loads `host/.env` relative to `__file__` first, then falls back to CWD `.env`. Required variables: `TOTP_SECRET_KEY`, `EMAIL_PASSWORD`, `EMAIL_SENDER`, `EMAIL_RECEIVER` (comma-separated list).

## Running & Development

Use the project virtual environment (`./env/bin/python` on macOS/Linux) when running local checks.

```bash
# Host server (run from repo root or host/)
python host/main.py

# Client GUI (prompts for 6-digit TOTP via AuthDialog if --code is omitted)
python client/client.py <HOST_IP>
python client/client.py <HOST_IP> --code 123456

# Generate a new TOTP secret and authenticator_qr.png
python host/setup_auth.py
```

- **Tests:** There is currently no automated test suite in the repository. Validate changes via syntax/import checks (`python -m py_compile ...`) and targeted unit/protocol checks.
- **Secrets:** Never print, log, or commit values from `host/.env` or `authenticator_qr.png`.

## Known Quirks & Debugging Watchpoints

Keep these in mind when diagnosing bugs:
1. **macOS Qt Modifier Swap (`client/client.py:_get_key_name`):** On macOS, Qt swaps `Control` and `Meta` by default (`Qt.Key.Key_Control` = Command, `Qt.Key.Key_Meta` = Control), which can invert `cmd`/`ctrl` mapping when combined with `MAC_TO_WIN_MAP` in `host/input_thread.py`.
2. **Handshake Partial Reads (`host/main.py:authenticate_client`):** Uses raw `client_socket.recv(4)` and `client_socket.recv(msglen)` instead of `recvall`, which can fail on fragmented TCP packets.
3. **Video Loop CPU Spin (`host/video_thread.py`):** When `curr_frame is None` or no pixels change (`bw == 0 or bh == 0`), the `while True` loop immediately `continue`s without yielding/sleeping, which can peg a CPU core (especially on the `mss` path).
4. **Concurrent Video Clients (`host/main.py` / `host/video_thread.py`):** Each accepted connection on Port 5050 spawns a new `video_stream_worker` without limiting concurrent sessions; multiple `dxcam` instances on Windows can conflict.
