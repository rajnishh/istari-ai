# Warden 1.3.0-beta.9

## Disk
- Build guard: while a build tool (Xcode, Gradle, Flutter, Swift, pnpm, bundlers) worked in the last 15 minutes, Warden leaves build files alone unless free space is under the floor. The log says "Leaving build files alone" once per build.
- Gradle's cache waits while a Gradle daemon worked in the last minute.
- Over the floor, build output that grew lately and iPhone support files used in the last 6 hours stay.
- Clearing starts once free space is 2 GB under the line, so hovering just under it doesn't clear all night.
- Disk alerts say what the line is made of: "under 35 GB (the 15 GB you keep free + 20 GB of room for swap)".

## Pause
- A pause written to Warden's pause file from outside the app counts within seconds, not only after the helper restarts.

## Beta
This is a beta. Turn off Get beta versions in Settings to go back to regular releases when the next one comes out.
