# Using FFcuesplitter in your Python program 

## Available classes 
- [FFCueSplitter](https://github.com/jeanslack/FFcuesplitter/wiki/Usage-from-Python/#ffcuesplitter) Useful for obtaining information and ready-to-use recipes.
- [FileSystemOperations](https://github.com/jeanslack/FFcuesplitter/wiki/Usage-from-Python/#filesystemoperations) For automating splitting processes.

## Arguments
- ***filename*** _(str)_ absolute or relative CUE sheet file pathname.
- ***outputdir*** _(str)_ absolute or relative pathname to output files, default is `"."`, the same as file pathname.
- ***del_orig_files*** _(bool)_ On `True`, schedule the removal of source files after a successful conversion. Default is `False`.
- ***collection*** _(str)_ adds audio collection sub-dirctories, one of `"author+album", "author", "album"`, default is `""` .
- ***outputformat*** _(str)_ output format, one of `"wav", "flac", "mp3", "ogg", "opus", "copy"`, default is `"flac"` .
- ***overwrite*** _(str)_ overwriting options, one of `"ask", "never", "always"`, default is `"ask"`.
- ***characters_encoding*** _(str)_ characters encoding, for instance `"-utf-8", "ascii", "iso-8859-15"` etc, default is `"auto"`.
- ***ffmpeg_cmd*** _(str)_ an absolute path command of ffmpeg, default is `"ffmpeg"`
- ***ffmpeg_default_args*** _(str)_ Additional parameters to be placed immediately after the ffmpeg executable, which will influence the output behavior (e.g., -hide_banner, -stats, etc.) Default is `"-hide_banner"`.
- ***ffmpeg_add_params*** _(str)_ additionals parameters of FFmpeg (require to be quoted in single quotes), default is `''`.
- ***ffmpeg_loglevel*** _(str)_ one of `"error", "warning", "info", "verbose", "debug"`, default is `"info"` .
- ***ffprobe_cmd*** _(str)_ an absolute path command of ffprobe, default is `"ffprobe"`.
- ***progress_meter*** _(str)_ one of `"tqdm", "standard"`, default is `"standard"`. Note that `tqdm` argument adds `-progress pipe:1 -nostats -nostdin` parameter to the FFmpeg recipes. Keep this in mind if you intend to use these recipes in your program.
- ***prg_loglevel*** _(str)_ program logging level of tracking events to console. One of `"error", "warning", "info", "debug"`, default is `"info"`.
- ***dry*** _(bool)_ with `True`, perform the dry run with no changes done to filesystem. From v1.1.1, FFmpeg command arguments are now `list` objects using `dry=False` (default), `str` objects using `dry=True`. This will make the resulting output dynamic, depending on its intended use.
- ***auto_probe*** _(bool)_ With `True` (default), an automatic probing process (*auto probing*) is performed to populate the `audiotracks` DURATION and `probedata` attributes. Use `auto_probe=False` if you want more control over the flow of tasks, such as using a separate worker thread.

----   
> [!NOTE]
> In the following examples we will use the sample file  [Three Samples_ASCII.cue](https://github.com/jeanslack/FFcuesplitter/tree/main/tests) inside the sources directory. To get the same results when trying the following examples yourself, be sure to open the Python console inside the source directory. 

## _FFCueSplitter_

The FFCueSplitter class was designed for retrieving essential data related to audio track splitting, audio CD information's and some probing properties. You can use this class, along with all its public methods and constructor arguments, without ever actually writing anything to your disks.

Possible constructors (see [Arguments](https://github.com/jeanslack/FFcuesplitter/wiki/Usage-from-Python/#arguments)):

```python
FFCueSplitter(filename='filename') 

FFCueSplitter(**kwargs) 

FFCueSplitter(
    filename='filename', outputdir='.', collection='', 
    outputformat='flac', overwrite='ask', ffmpeg_cmd='ffmpeg', 
    ffmpeg_loglevel='info', ffprobe_cmd='ffprobe', ffmpeg_add_params='', 
    progress_meter='standard', dry=False, prg_loglevel='info',
    del_orig_files=False, characters_encoding='auto', auto_probe=True,
    ffmpeg_default_args="-y -hide_banner",
)
```
> [!IMPORTANT]
> :point_right: **Update in version 1.1.1**
>
> Using `dry=False` (default), the `commandargs` method returns FFmpeg command arguments as a `list` object, whereas it returns them as a `str` object when `dry=True`. This makes the output of this method dynamic and adaptable to the intended use case.
>
> :point_right: **Update in version 1.2.0**
>
> - If you are integrating `FFCueSplitter` into a graphical interface (GUI), you can set `auto_probe=False` during initialization to parse the CUE sheet immediately without blocking the main thread, and run `probe_audio_sources()` inside a background worker thread (see [Decoupling ffprobe execution](https://github.com/jeanslack/FFcuesplitter/wiki/Usage-from-Python/_edit#decoupling-ffprobe-execution-for-gui--background-worker-threads-or-any) example below)
> - Added `ffmpeg_default_args` keyword with "-hide_banner" default value.


Examples: 

```python
>>> from ffcuesplitter.cuesplitter import FFCueSplitter
```
_For more details, type_ `help(FFCueSplitter)`    

```python
>>> getdata = FFCueSplitter(filename="tests/Three Samples_ASCII.cue", dry=True)
>>> tracks = getdata.audiotracks
>>> tracks
```
Output:   
```
[{'FILE': 'Three Samples.flac', 'ALBUM': 'Sox - Three samples', 'PERFORMER': 'Sox the genius', 'DATE': '2021', 'GENRE': 'Noise', 'COMMENT': 'Just a little bit of noise generated with sox', 'TITLE': '300 Hz', 'TRACK_NUM': '1', 'INDEX 01': '00:00:00', 'FILE_TITLE': '300 Hz', 'START': 0, 'END': 88200, 'DURATION': 2.0}, {'FILE': 'Three Samples.flac', 'ALBUM': 'Sox - Three samples', 'PERFORMER': 'Sox the genius', 'DATE': '2021', 'GENRE': 'Noise', 'COMMENT': 'Just a little bit of noise generated with sox', 'TITLE': '400 Hz', 'TRACK_NUM': '2', 'INDEX 01': '00:02:00', 'FILE_TITLE': '400 Hz', 'START': 88200, 'END': 176400, 'DURATION': 2.0}, {'FILE': 'Three Samples.flac', 'ALBUM': 'Sox - Three samples', 'PERFORMER': 'Sox the genius', 'DATE': '2021', 'GENRE': 'Noise', 'COMMENT': 'Just a little bit of noise generated with sox', 'TITLE': '500 Hz', 'TRACK_NUM': '3', 'INDEX 01': '00:04:00', 'FILE_TITLE': '500 Hz', 'START': 176400, 'DURATION': 2.0}]
```

```python
>>> getdata.commandargs(tracks)
```

Output:   
```
{'recipes': [("ffmpeg -loglevel info -ss 0.0 -i 'tests/Three Samples.flac' -t 2.0 -metadata 'ARTIST=Sox ASCII' -metadata 'ALBUM=Test Samples ASCII' -metadata 'TITLE=300 Hz, ASCII' -metadata TRACK=1/3 -metadata DISCNUMBER= -metadata GENRE=Electronic -metadata DATE=2025 -metadata 'COMMENT=Just a little bit of frequency generated using Sox library' -metadata DISCID= -c:a flac -ar 44100 -y './01 - 300 Hz, ASCII.flac'", {'duration': 2.0, 'titletrack': '01 - 300 Hz, ASCII.flac'}), ("ffmpeg -loglevel info -ss 2.0 -i 'tests/Three Samples.flac' -t 2.0 -metadata 'ARTIST=Sox ASCII' -metadata 'ALBUM=Test Samples ASCII' -metadata 'TITLE=400 Hz, ASCII' -metadata TRACK=2/3 -metadata DISCNUMBER= -metadata GENRE=Electronic -metadata DATE=2025 -metadata 'COMMENT=Just a little bit of frequency generated using Sox library' -metadata DISCID= -c:a flac -ar 44100 -y './02 - 400 Hz, ASCII.flac'", {'duration': 2.0, 'titletrack': '02 - 400 Hz, ASCII.flac'}), ("ffmpeg -loglevel info -ss 4.0 -i 'tests/Three Samples.flac' -metadata 'ARTIST=Sox ASCII' -metadata 'ALBUM=Test Samples ASCII' -metadata 'TITLE=500 Hz, ASCII (è, é, ì, ò, à, ç, °)' -metadata TRACK=3/3 -metadata DISCNUMBER= -metadata GENRE=Electronic -metadata DATE=2025 -metadata 'COMMENT=Just a little bit of frequency generated using Sox library' -metadata DISCID= -c:a flac -ar 44100 -y './03 - 500 Hz, ASCII (è, é, ì, ò, à, ç, °).flac'", {'duration': 2.0, 'titletrack': '03 - 500 Hz, ASCII (è, é, ì, ò, à, ç, °).flac'})]}
```

```python
>>> getdata.cue.meta.data  # get CD info
```
Output:   
```
{'ALBUM': 'Sox - Three samples', 'PERFORMER': 'Sox the genius', 'DATE': '2021', 'GENRE': 'Noise', 'COMMENT': 'Just a little bit of noise generated with sox'}
```

```python
>>> getdata.probedata
```

Output:

```
[{'programs': [], 'stream_groups': [], 'streams': [{'codec_long_name': 'FLAC (Free Lossless Audio Codec)', 'codec_type': 'audio', 'sample_fmt': 's16', 'sample_rate': '44100', 'channel_layout': 'mono'}], 'format': {'filename': 'tests/Three Samples.flac', 'format_name': 'flac', 'duration': '6.000000'}}]
```

#### Decoupling `ffprobe` execution (for GUI / background worker threads or any)

```python
>>> from ffcuesplitter.cuesplitter import FFCueSplitter
>>> decoup = FFCueSplitter(filename="tests/Three Samples_ASCII.cue", auto_probe=False, ffmpeg_default_args="-hide_banner -stats")
>>> # `decoup.audiotracks` and `decoup.cue.meta.data` are already available here (without `DURATION`)
>>> tracks = decoup.probe_audio_sources()  # run this inside your worker thread
>>> cmdargs = decoup.commandargs(tracks)
```

## _FileSystemOperations_

Essentially, this class is designed to perform write operations to disk. It implements a convenient interface for file system operations, such as overwrite file checking and file destinations, writing files in a temporary context, move files from temporary directory to output directory, and optionally deleting source files. 

> [!CAUTION]
> Do NOT use the `work_on_temporary_directory()` method if the constructor arguments `dry=True` and `del_orig_files=True` are set. In this context, the `dry=True` argument is ineffective when combined with `del_orig_files=True`; even though the final audio tracks are not written, the source files will still be permanently deleted. 

> [!WARNING]
> When the `collection` argument is specified—for example, `collection='author+album'`—the `author/album` directory is always created, even when `dry=True`. This is a side effect of using the `work_on_temporary_directory()` method.

Possible constructors (see [Arguments](https://github.com/jeanslack/FFcuesplitter/wiki/Usage-from-Python/#arguments)):

```python
FileSystemOperations(filename='filename') 

FileSystemOperations(**kwargs) 

FileSystemOperations(
    filename='filename', outputdir='.', collection='', 
    outputformat='flac', overwrite='ask', ffmpeg_cmd='ffmpeg', 
    ffmpeg_loglevel='info', ffprobe_cmd='ffprobe', ffmpeg_add_params='', 
    progress_meter='standard', dry=False, prg_loglevel='info',
    del_orig_files=False, characters_encoding='auto', auto_probe=True
    ffmpeg_default_args="-y -hide_banner",
)
```
Examples: 


```python
>>> from ffcuesplitter.user_service import FileSystemOperations
```
_For more details, type_ `help(FileSystemOperations)` 

```python
>>> split = FileSystemOperations(filename="tests/Three Samples_ASCII.cue")
>>> if split.kwargs['dry']:
>>>     split.dry_run_mode()
>>> else:
>>>     overwr = split.check_for_overwriting()
>>>     if not overwr:
>>>         split.work_on_temporary_directory()
```
