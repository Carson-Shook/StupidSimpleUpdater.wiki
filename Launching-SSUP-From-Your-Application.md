StupidSimpleUpdater must be launched by your application in order to check for updates. How exactly you decide to launch it will depend on the languages/frameworks you are using and your specific needs, but a few complete examples can be found on this page. 

## Launch with -appinv

When launching SSUP from your application, you should launch it with the `-appinv` argument. This argument indicates that the updater was launched by an application as opposed to having been launched by a user.
When launched by an application, the UpdateFrequency set in the [SSUPConfig](https://github.com/Carson-Shook/StupidSimpleUpdater/wiki/The-SSUPConfig-file) will be used to determine whether or not SSUP should check for a new version of your application. Generally you should always use this argument unless you need to handle the update schedule on your own or offer the user a way to manually check for an update.

## Examples

### C#

    try
    {
        Process.Start(AppDomain.CurrentDomain.BaseDirectory + @"StupidSimpleUpdater.exe");
    }
    catch
    {
        // Do nothing here because the user should not be interrupted if you misconfigure the updater.
    }

### C++

    void RunUpdater()
    {
        const int MAX_CMD = 32767;
        wchar_t pPath[MAX_PATH];
        wchar_t commandLine[MAX_CMD] = L"\"";
    
        GetModuleFileName(0, pPath, MAX_PATH);
        PathRemoveFileSpec(pPath);
        PathAppend(pPath, L"\\StupidSimpleUpdater.exe");
        wcscat_s(commandLine, pPath);
        wcscat_s(commandLine, L"\" -appinv");
    
        STARTUPINFO si;
        PROCESS_INFORMATION pi;
    
        ZeroMemory(&si, sizeof(si));
        si.cb = sizeof(si);
        ZeroMemory(&pi, sizeof(pi));
    
        CreateProcess(pPath, 
            commandLine, 
            NULL, 
            NULL, 
            FALSE, 
            CREATE_DEFAULT_ERROR_MODE | CREATE_NEW_PROCESS_GROUP, 
            NULL, 
            NULL, 
            &si, 
            &pi)
    }