

I like the idea of the `hwaccel` param to `av.open` to allow for some magic, e.g.:

```
av.open(..., hwaccel=True or 'auto')  # automatically set up what it can.
av.open(..., hwaccel='CUDA')  # use cuda with default options
av.open(..., hwaccel='/dev/gpu0')  # use whatever device type with the given device
av.open(..., hwaccel=dict(device_type='CUDA', device='/dev/gpu0', ...))  # more options
av.open(..., hwaccel=('CUDA', '/dev/gpu0'))  # shortcut for type and driver
```

There are a few options (look in `vendor/ffmpeg-4.2//libavutil/hwcontext_*.c`):
- `vaapi`: `connection_type`, `kernel_driver`, and `driver`;
- `qsv`: `child_device` (and maybe forwards `kernel_driver` and `driver` to `vaapi`??);
- `d3d11va`: `debug`.


## TODO
- [x] `av.hwdevice.HWDeviceType` enum
- [x] `av.codec.hwconfig.HWConfig`
- [x] `av.codec.Codec.hardware_configs` tuple of `HWConfig`
- [x] Determine that there are even options to bother passing.
- [ ] What is `AVHWAccel` and can we use it?
- [ ] Design the `av.open` interface.
- [ ] Implement it.
