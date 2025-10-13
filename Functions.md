# Functions


### run()

### input(
            self, *inputs,
            map: List[str] | None = None,
            rate: int = 0)

### output(*outputs)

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
