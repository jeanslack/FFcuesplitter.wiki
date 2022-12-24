# Usage

```
ffcuesplitter -i FILENAMES DIRNAMES [FILENAMES DIRNAMES ...]   
              [-r]   
              [-f {wav,flac,mp3,ogg,copy}]   
              [-o OUTPUTDIR]   
              [-c {artist+album,artist,album}]   
              [-ow {ask,never,always}]   
              [--ffmpeg-cmd URL]   
              [--ffmpeg-loglevel {error,warning,info,verbose,debug}]   
              [--ffmpeg-add-params 'parameters']   
              [-p {tqdm,standard}]   
              [--ffprobe-cmd URL]   
              [--dry]   
              [-h]   
              [--version]   
```
## Description

### What does the program do?

The program takes one or more input files of type **"CUE"** sheet and/or folders containing such files and, by default, writes split audio tracks to the same folder as the input files, using `.flac` format by default.

### How do I specify the input?

Just give the `-i` option and pass one or more input files or folders to the program as arguments separated by a space from each other.   

Example:

`ffcuesplitter -i 'file1.cue'`

with a folder

`ffcuesplitter -i '/my/folder1'`

mixed

`ffcuesplitter -i 'file1.cue' '/my/folder1' 'my/folder2' 'file2.cue' ...`

### Recursion

The `-r` option is used to search for CUE sheet files based on the `.cue` suffix in all sub-folders starting from the base folder, i.e. the one you passed as an argument to the `-i` option. If you didn't passed at least a folder as argument this option will simply do nothing.

### How do I specify the output?

You can specify a single output folder for all input files with the `-o` option. If you specify a folder that doesn't exist yet, it will be created automatically. If no `-o` option is specified, the output files will be written to the default output folder (the same as input file/s).

Example:

`ffcuesplitter -i 'file1.cue' -o '/My/new/folder'`

### Output audio format

The following audio formats are available as arguments to the `-f` option: `wav`, `flac`, `mp3`, `ogg`, `copy`.   
The `copy` argument is not actually an audio format but is used to copy the source format without any quality lossless and just fast splitting of the audio tracks.

### `--ffmpeg-add-params` option

The `--ffmpeg-add-params` option allows you to add your own parameters to the ffmpeg command line, as codec quality, etc. Note, all
additional parameters must be quoted.

Example:

`ffcuesplitter -i 'file1.cue' -f mp3 --ffmpeg-add-params '-b:a 320k'`

### Overwrite existing files

By default, the program will ask the user to make a choice in the case of already existing files. However you can specify a different action using the `-ow` option. The `-ow` option expects one of three arguments : `ask`, `never`, `always`
- _ask_ Is the default option which will always ASK for a user response for each file to be overwritten or not.
- _never_ It will never overwrite files that already exist in the destination path.
- _always_ Force overwrite existing files. Will always overwrite files that already exist in the destination path.

### Automatically generate audio collection folders

Since the program saves split tracks without creating other folders, using the `-c` option you can define a hierarchy for your audio collection, for example `Artist/Album/Track-number - Title`. This option requires one of the following arguments: `artist+album`, `artist`, `album`

- _artist+album_ Creates two more sub-folders with artist and album names in a specified or default destination path.
- _artist_ Creates a single sub-folders with the artist's name in the specified or default destination path.
- _album_ Creates a single sub-folders with the album name in the specified or default destination path.

### The `--ffmpeg-cmd` and `--ffprobe-cmd` options 

These options set the full path to one of the executables other than the system defaults or you can provide a filename available at `$PATH`. By default it is `ffmpeg` and `ffprobe`

### `--ffmpeg-loglevel` option

The `--ffmpeg-loglevel` option also allows you to specify a log level for messages given by FFmpeg while processing files. This option accepts the following arguments: `error`, `warning`, `info`, `verbose`, `debug` the default is `info`.

### Progress meter 

The `-p` option is how processing progress is displayed.

### Dry option

The `--dry` option perform the dry run with no changes done to filesystem. Only show what would be done.
