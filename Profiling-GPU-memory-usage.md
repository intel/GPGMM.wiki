## Overview

GPGMM can provide more detailed insights to application developers on GPU memory usage as well provide feedback on the performance of allocation. When this isn't sufficient (ex. external fragmentation), additional OS tools can be used to get a more complete picture of bottlenecks.

## Profiling memory usage internal to GPGMM.

1. Specify `ALLOCATOR_RECORD_FLAGS` option when creating the allocator. 
2. Run the app, where upon termination, a captured trace file will be dumped to the current working directory.
2. Navigate to `chrome://tracing`, click the load button, then select the trace file to view.

## Profiling OS-level GPU memory usage

1. Install Windows Performance Toolkit (must be checked), a component of the [Windows 10 SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/).
2. Open `C:\Program Files (x86)\Windows Kits\10\Windows Performance Toolkit\perfcore.ini` in notepad.
3. Append `perf_dx.dll` to `perfcore.ini`.

Then to record:

1. Open a admin command-prompt by typing "cmd" in Windows Search then clicking "Run As Administrator".
2. Run `C:\Program Files (x86)\Windows Kits\10\Windows Performance Toolkit\gpuview\log.cmd` to START recording.
3. Run `C:\Program Files (x86)\Windows Kits\10\Windows Performance Toolkit\gpuview\log.cmd` again to STOP recording.
4. Open `Merged.etl` in GPUView.exe or Windows Performance Analyzer (WPA.exe) to view.
