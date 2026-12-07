# DRDL Aerodynamic GUI + OpenVSP Integration

## Windows 10 / Python 3.11.9 Setup and Continuation README

**Document purpose:** Recreate and continue the DRDL aerodynamic GUI and
OpenVSP integration on a Windows 10 computer using 64-bit Python 3.11.9,
carrying forward the verified work from the earlier Windows 7 / Python
3.6.8 environment.

**Status:** Migration plan and handover document. The Windows 10
installation and tests described below are steps to perform; they are
not claimed to have already been completed.

------------------------------------------------------------------------

## 1. Project objective

Build a professional DRDL aerodynamic design and optimization GUI that
connects:

1.  The existing aerodynamic machine-learning surrogate models.
2.  Differential Evolution (DE) geometry optimization.
3.  OpenVSP aircraft geometry, updated from the 15 geometry design
    variables.
4.  A separate live aircraft visualization window launched from the GUI.

The aim is to preserve the existing PySimpleGUI application architecture
and add a reliable OpenVSP integration layer. This is not a request to
rebuild the application in Streamlit or to replace the original GUI.

## 2. What has already been achieved in the earlier Windows 7 environment

### 2.1 Working legacy environment

-   OS: Windows 7 SP1, 64-bit.
-   Python: 3.6.8, 64-bit.
-   OpenVSP: 3.25.0.
-   VSPAERO: 6.2.0 (August 2021).
-   A working Python interpreter used for the OpenVSP tests was:
    `C:\Users\user\AppData\Local\Programs\Python\Python36\python.exe`
-   OpenVSP root used in the tests:
    `C:\OpenVSP-3.25.0-Python36\OpenVSP-3.25.0-win64`

The Python import path order that worked with that legacy installation
was:

``` python
import os
import sys

root = r"C:\OpenVSP-3.25.0-Python36\OpenVSP-3.25.0-win64"

sys.path[:0] = [
    os.path.join(root, "python", "utilities"),
    os.path.join(root, "python", "degen_geom"),
    os.path.join(root, "python", "openvsp"),
    os.path.join(root, "python"),
]

import openvsp as vsp
```

This path recipe is specific to the old installation. Do not blindly
reuse it for the newer OpenVSP package; first inspect its own `python`
directory and README.

### 2.2 OpenVSP API tests completed

The following were tested in the legacy environment:

-   Importing `openvsp` after correcting `sys.path` ordering.
-   Reading the aircraft `.vsp3` model with `ReadVSPFile`.
-   Finding geometry IDs using `FindGeoms()`.
-   Reading geometry names/types and parameter IDs/values.
-   Reading XSec surfaces and section parameter IDs.
-   Reading geometry bounding boxes using `GetGeomBBoxMin` and
    `GetGeomBBoxMax`.
-   Changing a wing section parameter in a test model and observing the
    geometry change.
-   Launching the OpenVSP GUI using the API.
-   Checking the VSPAERO path using `SetVSPAEROPath` and
    `CheckForVSPAERO`.

Some API methods assumed to exist were not present in OpenVSP 3.25.0,
including `GetVSPVersion`, `GetNumGeoms`, `GetGeomLocation`,
`GetParmLimits`, `GetAttachParent`, and `GetAttachID`. On the new
release, check API availability instead of assuming every method exists.

### 2.3 Aircraft geometry inventory already identified

The model contained six geometry components:

  Component         Geometry ID    Type
  ----------------- -------------- --------------
  Fuselage          `RTSCHELYRO`   FuselageGeom
  Main Wing         `LHBTXZGPTJ`   WingGeom
  Second Wing       `OPLKBCRSTC`   WingGeom
  Horizontal Tail   `DZBZNKKOIF`   WingGeom
  Additional Wing   `AUOOPEBJHJ`   WingGeom
  Vertical Tail     `GQRTTASHAY`   WingGeom

The main wing was found to have no parent and the second wing as its
child. The horizontal tail was attached in the component hierarchy
through the second wing. The vertical tail had a 90-degree X rotation.

These geometry IDs belong to the inspected legacy model. **Do not assume
the IDs will remain the same after importing or rebuilding the model in
another OpenVSP version.** Re-identify components by name and type after
loading the model on Windows 10.

### 2.4 Main-wing position issue discovered

In the legacy model, the Main Wing geometry ID was `LHBTXZGPTJ`.

-   Absolute-position flag parameter ID: `IYYVMOPCWUH`.
-   Absolute X parameter ID: `YWWDVHFMVYA`.
-   Relative X parameter ID: `SCDCHWWAILD`.

