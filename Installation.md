This guide provides detailed instructions for installing `gpaw-tools` along with its necessary dependencies on various operating systems. `gpaw-tools` is a Python-based suite designed to facilitate Density Functional Theory (DFT) and molecular dynamics (MD) simulations. To ensure a smooth installation process, please follow the steps outlined below corresponding to your operating system.

# Prerequisites

Before installing `gpaw-tools`, ensure that your system has the following components:

- **Operating System**: Linux (e.g., Ubuntu), macOS, or Windows (with Windows Subsystem for Linux, not NATIVE).
- **Python 3.9 or later**: `gpaw-tools` requires Python 3.9 or newer versions.
- **Administrative Privileges**: Necessary for installing system-wide packages.

# Step 1: Install System Dependencies

## Ubuntu/Debian

Open a terminal and execute the following commands to update your package list and install the required system packages:

```bash
sudo apt update
sudo apt install -y python3 python3-pip python3-venv build-essential libblas-dev liblapack-dev libxc-dev libfftw3-dev libopenmpi-dev libopenblas-dev libscalapack-mpi-dev libspglib-dev libhdf5-serial-dev python3-tk unzip python-is-python3 task-spooler git
```

## macOS (Not tried)
Using [Homebrew](https://brew.sh/), install the necessary packages:

```bash
brew update
brew install python3 libxc fftw open-mpi openblas scalapack hdf5
```

## Windows
For Windows users, it is recommended to use the Windows Subsystem for Linux (WSL) to ensure compatibility with scientific libraries. Install WSL and choose a Linux distribution (e.g., Ubuntu). Then, follow the Ubuntu/Debian instructions above within your WSL environment.

# Step 2: Set Up a Python Virtual Environment
Creating a virtual environment is advisable to manage project-specific dependencies and avoid conflicts:

```bash
python3 -m venv gpawenv
source gpawenv/bin/activate 
```

# Step 3: Install ASE and some Python Packages
With the virtual environment activated, install the necessary Python packages using pip:

```bash
pip install --upgrade pip
pip install --upgrade ase
pip install numpy scipy matplotlib
```

# Step 4: Install GPAW
GPAW is a real-space grid-based electronic structure code. Create a siteconfig.py file:

```bash
(gpawenv) $ mkdir -p ~/.gpaw
(gpawenv) $ cat > ~/.gpaw/siteconfig.py
fftw = True
scalapack = True
libraries = ['xc', 'blas', 'fftw3', 'scalapack-openmpi']
^D
```

Install it via pip:

```bash
pip install --upgrade gpaw
```

Note: Ensure that the system libraries required by GPAW (such as BLAS, LAPACK, LibXC, FFTW, MPI, and HDF5) are correctly installed as per Step 1.

However, PAW datasets are not installed yet. To install them, first create a directory under ~/.gpaw and then install PAW datasets.

```bash
(gpawenv) $ mkdir ~/.gpaw/gpaw-setups
(gpawenv) $ gpaw install-data ~/.gpaw/gpaw-setups/
```

# Step 5: Install ASAP3 and KIM-API
ASAP3 is used for fast atomistic simulations, and KIM-API provides interatomic potentials:

```bash
(gpawenv) $ pip3 install --upgrade asap3
(gpawenv) $ sudo apt-get install libkim-api-dev openkim-models libkim-api2 pkg-config
(gpawenv) $ pip3 install --upgrade kimpy
```

Now, to continue to install gpaw-tools first you must deactivate and then again activate the virtual environment to set up the correct PATH values:

```bash
(gpawenv) $ deactivate
```

or if it is not working try,

```bash
(gpawenv) $ source deactivate
```

then

```bash
$ source ~/gpawenv/bin/activate
```

# Step 6: Install other packages, Phonopy and elastic package
Phonopy is a package for phonon calculations and elastic package is for elastic calculations

Before, we need to install setuptools_scm seperately. Otherwise it can give an error.

```bash
pip3 install setuptools_scm
```

Then, other packages:

```bash
pip3 install spglib docutils elastic requests phonopy
```

If you want to use the energy consumption measurement feature, install:

```bash
pip3 install pyrapl pymongo pandas
```

# Step 7: Download and Set Up gpaw-tools
Clone the gpaw-tools repository from GitHub. This is the development version. However, you can find stable releases at [GitHub repo](https://github.com/sblisesivdin/gpaw-tools/releases).

```bash
git clone https://github.com/sblisesivdin/gpaw-tools.git
```

Navigate to the gpaw-tools directory:

```bash
cd gpaw-tools
```

Since gpaw-tools consists of standalone scripts, you can run them directly from this directory. Optionally, you can add this directory to your system's PATH to execute the scripts from anywhere.

```bash
nano ~/.bashrc
```

Add the following line at the end of your ~/.bashrc file.

```bash
export PATH=/home/YOURUSERNAME/gpaw-tools:$PATH
```

# Step 8: Verify the Installation
To confirm that all components are installed correctly, you can run a test calculation using gpaw-tools. For example, execute the following command to perform a test run:

```bash
gpawsolve.py -v
```

Ensure that the this gives a version information, indicating a successful installation. You can also run examples at the examples folder. There are README files for each example.
