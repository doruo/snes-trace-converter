# SNES Assembly Trace Converter 

This tool converts [Mesen](https://github.com/SourMesen/Mesen2) emulator `txt` log traces, into structured `asm` files.

It handles code repetitions and SPC700 audio code.

No setup, no dependency needed.

This was developed using [Mesen](https://github.com/SourMesen/Mesen2), but I don't guarantee it will work with other emulators. Contact me if it does !

It should be comptable for any SNES game.

> [!IMPORTANT]
> **No rom, game assets, nor extracted code in this repository**.

## Example result

Using a log named `DKC1_USA1_2.txt` :

Overview | Bank_00.asm
:-------------------------:|:-------------------------:
![result-overview](./img/result-overview.png) | ![result-bank](./img/result-bank.png)

## How to use it ?

No setup nor dependency required ! 

You only need to get trace logs from your emulator before using it.

You can find how to get traces below.

### Windows

```powershell
.\run.ps1
```

### Linux

```bash
bash run.sh
```

This will reads **all** `.txt` from `traces/`, delete double code found, and generate `.asm` files in `result/{TRACE_FILE_NAME}`.

> [!NOTE]
> This process can be very long depending on the trace files size, do not worry.

## How to get game code trace ?

### **1. Launch Trace Logger**

On the toolbar at the top, select `Trace Logger` :

![toolbar](./img/toolbar.png)

Make sure you got these exact settings for better compatibility :

![trace-logger-settings](./img/settings.png)

### **3. Log to a `.txt` file**

Select `Log to file...` :

![log-to-file](./img/log-to-file.png)

Save it as a `.txt` file in `this-project/traces` :

![place-traces](./img/place-traces.png)

### **4. Start trace log creation**

Press play button on the upper left to start trace creation :

![trace-log-run](./img/trace-log-run.png)

You should play the most possible in the game to get to use the most diverse code it can be found in you game.
The more you do in the game, the more code you will get.

> [!WARNING]
> Trace logging can quickly generate VERY large .txt file, a file from a 20min session can take up to ~60 Go !
> Make sure you got large free space.

## Updating

To update this tool, you just have to do the following :

```bash
cd snes-trace-converter
git pull
```

## IA Transparency

Nothing in this project was written or done by any LLM. Everything here is done with my bare keyboard and mouse.

It is a lightweight project I did for personnal use, without using Git initially. 
When It came to be working and stable, I started using Git.

BUT, I used IA only for helping me understand some technical problems (regex for example, I'm bad at it), 
and some specific SNES Assembly in particular, and explain to me some Python very specific concepts. 

Be assured, this project was not vibecoded and will not become one any sooner.

## More information

You can still take a look at Mesen repository if you need any more info. You can also contact me at doruo@proton.me :)