A diagnostic set the absolute X value to 15 and then called `Update()`.
The parameter reset to 0. A similar reset occurred for relative X. The
geometry bounding box did not move in those tests. Changing `Origin` did
not move it; changing `Scale` did affect the bounding box.

This is an unresolved behavior. Do not work around it by guessing a
parameter or changing the model hierarchy. Re-run the diagnostic on the
Windows 10 OpenVSP version and determine the correct supported
positioning/attachment method.

### 2.5 Horizontal-tail comparison

The horizontal tail used geometry ID `DZBZNKKOIF`. A previous geometry
test showed an X position of 28.7 surviving an update. The main-wing
reset and tail behavior therefore need to be compared carefully on the
new release, including attachment flags, parent/child hierarchy, and
update order.

### 2.6 Geometry parameter mapping work

A first-pass mapping was investigated for the 15 geometry design
variables. The working model scale used in the tests was 100 mm per
OpenVSP model unit, but this scale must be verified against the actual
model units before production use.

Representative test values used:

  -----------------------------------------------------------------------
  Design quantity                    Test value Approximate OpenVSP value
                                                           at 100 mm/unit
  ------------------- ------------------------- -------------------------
  Nose length                            300 mm                       3.0

  Body length                           2700 mm                      27.0

  Total fuselage                        3000 mm                      30.0
  length                                        

  Wing leading-edge                     1500 mm                      15.0
  location                                      

  Wing root chord                        200 mm                       2.0

  Wing tip chord                         150 mm                       1.5

  Wing semi-span                        1000 mm                      10.0

  Wing root thickness                     20 mm     thickness/chord ratio
                                                                     0.10

  Wing tip thickness                       5 mm     thickness/chord ratio
                                                                 0.033333

  Wing sweep                       2.86 degrees              2.86 degrees

  Tail leading-edge                     2870 mm                      28.7
  location                                      

  Tail root chord                        120 mm                       1.2

  Tail tip chord                          60 mm                       0.6

  Tail semi-span                         100 mm                       1.0

  Tail root thickness                     15 mm     thickness/chord ratio
                                                                    0.125

  Tail tip thickness                       5 mm     thickness/chord ratio
                                                                 0.083333
  -----------------------------------------------------------------------

OpenVSP `ThickChord` is a ratio, not an absolute thickness. Convert
thickness using thickness divided by the corresponding chord.

The final mapping must be verified by changing one design variable at a
time, updating the model, and checking the resulting geometry
dimensions/bounding box. The 15 input variables must be mapped
explicitly; do not claim a complete mapping until all 15 are tested.

## 3. Existing aerodynamic model and optimizer information

### 3.1 Dataset

Dataset name: `DRDL_aero_data_final.csv`

Previously identified locations on the old computer: - Downloads root. -
`AeroGUI\aerogui_modified`.

Dataset split previously reported: - 8,008 training rows. - 2,002 test
rows.

The 18 model inputs were:

``` text
nose_len, body_len, wing_le, root_chord, tip_chord,
semi_span, root_th, tip_th, wing_sweep, tail_le,
root_chord1, tip_chord1, semi_span1, root_th1, tip_th1,
mach, alpha, alt
```

The optimizer's geometry design variables are the first 15 geometry
inputs; Mach, alpha, and altitude are flight-condition inputs.

### 3.2 Machine-learning models and reported results

Previously used model families: - XGBoost. - Ensemble model. - MLP. - An
ExtraTrees training artifact was also reported.

Previously reported ExtraTrees artifact:
`Downloads\DRDL_Trained_Models\drdl_aerodynamic_models.pkl`

Previously reported test metrics: - CL R²: 0.972839 - CD R²: 0.986009 -
XCP R²: 0.896925

Do not retrain or overwrite model files during initial Windows 10 setup.
First copy the project and verify that the existing model artifacts load
under Python 3.11.9 and the installed dependency versions.

### 3.3 Differential Evolution

Previously used optimizer: - Differential Evolution. - Script:
`C:\Python36\drdl_differential_evolution.py` on the old computer. -
Population: 30. - Generations: 5. - Minimum CD constraint used in a
reported run: 0.12.

Previously reported best feasible result: - CL = 1.48255 - CD =
0.206565 - XCP = -5.090631 - CL/CD = 7.177148 - Fitness = 7.025805

These are historical reference results, not a guarantee that the new
environment will reproduce them exactly. Verify model versions,
preprocessing, random seeds, and dependency compatibility before
comparing results.

### 3.4 Prediction and optimization data rule

The intended application must perform prediction and optimization from
the trained model/scaler artifacts. It must not require the original CSV
to be present during normal prediction or optimization.

