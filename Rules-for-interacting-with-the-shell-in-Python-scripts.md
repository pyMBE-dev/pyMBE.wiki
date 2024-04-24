In pyMBE, we avoid interacting with the shell using [`os.system()`](https://docs.python.org/3/library/os.html#os.system) (which directly exposes the shell), in favor of safer and more interoperable alternatives: [`subprocess.check_output()`](https://docs.python.org/3/library/subprocess.html#subprocess.check_output) (`shell=False` is default), [`tempfile.TemporaryDirectory()`](https://docs.python.org/3/library/tempfile.html#tempfile.TemporaryDirectory), [`os.makedirs()`](https://docs.python.org/3/library/os.html#os.makedirs), [`shutil.move()`](https://docs.python.org/3/library/shutil.html#shutil.move), [`glob.glob()`](https://docs.python.org/3/library/glob.html#glob.glob).

Rules for escaping characters with special meaning in paths (e.g. whitespace, slashes) are cumbersome and easy to forget; `subprocess` does all that for us. When interrupting a Python script that calls `os.system()` in a loop (e.g. the testsuite), the interrupt signal is forwarded to the subprocess without affecting the main process; hence the subprocess is interrupted but the main process continues iterating the loop. With `subprocess.check_output()`, the signal interrupts the subprocess *and* the main process (via a `KeyboardInterrupt` that can be caught and gracefully handled by a `try ... except` clause). When a shell command fails, `os.system()` silently ignores the issue: it returns an OS-specific error code, and Python continues executing the code; here is a somewhat contrived example:

```py
import os
import subprocess
print("os.system()")
os.system("ls important_file.bak") # is there a backup file?
print("rm important_file")         # oops!
print("subprocess.check_output()")
subprocess.check_output(["ls", "important_file.bak"])
print("rm important_file")         # will never execute without a backup file
```
Output:
```
ls: cannot access 'important_file.bak': No such file or directory
rm important_file
ls: cannot access 'important_file.bak': No such file or directory
Traceback (most recent call last):
  File "/home/user/mwe.py", line 5, in <module>
    subprocess.check_output(["ls", "important_file.bak"])
  File "/usr/lib/python3.10/subprocess.py", line 421, in check_output
    return run(*popenargs, stdout=PIPE, timeout=timeout, check=True,
  File "/usr/lib/python3.10/subprocess.py", line 526, in run
    raise CalledProcessError(retcode, process.args,
subprocess.CalledProcessError: Command '['ls', 'important_file.bak']' returned non-zero exit status 2.
```

Note that [`subprocess.run()`](https://docs.python.org/3/library/subprocess.html#subprocess.run) won't raise an exception: it returns an object that wraps the exception and provides more info, such as the error code and the command line arguments, to help the user diagnose the issue. Also, some of the `rm path/*` commands can probably be replaced with a temporary folder context manager, which is automatically cleaned up when leaving the context manager.