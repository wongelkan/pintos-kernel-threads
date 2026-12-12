# pintos-kernel-threads

Kernel-level threading work on [Pintos](https://web.stanford.edu/class/cs140/projects/pintos/pintos.html), a small x86 teaching operating system written in C. I added two features to the kernel:

- **Non-busy-waiting alarm clock.** I reimplemented `timer_sleep()` so sleeping threads block instead of spinning on `thread_yield()`.
- **Interactive kernel shell.** A small shell runs when the kernel boots with no command-line actions.

The full design write-up is in [`docs/DESIGN.md`](docs/DESIGN.md).

## Alarm clock

Originally, `timer_sleep()` looped and yielded the CPU until enough ticks had passed, so sleeping threads kept getting scheduled for nothing.

My version:

- Each thread stores the absolute tick at which it should wake (`wake_tick`), a per-thread semaphore initialized to 0 (`sleep_sema`), and a list element.
- `timer_sleep()` computes `wake_tick`, inserts the thread into a global `sleep_list` **sorted by wake time** (with interrupts disabled), then calls `sema_down()` to block.
- The timer interrupt handler advances the tick count, then pops threads from the front of `sleep_list` and calls `sema_up()` on each one whose `wake_tick` has arrived. Because the list is sorted, it stops at the first thread that isn't due, so each tick costs O(number woken) instead of a scan of every sleeper.
- I used interrupt disabling rather than a lock to protect `sleep_list`, because the interrupt handler can't block on a lock held by the thread it interrupted.

Changes: `src/devices/timer.c`, `src/threads/thread.h`, `src/threads/thread.c`.

## Shell

`run_shell()` in `src/threads/init.c` reads keystrokes with `input_getc()` into a fixed-size line buffer, echoes printable characters, and on Enter handles `whoami`, `exit` (returns to `main`, which shuts down), or prints `Invalid command`.

## Build and run

You need the Pintos toolchain (an i386 cross-compiler or `gcc -m32`, plus QEMU or Bochs).

```sh
cd src/threads
make
# run the alarm-clock tests
make check
# boot into the shell
cd build && pintos --qemu --
```

## Credits

Pintos was created by Ben Pfaff at Stanford University and is redistributed under its license (`src/LICENSE`). Everything outside the files listed above is the original Pintos code.
