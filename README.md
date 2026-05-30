# FHEAdvisor ResNet20 AESPA Demo

This standalone example mirrors the NPZ-backed `examples/resnet20_aespa`
implementation from FHEAdvisor. It runs encrypted CIFAR-10 ResNet20 inference
with the packed AESPA weights and preprocessed dataset included in this
directory.

## Layout

```text
fheadvisor_example/
  __init__.py
  main.py                  # CLI, FHEAdvisor context setup, dataset loop, reporting
  model.py                 # encrypted ResNet20 AESPA graph
  ops.py                   # encrypted convolution, pointwise conv, AESPA ops
  layout.py                # packing and slot-layout helpers
  data/cifar10/test_batch.npz
  resnet20_aespa_weights.npz
requirements.txt
```

## Setup

Download the FHEAdvisor wheel from the shared Google Drive folder:

```text
https://drive.google.com/drive/folders/1ePX9nafIIoYYTZMqlBjIOXH24l9Nrgeu
```

Choose the wheel that matches your Python version and CUDA runtime. For
example, a Python 3.12 Linux wheel uses `cp312-cp312` in the filename.

Create the local wheel directory:

```bash
mkdir -p dist
```

Place exactly one downloaded FHEAdvisor wheel in:

```text
fheadvisor_example/dist/
```

Then create and use the local virtual environment:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt dist/fheadvisor-*.whl
```

## Run

From the parent directory of this package:

```bash
python -m fheadvisor_example.main --total 1
```

The Python entrypoint defaults to `FHEADVISOR_BOOTSTRAP_STRATEGY=normal_giant`,
`FHEADVISOR_WEIGHT_CACHE_MODE=mix_of_middle_plain`,
`FHEADVISOR_WEIGHT_PLAIN_CACHE_POLICY=small_first`, and sets
`FHEADVISOR_WEIGHT_PLAIN_CACHE_GB` to the selected CUDA GPU's total memory minus
22 GiB when the variable is not already set.

Run more CIFAR-10 test images:

```bash
python -m fheadvisor_example.main --total 5
```

The Python entrypoint always performs one fixed warmup iteration before the
measured loop. `--total` only controls the number of measured iterations.

The default device is CUDA. To run on CPU:

```bash
python -m fheadvisor_example.main --device cpu
```

## Data And Weights

The default input data and packed weights live inside this directory:

```text
fheadvisor_example/data/cifar10/test_batch.npz
fheadvisor_example/resnet20_aespa_weights.npz
```

The dataset NPZ stores a single `samples` object array of `(image, label)` tuples.

Override the preprocessed CIFAR-10 dataset with:

```bash
FHEADVISOR_RESNET20_AESPA_DATASET=/path/to/test_batch.npz \
python -m fheadvisor_example.main
```

Override the weight artifact with:

```bash
FHEADVISOR_RESNET20_AESPA_WEIGHTS=/path/to/resnet20_aespa_weights.npz \
python -m fheadvisor_example.main
```

## Configuration

Useful environment variables:

```text
FHEADVISOR_TOTAL                       default number of images when no script arg is passed
FHEADVISOR_DEVICE                      FHEAdvisor device, usually cpu or cuda
FHEADVISOR_RESNET20_AESPA_DATASET      exact preprocessed CIFAR-10 NPZ path
FHEADVISOR_RESNET20_AESPA_WEIGHTS      exact resnet20_aespa_weights.npz path
FHEADVISOR_DNUM                        CKKS decomposition number, default 3
FHEADVISOR_DCRT_BITS                   CKKS dcrt bits, default 59
FHEADVISOR_FIRST_MOD                   CKKS first modulus bits, default 60
FHEADVISOR_INPUT_LEVEL                 encrypted input level, default 13
FHEADVISOR_POST_BOOTSTRAP_LEVELS       post-bootstrap circuit depth, default 11
FHEADVISOR_BOOTSTRAP_STRATEGY          double_hoist, normal_giant, or normal_bsgs; default normal_giant
FHEADVISOR_BOOTSTRAP_MODE              classic, modraise_first, slots_first, or stc_first
FHEADVISOR_SECRET_KEY_DIST             SPARSE_TERNARY or UNIFORM_TERNARY
FHEADVISOR_WEIGHT_CACHE_MODE           none, middle, plain, both, mix_of_middle_plain; default mix_of_middle_plain
FHEADVISOR_WEIGHT_PLAIN_CACHE_GB       optional plain cache limit in GiB; CUDA default is selected GPU memory minus 22 GiB
FHEADVISOR_WEIGHT_PLAIN_CACHE_POLICY   first_fit or small_first; default small_first
```
