# lagi dengerin lagu apa mas? | medium

*The guy is listening to music through his old, broken Bluetooth earbuds. I captured the traffic. Can you help find out what song he is actually listening to?*

**Flag format:** `PETIR{artist_songname}`
Examples: `PETIR{Radiohead_Creep}` | `PETIR{Tame Impala_The Less I Know The Better}`
*Note: If you already have the song but don't know the artist, pc the author.*

**Attachment:** `whatSong.pcapng`
**Author:** wavess

**Solution:**

I analyzed the `.pcapng` with `capinfos`:

![](../assets/regen_2234dfee2e.png)

`whatSong.pcapng` is a merge of 2 pcap files, with 2 interfaces: Bluetooth and Ethernet.

![](../assets/regen_dc7dd13411.png)

With help from AI, I looked at the payload bytes of each packet and found SBC audio data (Bluetooth's audio codec) in the stream. Byte `0x9c` is the sync word, and `0x34` means bitpool = 52. But Bluetooth frames do not always line up with SBC frames. The start of a packet's payload may be in the middle of an SBC frame, not at its header. So I could not check each packet alone and expect the first byte to be `0x9c`.

The fix: remove the first 9 transport header bytes from each packet, then join all ACL payloads into one continuous stream. Next, find the right start offset by scanning for candidate `0x9c` bytes, parsing the SBC header, and computing the frame length. The valid header gives 44.1 kHz, stereo, 16 blocks, 8 subbands, loudness, and bitpool 52, so one SBC frame is 116 bytes. The correct offset is confirmed when valid frames keep appearing every 116 bytes. This way the stream lines up with the real SBC boundaries.

Then I asked AI to write the script:

```javascript
"use strict";
const fs = require("node:fs");
const path = require("node:path");
const childProcess = require("node:child_process");

const LINKTYPE_BLUETOOTH_H4_LINUX = 201;
const BLOCK_TYPE_SECTION_HEADER = 0x0a0d0d0a;
const BLOCK_TYPE_INTERFACE_DESC = 0x00000001;
const BLOCK_TYPE_ENHANCED_PACKET = 0x00000006;
const HCI_ACL_PACKET_TYPE = 0x02;
// Per-packet transport header before the actual ACL payload:
// [4-byte Linux monitor pseudo-header][1-byte H4 packet type][4-byte ACL header]
const TRANSPORT_HEADER_LEN = 9;

function usage() {
  console.log(`Usage:
  node extract_sbc_from_pcapng.js <capture.pcapng> [options]

Options:
  --out-dir <dir>       Output directory (default: current directory)
  --prefix <name>       Output filename prefix (default: input basename)
  --interface <id>      Force interface id instead of auto-selecting linktype 201
  --ffmpeg <path>       ffmpeg binary for WAV decode (default: ffmpeg)
  --no-decode           Only write .sbc and .json
  -h, --help            Show this help
`);
}

function fail(message) {
  console.error(`[-] ${message}`);
  process.exit(1);
}

function parseArgs(argv) {
  const opts = {
    input: null,
    outDir: process.cwd(),
    prefix: null,
    interfaceId: null,
    ffmpeg: "ffmpeg",
    decode: true,
  };

  for (let i = 0; i < argv.length; i += 1) {
    const arg = argv[i];
    if (arg === "-h" || arg === "--help") {
      usage();
      process.exit(0);
    } else if (arg === "--out-dir") {
      opts.outDir = argv[++i];
      if (!opts.outDir) fail("Missing value for --out-dir");
    } else if (arg === "--prefix") {
      opts.prefix = argv[++i];
      if (!opts.prefix) fail("Missing value for --prefix");
    } else if (arg === "--interface") {
      const raw = argv[++i];
      if (!raw || !/^\d+$/.test(raw)) fail("Invalid value for --interface");
      opts.interfaceId = Number(raw);
    } else if (arg === "--ffmpeg") {
      opts.ffmpeg = argv[++i];
      if (!opts.ffmpeg) fail("Missing value for --ffmpeg");
    } else if (arg === "--no-decode") {
      opts.decode = false;
    } else if (arg.startsWith("--")) {
      fail(`Unknown option: ${arg}`);
    } else if (opts.input === null) {
      opts.input = arg;
    } else {
      fail(`Unexpected extra positional argument: ${arg}`);
    }
  }

  if (!opts.input) {
    usage();
    process.exit(2);
  }

  if (!opts.prefix) {
    opts.prefix = path.basename(opts.input, path.extname(opts.input));
  }

  return opts;
}

function parsePcapng(buffer) {
  if (buffer.length < 28) fail("Input too small to be a valid pcapng");

  const byteOrderMagic = buffer.readUInt32LE(8);
  if (byteOrderMagic !== 0x1a2b3c4d) {
    fail("This script only supports little-endian pcapng");
  }

  const interfaces = [];
  const packets = [];
  const packetCounts = new Map();

  let offset = 0;
  while (offset + 12 <= buffer.length) {
    const blockType = buffer.readUInt32LE(offset);
    const blockLen = buffer.readUInt32LE(offset + 4);
    if (blockLen < 12 || offset + blockLen > buffer.length) {
      fail(`Corrupt pcapng block at offset ${offset}`);
    }

    const bodyStart = offset + 8;
    const bodyEnd = offset + blockLen - 4;
    const tailLen = buffer.readUInt32LE(bodyEnd);
    if (tailLen !== blockLen) {
      fail(`Mismatched trailing block length at offset ${offset}`);
    }

    if (blockType === BLOCK_TYPE_SECTION_HEADER) {
      // Already checked the byte-order magic above.
    } else if (blockType === BLOCK_TYPE_INTERFACE_DESC) {
      const linkType = buffer.readUInt16LE(bodyStart);
      const snapLen = buffer.readUInt32LE(bodyStart + 4);
      interfaces.push({ id: interfaces.length, linkType, snapLen });
    } else if (blockType === BLOCK_TYPE_ENHANCED_PACKET) {
      const interfaceId = buffer.readUInt32LE(bodyStart);
      const capturedLen = buffer.readUInt32LE(bodyStart + 12);
      const packetStart = bodyStart + 20;
      const packetEnd = packetStart + capturedLen;
      if (packetEnd <= bodyEnd) {
        packets.push({
          interfaceId,
          data: buffer.subarray(packetStart, packetEnd),
        });
        packetCounts.set(interfaceId, (packetCounts.get(interfaceId) || 0) + 1);
      }
    }

    offset += blockLen;
  }

  return { interfaces, packets, packetCounts };
}

function chooseInterface(parsed, forcedId) {
  if (forcedId !== null) {
    const found = parsed.interfaces.find((iface) => iface.id === forcedId);
    if (!found) fail(`Interface id ${forcedId} not found`);
    return found;
  }

  const iface = parsed.interfaces.find((entry) => entry.linkType === LINKTYPE_BLUETOOTH_H4_LINUX);
  if (!iface) fail(`No interface with linktype ${LINKTYPE_BLUETOOTH_H4_LINUX} found`);
  return iface;
}

function extractAclPayloadStream(parsed, ifaceId) {
  const chunks = [];
  const stats = {
    totalPacketsOnInterface: 0,
    keptAclPackets: 0,
    skippedShortPackets: 0,
    skippedNonAclPackets: 0,
    payloadLengths: new Map(),
  };

  for (const packet of parsed.packets) {
    if (packet.interfaceId !== ifaceId) continue;
    stats.totalPacketsOnInterface += 1;

    if (packet.data.length < TRANSPORT_HEADER_LEN) {
      stats.skippedShortPackets += 1;
      continue;
    }

    // Byte 4 is the H4 packet type.
    if (packet.data[4] !== HCI_ACL_PACKET_TYPE) {
      stats.skippedNonAclPackets += 1;
      continue;
    }

    // ACL payload length lives in the ACL header at bytes 7..8 (little-endian).
    const declaredAclLen = packet.data.readUInt16LE(7);
    const availableLen = packet.data.length - TRANSPORT_HEADER_LEN;
    const payloadLen = Math.min(declaredAclLen, availableLen);
    const payload = packet.data.subarray(TRANSPORT_HEADER_LEN, TRANSPORT_HEADER_LEN + payloadLen);

    chunks.push(payload);
    stats.keptAclPackets += 1;
    stats.payloadLengths.set(payloadLen, (stats.payloadLengths.get(payloadLen) || 0) + 1);
  }

  if (!chunks.length) fail("No ACL payloads were extracted");
  return { stream: Buffer.concat(chunks), stats };
}

function parseSbcHeader(buffer, offset) {
  if (offset + 4 > buffer.length) return null;
  if (buffer[offset] !== 0x9c) return null;

  const headerByte = buffer[offset + 1];
  const bitpool = buffer[offset + 2];

  const sampleRate = [16000, 32000, 44100, 48000][(headerByte >> 6) & 0x03];
  const blocks = [4, 8, 12, 16][(headerByte >> 4) & 0x03];
  const channelModeIdx = (headerByte >> 2) & 0x03;
  const channelMode = ["mono", "dual_channel", "stereo", "joint_stereo"][channelModeIdx];
  const channels = channelModeIdx === 0 ? 1 : 2;
  const allocationMethod = (headerByte & 0x02) ? "snr" : "loudness";
  const subbands = (headerByte & 0x01) ? 8 : 4;

  let frameLength = 4 + (4 * subbands * channels) / 8;
  if (channelMode === "mono" || channelMode === "dual_channel") {
    frameLength += Math.ceil((blocks * channels * bitpool) / 8);
  } else if (channelMode === "stereo") {
    frameLength += Math.ceil((blocks * bitpool) / 8);
  } else {
    frameLength += Math.ceil((subbands + blocks * bitpool) / 8);
  }

  if (frameLength <= 4 || offset + frameLength > buffer.length) return null;

  return {
    offset,
    sampleRate,
    blocks,
    channelMode,
    channels,
    allocationMethod,
    subbands,
    bitpool,
    frameLength,
    samplesPerFrame: blocks * subbands,
  };
}

function scoreAlignment(buffer, offset) {
  const first = parseSbcHeader(buffer, offset);
  if (!first) {
    return {
      startOffset: offset,
      frameCount: 0,
      bytesConsumed: 0,
      header: null,
    };
  }

  let cursor = offset;
  let frameCount = 0;
  while (cursor < buffer.length) {
    const header = parseSbcHeader(buffer, cursor);
    if (!header) break;
    frameCount += 1;
    cursor += header.frameLength;
  }

  return {
    startOffset: offset,
    frameCount,
    bytesConsumed: cursor - offset,
    header: first,
  };
}

function findBestAlignment(buffer) {
  // We scan a small prefix because the true stream boundary is usually near the start.
  const searchLimit = Math.min(buffer.length, 4096);
  let best = null;

  for (let i = 0; i < searchLimit; i += 1) {
    if (buffer[i] !== 0x9c) continue;
    const candidate = scoreAlignment(buffer, i);
    if (
      !best ||
      candidate.frameCount > best.frameCount ||
      (candidate.frameCount === best.frameCount &&
        candidate.bytesConsumed > best.bytesConsumed)
    ) {
      best = candidate;
    }
  }

  if (!best || !best.header || best.frameCount === 0) {
    fail("Could not find a valid SBC alignment");
  }

  return best;
}

function mapToObject(map) {
  return Object.fromEntries([...map.entries()].sort((a, b) => Number(a[0]) - Number(b[0])));
}

function maybeDecodeWav(ffmpeg, sbcPath, wavPath) {
  const result = childProcess.spawnSync(
    ffmpeg,
    ["-hide_banner", "-y", "-f", "sbc", "-i", sbcPath, wavPath],
    { stdio: "inherit" }
  );

  if (result.error && result.error.code === "ENOENT") {
    console.warn(`[!] ffmpeg not found at ${ffmpeg}. Skipping WAV decode.`);
    return false;
  }
  if (result.error) fail(`Failed to start ffmpeg: ${result.error.message}`);
  if (result.status !== 0) fail(`ffmpeg exited with status ${result.status}`);
  return true;
}

function main() {
  const opts = parseArgs(process.argv.slice(2));
  if (!fs.existsSync(opts.input)) fail(`Input file not found: ${opts.input}`);

  const inputBuffer = fs.readFileSync(opts.input);
  const parsed = parsePcapng(inputBuffer);
  const iface = chooseInterface(parsed, opts.interfaceId);
  const extracted = extractAclPayloadStream(parsed, iface.id);
  const alignment = findBestAlignment(extracted.stream);

  const alignedStream = extracted.stream.subarray(
    alignment.startOffset,
    alignment.startOffset + alignment.bytesConsumed
  );

  const outDir = path.resolve(opts.outDir);
  fs.mkdirSync(outDir, { recursive: true });

  const sbcPath = path.join(outDir, `${opts.prefix}_aligned.sbc`);
  const wavPath = path.join(outDir, `${opts.prefix}_aligned.wav`);
  const jsonPath = path.join(outDir, `${opts.prefix}_aligned.json`);

  fs.writeFileSync(sbcPath, alignedStream);

  const durationSeconds =
    alignment.frameCount * (alignment.header.samplesPerFrame / alignment.header.sampleRate);

  const summary = {
    inputPath: path.resolve(opts.input),
    selectedInterface: {
      id: iface.id,
      linkType: iface.linkType,
      packetCount: parsed.packetCounts.get(iface.id) || 0,
    },
    extraction: {
      transportHeaderBytesStrippedPerPacket: TRANSPORT_HEADER_LEN,
      totalPacketsOnInterface: extracted.stats.totalPacketsOnInterface,
      keptAclPackets: extracted.stats.keptAclPackets,
      skippedShortPackets: extracted.stats.skippedShortPackets,
      skippedNonAclPackets: extracted.stats.skippedNonAclPackets,
      payloadLengths: mapToObject(extracted.stats.payloadLengths),
      concatenatedBytes: extracted.stream.length,
    },
    alignment: {
      offset: alignment.startOffset,
      validFrameCount: alignment.frameCount,
      bytesWritten: alignedStream.length,
    },
    sbc: {
      sampleRate: alignment.header.sampleRate,
      channelMode: alignment.header.channelMode,
      channels: alignment.header.channels,
      blocks: alignment.header.blocks,
      subbands: alignment.header.subbands,
      allocationMethod: alignment.header.allocationMethod,
      bitpool: alignment.header.bitpool,
      frameLength: alignment.header.frameLength,
      samplesPerFrame: alignment.header.samplesPerFrame,
      durationSeconds,
    },
    outputs: {
      sbcPath,
      wavPath: opts.decode ? wavPath : null,
      jsonPath,
    },
  };

  fs.writeFileSync(jsonPath, `${JSON.stringify(summary, null, 2)}\n`);

  console.log(`[+] Bluetooth interface: id=${iface.id}, linktype=${iface.linkType}`);
  console.log(`[+] Concatenated ACL payloads: ${extracted.stream.length} bytes from ${extracted.stats.keptAclPackets} packets`);
  console.log(`[+] Best SBC alignment: offset=${alignment.startOffset}, frames=${alignment.frameCount}, frame_len=${alignment.header.frameLength}`);
  console.log(`[+] Wrote SBC stream: ${sbcPath}`);
  console.log(`[+] Wrote summary: ${jsonPath}`);

  if (opts.decode) {
    if (maybeDecodeWav(opts.ffmpeg, sbcPath, wavPath)) {
      console.log(`[+] Wrote WAV audio: ${wavPath}`);
    }
  } else {
    console.log("[+] WAV decode skipped (--no-decode)");
  }
}

main();
```

**Flag:** `PETIR{The Strokes_The Adults Are Talking}`
