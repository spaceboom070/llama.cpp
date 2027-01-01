# Building llama.cpp with HTP and OpenCL kernels on WoS

Dec 02, 2026 · @spaceboom070

These are instructuions on building llama.cpp with MSVC clang and HTP0 + OpenCL kernels, hence adding NPU and Adreno support for llama.cpp
Yes I'm aware of GenieX, I use it myself personally for benchmarking but the bundled llama.cpp runtime in GenieX is a plugin, not a normal llama.cpp copy so you can't easily deploy it in other applications without GenieX Serve

I also just found out about windows.md in llama.cpp (base) in snapdragon, i wont be using that personally, i did not copy their docs

## Results

Qwen3-4B Q4\_0, measured with `llama-bench` (pp256 = prompt processing, tg64 = generation).

| Test | CPU only | Hexagon NPU |
| --- | --- | --- |
| Prompt processing (pp256) | 13.3 t/s | **1,009.9 t/s** |
| Generation (tg64) | 13.7 t/s | **20.6 t/s** |
| Chat in Unsloth Desktop | — | **18.4 t/s** |

The CPU run was not accurate due to background stuff (±12.4 on generation), so the real CPU baseline is probably a bit higher. The NPU figures come from a single repetition.

## Machine and versions

Everything below was tested with this combination. Version mismatches caused most of the problems, so match these when rebuilding.

| Component | Version used |
| --- | --- |
| Device | Snapdragon X Plus: Adreno X1-45 GPU, Hexagon v73 NPU |
| Windows | 11 Insider build 26300, ARM64 |
| NPU driver | Qualcomm `qcnspmcdm8380`, already installed (GenieX was working) |
| Hexagon SDK | 6.7.0.0, Hexagon Tools 21.0.04 |
| Adreno OpenCL SDK | 2.3.2 |
| Visual Studio | 2026 Build Tools , MSVC ARM64 + Clang |
| Windows SDK / WDK | 10.0.26100 (a 10.0.28000 kit is also installed, probably not needed) |
| llama.cpp | upstream ggml-org, build 13000 (`8b8de44c2`) |
| Unsloth Desktop | `C:\Users\space\AppData\Local\Unsloth Studio (Desktop)\unsloth-studio.exe` | (Example application I chose to deploy on)

## Step 1: Install the SDKs and build tools

The NPU driver was already confirmed to be working through GenieX, so no driver installs were needed(but like still check it for yourself). Only the build prerequisites were.
If you need to download/update your NPU drivers and or GPU drivers, use the Snapdragon Control Panel from Qualcomm Software Center
https://softwarecenter.qualcomm.com/catalog/item/SnapdragonControlPanel

