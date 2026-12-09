# Cholesky Benchmarking System

A C++ benchmarking application for comparing four Cholesky decomposition
implementations:

-   Serial
-   OpenMP
-   MPI
-   CUDA

The application reads Matrix Market (`.mtx`) files, converts supported
sparse coordinate matrices into dense matrices, calculates a reference
factor using Intel oneMKL LAPACK, validates the algorithm output, and
records benchmark measurements in CSV files.

## 1. Requirements

This project is configured for **Windows 10/11, x64**.

### Required for building the complete project

1.  **Visual Studio 2026 Community**
    -   Install the **Desktop development with C++** workload.
    -   Install the MSVC v145 C++ toolset and a Windows 10/11 SDK.
    -   Install the C++ CMake tools only if you need them for other
        work; this project uses a Visual Studio `.vcxproj`.
2.  **NVIDIA CUDA Toolkit 13.5**
    -   Install the CUDA Toolkit and Visual Studio integration.
    -   A compatible NVIDIA GPU and NVIDIA driver are required to
        execute the CUDA algorithm.
    -   The project file currently imports the CUDA 13.5 build
        customisation.
3.  **Intel oneAPI Math Kernel Library (oneMKL)**
    -   The project uses the LAPACKE interface for the reference
        Cholesky factorisation.
    -   The project links against `mkl_rt.lib`.
4.  **Microsoft MPI**
    -   Install the Microsoft MPI Runtime and SDK.
    -   The project uses `msmpi.lib` and `mpiexec.exe`.

OpenMP support is enabled in the Visual Studio project configuration.

> **Important:** The current Visual Studio project contains absolute
> include/library paths from the original development computer. On
> another computer, update these paths to match that computer's
> installation locations before building. See section 3.

## 2. Project structure

Keep the source folders and project files together:

``` text
Cholesky2.0/
├── Algorithms/
│   ├── CUDA/
│   ├── MPI/
│   ├── OpenMP/
│   └── Serial/
├── CLI/
├── Reference/
├── Shared/
├── TestData/
│   └── SuiteSparse/
│       └── *.mtx
├── Results/
├── main.cpp
├── Cholesky2.0.vcxproj
└── Cholesky2.0.vcxproj.filters
```

The `.mtx` files should be placed directly inside
`TestData\\SuiteSparse` for the current batch dataset discovery
implementation. The current discovery code scans that directory, not its
subfolders.

The `Results` folder is used for CSV benchmark output. If it does not
exist, create it before running the program if the application does not
create it automatically.

## 3. Configure the project on a new computer

Open `Cholesky2.0.vcxproj` in Visual Studio.

In **Project → Properties**, select **All Configurations** and **x64**
where appropriate. Update the following paths to the actual installation
directories on the computer.

### Intel oneMKL

Typical installation paths:

-   Include directory:
    `C:\\Program Files (x86)\\Intel\\oneAPI\\mkl\\latest\\include`
-   Library directory:
    `C:\\Program Files (x86)\\Intel\\oneAPI\\mkl\\latest\\lib`
-   Runtime DLL directory:
    `C:\\Program Files (x86)\\Intel\\oneAPI\\mkl\\latest\\bin`
-   Link dependency: `mkl_rt.lib`

### Microsoft MPI

Typical installation paths:

-   Include directory:
    `C:\\Program Files (x86)\\Microsoft SDKs\\MPI\\Include`
-   Library directory:
    `C:\\Program Files (x86)\\Microsoft SDKs\\MPI\\Lib\\x64`
-   Link dependency: `msmpi.lib`
-   Runtime executable:
    `C:\\Program Files\\Microsoft MPI\\Bin\\mpiexec.exe`

### CUDA 13.5

Typical installation paths:

-   Toolkit directory:
    `C:\\Program Files\\NVIDIA GPU Computing Toolkit\\CUDA\\v13.5`
-   Include directory: `<CUDA Toolkit directory>\\include`
-   Library directory: `<CUDA Toolkit directory>\\lib\\x64`
-   The project uses the CUDA 13.5 Visual Studio build customisation.
-   The current Release configuration links `cublas.lib`; keep it only
    if the source code/configuration requires it.

### Visual Studio property locations

Check these property pages:

-   **C/C++ → General → Additional Include Directories**
-   **Linker → General → Additional Library Directories**
-   **Linker → Input → Additional Dependencies**
-   **CUDA C/C++** settings, if shown

Use library *directories* in Additional Library Directories, and library
*filenames* such as `mkl_rt.lib` in Additional Dependencies. Do not put
a directory path in the library filename list.

The supplied project file may have different settings between Debug and
Release. Configure the configuration you intend to build, preferably
**Release \| x64**.

## 4. Build the application

1.  Open `Cholesky2.0.vcxproj` in Visual Studio.
2.  Select **Release** as the configuration.
3.  Select **x64** as the platform.
4.  Select **Build → Rebuild Solution**.
5.  Confirm that the build succeeds.

