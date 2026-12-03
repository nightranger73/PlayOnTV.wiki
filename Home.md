## Main Page
PlayOnTV manages your gamepad by automatically switching between native control within the launcher and mouse/keyboard emulation—via AntiMicroX—whenever you launch Progressive Web Apps (PWAs) or external programs. This allows you to control streaming sites and desktop software that lack native controller support, all from the comfort of your couch.

### Management within the launcher

- Native navigation: In PlayOnTV’s main grid-based menu, the gamepad is detected directly by the application (using XInput on Windows or joystick/evdev drivers on Linux). You can use the analog sticks and the D-pad to browse through categories and app tiles without the need for any intermediary software.
- Integrated virtual keyboard: When you need to enter login credentials, passwords, or web addresses, the launcher provides an on-screen keyboard designed for "10-foot UI" (viewing from a distance), which can be operated entirely using your gamepad buttons.

### Launching and controlling PWAs (Web Apps)

- Full-screen Kiosk mode: Web applications (such as Netflix, YouTube, or Prime Video) open in a dedicated browser window in kiosk mode, free from address bars or window borders. You can choose between using shared or isolated browser profiles for each individual app.
- Automatic AntiMicroX activation: Since web browsers and streaming sites do not respond to gamepad inputs, PlayOnTV automatically launches AntiMicroX in the background the moment you open a PWA.
- Mouse emulation and shortcuts: While using a web app, the controller’s analog sticks move the mouse cursor, and the buttons simulate mouse clicks or multimedia commands (such as play, pause, or toggling full-screen mode). External Apps and Session Termination
- Focus Switching: When you open a native application (such as Kodi, Steam, or a video game), PlayOnTV moves to the background to free up resources and hand direct control over to the external application. If the external app does not provide native gamepad support, you can still assign an emulation profile to it.
- Returning to the Launcher: Upon closing a PWA or an external program, PlayOnTV terminates any active instance of AntiMicroX and automatically brings its own interface back to the foreground, restoring native gamepad navigation.