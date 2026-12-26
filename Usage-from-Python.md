# Using FFcuesplitter in your Python program

## Available classes

* [`FFCueSplitter`](#ffcuesplitter): Useful for retrieving track metadata, probing properties, and ready-to-use FFmpeg recipes.
* [`FileSystemOperations`](#filesystemoperations): Designed for automating file splitting and disk write operations.

## Arguments

* **`filename`** *(str)*: Absolute or relative path to the CUE sheet file.
* **`outputdir`** *(str)*: Absolute or relative path to the output directory (the default is `"."`, the same directory as the input file).
* **`del_orig_files`** *(bool)*: When `True`, schedules the removal of source files after a successful conversion (the default is `False`).
* **`collection`** *(str)*: Creates audio collection subdirectories. Accepts `"author+album"`, `"author"`, or `"album"` (the default is `""`).
* **`outputformat`** *(str)*: Output audio format. Accepts `"wav"`, `"flac"`, `"mp3"`, `"ogg"`, `"opus"`, or `"copy"` (the default is `"flac"`).
* **`overwrite`** *(str)*: Overwriting behavior for existing files. Accepts `"ask"`, `"never"`, or `"always"` (the default is `"ask"`).
* **`characters_encoding`** *(str)*: Character encoding of the CUE file, such as `"utf-8"`, `"ascii"`, or `"iso-8859-15"` (the default is `"auto"`).
* **`ffmpeg_cmd`** *(str)*: Full path to the `ffmpeg` executable, or a binary name available in `$PATH` (the default is `"ffmpeg"`).
* **`ffmpeg_default_args`** *(str)*: Global parameters placed immediately after the `ffmpeg` executable to control its general behavior, such as `"-hide_banner"` or `"-stats"` (the default is `"-hide_banner"`).
* **`ffmpeg_add_params`** *(str)*: Additional parameters passed to FFmpeg; must be enclosed in single quotes (the default is `''`).
* **`ffmpeg_loglevel`** *(str)*: FFmpeg logging verbosity level. Accepts `"error"`, `"warning"`, `"info"`, `"verbose"`, or `"debug"` (the default is `"info"`).
* **`ffprobe_cmd`** *(str)*: Full path to the `ffprobe` executable, or a binary name available in `$PATH` (the default is `"ffprobe"`).
* **`progress_meter`** *(str)*: Progress reporting mode. Accepts `"tqdm"` or `"standard"` (the default is `"standard"`). Note that `"tqdm"` appends `-progress pipe:1 -nostats -nostdin` to the FFmpeg recipes; keep this in mind if you intend to reuse these recipes in your own code.
* **`prg_loglevel`** *(str)*: Logging level for application events printed to the console. Accepts `"error"`, `"warning"`, `"info"`, or `"debug"` (the default is `"info"`).
* **`dry`** *(bool)*: When `True`, performs a dry run without modifying the filesystem. Since v1.1.1, FFmpeg command arguments are returned as `list` objects when `dry=False` (the default) and as `str` objects when `dry=True`, making the output adaptable to your intended use case.
* **`auto_probe`** *(bool)*: When `True` (the default), automatically probes the audio source (*auto probing*) to populate the `DURATION` field in `audiotracks` as well as the `probedata` attribute. Set `auto_probe=False` if you need finer control over execution flow, such as running the probe in a separate worker thread.

> [!NOTE]
> The following examples use the sample file `Three Samples_ASCII.cue` located inside the `sources` directory. To reproduce the exact same output, open your Python console from within that directory.

## `FFCueSplitter`

The `FFCueSplitter` class is designed to retrieve essential data for audio track splitting, audio CD metadata, and stream probing properties. You can use this class—along with all its public methods and constructor arguments—without writing anything to your disk.

Possible constructors (see [Arguments](#arguments)):

```python
FFCueSplitter(filename='filename')

FFCueSplitter(**kwargs)

FFCueSplitter(
    filename='filename',
    outputdir='.',
    collection='',
    outputformat='flac',
    overwrite='ask',
    ffmpeg_cmd='ffmpeg',
    ffmpeg_loglevel='info',
    ffprobe_cmd='ffprobe',
    ffmpeg_add_params='',
    progress_meter='standard',
    dry=False,
    prg_loglevel='info',
    del_orig_files=False,
    characters_encoding='auto',
    auto_probe=True,
    ffmpeg_default_args='-y -hide_banner',
)
```
> [!IMPORTANT]
> :point_right: **Update in version 1.1.1**
>
> When `dry=False` (default), the `commandargs()` method returns FFmpeg command arguments as a `list` object, whereas it returns them as a `str` object when `dry=True`. This makes the method's output dynamic and adaptable to your intended use case.
>
> :point_right: **Update in version 1.2.0**
>
> * If you are integrating `FFCueSplitter` into a graphical user interface (GUI), set `auto_probe=False` during initialization to parse the CUE sheet immediately without blocking the main thread, then run `probe_audio_sources()` inside a background worker thread (see the [Decoupling `ffprobe` execution](#decoupling-ffprobe-execution-for-gui--background-worker-threads) example below).
> * Added the `ffmpeg_default_args` keyword argument with `"-hide_banner"` as its default value.

### Examples

Import the class (run `help(FFCueSplitter)` for full docstrings):

```python
>>> from ffcuesplitter.cuesplitter import FFCueSplitter
```

Initialize the parser in dry-run mode and retrieve the parsed track list:

```python
>>> getdata = FFCueSplitter(filename="tests/Three Samples_ASCII.cue", dry=True)
>>> tracks = getdata.audiotracks
>>> tracks
```

*Output:*

```
[{'FILE': 'Three Samples.flac', 'ALBUM': 'Sox - Three samples', 'PERFORMER': 'Sox the genius', 'DATE': '2021', 'GENRE': 'Noise', 'COMMENT': 'Just a little bit of noise generated with sox', 'TITLE': '300 Hz', 'TRACK_NUM': '1', 'INDEX 01': '00:00:00', 'FILE_TITLE': '300 Hz', 'START': 0, 'END': 88200, 'DURATION': 2.0}, {'FILE': 'Three Samples.flac', 'ALBUM': 'Sox - Three samples', 'PERFORMER': 'Sox the genius', 'DATE': '2021', 'GENRE': 'Noise', 'COMMENT': 'Just a little bit of noise generated with sox', 'TITLE': '400 Hz', 'TRACK_NUM': '2', 'INDEX 01': '00:02:00', 'FILE_TITLE': '400 Hz', 'START': 88200, 'END': 176400, 'DURATION': 2.0}, {'FILE': 'Three Samples.flac', 'ALBUM': 'Sox - Three samples', 'PERFORMER': 'Sox the genius', 'DATE': '2021', 'GENRE': 'Noise', 'COMMENT': 'Just a little bit of noise generated with sox', 'TITLE': '500 Hz', 'TRACK_NUM': '3', 'INDEX 01': '00:04:00', 'FILE_TITLE': '500 Hz', 'START': 176400, 'DURATION': 2.0}]
```

```python
>>> getdata.commandargs(tracks)
```

*Output:*  

```
{'recipes': [("ffmpeg -loglevel info -ss 0.0 -i 'tests/Three Samples.flac' -t 2.0 -metadata 'ARTIST=Sox ASCII' -metadata 'ALBUM=Test Samples ASCII' -metadata 'TITLE=300 Hz, ASCII' -metadata TRACK=1/3 -metadata DISCNUMBER= -metadata GENRE=Electronic -metadata DATE=2025 -metadata 'COMMENT=Just a little bit of frequency generated using Sox library' -metadata DISCID= -c:a flac -ar 44100 -y './01 - 300 Hz, ASCII.flac'", {'duration': 2.0, 'titletrack': '01 - 300 Hz, ASCII.flac'}), ("ffmpeg -loglevel info -ss 2.0 -i 'tests/Three Samples.flac' -t 2.0 -metadata 'ARTIST=Sox ASCII' -metadata 'ALBUM=Test Samples ASCII' -metadata 'TITLE=400 Hz, ASCII' -metadata TRACK=2/3 -metadata DISCNUMBER= -metadata GENRE=Electronic -metadata DATE=2025 -metadata 'COMMENT=Just a little bit of frequency generated using Sox library' -metadata DISCID= -c:a flac -ar 44100 -y './02 - 400 Hz, ASCII.flac'", {'duration': 2.0, 'titletrack': '02 - 400 Hz, ASCII.flac'}), ("ffmpeg -loglevel info -ss 4.0 -i 'tests/Three Samples.flac' -metadata 'ARTIST=Sox ASCII' -metadata 'ALBUM=Test Samples ASCII' -metadata 'TITLE=500 Hz, ASCII (è, é, ì, ò, à, ç, °)' -metadata TRACK=3/3 -metadata DISCNUMBER= -metadata GENRE=Electronic -metadata DATE=2025 -metadata 'COMMENT=Just a little bit of frequency generated using Sox library' -metadata DISCID= -c:a flac -ar 44100 -y './03 - 500 Hz, ASCII (è, é, ì, ò, à, ç, °).flac'", {'duration': 2.0, 'titletrack': '03 - 500 Hz, ASCII (è, é, ì, ò, à, ç, °).flac'})]}
```

```python
>>> getdata.cue.meta.data  # get CD info
```

*Output:* 

```
{'ALBUM': 'Sox - Three samples', 'PERFORMER': 'Sox the genius', 'DATE': '2021', 'GENRE': 'Noise', 'COMMENT': 'Just a little bit of noise generated with sox'}
```

```python
>>> getdata.probedata
```

*Output:*

```
[{'programs': [], 'stream_groups': [], 'streams': [{'codec_long_name': 'FLAC (Free Lossless Audio Codec)', 'codec_type': 'audio', 'sample_fmt': 's16', 'sample_rate': '44100', 'channel_layout': 'mono'}], 'format': {'filename': 'tests/Three Samples.flac', 'format_name': 'flac', 'duration': '6.000000'}}]
```

#### Decoupling ffprobe execution (for GUI / background worker threads)

```python
>>> from ffcuesplitter.cuesplitter import FFCueSplitter
>>> decoup = FFCueSplitter(
...     filename="tests/Three Samples_ASCII.cue",
...     auto_probe=False,
...     ffmpeg_default_args="-hide_banner -stats",
... )
>>> # `decoup.audiotracks` and `decoup.cue.meta.data` are already available here (without `DURATION`)
>>> tracks = decoup.probe_audio_sources()  # Run this inside your background worker thread
>>> cmdargs = decoup.commandargs(tracks)
```

## `FileSystemOperations`

This class is designed to perform write operations to disk. It provides a convenient interface for file system tasks, such as checking destination paths for existing files, writing tracks in a temporary directory, moving them to the final output directory, and optionally deleting the source files.

> [!CAUTION]
> Do NOT use the `work_on_temporary_directory()` method when the constructor arguments `dry=True` and `del_orig_files=True` are both set. In this context, `dry=True` does not prevent file deletion; even though the final audio tracks are not written, the source files will still be permanently deleted.

> [!WARNING]
> When the `collection` argument is specified—for example, `collection='author+album'`—the `author/album` directory is always created, even when `dry=True`. This is a side effect of using the `work_on_temporary_directory()` method.

Possible constructors (see [Arguments](#arguments)):

```python
FileSystemOperations(filename='filename')

FileSystemOperations(**kwargs)

FileSystemOperations(
    filename='filename',
    outputdir='.',
    collection='',
    outputformat='flac',
    overwrite='ask',
    ffmpeg_cmd='ffmpeg',
    ffmpeg_loglevel='info',
    ffprobe_cmd='ffprobe',
    ffmpeg_add_params='',
    progress_meter='standard',
    dry=False,
    prg_loglevel='info',
    del_orig_files=False,
    characters_encoding='auto',
    auto_probe=True,
    ffmpeg_default_args='-y -hide_banner',
)
```

### Examples

Import the class (run `help(FileSystemOperations)` for full docstrings):

```python
>>> from ffcuesplitter.user_service import FileSystemOperations
```

Initialize the class and execute the splitting workflow safely:

```python
>>> split = FileSystemOperations(filename="tests/Three Samples_ASCII.cue")
>>> if split.kwargs['dry']:
...     split.dry_run_mode()
... else:
...     overwr = split.check_for_overwriting()
...     if not overwr:
...         split.work_on_temporary_directory()
...
```