The executable is normally generated in the solution's `x64\\Release`
output directory. The exact location depends on the Visual Studio
solution layout and project output settings.

## 5. Run the application

Run commands from the **project working directory**: the directory
containing `main.cpp` and the `TestData` folder. Dataset paths below are
relative to this working directory.

Open PowerShell in that directory and set the Intel oneMKL runtime
environment:

``` powershell
$env:MKL_THREADING_LAYER = "SEQUENTIAL"
$env:PATH = "C:\Program Files (x86)\Intel\oneAPI\mkl\latest\bin;$env:PATH"
```

If oneMKL is installed elsewhere, replace the path with the correct
`bin` directory.

The following examples assume the executable is located at
`..\\x64\\Release\\Cholesky_Project.exe`. Adjust this path if your build
output is elsewhere.

### Run one dataset

**Serial**

``` powershell
& "..\x64\Release\Cholesky_Project.exe" run -a serial -f "TestData/SuiteSparse/bcsstk01.mtx"
```

**OpenMP (4 threads)**

``` powershell
& "..\x64\Release\Cholesky_Project.exe" run -a openmp -t 4 -f "TestData/SuiteSparse/bcsstk01.mtx"
```

**CUDA**

``` powershell
& "..\x64\Release\Cholesky_Project.exe" run -a cuda -f "TestData/SuiteSparse/bcsstk01.mtx"
```

**MPI (4 processes)**

``` powershell
mpiexec -n 4 "..\x64\Release\Cholesky_Project.exe" run -a mpi -f "TestData/SuiteSparse/bcsstk01.mtx"
```

### Run a batch of datasets

The batch command processes the `.mtx` files found directly in
`TestData\\SuiteSparse`.

``` powershell
& "..\x64\Release\Cholesky_Project.exe" batch -a serial
& "..\x64\Release\Cholesky_Project.exe" batch -a openmp -t 4
& "..\x64\Release\Cholesky_Project.exe" batch -a cuda
mpiexec -n 4 "..\x64\Release\Cholesky_Project.exe" batch -a mpi
```

Run each command separately and allow the previous benchmark to finish
before starting the next one.

## 6. Supported input files and validation

The current Matrix Market reader supports:

-   Coordinate format
-   Real, integer, and pattern values
-   General and symmetric matrix declarations
-   Square matrices

It does not currently support Matrix Market array format, complex
values, skew-symmetric matrices, or Hermitian matrices.

Cholesky decomposition requires a symmetric positive definite (SPD)
matrix. A file may load successfully but still be rejected if it is not
suitable for Cholesky decomposition. The application calculates a LAPACK
reference and validates the computed factor.

The reader converts the input matrix to dense storage. Large sparse
matrices can therefore require substantially more memory after loading.

## 7. Results

Benchmark output is written to CSV files under `Results` (depending on
the output filenames configured in the source), including measurement,
summary, and skipped-dataset records.

Back up or move existing CSV files before starting a fresh benchmark if
you do not want new results appended to previous results.

For a fair comparison:

-   Use the same datasets for all algorithms.
-   Use the same repetition count and OpenMP thread count throughout a
    comparison.
-   Use a Release x64 build.
-   Close unnecessary applications.
-   Keep the laptop connected to power and use a consistent power mode.
-   Record CPU, GPU, RAM, driver, compiler, CUDA, MPI, and oneMKL
    versions with the results.

## 8. Troubleshooting

### `mkl_rt.dll` or another oneMKL DLL cannot be found

Add the oneMKL `bin` directory to `PATH` in the PowerShell session
before running the executable.

### `mpi.h` cannot be found or `msmpi.lib` cannot be opened

Check the Microsoft MPI SDK include and x64 library directories in the
Visual Studio project properties. Make sure the Microsoft MPI Runtime is
installed to run MPI commands.

### CUDA build customisation or CUDA headers cannot be found

Install the CUDA Toolkit version expected by the project (currently
13.5), including Visual Studio integration. Check the CUDA
include/library paths and build customisation imports.

### CUDA cannot run

Check that the computer has a compatible NVIDIA GPU, a suitable NVIDIA
driver, and the required CUDA runtime libraries. A computer without a
compatible NVIDIA GPU cannot run the CUDA implementation as configured.

### Dataset cannot be found

Run PowerShell from the project working directory and check that the
`.mtx` file exists at the path supplied with `-f`.

### Dataset is rejected

Check that the file is a supported Matrix Market coordinate file, is
square and symmetric, and is positive definite.

------------------------------------------------------------------------

## Notes

-   This README describes the current project configuration and
    command-line interface.
-   The complete build requires the dependencies listed above.
-   The executable path and dependency paths may need adjustment on
    another computer.
-   Include the required `.mtx` datasets when distributing the project;
    source code alone does not include the benchmark input data.
