
This page provides installation and setup instructions for the dependencies required to run SpaceZilla. The steps below describe how to install MBEDTLS, ION‑DTN, pyion, and PySide6 on Ubuntu. These instructions are based on the project’s Quick Start Guide and have been adapted for clarity and consistency.

---

## Contents
* [Prerequisites](#prerequisites)
  * [If you are not using Ubuntu](#if-you-are-not-using-ubuntu)
* [Installing MBEDTLS](#installing-mbedtls)
* [Building MBEDTLS](#building-mbedtls)
  * [MODIFY AND BUILD – MBEDTLS](#modify-and-build--mbedtls)
* [Installing ION](#installing-ion)
* [Building ION](#building-ion)
  * [Note on experimental ION builds](#note-on-experimental-ion-builds)
* [Installing pyion](#installing-pyion)
* [Building pyion](#building-pyion)
* [Installing PySide6](#installing-pyside6)
* [Running the application](#running-the-application)
* [Setting up Docker (optional)](#setting-up-docker-optional)
* [General notes](#general-notes)
* [Additional resources](#additional-resources)
* [Next steps](#next-steps)

---

## Prerequisites
<!-- Python version, OS requirements, dependencies -->

### If you are not using Ubuntu

SpaceZilla and its dependencies (ION‑DTN, pyion, MBEDTLS) are developed and tested on **Ubuntu Linux**.  
Users who are not running Ubuntu natively have two fully supported options:

#### Windows users (recommended: WSL2)
Windows users should install **Ubuntu through WSL2 (Windows Subsystem for Linux)**.  
WSL2 provides a full Linux environment with near‑native performance and supports all required build tools.

Recommended setup:
1. Enable WSL2 in Windows.
2. Install Ubuntu from the Microsoft Store.
3. Open the Ubuntu terminal and follow this guide exactly as written.

This is the method used by several members of the SpaceZilla team and is fully compatible with ION, pyion, and PySide6.

#### macOS or unsupported Linux users (recommended: VirtualBox)
macOS and non‑Ubuntu Linux users should install Ubuntu inside a **virtual machine**.

Recommended setup:
1. Install Oracle VirtualBox.
2. Download the official Ubuntu `.iso` file.
3. Create a new VM and install Ubuntu.
4. Follow this guide inside the VM.

This method has also been used successfully by the SpaceZilla team and behaves similarly to a native Ubuntu installation.

#### Notes on native macOS or other Linux distributions
* Native macOS builds of ION and pyion are not supported for this project.
* Other Linux distributions may require different package names or build tools.
* Only Ubuntu has been validated for SpaceZilla development.

If you are not using Ubuntu, the recommended approach is:
1. **WSL2 (Windows)**  
2. **VirtualBox VM (macOS or unsupported Linux)**  
3. **Dedicated Ubuntu machine** if available

---

The following packages should be installed before building any components.  
Enter the commands below in a terminal.

To install essential build tools and dependencies:

sudo apt-get update && sudo apt-get install automake autoconf libtool m4 gcc make git

To install a text editor such as Neovim:

sudo apt install neovim

## Installing MBEDTLS

MBEDTLS version 2.28.8 is required for ION’s cryptographic features.

Download the release archive from the official repository:

https://github.com/Mbed-TLS/mbedtls/releases/tag/v2.28.8

Extract the tarball and open a terminal inside the extracted directory.

---

## Building MBEDTLS

The following steps describe how to modify and build MBEDTLS. These instructions include detailed tips for users who may be unfamiliar with terminal editors such as Neovim.

### MODIFY AND BUILD – MBEDTLS

**3a. ENTER THE FOLLOWING:**

nvim include/mbedtls/config.h

We want to uncomment `#define MBEDTLS_NIST_KW_C` in this config file. To do so:

**3b. NAVIGATE to the line with `#define MBEDTLS_NIST_KW_C`**  
***tip*** HIT `/` then TYPE:

NIST_KW_C and HIT `enter`. This should get you close.

**3c. HIT `i`** to enter insert mode, DELETE the `//`’s to uncomment, then HIT `esc`  
to get back to normal mode.

**3d. HIT `:` then TYPE:**

wq and HIT `enter` to write to file and quit nvim.

---

Now back at the top of the MBEDTLS directory:

**4. ENTER THE FOLLOWING:**

make SHARED=1

Once it finishes:

**5. ENTER:** 

make check

This tests the libraries.

Finally:

**6. ENTER:**

sudo make install

*Take note where the libraries and header files get installed.*  
It is recommended to:

ls /usr/local/lib

ls /usr/local/include

Look for files that clearly belong to MBEDTLS.  
If they are present, the installation succeeded.  
If not, locate them manually and keep the directory paths in mind.

## Installing ION
<!-- Steps or references for installing ION -->

Return to the parent directory, then clone the ION‑DTN repository:

git clone https://github.com/nasa-jpl/ION-DTN.git

Enter the repository directory after cloning.

---

## Building ION

To prepare the build system:

autoreconf -fi

To configure ION with MBEDTLS support:

./configure --enable-crypto-mbedtls --enable-bpsec-debugging

The debugging option is optional.

To build ION:

make

To install ION:

sudo make install

To run the test suite:

make test

To update the system’s shared library cache:

sudo ldconfig


### Note on experimental ION builds

Some experimental ION distributions include additional directories such as `custom_files`.  
When using these versions, the configuration step may require additional flags, for example:

./configure --enable-crypto-mbedtls --enable-bpsec-debugging --enable-ewchar CFLAGS="-DGDSLOGGER -DGDSWATCHER -I/path/to/custom_files/"

All other build steps remain the same.

---

## Installing pyion
<!-- Installation instructions -->

Return to the parent directory before cloning pyion.

Clone the required version of pyion:

git clone --branch v4.1.4-a.2 https://github.com/nasa-jpl/pyion.git

Enter the pyion directory after cloning.

---

## Building pyion

Several environment variables must be set before installation.

Set the variables as shown below, replacing paths with the appropriate locations:

export ION_HOME=/path/to/your/ION-installation

unset LD_LIBRARY_PATH

export PYION_BP_VERSION=BPv7

export PYION_HOME=/path/to/your/pyion/directory


To install pyion:

python3 setup.py install --user

This command should be executed from within the pyion directory.

---

## Installing PySide6

PySide6 is required for the SpaceZilla graphical interface.  
Although PySide6 typically expects a virtual environment, pyion does not behave correctly when a virtual environment is active. For this reason, PySide6 should be installed system‑wide.

To install PySide6:

sudo pip install pyside6 --break-system-packages

PySide6 Designer can be launched with:

pyside6-designer

---

## Running the application

After all dependencies are installed, SpaceZilla can be launched from the project directory using Python.  
Additional instructions for running the GUI will be provided in the User guide page.

---

## Setting up Docker (optional)

Docker provides an alternative way to run SpaceZilla without manually installing MBEDTLS, ION‑DTN, or pyion.  
This method is recommended for users who want a faster setup or who prefer containerized environments.

> **Note:**  
> Use Docker if you want a simplified setup or if you are running on WSL2 or a VM and prefer not to install dependencies manually.  
> Use the manual installation path if you plan to work directly with ION, pyion, or CFDP internals.  
> For more details on how SpaceZilla interacts with these components, see the [[Architecture and design]] page.

The following instructions describe how to set up Docker on Ubuntu and run SpaceZilla using the entrypoint workflow.

### 1. Install git and uv

sudo apt install git
sudo snap install astral-uv --classic

### 2. Set up Docker Engine

Copy and run the following block exactly as written:

### Add Docker's official GPG key:

sudo apt update  
sudo apt install ca-certificates curl  
sudo install -m 0755 -d /etc/apt/keyrings  
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc  
sudo chmod a+r /etc/apt/keyrings/docker.asc  

### Add the repository to Apt sources:

sudo tee /etc/apt/sources.list.d/docker.sources <<EOF  
Types: deb  
URIs: https://download.docker.com/linux/ubuntu  
Suites: (. /etc/os-release && echo "{UBUNTU_CODENAME:-$VERSION_CODENAME}")  
Components: stable  
Architectures: $(dpkg --print-architecture)  
Signed-By: /etc/apt/keyrings/docker.asc  
EOF  

sudo apt update  

Then install Docker:

sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

Verify the installation:

sudo docker run hello-world

### 3. Pull from the entrypoint branch

git clone -b feature/entrypoint https://github.com/Cal-State-LA-Capstone/SpaceZilla-DTN-OVER-CFDP.git

### 4. Sync uv

uv sync && uv sync --only-dev

### 5. Set up Docker (first time)  
Add your user to the Docker group:

sudo usermod -aG docker $USER

Log out and back in, then test:

docker info

### 6. Run the application  
From inside the project directory:

uv run main.py

---

## General notes

* Running terminals from within the pyion directory may reduce module path issues.
* A simple test environment can be created using:

ionstart -I loopback.rc



## Additional resources

The links below provide official documentation for the tools and libraries used in SpaceZilla.  
These links are included here for convenience and are also listed on the **References** page.

### PySide6 (Qt for Python)
https://doc.qt.io/qtforpython-6/gettingstarted.html

### pyion documentation
https://app.readthedocs.org/projects/pyion/downloads/pdf/latest/

### ION‑DTN documentation
https://ion-dtn.readthedocs.io/en/ion-open-source-4.1.4-b.1/

## Next steps

After completing the installation steps in this guide, continue with the following pages:

* [[Configuration]] — learn how to set up CFDP entities and ION nodes  
* [[User guide]] — instructions for launching and using the SpaceZilla GUI  
* [[Architecture and design]] — overview of the system’s structure and components  

These pages provide the information needed to configure the environment, run the application, and understand how SpaceZilla interacts with ION and pyion.

<!-- ## Installing SpaceZilla -->
<!-- How to clone and run the project -->

<!-- ## Running the Application -->
<!-- Commands or steps to launch the GUI -->
