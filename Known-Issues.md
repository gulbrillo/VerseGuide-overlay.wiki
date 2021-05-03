### A JavaScript error occured in the main process
```
Uncaught Exception:
Error [ERR_SOCKET_DGRAM_NOT_RUNNING]: Not running
  at healthCheck (dgram.js:888:11)
  at Socket.close (dgram.js:710:3)
  at node_(...?):24
at processTicksAndRejections (internal/process/task_queues.js:83:21)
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