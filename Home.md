## Create Linux development environment on Microsoft Windows 11
Development of the UPnP software development kit has been started on Linux and was then ported to Microsoft Windows. So main development is done on Linux. For this I use virtual machines with **Debian** that I connect with **OpenSSH**. A similar environment on MS Windows help me to be consistent with my other workstations and I have no experience with Visual Studio. Fortunately MS Windows 10/11 provides an **OpenSSH server**, the **W**indows **S**ubsystem for **L**inux (**wsl**) and the command-line toolset [Build Tools for Visual Studio](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022) for free that do not need complete Visual Studio. For details have a look at [Use the Microsoft C++ toolset from the command line](https://learn.microsoft.com/en-us/cpp/build/building-on-the-command-line).

On the MS Windows 11 device
- Create a user account, add it to the administrators group and use it now.<br/>
  (Computer Management -> Local Users and Groups -> Users)
- Enable the **OpenSSH Server** as described at [Install OpenSSH for Windows Server](https://learn.microsoft.com/en-us/windows-server/administration/OpenSSH/openssh_install_firstuse?tabs=gui&pivots=windows-server-2022#install-openssh-for-windows-server)
- Download and [Install Git for Windows](https://learn.microsoft.com/en-us/devops/develop/git/install-and-set-up-git#install-git-for-windows)<br/>
  Accept the default options except<br/>
  check: Use external OpenSSH<br/>
  check: Checkout as is, commit Unix style line endings<br/>
  I do not want git to use a credential store. So later on a **wsl** command prompt I disable it with `git.exe config --unset credential.helper`
- If you use the Remote Desktop as I do then you can enable it<br/>
  (System -> For developers -> Remote Desktop = ON)<br/>
  I do not have a Domain server providing a Microsoft Windows Domain. So I have to **uncheck** "*Require devices to use Network level Authentication to connect (Recommended)*". As responsible developer you should have a protected environment so that the given warnings shouldn't matter.

On my Linux Management Workstation I
- install **rdesktop** and use it:
```
~$ sudo apt install rdesktop
~$ rdesktop -u username win11-devel &
```
- ssh into then MS Windows device (e.g. `win11-devel`), install **wsl** [How to install Linux on Windows with WSL](https://learn.microsoft.com/en-us/windows/wsl/install), and start it:
```
~$ ssh win11-devel
username@WIN11-DEVEL C:\Users\username> wsl --install -d Debian
username@WIN11-DEVEL C:\Users\username> wsl
```
- You are now in the Linux subsystem. Use your favorite editor. If not available you can install it with `apt`. You need it to create cofiguration files. Create this file for the MS Windows development environment. For details look at [Use the Microsoft C++ toolset from the command line](https://learn.microsoft.com/en-us/cpp/build/building-on-the-command-line). For setting `TERM=msys` have a look at [how to fix "WARNING: terminal is not fully functional" error in command console?](https://stackoverflow.com/questions/11219266/how-to-fix-warning-terminal-is-not-fully-functional-error-in-command-console#comment31504293_11219295).
```
username@win11-devel:/mnt/c/Users/username$ cat setenv.bat
set TERM=msys
@set PATH=%PATH%C:\Users\username\devel\UPnPsdk-dev\UPnPsdk-project\build\bin\Debug;
@set PATH=%PATH%C:\Users\username\devel\UPnPsdk-dev\UPnPsdk-project\build\bin\Release
"C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Auxiliary\Build\vcvarsall.bat" amd64
@rem The batch file above will exit directly to the console prompt. Following commands here will never be executed.
```
- For managing directory and file permissions create this file. For detailed information look at [Fix Windows Subsystem for Linux (WSL) File Permissions](https://www.turek.dev/posts/fix-wsl-file-permissions/)
```
username@win11-devel:/mnt/c/Users/username$ cat /etc/wsl.conf
[automount]
# umask value masks out (i.e. unsets) the group and others write bit for both files and directories
# fmask value masks out the user, group and others execute bit for just files
options = "metadata,umask=22,fmask=111"`
```
- For MS Windows it is always a good idea to reboot after some installation and configuration. So logout on all sessions and do it.

From the Linux Workstation:

- To start working execute:
```
~$ ssh win11-devel
username@WIN11-DEVEL C:\Users\username> setenv.bat
username@WIN11-DEVEL C:\Users\username> wsl
username@win11-devel:/mnt/c/Users/username$ sudo mkdir /run/screen --mode=777 && screen   # if you like to use it. Maybe you have to install screen before.
username@win11-devel:/mnt/c/Users/username$ mkdir -p devel/UPnP-dev/
username@win11-devel:/mnt/c/Users/username$ cd devel/UPnP-dev/
username@win11-devel:/mnt/c/Users/username$ chmod u+x '/mnt/c/Program Files/Git/cmd/git.exe   # only one time needed
username@win11-devel:/mnt/c/Users/username$ git.exe clone https://github.com/UPnPsdk/UPnPsdk.git UPnPsdk-project/
username@win11-devel:/mnt/c/Users/username$ chmod u+x '/mnt/c/Program Files (x86)/Microsoft Visual Studio/2022/BuildTools/Common7/IDE/CommonExtensions/Microsoft/CMake/CMake/bin/cmake.exe'   # only one time needed
username@win11-devel:/mnt/c/Users/username$ cmake.exe -S . -B build -D UPnPsdk_WITH_GOOGLETEST=ON -D UPnPsdk_WITH_OPENSSL=OFF
```
- Run tests:
```
username@win11-devel:/mnt/c/Users/username$ pwsh.exe -c "[System.Environment]::SetEnvironmentVariable('GITHUB_ACTIONS', 'set'); [System.Environment]::SetEnvironmentVariable('UPnPsdk_DEBUG', 'set'); cd .\build\; ctest -C Release --timeout 1 --output-on-failure"
```