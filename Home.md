# TODO (roughly in order of importance)

- check if built firmware actually works
- build uf2 firmware package, probably using [uf2conv](https://github.com/sajattack/uf2conv-rs)
- check if integration with cortex-m-rt is correct (eg. just providing a different link.x script)
- wrap peripherals with safe abstractions from [embedded-hal](https://crates.io/crates/embedded-hal)
- if possible, provide compatibility with [probe-rs](https://probe.rs/)
- provide easy access to the programmable input/output blocks (PIO)
- replace [stage-2 boot loader from SDK](https://github.com/raspberrypi/pico-sdk/tree/master/src/rp2_common/boot_stage2) with a version written in rust