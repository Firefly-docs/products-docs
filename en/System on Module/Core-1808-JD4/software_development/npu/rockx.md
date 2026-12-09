## Rock-X AI component library

### Introduction

Rock-X SDK is a set of fast AI component libraries based on RK3399Pro, RK1808. The initial version includes: face detection, face recognition, living body detection, face attribute analysis, face feature points, head detection, human skeleton key points, Finger key points, human and vehicle detection, and other functions, developers only need a few API calls to use these functions offline in embedded products without having to care about the deployment details of the model, which greatly speeds up product prototype verification and Development and deployment. The Rock-X component library will continue to expand based on user needs.

### Obtain [step]

Download in the `<rk1808-sdk-path>/external/rockx` directory under the SDK or download it via Google's web disk Download address.

### Compile [step]

#### RK1808

The RK1808 firmware has been added as a dependency of the Rock-X component library. You only need to compile the corresponding application and download it to the board to run. The compilation is as follows:

##### Set the build tool path

You need to set the path of the compilation tool before compiling. There is a compilation tool in the bin directory or download the compilation tool yourself. [Link](https://releases.linaro.org/components/toolchain/binaries/6.3-2017.05/aarch64-linux-gnu/)

```
cd rockx / demo / command_line_demo
vi build-linux-rk1808.sh

#Modify the compilation tool path
...
#This path is the path of the compilation tool, please fill in the actual path
GCC_COMPILER_PATH = <rk1808-sdk-path> /prebuilts/gcc/linux-x86/aarch64/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu/
...
```

##### Compile

```
./build-linux-rk1808.sh
```
##### Download and run

```
adb push install / rockx_rk1808_linux_aarch64 / userdata /
cd / userdata / rockx_face_landmark_demo
./rockx_face_landmark face4.jpg 68
```
For more detailed introduction of the component library and API application method, please see the documents in the doc directory. Compile and deploy the program according to the `demo/command_line_demo/READNE.md` document for different systems or platforms
