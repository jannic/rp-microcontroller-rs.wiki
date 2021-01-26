# TODO (roughly in order of importance)

- [x] check if built firmware actually works
- [ ] update startup code with rp2040 specific functions:
  - [ ] point VTOR to vector table in flash (instead of the one stored in ROM)
  - [ ] or even better: copy vector table to RAM, for guaranteed low-latency access
  - [ ] handle second core in reset code
- [x] build uf2 firmware package, probably using [uf2conv](https://github.com/sajattack/uf2conv-rs)
- [ ] check if integration with cortex-m-rt is correct (eg. just providing a different link.x script)
- [ ] wrap peripherals with safe abstractions from [embedded-hal](https://crates.io/crates/embedded-hal)
- [ ] if possible, provide compatibility with [probe-rs](https://probe.rs/)
- [ ] provide easy access to the programmable input/output blocks (PIO)
- [ ] document how the second core can be used safely
  - [cortex_m::interrupt::Mutex](https://docs.rs/cortex-m/0.7.0/cortex_m/interrupt/struct.Mutex.html) is not sufficient on multi-core systems
  - RTIC seems to have [experimental multi-core support](https://rtic.rs/0.5/book/en/homogeneous.html)
- [ ] maybe use the optimized functions provided in ROM?
  - [ ] also, the hardware integer divider, <https://github.com/raspberrypi/pico-sdk/blob/master/src/rp2_common/hardware_divider/include/hardware/divider.h>. Would need replacing intrinsics like __aeabi_idiv
- [ ] replace [stage-2 boot loader from SDK](https://github.com/raspberrypi/pico-sdk/tree/master/src/rp2_common/boot_stage2) with a version written in rust
- [ ] add [picotool compatible binary information](https://github.com/raspberrypi/picotool#binary-information)