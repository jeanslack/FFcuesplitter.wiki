Example of processing a single track (track 3):

```Python
import tempfile
from ffcuesplitter.cuesplitter import FFCueSplitter

myfile = FFCueSplitter('/home/user/my_file.cue', progress_meter='tqdm')
myfile.open_cuefile()
with tempfile.TemporaryDirectory(suffix=None, prefix='ffcuesplitter_', dir=None) as tmpdir:
    myfile.kwargs['tempdir'] = '/tmp/mytempdir'
    myfile.ffmpeg_arguments()
    myfile.processing(myfile.arguments[2], myfile.seconds[2])
    myfile.move_files_to_outputdir()
```
            