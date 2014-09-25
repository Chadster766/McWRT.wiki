# DRAFT

There are occasions when a prebuilt McWRT Image does not meet your particular needs, but you do not want to download the source and compile. The OpenWRT Image Generator provides a good middle ground between ease of setup and flexibility.

Reasons for using Image Generator are:
* Learning.
* Testing.
* Embedding packages directly into the SquashFS to reduce space requirements on the target device.
* Building minimal images. for example without the web interface.

At this stage in McWrt development, the Image Generator is particularly useful for reflashing your device back to a known working image and configuration after a round of testing.

## Download

TODO

## Generate Image

```
make image PROFILE=XXX PACKAGES="pkg1 pkg2 pkg3 -pkg4 -pkg5 -pkg6" FILES=files/
```

### Profile

### Packages

### Files

### Sample Usage