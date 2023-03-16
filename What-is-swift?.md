# swift
**S**NU **w**idget **i**ntegration **f**ramework for PyQ**t**

A framework for integration of PyQt widgets where they can communicate with each other.  
This project is mainly developed for trapped ion experiment controller GUI in SNU QuIQCL.

`swift` provides a dashboard-like main window, in which variety of `Frame`s reside.  
A `Frame` is in fact a special `QWidget` which obeys the interface of `swift`, and it will be wrapped by a `QDockWidget`.

## Features
- Independent development of each `Frame`, which is a sub-window application resides in the framework
- Communication channel between `Frame`s
- Thread-safety


## Structure chart
### Overall structure
<img width="80%" alt="image" src="https://user-images.githubusercontent.com/76851886/219574551-2f798863-ea48-4857-8db6-15840a0505e5.png">

### App structure
<img width="50%" alt="image" src="https://user-images.githubusercontent.com/76851886/220836255-055aab3f-d65c-4809-9024-34fb2122a933.png">

A `Frame` simply means a window of PyQt that we see.

In fact, an engine which makes a `Frame` works is an `App`.
An `App` can 
- show/hide `Frame`s, which the `App` manages
- set a slot for each signal of `Frame`
- receive a signal which the `Frame` emits
- emit a signal to `Frame` or a global signal to `swift`
- communicate `backend` APIs

A `swift` recognizes only `App`, not `Frame` or `backend`. Thus, every order for `Frame` is implemented in `App`.

A `backend` is a set of APIs for handling UI-independent operations, such as controlling hardwards, polling something, and connecting DB.
