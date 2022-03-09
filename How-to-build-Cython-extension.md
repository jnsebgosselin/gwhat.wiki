In order for this to work on Windows 10, you need to:

1. Install `Numpy` and `Cython`
2. Instal Download Visual Studio Community 20222 from https://visualstudio.microsoft.com
3. From `Desktop development with C++` Workload install:
   - `MSVC v143 - VS 2022 C++ x64/x86 build tools`
   - `Windows 11 SDK` if on Win11 or `Windows 10 SDK` if on Win10
4. From within the gwhat repo, run: `python setup.py build_ext --inplace`

![image](https://user-images.githubusercontent.com/10170372/157499435-e4e982d9-b8a2-4bb3-88f6-2befcb8d85cd.png)

