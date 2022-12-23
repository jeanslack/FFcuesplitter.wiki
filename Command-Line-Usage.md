# Usage

```
ffcuesplitter -i FILENAMES DIRNAMES [FILENAMES DIRNAMES ...]   
              [-r]   
              [-f {wav,flac,mp3,ogg,copy}]   
              [-o OUTPUTDIR]   
              [-s {artist+album,artist,album}]   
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

### Overwrite existing files

By default, the program will ask the user to make a choice in the case of already existing files. However you can specify a different action using the `-ow` option. The `-ow` option expects one of three arguments : `ask, never, always`
- _ask_ Is the default option which will always ASK for a user response for each file to be overwritten or not.
- _never_ It will never overwrite files that already exist in the destination path.
- _always_ Force overwrite existing files. Will always overwrite files that already exist in the destination path.

### Audio collection folders 

Since the program saves split tracks without creating other folders, using the `-ac` option you can define a hierarchy for your audio collection, for example `Artist/Album/Track-number - Title`. This option requires one of the following arguments: `artist+album, artist, album`

- _artist+album_ Creates two more sub-folders with artist and album names in the specified or default destination path.
- _artist_ Creates a single sub-folders with the artist's name in the specified or default destination path.
- _album_ Creates a single sub-folders with the album name in the specified or default destination path.



