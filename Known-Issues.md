### Stop process listener
```
[20324:0508/151517.614:ERROR:crashpad_client_win.cc(808)] not connected
Renderer process crashed - see https://www.electronjs.org/docs/tutorial/application-debugging for potential debugging information.
```
needs a try catch

### Mouse drags to the left when overlay is active
mouse interception seems to be translated to left movement

### A JavaScript error occured in the main process
```
Uncaught Exception:
Error [ERR_SOCKET_DGRAM_NOT_RUNNING]: Not running
  at healthCheck (dgram.js:888:11)
  at Socket.close (dgram.js:710:3)
  at node_(...?):24
at processTicksAndRejections (internal/process/task_queues.js:83:21)
```

this is Socket.close() on in ntp module (line 24)

also github api. all internet access fails during sleep mode
```
[9356:0508/042856.773:WARNING:dns_config_service_win.cc(692)] Failed to read DnsConfig.
[23508:0508/042856.785:WARNING:dns_config_service_win.cc(692)] Failed to read DnsConfig.
[23508:0508/150547.494:INFO:CONSOLE(777)] "Error: getaddrinfo ENOTFOUND api.github.com", source: file:///C:/Users/Simon/Documents/Web/verseguide.electron/verseguide-overlay/client/dist/index/index.html (777)
[23508:0508/150548.753:WARNING:dns_config_service_win.cc(692)] Failed to read DnsConfig.
[9356:0508/150548.756:WARNING:dns_config_service_win.cc(692)] Failed to read DnsConfig.
```
### .dll is in use when Star Citizen is running even when overlay app is terminated

this might break updates

node-ovhook/src/main.cc
```cpp
  std::wcout << helper << " with dll: " << dll;
  std::wstring args = std::to_wstring(processId) + L" " + std::to_wstring(threadId) + L" \"" + dll + L"\"";
  return win_utils::createProcess(helper, args);
```

node-ovhook/src/utils.hpp
```cpp
inline bool createProcess(const std::wstring& path, const std::wstring& argument)
{
    PROCESS_INFORMATION ProcInfo = { 0 };
    STARTUPINFO StartupInfo = { 0 };

    std::wstring dir = path;
    dir.erase(path.find_last_of('\\'));
    std::wstring cmdLine = L"\"";
    cmdLine.append(path).append(L"\" ").append(argument);

    BOOL ret = CreateProcessW(path.c_str(), (LPWSTR)(cmdLine.c_str()), NULL, NULL, FALSE, CREATE_NO_WINDOW, NULL, dir.c_str(), &StartupInfo, &ProcInfo); //CREATE_NO_WINDOW prevents a console to be created. otherwise pass 0

    if (ProcInfo.hProcess != NULL)
    {
        CloseHandle(ProcInfo.hProcess);
    }
    if (ProcInfo.hThread != NULL)
    {
        CloseHandle(ProcInfo.hThread);
    }

    return ret == TRUE;
}
```

### handle --squirrel-firstrun (make sure the app does not update on first run)

see https://github.com/electron/windows-installer#handling-squirrel-events

Notice that the first time the installer launches your app, your app will see a --squirrel-firstrun flag. This allows you to do things like showing up a splash screen or presenting a settings UI. Another thing to be aware of is that, since the app is spawned by squirrel and squirrel acquires a file lock during installation, you won't be able to successfully check for app updates till a few seconds later when squirrel releases the lock.

### Process monitor may throw `ERR_WQL_QUERY_FAILED`

this breaks the app. add graceful error.

client\node_modules\wql-process-monitor\lib\processMonitor.cjs

### ERR_SOCKET_DGRAM_NOT_RUNNING

at healthCheck dgram.js:888:11 
at Socket.close dgram.js:710:3

(maybe related to `Error: Operation timed out`)

### Mouse always moves left

when overlay is active and mouse is intercepted
