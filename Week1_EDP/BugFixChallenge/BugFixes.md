# Bug Fix Documentation

## Bug 1: Blocking the EDT

- **Symptom:** UI freezes when button clicked.
- **Cause:** Long operation runs on EDT.
- **Fix:** Run operation in background thread, update UI on EDT.
- **Code Change:** Replaced the blocking Thread.sleep() operation with a background thread and used SwingUtilities.invokeLater() to update the label safely.

## Bug 2: Missing Listener

- **Symptom:** Button click does nothing.
- **Cause:** No ActionListener registered.
- **Fix:** Added ActionListener to increment button.
- **Code Change:** Added an ActionListener that increases the counter and updates the count label whenever the button is clicked.

## Bug 3: Wrong Thread

- **Symptom:** Erratic behavior, potential crashes.
- **Cause:** GUI updated from background thread.
- **Fix:** Used SwingUtilities.invokeLater() for GUI updates.
- **Code Change:** Changed the clock update so that the background thread sends the label update to the Event Dispatch Thread using SwingUtilities.invokeLater().

## Bug 4: Memory Leak

- **Symptom:** Memory usage grows over time.
- **Cause:** References kept in list after removal from UI.
- **Fix:** Clear the list when removing buttons.
- **Code Change:** Added createdButtons.clear() to remove references to buttons from the list when all buttons are removed from the panel.