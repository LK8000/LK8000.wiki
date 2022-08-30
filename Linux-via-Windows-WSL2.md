## Windows Subsystem for Linux / WSL2
Though it's not yet possible to natively run Linux GUI apps under Windows (it's announced for the end of 2020), you can run a command-line Ubuntu via Windows Subsystem for Linux (WSL2) that boots in seconds vs. a traditional Virtual Machine. 

WSL2 is recommended vs. WSL as it [improves file system performance](https://docs.microsoft.com/en-us/windows/wsl/compare-versions) and supports 32 bits builds. If WSL2 isn't installed there are many tutorials online, basically it entails adding the feature to Windows (Control Panel / Programs / Programs and Features / Turn Windows features on or off / Enable Windows subsystem for Linux), and next installing Ubuntu from the Windows Store. Ensure you first [upgraded to Windows 10 2204](https://www.microsoft.com/en-gb/software-download/windows10) (as of June 2020). Microsoft's instructions to setup WSL2 can be found [here](https://docs.microsoft.com/en-us/windows/wsl/install-win10).

Additionally you may want to install the enhanced Windows Terminal from the Windows Store that offers a few bells & wistles such as tabs support.  

### Setup your environment
Now that WSL2 is setup, open your new Ubuntu terminal and follow the [[Linux]] steps. 

#### Symlinks for android build
If you intend to build for android, don't forget about symlinks: when cloning your LK8000 fork, run WSL **as admin** and clone your repo with symlinks. If you forget this step some symbolic links will be wrong and the android build will fail.
```
git clone -c core.symlinks=true --recurse-submodules https://github.com/your_git_user/LK8000.git
```
If you haven't done so, [[Install-GeographicLib--(v6.1-and-later)]]

Also install MinGW: 
```
sudo apt install mingw-w64
```

Build for PC, from the root of the LK8000 project with:
```
make TARGET=PC
```
Note: if you want a shorter build time, add a -j16 (or whatever number of threads you want to assign to it) to the make command. 

Build for Linux should work fine, though you won't be able to run LK8000 unless you setup an X server running on Windows and adjust the DISPLAY variable in bash. 

[[Android]] requires further steps. 

### Visual Studio Code and WSL
If you install the [Remote WSL extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl) in vscode, you can then launch it in bash/zsh from the root of the LK8000 project with:
```
code .
```
This will open Visual Studio Code from Windows but access your repo in WSL Linux and deal with the Windows/Linux file systems without messing up files. 
 
Popular and useful extensions in vscode are:
* C/C++
* Git Lens
* Git Graph
* GitHub Pull Requests and Issues

Note: If WSL2 is installed, virtualbox won't work, unless you disable Nested VT-x/AMD-V for the VM (which unfortunately will make your VM very slooow)
