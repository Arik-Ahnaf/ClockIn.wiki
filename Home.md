# Using ClockIn

ClockIn lets you run multiple countdowns and keep them visible in small floating windows while you work. Each timer runs independently, and your timer durations are saved automatically.

## Create and start a timer

1. Open ClockIn.
2. Click the **Add timer** button at the bottom of the main window, choose **Settings → New timer**, or press **Ctrl+N**.
3. Enter the **Hour**, **Minute**, and **Second** values in the **Set the parameters** window.
4. Click **Set timer** to save the timer, or **Cancel** to discard it.
5. Click the timer card’s **play** button to start the countdown and open its floating window.

Durations can range from **00:00:01** to **99:59:59**. Repeat these steps to create more timers.

## Use floating timers

Drag a floating timer by its text or background to move it anywhere on your screen. You can minimize the main ClockIn window and continue using the floating timers.

Click the floating timer’s surface to show or hide its controls:

- **Pause** pauses the countdown and preserves the remaining time.
- **Play** resumes a paused timer or starts a new countdown after it finishes.
- **Delete** stops and removes the timer from ClockIn.

The controls also appear while dragging and collapse automatically after a short period without interaction.

Right-click a floating timer for **Pause** or **Start / resume**, **Reset**, **Hide floating timer**, and **Delete timer**.

## Change or reset a timer

To change a duration, click the time on its card in the main window, or right-click the card and choose **Edit timer**. Enter the new duration and click **Set timer**.

Saving a new duration stops the current countdown and returns the timer to its new starting time. Click **play** when you want to start it again.

To reuse the existing duration, right-click the card and choose **Reset timer**, or right-click its floating window and choose **Reset**. Resetting stops the countdown and restores the full configured duration without starting it.

## Hide or remove a timer

**Hiding** a floating timer leaves its countdown running. Right-click it and choose **Hide floating timer**, or press **Escape** when its controls are already collapsed. Click its card’s **play** button in the main window to show it again. That button also resumes a paused timer or restarts a finished one.

**Removing** a timer stops it and deletes its saved entry. You can:

- Click **Edit timers** at the bottom of the main window, then click a timer’s removal control. Click the edit button again to finish editing.
- Right-click a timer card and choose **Remove timer**.
- Use the floating timer’s **Delete** button, right-click menu, or **Delete** keyboard shortcut.

## Settings

Open **Settings** at the top of the main window.

| Option | What it does |
| --- | --- |
| **New timer** | Opens the timer creation window. |
| **Pause all timers** | Pauses every running countdown. Resume timers individually when ready. |
| **Reset all timers** | Stops every countdown and restores each timer’s configured duration. |
| **Hide floating timers** | Hides all floating windows while running countdowns continue. |
| **Transparent Background** | Makes floating timer backgrounds partially transparent when checked, or opaque when unchecked. This preference is saved between launches. |
| **Timers stay on top** | Keeps floating timers above other applications when checked. Uncheck it to allow other windows to cover them. It starts checked each time ClockIn launches. |
| **Quit** | Closes ClockIn and stops all countdowns. |

The background and stay-on-top options update existing floating timers immediately and also apply to timers opened afterward. A checkmark means the option is enabled.

## When a timer finishes

The countdown reaches zero and ClockIn plays the operating system’s alarm sound once, including when the floating timer is hidden. Sound volume and muting follow your system settings.

Click **play** to run the timer again with the same duration.

## Keyboard shortcuts

| Shortcut | Where | Action |
| --- | --- | --- |
| **Ctrl+N** | Main window | Create a timer. |
| **Space** | Active floating timer | Pause, resume, or start the timer. |
| **Delete** | Active floating timer | Stop and remove the timer. |
| **Escape** | Active floating timer | Collapse its controls; if already collapsed, hide the window. |
| **Escape** | Timer creation or editing window | Cancel changes. |

## Saved timers and closing ClockIn

Timer additions, duration changes, and deletions are saved automatically. When you reopen ClockIn, your saved timers appear at their full configured durations, ready to start.

Countdown progress and floating-window positions are not restored. Closing the main window or choosing **Settings → Quit** exits the app and stops all countdowns. Minimize the main window if you want timers to keep running.

## Help

Click **Help** in the main window for a quick reminder of the controls. To report a problem or suggest a feature, visit the [ClockIn issue tracker](https://github.com/Arik-Ahnaf/ClockIn/issues).
Welcome to the ClockIn wiki!
