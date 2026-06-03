# sageattention-wheel

Pre-built [SageAttention](https://github.com/thu-ml/SageAttention) wheels for
Linux x86_64. Built because the upstream project ships source only, and
compiling from source against CUDA 12.8 with `sm_89;sm_120` takes ~15 minutes
on a fast builder — too long for some CI/build-time budgets.

## Releases

Each release tag pins a specific upstream SHA, CUDA toolkit version, and the
`TORCH_CUDA_ARCH_LIST` used at build time. See release notes for details.

## Install

```bash
pip install https://github.com/thekie/sageattention-wheel/releases/download/<tag>/<wheel-filename>
```

## Notes

- Hopper (sm_9.0) is intentionally omitted — sage's Hopper-specific kernels
  use `wgmma` instructions that the compiler refuses to emit when the same
  global flag list also targets sm_12.0a.
- Built with `--no-build-isolation` against PyTorch 2.10+cu128 on Python 3.12.
