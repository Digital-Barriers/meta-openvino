# meta-openvino

Yocto/OpenEmbedded recipes for building the OpenVINO toolkit.

The Digital Barriers `wrynose` branch provides OpenVINO 2025.1 for the Yocto
Project Wrynose release. It is used by Papillon Edge on x86-64 and includes the
source-layout and GCC 15 compatibility changes required by the Wrynose toolchain.

This branch is based on the upstream Walnascar-era OpenVINO 2025.1 recipes and
adds Wrynose compatibility. Use a branch matching the release of the consuming
Yocto project rather than mixing this branch into an older build.

## Recommended Papillon workspace

Use
[`papillon-edge-poky`](https://github.com/Digital-Barriers/papillon-edge-poky)
for a complete Papillon Edge Wrynose workspace. It pins compatible revisions of
this layer and `meta-papillon`, configures the other dependencies, and provides
QEMU, container, desktop, and bootable USB targets.

```sh
git clone --branch wrynose --recurse-submodules \
  git@github.com:Digital-Barriers/papillon-edge-poky.git
cd papillon-edge-poky
make setup
make qemu-build
```

For physical Intel GPU validation, build a USB image instead:

```sh
make usb-build
# or: make desktop-usb-build
```

## Recipes

The layer currently provides:

| Recipe | Version | Purpose |
| --- | --- | --- |
| `openvino-inference-engine` | 2025.1.0 | OpenVINO runtime, development files, samples, optional Intel GPU plugin, and optional Python API |
| `open-model-zoo` | 2025.1.0 | Open Model Zoo tools and model metadata |
| `arm-compute-library` | 24.11 | Arm Compute Library support for applicable targets |

The recipe builds the ONNX frontend required by Papillon 8 and its ONNX face
models. The default OpenVINO `PACKAGECONFIG` builds samples. Available options
include:

| Option | Purpose |
| --- | --- |
| `samples` | Build OpenVINO samples and the compile tool |
| `opencl` | Build the Intel GPU plugin using an OpenCL ICD provider |
| `python3` | Build and package the Python API |
| `verbose` | Enable verbose build output |

## Standalone layer integration

Prepare a Wrynose/OpenEmbedded workspace and add the required layers:

```sh
bitbake-layers add-layer /path/to/meta-openembedded/meta-oe
bitbake-layers add-layer /path/to/meta-openembedded/meta-python
bitbake-layers add-layer /path/to/meta-openvino
```

The declared layer dependencies are:

```text
core openembedded-layer meta-python
```

The Papillon x86-64 build additionally uses `meta-intel` and
`meta-clang-revival`. `meta-intel` supplies the Intel graphics runtime and
firmware packages used in the target image; `meta-clang-revival` satisfies the
compiler requirements of the Intel GPU/OpenCL stack on Wrynose.

Confirm the resulting layer configuration with:

```sh
bitbake-layers show-layers
```

## Build configuration

Add OpenVINO to an image in `local.conf` or the image recipe:

```bitbake
IMAGE_INSTALL:append = " openvino-inference-engine"
```

Enable the Intel GPU plugin:

```bitbake
PACKAGECONFIG:append:pn-openvino-inference-engine = " opencl"
```

The build must also provide an OpenCL ICD. For the Intel x86-64 runtime used by
Papillon Edge, the image includes:

```bitbake
IMAGE_INSTALL:append = " \
    opencl-icd-loader \
    intel-compute-runtime \
    level-zero-loader \
    clinfo \
    kernel-module-i915 \
    linux-firmware-i915 \
"
```

Enable the Python API when needed:

```bitbake
PACKAGECONFIG:append:pn-openvino-inference-engine = " python3"
IMAGE_INSTALL:append = " openvino-inference-engine-python3"
```

Development files and samples can be installed explicitly:

```bitbake
IMAGE_INSTALL:append = " \
    openvino-inference-engine-dev \
    openvino-inference-engine-samples \
"
```

Then build the consuming image, for example:

```sh
bitbake core-image-minimal
```

Verify the generated packages on the build host with:

```sh
oe-pkgdata-util list-pkgs | grep openvino
```

## Intel GPU runtime validation

On a physical Intel target, first confirm that the Direct Rendering
Infrastructure devices exist and that the OpenCL implementation is visible:

```sh
ls -l /dev/dri
clinfo -l
```

Typical Intel systems expose render nodes such as `/dev/dri/renderD128`. If
`clinfo -l` reports no platforms, check the i915 driver, firmware, Intel Compute
Runtime packages, and permissions on the render device before investigating
OpenVINO itself.

QEMU does not normally expose the host Intel integrated GPU to the guest. CPU
inference is therefore expected in the QEMU image. Containers can use the host
GPU when `/dev/dri` is passed through, for example:

```sh
docker run --rm -it --device=/dev/dri:/dev/dri IMAGE clinfo -l
```

The `papillon-edge-poky` Makefile provides equivalent
`container-run-gpu` and `container-check-gpu` targets.

## Wrynose compatibility changes

Compared with the upstream Walnascar recipe, this branch:

- declares `wrynose` in `LAYERSERIES_COMPAT_openvino`;
- uses `${BP}`-relative destinations for OpenVINO's nested source repositories;
- carries the GCC 15 build compatibility patch set;
- sets a compatible minimum CMake policy version;
- enables and packages the ONNX frontend with cross-emulated protobuf
  generation;
- carries Intel Iris Xe FP16 kernel compatibility fixes for the Wrynose Intel
  graphics compiler stack;
- disables the JavaScript bindings for this embedded build; and
- removes an obsolete GoogleTest patch that is not applicable to this source layout.

These changes are part of the tested Papillon Edge build and should be preserved
when updating the OpenVINO recipe.

## Layer development

Commit reusable OpenVINO recipe changes in this repository first, then update
the submodule revision in `papillon-edge-poky`:

```sh
cd layers/meta-openvino
git switch wrynose
git add <files>
git commit
git push origin wrynose

cd ../..
git add layers/meta-openvino
git commit -m "Update meta-openvino revision"
```

The parent repository records the exact tested revision of this layer.
