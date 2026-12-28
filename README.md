![Pixel salmon nigiri and a trace of the eight packets in the demo](mark.svg)

I use Wireshark in class, so the first question I'd ask about [PacketFolio](https://github.com/GourmetSushi/PacketFolio) is the same one you're probably thinking. Why wouldn't I just use Wireshark?

Most of the time I would. What I wanted was a quick way to put two captures side by side and ask an AI what changed without handing it the contents of every packet.

**[Try the eight-packet demo](https://github.com/GourmetSushi/PacketFolio/releases/latest/download/PacketFolio.html)** · [Windows build](https://github.com/GourmetSushi/PacketFolio/releases/latest) · [How the agent sees it](https://github.com/GourmetSushi/PacketFolio#optional-mcp-server)

Open the downloaded file and click **HTTP**. It takes you to packet 6. Select **First line** to see exactly which bytes back up the label.

### On my PC

I switched from CachyOS back to Windows. I'm still curious whether half the tweaks people recommend actually make anything faster.

[BloodPerf](https://github.com/GourmetSushi/BloodPerf) compares the assembly from two Blood builds on Windows. [Needleburst](https://github.com/GourmetSushi/needleburst#benchmark-and-scope) is a more specific experiment: how much does AVX2 help when you're looking for a few strings in a file?

[Notes on checking backups](notes/backup.md) · [LinkedIn](https://www.linkedin.com/in/janeirobeinsau)
