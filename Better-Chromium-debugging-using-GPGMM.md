GPGMM has built-in support for Chromium based builds which enables custom integrations for Chromium based GPU APIs.

## WebGPU/Dawn
```sh
> cd src\third_party\dawn
> curl https://raw.githubusercontent.com/intel/GPGMM/main/patches/gpgmm_dawn.diff | git apply --ignore-space-change --ignore-whitespace
> git clone https://github.com/intel/gpgmm third_party\gpgmm
```

## WebNN
TBD.

Then build Chromium per usual.