**Qualcomm SDKs.** Download the OpenCL SDK 2.3.2 and Hexagon SDK 6.7.0.0 archives from the [snapdragon-toolchain](https://github.com/snapdragon-toolchain) releases, then extract them. The archives may create an extra folder inside the version folder, so rearrange it until `include`, `lib` and `tools` sit directly inside.

Shortcut to quickly extract and flatten the files to C:/Qualcomm

```powershell
mkdir C:\Qualcomm\OpenCL_SDK\2.3.2, C:\Qualcomm\Hexagon_SDK\6.7.0.0 -Force
tar -xf .\adreno-opencl-sdk-v2.3.2-arm64-wos.tar.xz -C C:\Qualcomm\OpenCL_SDK\2.3.2
tar -xf .\hexagon-sdk-v6.7.0.0-arm64-wos.tar.xz -C C:\Qualcomm\Hexagon_SDK\6.7.0.0
# Flatten if a nested version folder appears, for example:
Move-Item C:\Qualcomm\OpenCL_SDK\2.3.2\2.3.2\* C:\Qualcomm\OpenCL_SDK\2.3.2\
Remove-Item C:\Qualcomm\OpenCL_SDK\2.3.2\2.3.2
```

**Build tools.** Install Visual Studio Build Tools with MSVC ARM64/ARM64EC build tools, C++ Clang Compiler for Windows, MSBuild support for LLVM, and the Windows 11 SDK. Then install the matching SDK and WDK pair from https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk

The compiler must be the MSVC flavor of Clang, so `aarch64-pc-windows-msvc`. If you have another flavor, i recommend you uninstall it so nothing bad happens with PATH.

## Step 2: Enable test-signing and create a certificate

Windows only loads the NPU kernels if their `.cat` catalog is signed by a trusted certificate. For this build that means test mode and a self-signed certificate. Run these in an **Administrator** PowerShell. (If you have SUDO enabled, you might aswell just use that or sudo powershell)

PS: If you feel uncomfortable running SUDO commands on your PC and turning off security features from instructions on the internet, it's always safe to stop here and uninstall everything, no pressure.

## Proceeding

Make sure to have your BitLocker key, turning test_signing on usually requires secure boot off so if you have an encrypted drive, it's gonna ask for your key

```powershell
bcdedit /set TESTSIGNING ON
bcdedit /enum | Select-String testsigning   # testsigning Yes
Confirm-SecureBootUEFI                      # False
```

Create the certificate and export a passwordless `.pfx`:

```powershell
mkdir $env:USERPROFILE\Certs -Force | Out-Null
$cert = New-SelfSignedCertificate -Type CodeSigningCert -Subject "CN=GGML.HTP.v1" `
  -CertStoreLocation Cert:\CurrentUser\My -KeyExportPolicy Exportable `
  -KeyAlgorithm RSA -KeyLength 2048 -HashAlgorithm SHA256 -NotAfter (Get-Date).AddYears(5)
$pfx = "$env:USERPROFILE\Certs\ggml-htp-v1.pfx"
$cer = "$env:USERPROFILE\Certs\ggml-htp-v1.cer"
[IO.File]::WriteAllBytes($pfx, $cert.Export([Security.Cryptography.X509Certificates.X509ContentType]::Pfx))
Export-Certificate -Cert $cert -FilePath $cer | Out-Null
```

Trust it machine-wide, in the same window so $cer variable is still set:

```powershell
Import-Certificate -FilePath $cer -CertStoreLocation Cert:\LocalMachine\Root
Import-Certificate -FilePath $cer -CertStoreLocation Cert:\LocalMachine\TrustedPublisher
```

The "pfx." is passwordless so thats basically your private key, best not to share it

## Step 3: Build llama.cpp with the Hexagon backend

Work in an ARM64 developer shell (Developer Powershell for VS 18).

Clone the repo and apply the catalog patch. The installed `inf2cat` does not know the `10_25H2_ARM64` OS code that llama.cpp passes, swapping it for `10_GE_ARM64` (24H2):

```powershell
cd C:\
git clone https://github.com/ggml-org/llama.cpp
cd C:\llama.cpp
if (Test-Path docs\backend\snapdragon\CMakeUserPresets.json) { Copy-Item docs\backend\snapdragon\CMakeUserPresets.json . -Force }
$cm = "ggml\src\ggml-hexagon\CMakeLists.txt"
(Get-Content $cm) -replace '10_25H2_ARM64','10_GE_ARM64' | Set-Content $cm
```

Set the build variables. Btw `WINDOWS_SDK_BIN` is the version folder itself: the current llama.cpp appends `\arm64` and `\x86` on its own, faced problems with this step.

```powershell
$env:OPENCL_SDK_ROOT    = "C:\Qualcomm\OpenCL_SDK\2.3.2"
$env:HEXAGON_SDK_ROOT   = "C:\Qualcomm\Hexagon_SDK\6.7.0.0"
$env:HEXAGON_TOOLS_ROOT = "C:\Qualcomm\Hexagon_SDK\6.7.0.0\tools\HEXAGON_Tools\21.0.04"
$env:HEXAGON_HTP_CERT   = "$env:USERPROFILE\Certs\ggml-htp-v1.pfx"
$env:WINDOWS_SDK_BIN    = (Get-ChildItem "C:\Program Files (x86)\Windows Kits\10\bin" -Directory -Filter "10.*" |
                           Where-Object { Test-Path "$($_.FullName)\x86\inf2cat.exe" } | Sort-Object Name | Select-Object -Last 1).FullName
```

Configure, build and install. Configure's supposed to print "hexagon: using ...ggml-htp-v1.pfx to sign libggml-htp skels" but ig you never know atp.

```powershell
cmake --preset arm64-windows-snapdragon-release -B build-wos
cmake --build build-wos -j
cmake --install build-wos --prefix pkg-snapdragon
```

Check the signature. The SDK's `signtool` lives in the 26100 folder for this one:

```powershell
& "C:\Program Files (x86)\Windows Kits\10\bin\10.0.26100.0\arm64\signtool.exe" verify /v /pa .\pkg-snapdragon\lib\libggml-htp.cat
# Expect: Successfully verified, issued to GGML.HTP.v1
```

## Step 4: Test on the NPU

On Windows the NPU loader looks for the kernels next to the executable, so copy them (with the catalog) into `bin`. Redo this after every rebuild. (Assuming this one finishes succesfully)

```powershell
cd C:\llama.cpp
Copy-Item .\pkg-snapdragon\lib\libggml-htp* .\pkg-snapdragon\bin\ -Force
$env:ADSP_LIBRARY_PATH = "C:\llama.cpp\pkg-snapdragon\bin"
.\pkg-snapdragon\bin\llama-cli.exe --list-devices   # expect HTP0: Hexagon
```

Benchmark against the CPU. Run these in a normal window, not an elevated SUDO one.

```powershell
$model = "C:\Users\space\.cache\geniex\models\unsloth\Qwen3-4B-GGUF\Qwen3-4B-Q4_0.gguf"
.\pkg-snapdragon\bin\llama-bench.exe -m $model -dev HTP0 -ngl 99 -p 256 -n 64 -r 1
.\pkg-snapdragon\bin\llama-bench.exe -m $model -dev none -ngl 0 -p 256 -n 64 -r 1
```

## Step 5: Run it from Unsloth Desktop (Best choice according to a 14 yr old kid)

Unsloth launches whatever `LLAMA_SERVER_PATH` points to, and llama.cpp reads its options from `LLAMA_ARG_*` environment variables. A launcher script sets them only for Unsloth, so other llama.cpp tools are unaffected. It is saved as `C:\llama.cpp\start-unsloth-npu.ps1` I personally made the ps1 file a bookmark in command pallete:

```powershell
$env:ADSP_LIBRARY_PATH      = "C:\llama.cpp\pkg-snapdragon\bin"
$env:LLAMA_ARG_DEVICE       = "HTP0"
$env:LLAMA_ARG_N_GPU_LAYERS = "99"
$env:LLAMA_ARG_UBATCH       = "256"
$env:LLAMA_SERVER_PATH      = "C:\llama.cpp\pkg-snapdragon\bin\llama-server.exe"
Start-Process "C:\Users\space\AppData\Local\Unsloth Studio (Desktop)\unsloth-studio.exe"
```

you can also use the below script to make the model split on the HTP0 and GPU instead of running everything on the NPU but it's not neccessary unless you need to run large models
```powershell
$env:ADSP_LIBRARY_PATH      = "C:\llama.cpp\pkg-snapdragon\bin"
$env:LLAMA_ARG_DEVICE       = "HTP0, GPUOpenCL"
$env:LLAMA_ARG_TENSOR_SPLIT = "3,2" 
$env:LLAMA_ARG_N_GPU_LAYERS = "99"
$env:LLAMA_ARG_UBATCH       = "256"
$env:LLAMA_SERVER_PATH      = "C:\llama.cpp\pkg-snapdragon\bin\llama-server.exe"
Start-Process "C:\Users\space\AppData\Local\Unsloth Studio (Desktop)\unsloth-studio.exe"
```

- `LLAMA_ARG_DEVICE` keeps the model off the Adreno GPU, turned it off cuz Unsloth Desktop's interface uses it's resources and having an the purpose of an NPU is basically to keep all AI calculations in it self. Turn it on if yw.
- `LLAMA_ARG_N_GPU_LAYERS` puts every layer on the NPU and makes Unsloth's `--fit on` step aside.
- `LLAMA_ARG_UBATCH` shrinks the NPU's compute buffer so it fits in the session.

To start Unsloth on the NPU:

1. Kill every Unsloth process, including the background backend:

   ```powershell
   Get-Process | Where-Object { $_.Path -like "*Unsloth Studio*" -or $_.Path -like "*\.unsloth\*" -or $_.Name -eq "llama-server" } | Stop-Process -Force
   ```

2. Run `powershell -ExecutionPolicy Bypass -File C:\llama.cpp\start-unsloth-npu.ps1`.
3. Load a Q4\_0 model, if it doesn't work try changing the context length to 8192 in load settings in Unsloth.
4. Confirm with `Get-Process llama-server | Select-Object Path`, which should point to `C:\llama.cpp\pkg-snapdragon\bin`.

## Expected problems I hit and how to fix

In the order they came up. Most were toolchain plumbing; the last four were about how Unsloth launches the server.

| Problem | Cause | Fix |
| --- | --- | --- |
| Clang reported target `aarch64-w64-windows-gnu` | MSYS2's MinGW Clang; the build needs the MSVC ABI | Installed Visual Studio's Clang component and uninstalled MSYS2 |
| Developer PowerShell could not find `clang` | Clang component not actually installed (winget ignores `--add` for existing products), shell started as x86/x64 | Added the component in the VS Installer GUI; started the shell with `-arch=arm64 -host_arch=arm64` |
| `Import-Certificate`: FilePath is null | Ran in a new window, so `$cer` was gone | Redefined the paths in the same window |
| Four certificate entries instead of two | The certificate step ran twice, creating two certificates | Removed the one whose thumbprint did not match the `.cer` file |
| `inf2cat.exe` not found | The SDK/WDK winget step was skipped; also, `inf2cat` lives in the `x86` folder | Installed the SDK and WDK; set `WINDOWS_SDK_BIN` to the version folder, not `\arm64` |
| winget stuck at "Starting package install..." | The SDK bootstrapper downloads 1–2 GB silently | Wait; also check Task Manager and for a hidden UAC prompt |
| `inf2cat` does not list `10_25H2_ARM64` | This `inf2cat` stops at 24H2 (`10_GE_ARM64`) | Patched llama.cpp's CMakeLists to use `10_GE_ARM64` |
| CMake: Could NOT find OpenCL | Archive extracted into `2.3.2\2.3.2` | Flattened the folder |
| 20 errors: `Q6_Vw_equals_Vsf` undeclared | Hexagon SDK 6.4.0.2 is too old for current llama.cpp | Used the version named in the repo's own docs: 6.7.0.0, tools 21.0.04 |
| `signtool.exe` not found under `10.0.28000.0` | The 28000 kit has the WDK but not the SDK's `signtool` | Used `10.0.26100.0\arm64\signtool.exe` |
| `error: invalid argument: -no-cnv` | `llama-cli` is chat-only in newer llama.cpp | Used `llama-completion` for one-shot prompts |
| `-hf`: HTTPS is not supported | Built without an SSL library | Used a local GGUF with `-m` (rebuild with `-DLLAMA_BUILD_BORINGSSL=ON` to fix) |
| `HTP0 failed to open session ... error 0x80000406` | The NPU could not load `libggml-htp-v73.so` | Copied the `.so` files and `.cat` into `bin`, set `ADSP_LIBRARY_PATH` to `bin`, then rebooted |
| `error: invalid argument: HTP0` | Elevated (admin) processes did not see the NPU | Ran llama.cpp from a normal window |
| `pnputil`: publisher not trusted | Registering the `.inf` as a driver package is not needed | Skipped it |
| Unsloth stuck at 99%, then slow garbled output (`#月24月25`) | Unsloth passes no `-ngl`, and `--fit on` split the model between CPU and NPU | Set `LLAMA_ARG_N_GPU_LAYERS=99` |
| `op does not fit into empty batch`, compute buffer 5,155 MiB | The 40,960 default context exceeds the \~3 GB NPU session; v73 allows one session only | Set context to 8192 and `LLAMA_ARG_UBATCH=256` |
| Same crash even at 8192 | Unsloth was still running in the background without the variables | Killed every Unsloth process, then started through the launcher |

## Things to remember

- **Always start Unsloth through the launcher.** Opened any other way, it falls back to its own server and the CPU. A desktop shortcut to `powershell -ExecutionPolicy Bypass -File C:\llama.cpp\start-unsloth-npu.ps1` makes it one click.
- **Fully quit Unsloth before relaunching**, including the tray icon and background backend.
- **Use Q4\_0 GGUFs.** They have the best NPU support. Other quant types may run partly on the CPU or not at all.
- **Keep the context modest.** 8192 works. Try larger values by unloading and reloading the model each time, and keep the `HTP0 compute buffer size` log line well under \~3,000 MiB.
- **Reboot first if `0x80000406` returns.** That cleared a stuck NPU state.
- **Test mode must stay on.** If an update or BIOS change re-enables Secure Boot, the NPU kernels stop loading.
- **Run llama.cpp from normal windows**, not elevated ones.
- **After every rebuild**, copy `pkg-snapdragon\lib\libggml-htp*` into `pkg-snapdragon\bin` again and recheck the signature.
- **New PowerShell windows forget variables.** Save the Step 3 variables and dev-shell lines as `C:\llama.cpp\env.ps1` and dot-source it with `. C:\llama.cpp\env.ps1`.
- **Match versions to the repo.** If llama.cpp is updated, check `docs\backend\snapdragon\windows.md` for the Hexagon SDK version it expects before building.


## Sources

- [Hardware Busters: Unsloth Desktop NPU support](https://hwbusters.com/?p=124441)
- [Unsloth issue #9059: custom llama.cpp dir](https://github.com/unslothai/unsloth/issues/9059)
- [Unsloth issue #4415: LLAMA\_SERVER\_PATH](https://github.com/unslothai/unsloth/issues/4415)
- [Unsloth issue #4670: context slider max bug](https://github.com/unslothai/unsloth/issues/4670)
- [Unsloth issue #4893: context stuck at 4096](https://github.com/unslothai/unsloth/issues/4893)
- [llama.cpp Snapdragon Windows guide (mirror)](https://huggingface.co/datasets/echodict/llama.cpp/blob/main/docs/backend/snapdragon/windows.md)
- [ggml-hexagon CMakeLists.txt (mirror)](https://docs.rs/crate/llama-cpp-sys-4/0.2.37/source/llama.cpp/ggml/src/ggml-hexagon/CMakeLists.txt)
- [llama.cpp issue #18932: 0x80000406 on Windows](https://github.com/ggml-org/llama.cpp/issues/18932)
- [llama.cpp issue #28288: 0x80000406 eval bug](https://github.com/ggml-org/llama.cpp/issues/28288)
- [Steward PR #201: ADSP\_LIBRARY\_PATH on Windows](https://github.com/Jcollier0120/Steward/pull/201)
- [Hexagon developer notes](https://huggingface.co/OpenTransformer/llama.cpp-prismml/blob/main/docs/backend/snapdragon/developer.md)
- [Download the WDK (Microsoft Learn)](https://learn.microsoft.com/windows-hardware/drivers/download-the-wdk)
- [Other WDK downloads (Microsoft Learn)](https://learn.microsoft.com/en-my/windows-hardware/drivers/other-wdk-downloads)
- [Install the WDK using WinGet (Microsoft Learn)](https://learn.microsoft.com/en-au/windows-hardware/drivers/install-the-wdk-using-winget)
- [Qualcomm GenieX docs](https://docs.qualcomm.com/nav/home/geniex.html?product=1601111740057789)
