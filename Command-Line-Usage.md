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

The program takes one or more input files of type **"CUE"** sheet and/or directories containing such files and, by default, writes split audio tracks to the same directory as the input files using `.flac` output format (default).

### How do I specify the input?

Just give the `-i` option and pass one or more input files or directories to the program as arguments separated by spaces from each other, for example:   

just a file

`ffcuesplitter -i 'file1.cue'`

just a directory

`ffcuesplitter -i '/my/directory1'`

mixed

`ffcuesplitter -i 'file1.cue' '/my/directory1' 'my/directory2' 'file2.cue' ...`

### Well how can I process a bunch of cue files at once?

If you have many cue files in multiple directories on your file system, then just pass them as an argument to the `-i` option.
If instead all your cue files are cataloged in various sub-directories you should use the procedure above but using the `-r` option.
The `-r` option works recursively with directories only and expect no arguments. It is used to search for CUE sheet files based on the `.cue` suffix in all sub-directories starting from a base directory (called root directory). A base directory it is the one you passed as an argument to the `-i` option. If you didn't passed at least a directory as argument this option will simply do nothing.

### How do I specify the output?

You can specify a single output directory for all split files using the `-o` option. If you specify a directory that doesn't exist yet, it will be created automatically. If no `-o` option is specified, the output files will be written to the default output directory, the same as input file(s).

Example:

`ffcuesplitter -i 'file1.cue' -o '/My/new/directory'`

### Automatically generate audio collection directories

Usually, music album collections are cataloged in sub-directories with the author and album names. You can do this by using the `-c` option to define a hierarchy for the audio collection, for example: `Author/Album/TrackNumber - Title` .   
This option expects one of the following arguments: `author+album`, `author`, `album`

- `author+album` Creates two more sub-directories with author and album names in a specified or default destination path.
- `author` Creates a single sub-directories with the author's name in the specified or default destination path.
- `album` Creates a single sub-directories with the album name in the specified or default destination path.

### Overwrite existing files

By default, the program will ask the user to make a choice in the case of already existing files. However you can specify a different action using the `-ow` option. The `-ow` option expects one of the following arguments: `ask`, `never`, `always`.

- `ask` Is the default option which will always ASK for a user response for each file to be overwritten.
- `never` It will never overwrite files that already exist in the destination path.
- `always` Force overwrite existing files. Will always overwrite files that already exist in the destination path.

### Can I remove the source files?

The source files, i.e. the CUE file and the associated audio file, can only be permanently removed after the new split audio tracks have been successfully created. To schedule the removal of the source files simply use the `-del` or `--del-orig-files` option.   
**Do this at your own risk.**

### Output audio format

The following audio formats are available using the `-f` option: `wav`, `flac`, `mp3`, `ogg`, `opus`.   
If you want to copy the codec and audio format of the source files without re-encoding to preserving the audio quality and speeding up the splitting operation, try to pass the `-c copy` flag to the FFmpeg command line parameters. To do this, use the [--ffmpeg-add-params](https://github.com/jeanslack/FFcuesplitter/wiki/Command-Line-Usage#--ffmpeg-add-params-option) option described below.

### What if the auto-detected encoding of the CUE file is incorrect?

A typical error is the incorrect display of non-ASCII characters (e.g. **è, à, ç, ì, ò,** etc.). Unfortunately, each character set detector is highly dependent on the amount of content available, and on very small text content it would lead to a higher error margin. To correct this typical error you can use the `-ce` option and type the correct encoding as an argument. By default it is `auto`.

### `--ffmpeg-add-params` option

This option allows you to add custom parameters to the ffmpeg command line, such as preferred codec quality, audio bitrate, or stream copy, etc.   
> [!IMPORTANT]
> The additional parameters string must be delimited by an equals sign `=` and enclosed in single quotes `'...'`.

Example:

`ffcuesplitter -i 'file1.cue' -f mp3 --ffmpeg-add-params='-b:a 320k'`

> [!WARNING] 
> Using the `-c copy` (stream copy) parameter automatically inserts the `-ss` argument after `-i` and may preserve the original packet timestamps in the output file in some formats/containers (notably Ogg/Opus, for example, the file may start at 120.0 seconds instead of 0.0), which may cause problems with some players. To avoid this, it is good practice to add `-avoid_negative_ts make_zero` when using `-c copy` or `-c:a copy` parameters:

`ffcuesplitter -i 'file1.cue' --ffmpeg-add-params='-c copy -avoid_negative_ts make_zero'`

### The `--ffmpeg-cmd` and `--ffprobe-cmd` options 

Each of these options sets the full path to the executable other than the system default. Or you can provide the filename available at `$PATH`. By default it is `ffmpeg` and `ffprobe` respectively.

### `--ffmpeg-loglevel` option

The log level option allows you to specify a log level for messages given by FFmpeg while processing files. This option expects one of the following arguments: `error`, `warning`, `info`, `verbose`, `debug`, default is `info`.
For the meaning of log levels please see the [FFmpeg documentation](https://ffmpeg.org/ffmpeg.html#Generic-options).

### Progress meter mode (`-p`, `--progress-meter`)

Specifies how processing progress is displayed when running FFmpeg. This option accepts either `tqdm` or `standard` (the default is `tqdm`). Unlike `tqdm`, the `standard` mode only prints output to the console and does not write it to the log file.

* `tqdm`: Displays a progress bar along with additional processing details in the command-line output.
* `standard`: Displays FFmpeg's default, more verbose progress messages.

> [!NOTE]
> Setting `-p` to `tqdm` appends `-progress pipe:1 -nostats -nostdin` to the FFmpeg command line, whereas `standard` leaves the command unchanged. Keep this in mind if you intend to adapt or reuse the generated recipes on your own.

### `--dry` option

The `--dry` option perform the dry run with no changes done to filesystem. Only show what would be done.
You may enjoy using this option to try and see the results of many of the options described above.

### `--prg-loglevel` option

Set the program logging level of tracking events to console. It expects one of the following arguments: `debug`, `info`, `warning`, `error`, default is `info`.

### `-h` and `--version` options

The `-h` option gives you help for all program options. The `--version` option will give you the program version and release date
