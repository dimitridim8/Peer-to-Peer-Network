## CNT Project README

This project is a Java implementation of a BitTorrent-style peer that coordinates with other peers to share a file. Each peer reads common settings and the peer list from the config files, brings up a server on its assigned port, and then connects to other peers to exchange pieces until everyone has a full copy of the target file.

### How it works
- Implements the full handshake and message flow (handshake, bitfield, interested/not interested, choke/unchoke, have, request, piece).
- Preferred and optimistic choking intervals come from `resources/Common.cfg`, driving which peers get bandwidth.
- `PieceManager` keeps the bitfield in sync with disk, tracks outstanding requests, and writes completed pieces.
- `ConnectionManager` maintains all sockets, schedules choke/unchoke decisions, and routes protocol messages through `MessageHandler`.
- `PeerLogger` writes human-readable logs under `peer_<id>/` so you can trace connections, requests, and completions.

### Repository layout
- `src/peer`: implementation (protocol, networking, config parsing, logging, piece management).
- `resources/Common.cfg`: global settings like neighbor counts, file name, size, and piece size.
- `resources/PeerInfo.cfg`: peer IDs, hostnames, ports, and whether each peer starts with the complete file.
- `run.sh`: compiles the sources to `out/` and launches one or more peers.
- `peer_<id>/`: per-peer working folders created at runtime with logs and downloaded pieces.

### Running the peers
1. Ensure Java is available on your PATH.
2. Optionally set `CONFIG_DIR` to point at an alternate config directory (defaults to `resources`).
3. Start one or more peers by ID as listed in `PeerInfo.cfg`:
   ```bash
   ./run.sh 1001 1002 1003
   ```
   Each peer will compile the code (if needed), read the configs, create its `peer_<id>/` folder, and begin exchanging pieces with the others until the file is fully replicated.

### Configuration notes
- Tune `NumberOfPreferredNeighbors`, `UnchokingInterval`, and `OptimisticUnchokingInterval` in `Common.cfg` to adjust choking behavior.
- `FileName`, `FileSize`, and `PieceSize` determine how the file is sliced; `PieceManager` computes the piece count from these values.
- Update `PeerInfo.cfg` to add/remove peers or change which one seeds the file (`hasFile` flag).
