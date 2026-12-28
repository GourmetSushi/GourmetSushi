![Pixel salmon nigiri and a trace of the eight packets in the demo](mark.svg)

I use Wireshark in class, so the first question I'd ask about [Hemaframe](https://github.com/GourmetSushi/Hemaframe) is the same one you're probably thinking. Why wouldn't I just use Wireshark?

Most of the time I would. What I wanted was a quick way to put two captures side by side and ask an AI what changed without handing it the contents of every packet.

The [Blood CLI](https://github.com/GourmetSushi/Hemaframe/blob/main/WORKBENCH.md) can also follow the TCP conversation in the demo without Wireshark installed.

**[Try the eight-packet demo](https://github.com/GourmetSushi/Hemaframe/releases/latest/download/Hemaframe.html)** · [Windows build](https://github.com/GourmetSushi/Hemaframe/releases/latest) · [How the agent sees it](https://github.com/GourmetSushi/Hemaframe#optional-mcp-server)

Open the HTML demo and click **HTTP**. It takes you to packet 6. Select **First line** to see exactly which bytes back up the label.

### On my PC

I switched from CachyOS back to Windows. I'm still curious whether half the tweaks people recommend actually make anything faster.

[BloodPerf](https://github.com/GourmetSushi/BloodPerf) compares the assembly from two Blood builds on Windows. [Needleburst](https://github.com/GourmetSushi/needleburst#benchmark-and-scope) is a more specific experiment: how much does AVX2 help when you're looking for a few strings in a file?

[Notes on checking backups](notes/backup.md) · [LinkedIn](https://www.linkedin.com/in/janeirobeinsau)