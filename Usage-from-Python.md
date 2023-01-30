# How to use FFcuesplitter in your Python program.

## Available classes 
- `FFCueSplitter()` Useful for obtaining information and ready-to-use recipes.
- `FileSystemOperations()` Useful for automating splitting processes.

The arguments passed to the constructors of these classes are exactly the same. The `FileSystemOperations` class is a subclass of `FFCueSplitter` which inherits from the base class `FFMpeg`. See below.

```python
FFCueSplitter(filename, outputdir='.', collection='', 
              outputformat='flac', overwrite='ask', ffmpeg_cmd='ffmpeg', 
              ffmpeg_loglevel='info', ffprobe_cmd='ffprobe', ffmpeg_add_params='', 
              progress_meter='standard', dry=False, prg_loglevel='info')
```

```python
FileSystemOperations(filename, outputdir='.', collection='', 
                     outputformat='flac', overwrite='ask', ffmpeg_cmd='ffmpeg', 
                     ffmpeg_loglevel='info', ffprobe_cmd='ffprobe', ffmpeg_add_params='', 
                     progress_meter='standard', dry=False, prg_loglevel='info')
```
Parameters meaning
- ***filename:*** _(str)_ absolute or relative CUE sheet file pathname.
- ***outputdir:*** _(str)_ absolute or relative pathname to output files, default is `"."`
- ***collection:*** _(str)_ auto-create additional sub-folders, one of `"artist+album", "artist", "album"`, default is `""` .
- ***outputformat:*** _(str)_ output format, one of `"wav", "flac", "mp3", "ogg", "opus", "copy"`, default is `"flac"` .
- ***overwrite:*** _(str)_ overwriting options, one of `"ask", "never", "always"`, default is `"ask"`.
- ***ffmpeg_cmd:*** _(str)_ an absolute path command of ffmpeg, default is `"ffmpeg"`
- ***ffmpeg_add_params:*** _(str)_ additionals parameters of FFmpeg (require to be quoted in single quotes), default is `''`.
- ***ffmpeg_loglevel:*** _(str)_ one of `"error", "warning", "info", "verbose", "debug"`, default is `"info"` .
- ***ffprobe_cmd:*** _(str)_ an absolute path command of ffprobe, default is `"ffprobe"`.
- ***progress_meter:*** _(str)_ one of `"tqdm", "standard"`, default is `"standard"`. The `tqdm` argument provides slightly different FFmpeg command output from the `standard` argument because it adds the `-progress pipe:1 -nostats -nostdin` parameter to the FFmpeg commands in recipes. Keep this in mind if you intend to use the recipes in your own way.
- ***dry:*** _(bool)_ with `True`, perform the dry run with no changes done to filesystem.
- ***prg_loglevel:*** _(str)_ program loglevel to tracking events to console. One of `"debug", "info", "warning", "error"`, default is `"info"`.

----   

> For all the following examples we will use the resources in the [tests](https://github.com/jeanslack/FFcuesplitter/tree/main/tests) directory of the FFcuesplitter sources. Make sure you open the Python console inside the source directory. 

## Using FFCueSplitter class

```python
>>> from ffcuesplitter.cuesplitter import FFCueSplitter
```
_For more details, type_ `help(FFCueSplitter)`     

```python
>>> getdata = FFCueSplitter("tests/Three Samples_ASCII.cue", dry=True)
>>> getdata.open_cuefile()  # you need to open the cue file first.
>>> getdata.audiotracks  # get audio tracks list taken from the cue file.
[{'FILE': 'Three Samples.flac', 'ALBUM': 'Sox - Three samples', 'PERFORMER': 'Sox the genius', 'DATE': '2021', 'GENRE': 'Noise', 'COMMENT': 'Just a little bit of noise generated with sox', 'TITLE': '300 Hz', 'TRACK_NUM': '1', 'INDEX 01': '00:00:00', 'START': 0, 'END': 88200, 'DURATION': 2.0}, {'FILE': 'Three Samples.flac', 'ALBUM': 'Sox - Three samples', 'PERFORMER': 'Sox the genius', 'DATE': '2021', 'GENRE': 'Noise', 'COMMENT': 'Just a little bit of noise generated with sox', 'TITLE': '400 Hz', 'TRACK_NUM': '2', 'INDEX 01': '00:02:00', 'START': 88200, 'END': 176400, 'DURATION': 2.0}, {'FILE': 'Three Samples.flac', 'ALBUM': 'Sox - Three samples', 'PERFORMER': 'Sox the genius', 'DATE': '2021', 'GENRE': 'Noise', 'COMMENT': 'Just a little bit of noise generated with sox', 'TITLE': '500 Hz', 'TRACK_NUM': '3', 'INDEX 01': '00:04:00', 'START': 176400, 'DURATION': 2.0}]
>>> getdata.cue.meta.data  # get CD info
{'ALBUM': 'Sox - Three samples', 'PERFORMER': 'Sox the genius', 'DATE': '2021', 'GENRE': 'Noise', 'COMMENT': 'Just a little bit of noise generated with sox'}
>>> getdata.commandargs()  # get FFmpeg command/arguments recipes.
{'recipes': [('"ffmpeg"  -loglevel info  -i "tests/Three Samples.flac" -ss 0.0 -to 2.0 -metadata ARTIST="Sox the genius" -metadata ALBUM="Sox - Three samples" -metadata TITLE="300 Hz" -metadata TRACK="1/3" -metadata DISCNUMBER="" -metadata GENRE="Noise" -metadata DATE="2021" -metadata COMMENT="Just a little bit of noise generated with sox" -metadata DISCID="" -c:a flac -ar 44100  -y "./01 - 300 Hz.flac"', {'duration': 2.0, 'titletrack': '01 - 300 Hz.flac'}), ('"ffmpeg"  -loglevel info  -i "tests/Three Samples.flac" -ss 2.0 -to 4.0 -metadata ARTIST="Sox the genius" -metadata ALBUM="Sox - Three samples" -metadata TITLE="400 Hz" -metadata TRACK="2/3" -metadata DISCNUMBER="" -metadata GENRE="Noise" -metadata DATE="2021" -metadata COMMENT="Just a little bit of noise generated with sox" -metadata DISCID="" -c:a flac -ar 44100  -y "./02 - 400 Hz.flac"', {'duration': 2.0, 'titletrack': '02 - 400 Hz.flac'}), ('"ffmpeg"  -loglevel info  -i "tests/Three Samples.flac" -ss 4.0 -metadata ARTIST="Sox the genius" -metadata ALBUM="Sox - Three samples" -metadata TITLE="500 Hz" -metadata TRACK="3/3" -metadata DISCNUMBER="" -metadata GENRE="Noise" -metadata DATE="2021" -metadata COMMENT="Just a little bit of noise generated with sox" -metadata DISCID="" -c:a flac -ar 44100  -y "./03 - 500 Hz.flac"', {'duration': 2.0, 'titletrack': '03 - 500 Hz.flac'})]}
```

## Using FileSystemOperations class

```python
>>> from ffcuesplitter.user_service import FileSystemOperations
```
_For more details, type_ `help(FileSystemOperations)` 

```python
>>> split = FileSystemOperations("tests/Three Samples_ASCII.cue")
>>> if split.kwargs['dry']:
>>>     split.dry_run_mode()
>>> else:
>>>     overwr = split.check_for_overwriting()
>>>     if not overwr:
>>>         split.work_on_temporary_directory()
```

