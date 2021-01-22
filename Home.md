# TODO (roughly in order of importance)

- include (stage-2 boot loader)[https://github.com/raspberrypi/pico-sdk/tree/master/src/rp2_common/boot_stage2]
- fix memory.x
- build uf2 firmware package, probably using (uf2conv)[https://github.com/sajattack/uf2conv-rs]
- wrap peripherals with safe abstractions from (embedded-hal)[https://crates.io/crates/embedded-hal]
- if possible, provide compatibility with (probe-rs)[https://probe.rs/]
- provide easy access to the programmable input/output blocks (PIO)  