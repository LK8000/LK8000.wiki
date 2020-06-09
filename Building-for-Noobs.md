If you're new to Linux and/or software development, or if it's your first time contributing to an open source project hosted on GitHub, here are more detailed steps than in the [[Linux]] Wiki page. 

## Choose your development environment
LK8000 is developed in a Linux environment and can be compiled or cross-compiled to many targets (Android/PC/Linux/Kobo/WinCE/Raspberry Pi/Cubie/OpenVario...). To write and update the existing code you will need either of: 
* a machine booting to Linux
* a Virtual Machine running Linux from your your OS
* [WSL2](Windows#windows-subsystem-for-linux--wsl2) running Linux from Windows
* a Docker container (WSL2 recommended if on Windows)


## Setup git 
We're assuming that you already have a GitHub account, that you created your personal LK8000 fork and that you will clone your fork into the folder /home/your_linux_user/Forks/LK8000. Nate that the "-c core.symlinks=true" isn't needed if you're not under Windows.

Get your packages up to date
```
sudo apt-get update
```

Get the code from your GitHub online fork into your local machine
```
cd ~
mkdir Forks
cd Forks/
git clone -c core.symlinks=true https://github.com/your_git_username/LK8000.git
cd LK8000/
```
git config --global user.email your_github_email
git config --global user.name your_github_username



sudo apt-get install build-essential pkg-config libsdl2-dev libsdl2-mixer-dev libzzip-dev libboost-dev libfreetype6-dev libpng-dev libgeographic-dev xsltproc imagemagick ttf-dejavu zip libgl1-mesa-dev libegl1-mesa-dev libx11-dev libasound2-dev libsndfile1-dev
```