The GUI should support: - ML-only prediction. - Combined ML + OpenVSP
workflow. - Optimization using the trained surrogate. - Display of
aerodynamic outputs and optimizer progress.

## 4. Windows 10 target environment

Target: - Windows 10, 64-bit. - Python 3.11.9, 64-bit. - OpenVSP Windows
64-bit package specifically built for Python 3.11. - Matching 64-bit
dependencies.

### Critical OpenVSP/Python compatibility rule

OpenVSP's official Python API documentation states that the Python
version must match the version used to compile the OpenVSP Python
bindings. The old OpenVSP 3.25 / Python 3.6 `_vsp.pyd` must not be
loaded into Python 3.11.9.

The official OpenVSP download page currently lists Windows 64-bit
packages built for Python 3.11. Select the Windows 64-bit **Python
3.11** package, not Python 3.13 and not an older Python 3.6 package.

Official sources: - OpenVSP downloads:
https://openvsp.org/download.php - OpenVSP Python API documentation:
https://openvsp.org/pyapi_docs/latest/ - OpenVSP source repository:
https://github.com/OpenVSP/OpenVSP

At the time this README was prepared, the download page showed OpenVSP
3.57.1 Windows 64-bit packages for Python 3.11 and Python 3.13. Re-check
the download page at installation time and select the current Python
3.11 build.

## 5. Recommended Windows 10 folder layout

Use a clean, separate installation. Example:

``` text
C:\DRDL_AERO\
    OpenVSP\
        OpenVSP-3.xx.x-win64-Python3.11\
    Project\
        app.py
        openvsp_interface.py
        vsp_visualizer.py
        aero_body_vis.py
        models\
        reports\
        tests\
        README.md
    Data_Backup\
```

The folder names above are examples. Adjust them to the actual extracted
folder names.

Keep the original Windows 7 project and aircraft files unchanged. Copy
the project into the Windows 10 folder; do not develop directly inside
the only backup.

## 6. Windows 10 installation sequence

### Step 1 --- Confirm Python 3.11.9 and architecture

Open Command Prompt:

``` cmd
py -3.11 --version
py -3.11 -c "import struct,sys; print(sys.version); print(struct.calcsize('P')*8)"
```

Expected: - Python 3.11.9 (or the exact installed 3.11 patch version). -
64.

If `py -3.11` is not recognized, use the full path to `python.exe` in
all commands.

### Step 2 --- Install the matching OpenVSP build

1.  Open https://openvsp.org/download.php
2.  Download the Windows 64-bit package labelled Python 3.11.
3.  Extract it into a dedicated folder, for example
    `C:\DRDL_AERO\OpenVSP\`.
4.  Do not copy the old Python 3.6 `_vsp.pyd`, `openvsp` package, or old
    DLLs into the new installation.
5.  Keep the old OpenVSP 3.25 folder untouched for reference.

### Step 3 --- Inspect the extracted OpenVSP Python package

Use Command Prompt, changing the path to the actual extracted directory:

``` cmd
dir "C:\DRDL_AERO\OpenVSP"
dir "C:\DRDL_AERO\OpenVSP\OpenVSP-3.xx.x-win64-Python3.11"
dir "C:\DRDL_AERO\OpenVSP\OpenVSP-3.xx.x-win64-Python3.11\python"
```

Read the Python README included in the new OpenVSP distribution. Follow
its installation instructions. Do not assume the legacy `sys.path` order
or DLL-loading method is unchanged.

### Step 4 --- Create a Python 3.11 virtual environment

Example (run from Command Prompt):

``` cmd
mkdir C:\DRDL_AERO\Project
cd /d C:\DRDL_AERO\Project
py -3.11 -m venv .venv
.venv\Scripts\activate
python --version
python -m pip install --upgrade pip
```

Install dependencies only after reviewing the existing project imports
and the new OpenVSP package requirements. Avoid installing arbitrary
latest versions of every library; use pinned versions once compatibility
has been checked.

### Step 5 --- Verify OpenVSP import before integrating the GUI

Create a small test script after following the new distribution's Python
README. The following is a diagnostic template; the `sys.path` entries
may need to be adjusted to the new package layout:

``` python
import os
import sys
import traceback

OPENVSP_ROOT = r"C:\DRDL_AERO\OpenVSP\OpenVSP-3.xx.x-win64-Python3.11"

