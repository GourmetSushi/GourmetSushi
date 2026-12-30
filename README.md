![Pixel salmon nigiri and a trace of the eight packets in the demo](mark.svg)

I study cybersecurity and digital forensics. I use Wireshark in class, and I keep coming back to one question: how do I follow a conversation without losing sight of what happened around it?

### [Hemaframe](https://github.com/GourmetSushi/Hemaframe)

A Windows packet analyzer written in [Blood](https://github.com/anomalyco/blood). Pin a TCP conversation, inspect a different packet, then jump back without clearing the display filter. You can also compare two captures and go straight to the frames behind a new conversation.

**[Windows download and setup](https://github.com/GourmetSushi/Hemaframe#hemaframe)** · [How TCP Focus works](https://github.com/GourmetSushi/Hemaframe/blob/main/CONTEXT.md) · [Read-only MCP tools](https://github.com/GourmetSushi/Hemaframe/blob/main/native/README.md#offline-evidence)

The demo works offline. Select frame 6, click **Pin TCP**, then select frame 1. **Next** takes you back into the pinned conversation. Click a port to see the bytes behind it.

### Before sharing a capture

[vein-pcapng](https://github.com/GourmetSushi/vein-pcapng) checks for embedded secrets blocks, comments and other metadata without printing their contents. A clean result doesn’t mean the packet payloads are safe to share.

### On my PC

I switched from CachyOS back to Windows. I'm still curious whether half the tweaks people recommend actually make anything faster.

[BloodPerf](https://github.com/GourmetSushi/BloodPerf) compares the assembly from two Blood builds on Windows. [Needleburst](https://github.com/GourmetSushi/needleburst#benchmark-and-scope) is a more specific experiment: how much does AVX2 help when you're looking for a few strings in a file?

[Notes on checking backups](notes/backup.md) · [LinkedIn](https://www.linkedin.com/in/janeirobeinsau)