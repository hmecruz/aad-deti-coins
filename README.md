# DETI Coins Miner

A fast MD5 search in C, sped up with SIMD instructions, OpenMP, a TCP client/server mode and CUDA.

![C](https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=white)
![OpenMP](https://img.shields.io/badge/OpenMP-parallel-2C5BB4)
![AVX2](https://img.shields.io/badge/SIMD-AVX%20%7C%20AVX2-0071C5?logo=intel&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-GPU-76B900?logo=nvidia&logoColor=white)

## About

A DETI coin is a 52-byte text whose MD5 hash matches a required pattern. Finding one means hashing huge numbers of
candidate texts, so the goal is raw speed. This miner was written for the High Performance Computer Architectures
course at the University of Aveiro (Arquiteturas de Alto Desempenho, 2024/25), starting from the course's MD5 code
and reference search.

## Features

- SIMD searches with AVX and AVX2, computing several MD5 hashes at once.
- Multi-threaded versions with OpenMP.
- A TCP client/server mode that splits the work between processes.
- A CUDA search for NVIDIA GPUs.
- A search for coins that contain a chosen text.
- Every coin found is appended to `deti_coins_vault.txt`.

## How it works

```mermaid
flowchart LR
    S[Server] -- random prefix --> C1[Client 1]
    S -- random prefix --> C2[Client 2]
    C1 -- coins found --> S
    C2 -- coins found --> S
```

In client/server mode, the server accepts up to 5 clients at once and 10 over its lifetime. It gives each client a
random prefix and counts the coins they send back. Each client mines from its prefix with AVX and OpenMP. The server
stops when the last client leaves.

## Getting started

### Prerequisites

- A C compiler with AVX2 and OpenMP support (`cc`, usually gcc)
- For the GPU mode: the CUDA toolkit

### Build

```bash
make -B deti_coins_intel    # -B rebuilds: a prebuilt binary is tracked in the repository
```

The CUDA build targets compute capability 7.5 (`CUDA_ARCH = sm_75` in the makefile). Change it for other GPUs.

```bash
make md5_cuda_kernel.cubin deti_coins_cuda_kernel_search.cubin deti_coins_intel_cuda
```

## Usage

```bash
./deti_coins_intel -s<mode> [seconds] [n_random_words] [n_threads]
```

| Mode | Search |
|---|---|
| `-s0` | scalar CPU search (the course reference) |
| `-s1` | AVX |
| `-s2` | AVX with OpenMP (8 threads by default, or `n_threads`) |
| `-s3` | AVX2 |
| `-s4` | AVX2 with OpenMP |
| `-s6 <port>` | server |
| `-s7 <seconds> <port>` | client |
| `-sa [seconds] [text]` | coins that contain a chosen text (default `DEFAULT`) |
| `-s9` | CUDA, in the `deti_coins_intel_cuda` build only |

Client and server example:

```bash
./deti_coins_intel -s6 5000          # server on port 5000
./deti_coins_intel -s7 1800 5000     # client: mine for 1800 s against port 5000 on 127.0.0.1
```

## Tests

```bash
./deti_coins_intel -t     # scalar MD5 against md5sum, then each compiled SIMD version against the scalar one
./test_vault.bash         # re-hashes every coin in the vault
```

## Known limitations

- The AVX-512 code (`-s5`) is never compiled: `md5_cpu_avx512.h` checks `__AVX512__`, which GCC doesn't define.
- There is no ARM NEON search, so `-s8` isn't available.
- The client always connects to `127.0.0.1`.

The assignment is `AAD_A1.pdf`.
