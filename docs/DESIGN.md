# Design Document

**Name:** Elkan Wong


---

## Simple Shell

### Data Structures

Added a local line buffer to run_shell of size 128 to track what's written on the line. Buffer position is tracked using the sizet count variable

### Algorithms

- run_shell reads a character with input_getc() until the enter key is detected (\r or \n)
- once the enter key is detected, store \0 (end of line character) to the buffer
- then, the command is passed through three conditions to check: whoami (prints my username), exit (returns to main, stops the thread), "invalid command" otherwise

### Synchronization

No synchronization since input_getc handles this for us. When no key is waiting in the input buffer, the thread is blocked. Only when a key arrives is the thread woken up

### Design Justification


- Used a fixed size buffer to track the command since we only need this in run_shell. It's lightweight, and being local, is enough for the simple shell purpose.
- I ignored characters from buffer when full because we don't need to remember commands that long. The longest valid command is 'whoami'. Anything longer than that is invalid, so there's no point in using malloc to increase the buffer (which would also increase complexity)
- Return to main on 'exit', which already handles shutdown

---

## Alarm Clock

### Data Structures

Added in thread.h:
- wake_tick: stores the tick value which the thread should wake up. Uses the global Tick to calculate this
- sleep_sema: each thread has a sleep_sema that tells them when to sleep/wakeup
- tag so that we can store threads in sleep_list

Added in timer.c:
- sleep_list: list of threads that are asleep
- wake_tick_less: used to compare two threads wakeup tick. Return true if thread a wakeup is less than b

### Algorithms

timer_sleep now calculates the wake_tick (global tick + sleep time) with ticks + timer_ticks () and also inserts the thread to sleep_list in order using list_insert_ordered. One note is that list_insert_ordered is able to sort by wakeup time using wake_tick_less, which acts as a rule card of sorts for list_insert_ordered

timer_interrupt first advances tick counter before checking any condition so that threads on that tick are woken up. Then, while the sleep_list isn't empty, continously check each threads wakeup time. If wakeup time is within the global tick, it is woken up by calling the thread's semaphore up(). If wakeup time is greater than the global tick, the thread should be woken up in the future and we break. Because the sleep_list is sorted, we only need to check up until the first future wakeup thread since all following threads have greater wake up times. Pop the thread that was woken up from sleep_list

### Synchronization

- Each thread has its own semaphore, initialized to 0, to signal sleep/wakeup. sleep_list is used by timer_sleep and timer_interrupt
- Didn't use mutex for timer_sleep because we can't sleep while thread holds a lock due to interrupts (interrupts need to be unlocked, but threads could be interrupted while holding the lock). So we just disable interrupts so that threads aren't interrupted halfway through their task

### Design Justification

Three major design choices:

1. Checking wakeup by checking the global tick that wakeup should be, not by tracking a counter. This reduces overhead, since we don't have to update for each tick. We just have to compute the tick we are supposed to wake up in, which can be determined by adding global tick + sleep tick.
2. Using an ordered list of sleeping threads, ordered by wakeup time. The alternative would be using an unordered list, which would add a lot of overhead since every thread in the list needs to be checked to determine all the threads that should be woken up. Using an ordered lists allows us to determine all valid threads that can be woken up without searching the whole list. We just need to determine the first known thread that has a future wakeup, and we instantly know that all subsequent threads cannot be woken up
3. Using a semaphore to block the thread, preventing busy waiting/checking. Semaphore is initialized to 0, so when a thread calls sema_down (in timer_sleep) the thread goes to sleep, and only wakes up with timer_interrupt. Didn't use a lock because we want to remember if a thread wakes up too early. Also, because of timer interrupts, we cannot lock the thread in case a thread that holds the lock is interrupted mid-task. This would lead to a deadlock since the interrupt needs to be unlocked to check A, but A is paused and holds the lock
