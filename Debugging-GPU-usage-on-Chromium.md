GPGMM has built-in support for Chromium based builds which enables custom integrations for Chromium based GPU APIs.

![Capture](https://user-images.githubusercontent.com/15808629/164122971-a3c6c70c-f1e9-40a6-80c4-51f60bcc7335.PNG)

Example trace of mixed 3D/ML work

# Build

Configure args.gn (optional)
```
# Required when is_debug = false
gpgmm_force_tracing = true
```

```sh
> cd src\third_party\<project>
> curl https://raw.githubusercontent.com/intel/GPGMM/main/.github/workflows/.patches/<project>.diff | git apply --ignore-space-change --ignore-whitespace
> git clone https://github.com/intel/gpgmm third_party\gpgmm
```

To record URL through GPGMM:
```sh
chrome --no-sandbox <url>
```
