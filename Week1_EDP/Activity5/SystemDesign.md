# EVENT-DRIVEN SYSTEM DESIGN

## System Name: Smart Home Controller

## Part 1: Event Sources

1. Lights Toggle Button - Generates events when the user turns lights ON or OFF.
2. Security Toggle Button - Generates events when the security system is armed or disarmed.
3. Door Sensor Button - Generates an event when the user simulates opening the door.
4. User Interface - Generates events through user interactions with the controls.
5. System Status Display - Reflects changes in the current system state.

---

## Part 2: Events

| Event Name | Source | Description |
|---|---|---|
| Lights Turned ON/OFF | Lights Toggle Button | User changes the lighting state. |
| Security Armed | Security Toggle Button | User activates the security system. |
| Security Disarmed | Security Toggle Button | User deactivates the security system. |
| Door Opened | Door Sensor Button | User simulates opening the door. |
| Intruder Detected | Door Sensor Button | Door opens while security is armed. |

---

## Part 3: Event Handlers

| Event | Handler Action |
|---|---|
| Lights Turned ON/OFF | Updates the lighting status and records the event. |
| Security Armed | Activates security and updates the status display. |
| Security Disarmed | Deactivates security and updates the status display. |
| Door Opened | Records the door event and displays the door status. |
| Intruder Detected | Activates an alarm message and changes the window background to red. |

---

## Part 4: Event Flow Diagram

User Action  
↓  
Event Source (Button)  
↓  
Event Object  
↓  
Event Queue  
↓  
Event Dispatch Thread (EDT)  
↓  
Event Handler (ActionListener)  
↓  
System State Updated  
↓  
GUI Displays the Result

---

## Part 5: Potential Issues

1. **Blocked Event Dispatch Thread:** Long operations may freeze the interface. This can be prevented by running lengthy tasks in background threads.
2. **Missing Event Listeners:** Buttons may fail to respond when listeners are not registered. This can be prevented by attaching the correct ActionListener to each button.
3. **Incorrect System State:** The displayed status may not match the actual state of the system. This can be prevented by updating the interface whenever a control changes.

## Conclusion

The Smart Home Controller demonstrates how event-driven programming can be used to control different devices through user interactions. It uses event sources, listeners and handlers to respond to actions and update the system interface.