# Contributing Guidelines

Please check out contributing guidelines [here](https://docs.github.com/articles/github-community-guidelines)

* Fork the project
* Switch to the branch that has the name of the OS you are using. i.e. build-darwin: MacOS, build-linux: Linux, build-windows: Windows.
* Navigate to `pyffmpeg/pyffmpeg/static/bin/` on your computer then select the folder for the OS and then copy the `.py` file also for the OS. i.e. `darwin/darwin.py`: MacOS, `linux/linux.py`: Linux, `win32/win32.py`: Windows.
* Copy the file outside the repo directory, becuase you will changed directory away from your build-`os` branch. So copy it to say your desktop.
* Now Switch branch to the `develop` branch and create a new branch with the `develop` branch as its base branch.
* After you make your changes send the pull request to the `develop` branch.
* After your pull resquest has been merged, delete your new branch. Switch to the develop branch and fetch upstream, then create a new branch out of the develop branch again.

## Testing
Always test your code whiles working with

```python local_t_est.py```

for pyffmpeg test and

```python local_probe_t_est.py```

for FFprobe test

When you are done, test using pytest

```pytest -v```
