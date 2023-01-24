# How to use FFcuesplitter in your Python program.

```python
from ffcuesplitter.cuesplitter import FFCueSplitter
```
_For more details, type_ `help(FFCueSplitter)`  

Arguments passed to the constructor
```python
FFCueSplitter(filename, outputdir='.', collection='', 
              outputformat='flac', overwrite="ask", ffmpeg_cmd='ffmpeg', 
              ffmpeg_loglevel="info", ffprobe_cmd="ffprobe", ffmpeg_add_params='', 
              progress_meter="standard", dry=False)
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
- ***progress_meter:*** _(str)_ one of `"tqdm", "standard"`, default is `"standard"`.
- ***dry:*** _(bool)_ with `True`, perform the dry run with no changes done to filesystem.

----

## Examples    
For all the following examples we will use the resources in the [tests](https://github.com/jeanslack/FFcuesplitter/tree/main/tests) directory of the FFcuesplitter sources   

### Splittings from a cue file:   

```python
split = FFCueSplitter('Three Samples_ASCII.cue')
split.open_cuefile()
split.do_operations()
```

### Get data tracks and FFmpeg args command:   

```python
data = FFCueSplitter('Three Samples_ASCII.cue', dry=True)
data.open_cuefile()
data.audiotracks  # trackdata
data.cue.meta.data  # cd_info
data.ffmpeg_arguments()
```

### Some examples of more complex use (get more control)
 
Case One (Processing only specific tracks)   
```Python
import tempfile
from ffcuesplitter.cuesplitter import FFCueSplitter
from ffcuesplitter.exceptions import FFMpegError

myfile = FFCueSplitter('Three Samples_ASCII.cue', progress_meter='tqdm')
myfile.open_cuefile()

with tempfile.TemporaryDirectory(suffix=None, prefix='ffcuesplitter_', dir=None) as tmpdir:
    myfile.kwargs['tempdir'] = tmpdir
    myfile.ffmpeg_arguments()
    try:
        myfile.processing(myfile.arguments[1], myfile.seconds[1]) # Audio track number 2 should be extracted
        myfile.move_files_to_outputdir()
    except (IndexError, FFMpegError) as err:
        raise(err)
```

Case Two (Another possible implementation)   
```Python
import sys
import shutil
import tempfile
from ffcuesplitter.cuesplitter import FFCueSplitter

myfiles = FFCueSplitter('Three Samples_ASCII.cue', progress_meter='tqdm')

try:
    myfiles.open_cuefile()
except Exception as err:
    sys.exit(err)

# Check for file overwriting (optional but useful)
if myfiles.check_for_overwriting() is True or myfiles.audiotracks == []:
    sys.exit()

tmpdir = tempfile.mkdtemp(suffix=None, prefix='FFcuesplitterGUI_', dir=None)
myfiles.kwargs['tempdir'] = tmpdir
args = myfiles.ffmpeg_arguments()  # get command/arguments list

for cmd, tsec in zip(args['arguments'], args['seconds']):
    myfiles.processing(cmd, tsec)  # using one of availables processing
    # Note that you can also use your custom processing

myfiles.move_files_to_outputdir()
shutil.rmtree(tmpdir, ignore_errors=True)
```