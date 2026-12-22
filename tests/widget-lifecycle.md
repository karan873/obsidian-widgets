# Widget timer regression checks

Verify clock cleanup with the clock formatting fix from #66 applied. Countdown cleanup can be tested independently.

Use a test vault with the plugin enabled. Open Developer Tools and record a
Performance trace while running each check. Follow timer callbacks to the
plugin bundle to distinguish them from Obsidian's own timers.

1. Open a note in Reading view with the two blocks below. Both widgets should
   update. Remove the clock block and switch back to Reading view. Only the
   countdown should keep updating.
2. Wait for the completion message. The countdown timer should stop firing
   while the message remains visible.
3. Restore the blocks and close the note before the countdown ends. Neither
   timer should keep firing.
4. Open a clock in the sidebar. Edit and save it twice, then close and reopen
   the view. Check for one active clock timer while open, none after closing,
   and no duplicate React root warnings.

```widgets
type: clock
```

```widgets
type: countdown
date: +15s
```
