## ReadCPUInfo

### Build
* windows
  * vs studio build 

* linux
  * build command
    * LINUX X64
      * dotnet build -c Release -o  -p:DefineConstants=LINUX64 -p:Version=<Version>
    * ARM
      * dotnet build  -c Release -o -p:DefineConstants=ARMV7 -p:Version=<Version>
