If you're new to Linux and/or software development, or if it's your first time contributing to an open source project hosted on GitHub, here are more detailed steps than in the [[Linux]] Wiki page. 

## Choose your development environment
LK8000 is developed in a Linux environment and can be compiled or cross-compiled to many targets (Android/PC/Linux/Kobo/WinCE/Raspberry Pi/Cubie/OpenVario...). To write and update the existing code you will need either of: 
* a machine booting to Linux
* a Virtual Machine running Linux from your your OS
* [WSL2](Windows#windows-subsystem-for-linux--wsl2) running Linux from Windows
* a Docker container (WSL2 recommended if on Windows)


## Setup git 
We're assuming that you already have a GitHub account, that you created your personal LK8000 fork and that you will clone your fork into the folder /home/your_linux_user/Forks/LK8000. 

Get your packages up to date
```
sudo apt-get update
```

Get the code from your GitHub online fork into your local machine. Note that the "-c core.symlinks=true" isn't needed if you're not under Windows.
```
cd ~
mkdir Forks
cd Forks/
git clone -c core.symlinks=true https://github.com/your_git_username/LK8000.git
cd LK8000/
```

Now let's tell github about ourselves and about the main (upstream) LK8000 repository. You will make your changes on your fork first on your local machine, then when you're happy with them you'll push them to your online GitHub and you will create a Pull Request to ask the gurus to review your code that's sitting on GitHub and potentially integrate it into the main public LK8000 code.   
````
git config --global user.email your_github_email
git config --global user.name your_github_username
git remote add upstream https://github.com/LK8000/LK8000.git
```

Git is ready, you can start editing your code but while we're installing stuff, let's also install 
```
sudo apt-get install build-essential pkg-config libsdl2-dev libsdl2-mixer-dev libzzip-dev libboost-dev libfreetype6-dev libpng-dev libgeographic-dev xsltproc imagemagick ttf-dejavu zip libgl1-mesa-dev libegl1-mesa-dev libx11-dev libasound2-dev libsndfile1-dev
```
