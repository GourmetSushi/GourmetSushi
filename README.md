![Salmon nigiri beside a terminal prompt](mark.svg)

I’m into digital forensics and PC performance. Two questions I keep coming back to: what changed, and how do I prove it?

### Packet captures

[**PacketFolio**](https://github.com/GourmetSushi/PacketFolio) opens captures offline. Pick a packet, click a field and see which bytes it came from. The [sample capture](https://github.com/GourmetSushi/PacketFolio/releases/latest/download/PacketFolio.html) starts with a DNS lookup and ends with HTTP.

### Other experiments

- [BloodPerf](https://github.com/GourmetSushi/BloodPerf) compares assembly from two Windows builds. A smaller function isn’t necessarily faster, so it measures runtime separately.
- [Needleburst](https://github.com/GourmetSushi/needleburst#benchmark-and-scope) runs the same file search with and without AVX2.
- [DoneSift](https://github.com/GourmetSushi/donesift) came from an AI agent telling me a project was done when it was still sitting on my PC. It checks what a job actually left behind.

[Why a backup can pass the wrong check](notes/backup.md) · [LinkedIn](https://www.linkedin.com/in/janeirobeinsau)
