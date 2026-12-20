# Warden 1.3.0-beta.10

## Acting at the right time
- Every automatic action passes one check first: pause, mode, build guard, protected names, then limits on how much at once.
- A running build holds back only its own worktree; other worktrees' build output can still be cleared.
- When the disk fills fast (1 GB a minute, or the line reached within 15 minutes), Warden goes straight to the biggest safe piles. A step that freed nothing moves on to the next.
- Disk looks stop at once when memory or heat is under strain, unless the disk is short.

## Deleting safely
- Clearing never deletes a file a program has open, never enters another disk, and won't follow a link that is new, not yours, or leads outside your folders. Caches you moved to another drive are still cleared; anything skipped is named in the daily note.
- Before stopping or pausing a program, Warden reads it again and leaves it alone if its id now belongs to a newer program, another user or macOS.
- A merged worktree holding only uncommitted code or docs is saved first (a git ref and a patch), then removed. Restore a Saved Worktree in the menu brings it back. Each project can have its own timing (Settings → Disk → Projects).
- iPhone support files for several phones on the same iOS share one copy on disk instead of being deleted. Copies used in the last 7 days are never deleted.

## Undo and trust
- Every action is written to a small local ledger. Removed iPhone support files go to Warden's quarantine first: Put Back from Quarantine in the menu.
- New automatic rules watch first for a week and say in the daily note what they would have done. Rules you asked for act at once.
- `warden record` shows what Warden did on its own this month, how much was undone and what it freed.

## Staying up
- If Warden stalls while memory pressure is critical, a small emergency loop stops idle AI servers (only when freeze relief may stop them), biggest first, at most 3.
- The commands folder is now yours only.
- Calm, Balanced and Aggressive modes; one quiet note a day instead of tidy-up alerts; far fewer disk writes.

## Beta
This is a beta. Turn off Get beta versions in Settings to go back to regular releases when the next one comes out.
