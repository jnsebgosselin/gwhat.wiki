In order for this to work on Windows 10, you need to:

- Install the required version of `Numpy` with `pip` 
- Install `Cython` with `pip`
- Install Visual Studio IDE 2017 (https://visualstudio.microsoft.com/)
- From the Visual Studio IDE 2017 intaller:
    - Install Desktop development with C++ Workload
    - Install Python Development Workload
- From within the gwhat repo, run: `python setup.py build_ext --inplace`