
# Prerequisites
* Windows 10 or higher
* Visual Studio 2017 is required.
* Windows SDK 10.0.17134.0
* JDK jdk7 or higher: http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
* Perl: You need perl to build openssl. https://www.activestate.com/activeperl/downloads
* Cygwin64 with development tool support. https://www.cygwin.com/install.html 
	- Make sure you selected Development option for cygwin. This will allow you to install make and bash shell program.
	- This project doesn't need X-window related options, so You may want to disable x-window related stuffs as they are super big and meaningless if you don't use it.
	- Cygwin should be installed "C:\cygwin64" . I assumed this path and it's referenced in a couple of script files. If you installed on different path you can create a junction.
		->mklink /J c:\cygwin64 [yourCygwinInstallPath]
* Any git client with LFS
    * Git command line programs: https://git-scm.com/downloads
    * Git GUI[optional]
        * Github client: https://desktop.github.com/
        * Tortoise: https://tortoisegit.org/download/
    * Git LFS: https://git-lfs.github.com/


# Download source from git
Do regular git clone process. After clone, you need to download files in LFS storage.
1. Open command line.
2. Move to a folder you want to download. 
3. Run git clone https://github.com/blue3k/StormForge.git
4. You can do lfs fetch and pull by yourself, bit if you are not familiar with LFS system simply run GitLFSFetch.cmd. 
5. Update submodule. StormForge uses modified ATF(https://github.com/blue3k/ATF.git) system for tools. Could be more in the future. 
    * To initialize submodules, run GitSubmoduleInit.cmd
    * To update submodule files, run GitSubmoduleUpdate.cmd
    * To need to update latest submodule change, run GitSubmoduleUpdateCheckpoint.cmd
 
# Build
1. Building 3rd party libraries. StormForge3rdParties.sln
2. Open Main Solution. StormForge.sln
