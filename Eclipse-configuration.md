## How to configure simple BBB "Hello world" project in eclipse for cross building and debuging.
## 1. Install eclipse
### 1.1. Download eclipse from https://www.eclipse.org/
### 1.2. Extract downloaded file
> cd ~/Downloads <BR>
> tar -xvf eclipse-spp-2018-09-linux-gtk-x86_64.tar.gz<BR>
> mv eclipse ..
## 2. Create "Hellow world" C++ project
> Project name: TestArm <BR>
> Project type: Hellow World C++ Project <BR>
> Toolchains: Cross GCC <BR>
> Cross compiler prefix: arm-linux-gnueabihf- <BR>
> Cross compiler path: /usr/bin <BR>
## 3. Install eclipse extensions
### 3.1. Open "Install new software"
> Help -> Install New Software ...
### 3.2. Add source and filter 
> Work with: Photon - http://download.eclipse.org/releases/Photon<BR>
> Filter: remote
### 3.3. Install 
> Mark extensions:
> - General Purpose Tools -> Remote System Explorer End-User Runtime
> - General Purpose Tools -> Remote System Explorer User Actions

> Click "Next" and install chosen extensions.
