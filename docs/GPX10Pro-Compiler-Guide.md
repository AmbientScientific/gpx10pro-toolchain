# GPX10Pro Compiler Guide

## Compiler introduction

The GPX compiler turns a trained DNN, CNN or RNN model into an application that runs on GPX10Pro hardware. You drive it with one command-line tool, `gpxCLITool`, which converts the model, builds the application, flashes the board and shows the output.

The toolchain has three parts: `gpxCLITool`, `gpx-compiler` and `gpx-utils`.

### ARM On and ARM Off modes

| Mode | How it works | Choose it for |
| --- | --- | --- |
| ARM On (default) | The ARM core schedules the compute operations and assembles the output. The MX8 core does the heavy calculations. | The full feature list |
| ARM Off | Supports a smaller set of DNN features. | Lower power usage |

Set the mode with `--arm`. [Compatibility](#compatibility) lists what each mode supports.

## System requirements

The compiler has no minimum hardware requirements. It runs on Windows and Linux, and macOS support is coming soon.

### Host platform

| Host platform | Status |
| --- | --- |
| Windows (x64) | Supported |
| Linux (x86-64) | Supported |
| macOS (Mac with Apple silicon) | Coming soon |

### Tools and hardware for running a model on the board

| Requirement | Used for | Where it comes from |
| --- | --- | --- |
| GPX compiler and prebuilt GPX runtime | Compiling the model and linking it into your application | Installed with the GPX SDK |
| `make` and `arm-none-eabi-gcc` | Building the application | Installed with the GPX SDK |
| J-Link software | Flashing and running the application | Installed with the GPX SDK |
| GPX10Pro board | Running the compiled model | Included in the GPX10Pro kit |
| Serial port connected to the board’s UART | Reading the model output | Your computer |

[Python and package versions](#python-and-package-versions) lists the Python environment.

## Installation

The GPX SDK installs the compiler, `make`, the Arm toolchain and J-Link, so there is no separate compiler installer. The only variable you set yourself is `GPX_DRIVERBIN`. The package is not yet available for download.

### Finish the setup

After you install the SDK:

1. Set the environment variable `GPX_DRIVERBIN` to the `DriverBin` folder of the SDK. The tool stops before compiling if it is not set.

   Windows:

   ```
   setx GPX_DRIVERBIN "<SDK folder>\chip\tools\generic-compiler\BIN\sdk\DriverBin"
   ```

   Linux (add the line to your shell profile to keep it):

   ```
   export GPX_DRIVERBIN="<SDK folder>/chip/tools/generic-compiler/BIN/sdk/DriverBin"
   ```
2. Open a new terminal and check that the tool starts.

   Windows:

   ```
   gpxCLITool.exe --version
   ```

   Linux:

   ```
   gpxCLITool --version
   ```
3. Connect the board through J-Link and its serial port, and note the port number. You pass this number to `-p`: for example, `3` for `COM3` on Windows, or `0` for `/dev/ttyUSB0` on Linux.

On Windows, if you see a long path error, enable the Windows long paths feature or add the prefix `\\?\` to the file path. For example, `D:\abc.txt` becomes `\\?\D:\abc.txt`.

## Compilation Workflow

Every task uses the same command with options that select the model, the input data, the board and the number formats. The command is `gpxCLITool.exe` on Windows and `gpxCLITool` on Linux. Use `\` as the path separator on Windows and `/` on Linux.

### Help output

![gpxCLITool help output listing the command-line options](gpxCLITool-help.png)

To show the help in your terminal, run the command with `--help`. The table below explains the main options.

### Options

**Per model** means you repeat the option once for every `-m` model. **Shared** means one value applies to all models.

| Option | Description | Several models | Default | Required |
| --- | --- | --- | --- | --- |
| `-a`, `--arm` | ARM mode on or off (`true` or `false`). | Shared | `true` | No |
| `--appname` | Application name, for running a wake word application. | – | – | Wake word application only |
| `--baud` | Baud rate. | Shared | `115200` | No |
| `-d`, `--driver` | Path to the driver application. | Shared | – | Yes |
| `--gsInput` | Configuration file for ARM Off mode (sensor fusion). | – | – | No |
| `-i`, `--input` | Path to the comma-separated input text file. | Per model | – | Yes |
| `-m`, `--model` | Path to the input model. | Per model | – | Yes |
| `-o`, `--opm` | OPM width (`8`, `16` or `32`): the integer bit width used for inputs. Use `16` with ArmShift. PackerOut needs `32`. | Shared | `32` | No |
| `-s`, `--sa` | Shift algorithm (`ArmShift` or `PackerOut`). Use `PackerOut` for `.h5` LSTM models and `ArmShift` for all other models, including TFLite LSTM models, ARM Off uses `MX8Shift`. | Per model | `ArmShift` | With several models |
| `-p`, `--up` | UART port number. On Windows, the COM port number: `3` for `COM3`. On Linux, the USB serial number: `0` for `/dev/ttyUSB0`. | Shared | – | Yes |
| `-w`, `--wtm` | WTM width (`8` or `16`): the integer bit width used for weights. Use `8`. Use `16` only for `.h5` models whose weights do not fit in 8 bits. | Shared | `16` | No |
| `-v`, `--version` | Show the tool version. | – | – | No |
| `-h`, `--help` | Show the help. | – | – | No |
| `-e`, `--encrypt` | Encrypt the model into a `.gpx` file, then stop. | Shared | – | No |
| `--debug-logs` | Write all pipeline commands and their output to a log file. Use it when a run stops without an error message. | Shared | – | No |
| `--printLastLayer` | Print the final layer output on the UART at the end of the run. | Shared | – | No |
| `--printRelease` | Deprecated. Use `--printLastLayer`. | – | – | No |
| `--negativeInt` | Use when the input values are already in sign-magnitude format. Negative values then reach the first layer without conversion. | Shared | – | No |
| `--sensorSimDemo` | Take the input from live sensor data. | Shared | – | No |

The log file is `temp/GC_<timestamp>/pipeline_<timestamp>.log`.

The defaults for `-o` and `-w` are `32` and `16`. For ArmShift models, set `-o 16 -w 8` explicitly.

### Run one model

Windows:

```
gpxCLITool.exe -m model.h5 -d ..\sample-project\ --arm=true -o 16 -w 8 -p 3 -i .\input.txt -s ArmShift
```

Linux:

```
gpxCLITool -m model.h5 -d ../sample-project/ --arm=true -o 16 -w 8 -p 0 -i ./input.txt -s ArmShift
```

### Run several models

Repeat `-m`, `-i` and `-s` once for each model, in the same order.

Windows:

```
gpxCLITool.exe -m model1.h5 -m model2.h5 -d ..\sample-project\ --arm=true -o 16 -w 8 -p 3 -i input1.txt -i input2.txt -s ArmShift -s ArmShift
```

Linux:

```
gpxCLITool -m model1.h5 -m model2.h5 -d ../sample-project/ --arm=true -o 16 -w 8 -p 0 -i input1.txt -i input2.txt -s ArmShift -s ArmShift
```

### Encrypt a model

Encryption produces a `.gpx` file that hides the model structure and weights. Nothing is built or run on the board, so `-i` and `-p` are not used.

Windows:

```
gpxCLITool.exe -m model.h5 -d ..\sample-project\ -s ArmShift -e
```

Linux:

```
gpxCLITool -m model.h5 -d ../sample-project/ -s ArmShift -e
```

The result is `<model name>.gpx` in `temp/GC_<timestamp>/`, under the folder you run the command from. With several `-m` models, each one gets its own `.gpx` file.

**Share only the `.gpx` file.** The same folder also holds the converted model files, which are not encrypted.

### Run an encrypted model

Pass the `.gpx` file to `-m` with the usual options.

Windows:

```
gpxCLITool.exe -m model.gpx -d ..\sample-project\ --arm=true -o 16 -w 8 -p 3 -i .\input.txt -s ArmShift
```

Linux:

```
gpxCLITool -m model.gpx -d ../sample-project/ --arm=true -o 16 -w 8 -p 0 -i ./input.txt -s ArmShift
```

## Compatibility

The compiler accepts Keras, ONNX, TFLite and encrypted GPX models. ARM On mode supports CNN, DNN and LSTM models; ARM Off mode supports DNN models.

### Python and package versions

The compiler uses Python 3.10.11 with these package versions:

```
tensorflow==2.15.1
keras==2.15.0
numpy==1.23.5
tqdm==4.67.1
pandas==2.3.1
seaborn==0.13.2
openpyxl==3.1.5
fitipy==0.1.2
prettyparse==0.1.4
attrs==23.2.0
ann_visualizer==2.5
onnx==1.15.0
colorama
matplotlib==3.10.8
librosa==0.10.1
wavio==0.0.9
pymlir==0.4
```

It also uses `tf2onnx` 1.18.0, from the wheel in the SDK: `generic-compiler/BIN/tf2onnx/tf2onnx-1.18.0-py3-none-any.whl`.

### Model and input files

| File | Extension | Notes |
| --- | --- | --- |
| Model | `.h5`, `.py`, `.onnx`, `.tflite` | – |
| Encrypted model | `.gpx` | Created with `--encrypt` |
| Input, decimal | `.txt` | NCHW, flattened to row-major order, separated by commas |
| Input, hexadecimal | `.txt` | NHWC, flattened to row-major order, separated by commas |

### Recommended settings by model

| Model | Shift algorithm (`-s`) | OPM width (`-o`) | WTM width (`-w`) |
| --- | --- | --- |-------|
| `.h5` LSTM | `PackerOut` | `32` | `16`  |
| TFLite LSTM | `ArmShift` | `16` | `16`  |
| Other `.h5` models | `ArmShift` | `16` | `16`  |
| All other models | `ArmShift` | `16` | `16`  |

ARM Off mode does not support `PackerOut` or `ArmShift`. Use `MX8Shift`.

### Layers and features in ARM On mode

| Area | Supported |
| --- | --- |
| Convolution | Conv1D, Conv2D, SeparableConv1D, SeparableConv2D, DepthwiseConv1D, DepthwiseConv2D |
| Convolution options | Symmetric and asymmetric input, kernel and strides; `valid` and `same` padding; dilation of 1; groups of 1 or more (depthwise only); with or without bias |
| Pooling | MaxPool, AveragePool and GlobalAveragePool, each in 1D and 2D |
| Pooling options | Symmetric and asymmetric pool size and strides; `valid` and `same` padding |
| Data format (convolution and pooling) | `channels_first`, `channels_last` |
| DNN | 16-bit and 32-bit input; with or without bias |
| LSTM | Forward direction; return sequences; integer-trained models |
| LSTM combinations | LSTM-LSTM, LSTM-DNN, CNN-LSTM. An LSTM cannot be the last layer. |
| Skip connections | Add, Multiply and Concatenate, for TFLite int8 models only |
| Batch normalization | Convolution, DNN and LSTM models |

### Activations in ARM On mode

| Activation | Convolution | DNN | LSTM |
| --- | --- | --- | --- |
| ReLU | Yes | Yes | – |
| Leaky ReLU | Yes | Yes | – |
| Sigmoid | Yes | Yes | Yes |
| Tanh | Yes | Yes | Yes |
| Softmax | Yes | Yes | – |
| HardSigmoid | – | – | Yes |

A dash means that the combination is not listed as supported. The LSTM column covers both the activation and the recurrent activation.

### Quantization

| Feature | TFLite | 128 (ArmShift, PackerOut) |
| --- | --- | --- |
| Convolution, 1D and 2D | Yes | Yes |
| Depthwise, pointwise and separable convolution, 1D and 2D | Yes | Yes |
| DNN | Yes | Yes |
| LSTM | Yes, default activations | Yes, `PackerOut` only |
| Batch normalization | Yes | Yes |
| Skip connections | Yes | No |

### ARM Off mode

| Feature | Supported |
| --- | --- |
| Input | 16-bit (320 inputs) or 32-bit (160 inputs) |
| Bias | With or without |
| Activations | Sigmoid, Tanh, ReLU |

A model can use Sigmoid or Tanh, but not both.

### Memory limit

The largest input image depends on the free heap space in SRAM. A convolution or fully connected (Gemm) layer runs only if its input fits in the heap.

### Known limitations

- macOS is not supported yet. Support for Mac with Apple silicon is coming soon.
- Skip connections work only with TFLite int8 models in ARM On mode.
- In ARM Off mode, a model cannot use both Sigmoid and Tanh, and `PackerOut` is not supported.
- LSTM cannot be the last layer of a model.

## Release Notes

| Feature                                  | Release Date |
|------------------------------------------|--------------|
| GAP & Latency Reduction                  | 22 Dec 2026  |
| TanH Support in ArmOff                   | 8 Dec 2026   |
| ReLU & Sigmoid Support in ArmOff         | 11 Nov 2026  |
| LSTM, BN, Conv1D Accuracy Increase Patch | 3 Nov 2026   |
| Linux Support                            | 23 Oct 2026  |