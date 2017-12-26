You can build the DLL if you have Delphi Seattle or later, or you will find a pre-built DLL in the Win32/Release folder.

Copy the MGStorage.DLL file to the desired permenant location, then run the following command As Administrator:

C:\>regsvr32 MGStorage.dll /install

To uninstall, use the /uninstall option:

C:\>regsvr32 MGStorage.dll /uninstall
