<div align="center">
    <h1>Button C++ library</h1>
    <h2>Developed by Marc Bresson</h2>
    <p align="center">
        <a href="https://linkedin.com/in/marc--bresson"><img src="https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555"/></a>
    </p>
</div>

This library provides an object to handle physical buttons for embedded systems.

See [Arduino's documentation](https://docs.arduino.cc/built-in-examples/digital/Button) on how to wire a button.

![Wire a button](ressources/circuit%20button.png)

# General functions

## update

```cpp
void update();
```
Compute the current state of the button. It is required to update a button state before any other function for them to work properly.

## reset

```cpp
void reset();
```
Reset the timers, the counters and the states of a button.

# Single events functions

![Single events detailed schema](ressources/single%20events.png)

## isPressed

```cpp
bool isPressed();
```
Returns true if the button is being pressed.

## isReleased

```cpp
bool isReleased();
```
Returns true if the button is not being pressed.

## onChange

```cpp
bool onChange();
```
Returns true if the button's state just changed.

## onPress

```cpp
bool onPress();
```
Returns true if the button has just been pressed.

## onRelease

```cpp
bool onRelease();
```
Returns true if the button has just been released.

## onClick

```cpp
bool onClick(unsigned long timeout, unsigned long delay);
```
Returns true if a click has just been registered. A click is a combination of a press then a release in a certain amount of time. A delay can be set for the event triggering to discriminate between a doubleClick and a single click (see [the Youtube video viewer example](#youtube-video-viewer-examplesyoutube_video_playercpp)).

default timeout: 500ms.
default delay: 0ms.

## isHeld

```cpp
bool isHeld(unsigned long timeout);
```
Returns true while the button is held for at least `timeout`.

default timeout: 700ms.

## getPressDuration

```cpp
unsigned long getPressDuration();
```
Returns how long the button was pressed, in ms.

# Double events functions

![Double events detailed schema](ressources/Double%20events.png)

## onDoublePress

```cpp
bool onDoublePress(unsigned long timeout);
```
Returns true if the button has just been double pressed. See [Consecutive actions computation](#consecutive-actions-computation).

default timeout: 500ms.

## onDoubleRelease

```cpp
bool onDoubleRelease(unsigned long timeout);
```
Returns true if the button has just been double released. See [Consecutive actions computation](#consecutive-actions-computation).

default timeout: 500ms.

## onDoubleClick

```cpp
bool onDoubleClick(unsigned long timeout);
```
Returns true if the button has just been double clicked. See [Consecutive actions computation](#consecutive-actions-computation).

default timeout: 500ms.

# Multiple events functions

![Nth consecutive events detailed schema](ressources/Nth%20consecutive%20actions%20event.png)

## onNthConsecutivePress

```cpp
bool onNthConsecutivePress(uint8_t N, unsigned long timeout);
```
Returns true if the button has just been pressed N time in a row. Each press must be separated by at most `timeout`. See [Consecutive actions computation](#consecutive-actions-computation).

default timeout: 500ms.

## onNthConsecutiveRelease

```cpp
bool onNthConsecutiveRelease(uint8_t N, unsigned long timeout);
```
Returns true if the button has just been released N time in a row. Each release must be separated by at most `timeout`. See [Consecutive actions computation](#consecutive-actions-computation).

default timeout: 500ms.

## onNthConsecutiveClick

```cpp
bool onNthConsecutiveClick(uint8_t N, unsigned long timeout, unsigned long delay);
```
See [Consecutive actions computation](#consecutive-actions-computation).

Returns true if the button has just been clicked N time in a row. Each click must be separated by at most `timeout`. A delay can be set for the event triggering to discriminate between a doubleClick and a single click (see [the Youtube video viewer example](#youtube-video-viewer-examplesyoutube_video_playercpp)).

default timeout: 500ms.
default delay: 0ms.

## getNumberConsecutivePresses

```cpp
uint8_t computeNumberOfConsecutivePresses(unsigned long timeout);
```
Returns the consecutive number of times the button has been pressed. See [Consecutive actions computation](#consecutive-actions-computation).

default timeout: 500ms.

## getNumberConsecutiveReleases

```cpp
uint8_t computeNumberOfConsecutiveReleases(unsigned long timeout);
```
Returns the consecutive number of times the button has been released. See [Consecutive actions computation](#consecutive-actions-computation).

default timeout: 500ms.

## getNumberConsecutiveClicks

```cpp
uint8_t computeNumberOfConsecutiveClicks(unsigned long timeout);
```
Returns the consecutive number of times the button has been clicked. See [Consecutive actions computation](#consecutive-actions-computation).

default timeout: 500ms.

# Note

## Consecutive actions computation

To avoid stress during the button state update, the consecutive actions are computed separetly whether its fore presses, clicks or releases. If you want to use consecutive actions, you must make the call in your loop.