# Inspect the new distribution's Python README and package layout first.
# Add only the paths required by that distribution.
possible_paths = [
    os.path.join(OPENVSP_ROOT, "python", "utilities"),
    os.path.join(OPENVSP_ROOT, "python", "degen_geom"),
    os.path.join(OPENVSP_ROOT, "python", "openvsp"),
    os.path.join(OPENVSP_ROOT, "python"),
]

for path in possible_paths:
    if os.path.isdir(path) and path not in sys.path:
        sys.path.insert(0, path)

try:
    import openvsp as vsp
    print("OPENVSP_IMPORT_OK")
    print("Module:", getattr(vsp, "__file__", "unknown"))
    print("ReadVSPFile available:", hasattr(vsp, "ReadVSPFile"))
    print("FindGeoms available:", hasattr(vsp, "FindGeoms"))
    print("Update available:", hasattr(vsp, "Update"))
except Exception:
    traceback.print_exc()
```

Run:

``` cmd
python test_openvsp_import.py
```

Do not proceed to geometry integration until `import openvsp` succeeds
using the Python 3.11.9 interpreter.

### Step 6 --- Verify the API against a copy of the aircraft model

1.  Copy the aircraft `.vsp3` file into the Windows 10 test folder.
2.  Do not open and save the only original.
3.  Load the copied model through the Python API.
4.  Call `FindGeoms()` and print each geometry's name and type.
5.  Rebuild the geometry ID map from the new model.
6.  Check bounding boxes and XSec counts.
7.  Save diagnostic output to a text report.
8.  Do not change geometry until read-only inspection succeeds.

### Step 7 --- Re-run the main-wing update diagnostic

Re-test: - Absolute X position. - Relative X position. -
`SetParmValUpdate`. - `UpdateGeom`. - `Update`. - Parent/child
attachment behavior. - Bounding-box movement before and after update.

Use the new release's parameter IDs discovered from the loaded model. Do
not reuse hard-coded IDs from the old model without re-discovery.

### Step 8 --- Verify geometry mapping one variable at a time

For each of the 15 geometry inputs:

1.  Record baseline parameter values and bounding box.
2.  Change only one input.
3.  Call the required OpenVSP update operation.
4.  Read back the parameter value.
5.  Measure the resulting geometry dimensions/bounding box.
6.  Confirm units and sign convention.
7.  Restore the baseline before testing the next variable.
8.  Write the result into a mapping report.

Do not save the model during diagnostic tests unless a separate test
copy is explicitly being used.

## 7. GUI integration architecture to preserve

Keep the existing PySimpleGUI `app.py` as the main application.

Expected project modules: - `app.py` --- main PySimpleGUI interface and
workflow control. - `openvsp_interface.py` --- OpenVSP API
initialization, model loading, geometry lookup, parameter updates, and
model validation. - `vsp_visualizer.py` --- separate OpenVSP
visualization window/process handling. - `aero_body_vis.py` --- existing
aerodynamic body visualization functionality; preserve its role unless
code inspection proves a change is necessary. - Existing ML
model/scaler/metrics files --- load from the project model directory.

Design principles: - Keep the existing tab-based GUI architecture. -
Keep tabs separate and avoid oversized controls. - Do not embed a
regular 3D preview in the main tabs. - Launch the aircraft view in a
separate window. - Preserve the existing optimizer and surrogate model
behavior. - Use live curves for optimizer progress; do not add bar
charts. - Keep fonts readable (approximately 12 pt or larger; Segoe UI,
Arial, or Helvetica). - Preserve the dark DRDL/AERO_PRO visual style. -
Do not replace the GUI with Streamlit. - Do not rewrite the whole
project when only the OpenVSP interface needs updating.

## 8. Migration rules

1.  Preserve the original Windows 7 project as a backup.
2.  Preserve the original aircraft `.vsp3` file and all backup models.
3.  Do not overwrite reports or model artifacts during initial tests.
4.  Do not copy Python 3.6 native extension files into Python 3.11.
5.  Re-discover geometry IDs and parameter IDs from the model.
6.  Verify the new OpenVSP API method signatures and behavior.
7.  Test the OpenVSP API independently before connecting it to
    PySimpleGUI.
8.  Test ML model loading independently before combining it with
    OpenVSP.
9.  Keep a separate test model for geometry modifications.
10. Only save modified aircraft models to explicitly named test/output
    files.

## 9. Recommended order of work on Windows 10

Use this order to avoid mixing installation problems with geometry or
GUI problems:

1.  Confirm Python 3.11.9 x64.
2.  Install the OpenVSP Windows x64 Python 3.11 build.
3.  Confirm `import openvsp` works.
4.  Read the model and list all geometry components.
5.  Recreate the geometry inventory and parameter inventory.
6.  Re-test the main-wing position/update issue.
7.  Complete and validate all 15 geometry input mappings.
8.  Test VSPAERO path and a small analysis separately.
9.  Test ML model/scaler loading in Python 3.11.9.
10. Test DE optimization independently.
11. Connect OpenVSP updates to the optimizer's best geometry.
12. Connect the separate visualization window to the PySimpleGUI
    application.
13. Run a complete end-to-end test and compare results against the
    historical baseline.

## 10. Acceptance checklist

The Windows 10 migration is not complete until all applicable checks
pass:

-   [ ] Python 3.11.9 x64 confirmed.
-   [ ] OpenVSP Python 3.11 x64 package installed.
-   [ ] `import openvsp` succeeds in the project virtual environment.
-   [ ] OpenVSP GUI launches.
-   [ ] Existing `.vsp3` model loads from a test copy.
-   [ ] Geometry inventory is recreated.
-   [ ] Geometry IDs and parameter IDs are discovered dynamically.
-   [ ] Main-wing position survives the correct update operation.
-   [ ] All 15 geometry variables are mapped and individually verified.
-   [ ] Units and thickness/chord ratios are verified.
-   [ ] VSPAERO executable path is found and validated.
-   [ ] ML model and scaler artifacts load successfully.
-   [ ] Prediction works without the original CSV.
-   [ ] Differential Evolution runs without the original CSV.
-   [ ] Best optimizer geometry updates the OpenVSP model.
-   [ ] Separate visualization window works.
-   [ ] Existing PySimpleGUI tabs and workflow remain intact.
-   [ ] No original model, backup, dataset, or model artifact was
    overwritten.

## 11. Troubleshooting notes

### `ImportError: DLL load failed` or module import failure

-   Confirm Python is 64-bit.
-   Confirm the OpenVSP package is the Windows 64-bit Python 3.11 build.
-   Confirm the active interpreter is the project virtual environment's
    Python 3.11.
-   Follow the new OpenVSP distribution's Python README for DLL and path
    setup.
-   Do not mix old OpenVSP 3.25 / Python 3.6 files with the new
    installation.

### `No module named openvsp`

-   Inspect the extracted OpenVSP `python` directory.
-   Follow its README and add the correct package path.
-   Print `sys.executable` and `openvsp.__file__` to confirm which
    interpreter and module are in use.

### Geometry IDs differ

-   This is expected to be possible. Enumerate `FindGeoms()` after
    loading the model and match components by name/type.
-   Never assume the old IDs are universal.

### A parameter resets after `Update()`

-   Record its value before and after each update call.
-   Check absolute/relative positioning, attachment flags, parent/child
    relationships, and update order.
-   Check the bounding box as well as the parameter value.
-   Do not silently ignore a reset or compensate by guessing another
    parameter.

### VSPAERO not found

-   Confirm the executable is included in the selected OpenVSP
    distribution.
-   Use the new distribution's API and documentation to configure/check
    the VSPAERO path.
-   Test solver availability independently of the GUI.

------------------------------------------------------------------------

## 12. Important project files from the earlier work

The following names were used in the previous environment. They may need
to be copied from the backup/project folder to the Windows 10 computer:

-   `DRDL_aero_data_final.csv`
-   `DRDL_Complete_Aircraft_corrected.vsp3`
-   `DRDL_Complete_Aircraft_corrected_backup`
-   `DRDL_Complete_Aircraft_original_backup`
-   `DRDL_Geometry_Mapping_Report.csv`
-   `DRDL_All_Airfoil_Section_Summary.csv`
-   `DRDL_parameter_inventory.txt`
-   `global_xforms_output.txt`
-   `drdl_full_geometry_report.txt`
-   `app.py`
-   `openvsp_interface.py`
-   `vsp_visualizer.py`
-   `aero_body_vis.py`
-   trained model, scaler, and metrics artifacts
-   optimizer source code

Some diagnostic files were generated in `%TEMP%` or on the old Desktop.
Recreate them on Windows 10 as needed rather than assuming those
temporary files will transfer.

## 13. Final handover note

The Windows 7 work established a useful OpenVSP API workflow, identified
the aircraft components, inspected wing/tail sections, tested geometry
updates, and exposed a main-wing positioning issue that still needs a
verified solution. It did **not** establish a completed, validated
mapping of all 15 design variables or a finished Windows 10 integration.

The safest approach is to migrate the project in stages: first make the
Python 3.11 OpenVSP API work, then re-inventory the model, then complete
geometry mapping, and only then connect the API to the existing
PySimpleGUI application and optimizer.
