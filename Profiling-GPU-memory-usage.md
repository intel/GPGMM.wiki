### Recording through GPGMM

1. Use `gpgmm_always_record = true` in ARGS.gn to force recording per build OR specify `ALLOCATOR_RECORD_FLAGS` flags when creating the allocator.
2. Navigate to `chrome://tracing`, click the load button, then select `gpgmm_event_trace.json` file to view.

### Recording system-wide on Windows OS

1. Install Windows Performance Toolkit (must be checked), a component of the [Windows 10 SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/).
2. Open `C:\Program Files (x86)\Windows Kits\10\Windows Performance Toolkit\perfcore.ini` in notepad.
3. Append `perf_dx.dll` to `perfcore.ini`.

Then to record:

1. Open a admin command-prompt by typing "cmd" in Windows Search then clicking "Run As Administrator".
2. Run `C:\Program Files (x86)\Windows Kits\10\Windows Performance Toolkit\gpuview\log.cmd` to START recording.
3. Run `C:\Program Files (x86)\Windows Kits\10\Windows Performance Toolkit\gpuview\log.cmd` again to STOP recording.
4. Open `Merged.etl` in GPUView.exe or Windows Performance Analyzer (WPA.exe) to view.
