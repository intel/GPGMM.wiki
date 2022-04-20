GPGMM has built-in support for Chromium based builds which enables custom integrations for Chromium based GPU APIs.

![Capture](https://user-images.githubusercontent.com/15808629/164122971-a3c6c70c-f1e9-40a6-80c4-51f60bcc7335.PNG)

Example trace of mixed 3D/ML work

## WebGPU/Dawn
```sh
> cd src\third_party\dawn
> curl https://raw.githubusercontent.com/intel/GPGMM/main/patches/gpgmm_dawn.diff | git apply --ignore-space-change --ignore-whitespace
> git clone https://github.com/intel/gpgmm third_party\gpgmm
```

## WebNN
TBD.

Then build Chromium per usual.