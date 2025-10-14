# Functions


### run()
This method is called for every chain method you call. `convert`, `options` are not chain commands and hence don't require you call this `run`.

### input(
            self, *inputs,
            map: List[str] | None = None,
            rate: int = 0)
You can set multiple files. You should include a map when you set multiple files.
```
ff.input(input_file, inp2, map=['0:v', '1:0']).output(out).run()
```
In the above we are selecting the video stream of the first input file `0` and using the first stream of the second file `1`.

### output(*outputs)

### clip(start, end)
Make subclib
```
ff.input(input_file).clip(5, 100).output(out).run()
```
The start and end time can be specified in int, float or as a timestamp ('10:01:05')

### duration(duration)
Set duration
```
ff.input(input_file).duration(10).output(out).run()
```

### bitrate(value: int, specifier: str = "")

### aspect_ratio(value: str, map: str)

### filter(value: str, specifier: str = "")

### force()

### channels(value: int, specifier: str, map: str)

### rate(value: int = 24, specifier: str= "", map: str = "")

### codec(value: str = 'copy', specifier: str = "")

### disable(value: str)

### map(value: str)

### convert:

### options:

### get_ffmpeg_bin:

### log_level

Set the log level to control how much info and errors are display in the console.

```python
ff = FFmpeg()
ff.loglevel = 'info'
ff.convert('path/to/music_folder/f.mp3', 'f.wav')
```

#### Default
Default value is ```fatal```

#### Possible values
Corresponds with FFmpeg loglevel flags

* 'quiet'
* 'panic'
* 'fatal'
* 'error'
* 'warning'
* 'info'
* 'verbose'
* 'debug'
* 'trace'
