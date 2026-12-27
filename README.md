Hi, I’m Christian. I started out writing software for ovens. Today I lead work on AI-assisted development for embedded teams at BSH Hausgeräte.

## Would the test catch a bug?

In the [RISC-V architectural tests](https://github.com/riscv/riscv-arch-test/pull/3334), 138 compare-and-swap cases passed on the Sail simulator without swapping a single value.

I fixed the test generator, then deliberately used the wrong source register in each case, one at a time. The old tests missed all 138 errors. The new tests caught every one.

## More upstream work

- [curl](https://github.com/curl/curl/commit/81280b3fb32d35fdd8f4fa64da6bcb7b76a58e0d) — Fixed a bug where resuming one download could silently skip bytes in the next.
- [Zephyr](https://github.com/zephyrproject-rtos/zephyr/pull/127519) — Fixed an ADC driver that overwrote earlier readings when retrying a sample.
- [LLVM / Clang](https://github.com/llvm/llvm-project/pull/249403) — Corrected how C++ `noexcept` handles two RISC-V load and store builtins.
- [RISC-V ISA manual](https://github.com/riscv/riscv-isa-manual/pull/3564) — Clarified how `JALR` forms a jump target with `LUI` or `AUIPC`.

## Support

If my open-source work is useful to you, [sponsor me on GitHub](https://github.com/sponsors/saggl). Your support funds more upstream fixes, tests and formal verification research.
