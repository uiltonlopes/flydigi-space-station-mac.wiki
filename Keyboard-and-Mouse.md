# Keyboard and Mouse

The app can turn controller input into keyboard and mouse events, the way Space Station does on Windows — here it is the app itself doing it, so it works while the app is running (window closed is fine).

## Before you start

1. **Settings → Keyboard & mouse → Allow…** and enable Space Station in macOS *Privacy & Security → Accessibility*. Without it nothing is posted.
2. Switch the controller to **DInput** (Mode row on the device card). Buttons marked as keyboard are hidden by the controller in XInput mode; sticks mapped to the mouse work in both.

## Buttons

Button tab → pick a button → **Special** → choose *Keyboard key* (click the field and press the key), *Left click*, *Right click*, *Mouse wheel up* or *down*. Apply the profile. The controller stops sending that button to games and the app produces the key instead.

## Sticks

Joystick tab → **Mapping**: *Keyboard* (4 or 8 directions, dead zone, W A S D by default — click a key to change it) or *Mouse* (dead zone, X and Y sensitivity).

## Gyro

Gyro tab → **Mapping to: Mouse**, choose the activation key (or *Always on*), set X/Y sensitivity, **apply the profile**. The controller only streams the sensor while the profile has the gyro enabled; the line under the sliders shows what the app is receiving.

Mappings are stored on this Mac per controller and per profile slot.
