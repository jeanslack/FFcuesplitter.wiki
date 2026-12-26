# Usage

```
ffcuesplitter -i FILENAMES DIRNAMES [FILENAMES DIRNAMES ...]   
              [-r]   
              [-f {wav,flac,mp3,ogg,opus}]   
              [-o OUTPUTDIR] 
              [-del]  
              [-c {author+album,author,album}]   
              [-ow {ask,never,always}]   
              [-ce  CHARACTERS_ENCODING]   
              [--ffmpeg-cmd URL]   
              [--ffmpeg-loglevel {error,warning,info,verbose,debug}]   
              [--ffmpeg-add-params='parameters']   
              [-p {tqdm,standard}]   
              [--ffprobe-cmd URL]   
              [--dry]   
              [--prg-loglevel {error,warning,info,debug}]   
              [-h]   
              [--version]   
```

## Description

### What does the program do?

This utility processes one or more **CUE** sheet files (or folders containing them) and splits the associated audio image into separate tracks. By default, the resulting tracks are saved in the `.flac` format inside the same folder as the source files.

### How do I specify the input?

Use the `-i` flag followed by one or more space-separated file paths or directory paths:

* **Single file:**
  ```bash
  ffcuesplitter -i 'album.cue'
  ```
* **Single directory:**
  ```bash
  ffcuesplitter -i '/music/rips'
  ```
* **Mixed paths:**
  ```bash
  ffcuesplitter -i 'album1.cue' '/music/rips' '/music/archive' 'album2.cue'
  ```
### How can I process multiple CUE files at once?

If your CUE files are stored across several folders, pass all their paths to the `-i` option. If they are nested inside subfolders, add the `-r` flag.

The `-r` option works recursively on directories only and expects no arguments. It searches for `.cue` files across all subfolders starting from the root directories provided via `-i`. If no directory is passed as an argument, this flag has no effect.

### How do I specify the output?

Use the `-o` option to set a single destination folder for all extracted tracks. If the target directory does not exist yet, it is created automatically. When `-o` is omitted, files are written to the same folder as the input source.

```bash
ffcuesplitter -i 'album.cue' -o '/music/extracted'
```

### Automatically generate audio collection directories

Music libraries are commonly organized into folders named after the artist and album. Use the `-c` option to build this hierarchy automatically (for example: `Author/Album/TrackNumber - Title`).

This option accepts one of the following values: `author+album`, `author`, or `album`.

* `author+album`: Creates nested author and album subdirectories inside the destination path.
* `author`: Creates a single subdirectory named after the author inside the destination path.
* `album`: Creates a single subdirectory named after the album inside the destination path.

### Overwrite existing files

By default, the program prompts you for confirmation before overwriting an existing file. You can change this behavior using the `-ow` option, which accepts `ask`, `never`, or `always` (the default is `ask`):

* `ask`: Prompts for confirmation before overwriting each existing file.
* `never`: Skips any file that already exists in the destination path.
* `always`: Overwrites existing files automatically without asking.

### Can I remove the source files?

The source files (both the `.cue` sheet and the original audio image) can be permanently deleted once all split tracks have been created. To enable this behavior, pass the `-del` or `--del-orig-files` flag.

> [!CAUTION]
> Source files are permanently deleted and cannot be recovered. Use this option at your own risk.

### Output audio format

Use the `-f` option to select one of the supported output formats: `wav`, `flac`, `mp3`, `ogg`, or `opus` (the default is `flac`).

To copy the original audio stream without re-encoding—preserving lossless quality and speeding up the process—pass `-c copy` through the [`--ffmpeg-add-params`](#--ffmpeg-add-params-option) option described below.

### What if the auto-detected encoding of the CUE file is incorrect?

A common issue is the garbled display of non-ASCII characters (such as **è, à, ç, ì, ò**). Because character set detection depends on text length, short `.cue` files carry a higher margin of error. To fix this, specify the exact character encoding using the `-ce` option (the default is `auto`).

### Custom FFmpeg arguments (`--ffmpeg-add-params`)

Pass extra flags straight to the underlying FFmpeg command, such as custom bitrates, codec tweaks, or direct stream copying.

> [!IMPORTANT]
> Always join the parameter string with an equals sign (`=`) and wrap it in single quotes (`'...'`).

```bash
ffcuesplitter -i 'album.cue' -f mp3 --ffmpeg-add-params='-b:a 320k'
```

> [!WARNING]
> Enabling stream copy (`-c copy`) places `-ss` after the input flag, which can retain non-zero packet timestamps in containers like Ogg or Opus and confuse some media players. Pair it with `-avoid_negative_ts make_zero` to reset track start times:
>
> ```bash
> ffcuesplitter -i 'album.cue' --ffmpeg-add-params='-c copy -avoid_negative_ts make_zero'
> ```

### Custom executable paths (`--ffmpeg-cmd`, `--ffprobe-cmd`)

Override the default system binaries by supplying either a full filesystem path or any executable name reachable via `$PATH` (defaults to `ffmpeg` and `ffprobe`).

### FFmpeg verbosity (`--ffmpeg-loglevel`)

Control the detail level of messages emitted by FFmpeg during conversion. Accepted values are `error`, `warning`, `info`, `verbose`, and `debug` (default is `info`). Refer to the [FFmpeg Generic Options](https://ffmpeg.org "FFmpeg Generic Options documentation") for details on each level.

### Progress meter mode (`-p`, `--progress-meter`)

Specifies how processing progress is displayed when running FFmpeg. This option accepts either `tqdm` or `standard` (the default is `tqdm`). Unlike `tqdm`, the `standard` mode only prints output to the console and does not write it to the log file.

* `tqdm`: Displays a progress bar along with additional processing details in the command-line output.
* `standard`: Displays FFmpeg's default, more verbose progress messages.

> [!NOTE]
> Setting `-p` to `tqdm` appends `-progress pipe:1 -nostats -nostdin` to the FFmpeg command line, whereas `standard` leaves the command unchanged. Keep this in mind if you intend to adapt or reuse the generated recipes on your own.

### Dry run (`--dry`)

Performs a dry run without making any changes to the filesystem, showing only what would be executed. This is useful for previewing the results of your chosen options before running the actual conversion.

### Program verbosity (`--prg-loglevel`)

Sets the logging level for application events printed to the console. Accepted values are `debug`, `info`, `warning`, and `error` (the default is `info`).

### Help and version (`-h`, `--version`)

* `-h`, `--help`: Displays the help message listing all available options.
* `--version`: Prints the installed version and release date.




