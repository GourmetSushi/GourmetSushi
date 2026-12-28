# Why a backup can pass the wrong check

A copied report can have the right filename, the right column headings and the wrong numbers. A check for an empty file would still pass.

In a fresh copy of the [DoneSift Windows release](https://github.com/GourmetSushi/donesift/releases/latest), open PowerShell in the extracted folder and run:

```powershell
.\donesift.exe examples/handoff.sift
```

Change one value in `examples/backup.csv` and run the command again. The report still passes its text checks. The `same` rule fails because the two files differ.

That rule works here because the backup should be an exact copy. If a spreadsheet editor changes just the line endings, the check fails too. And if both copies contain the same wrong number, it passes.

[Example rules](https://github.com/GourmetSushi/donesift/blob/v0.1.0/examples/handoff.sift) · [How the checker works](https://github.com/GourmetSushi/donesift/blob/v0.1.0/main.blood)
