# CS501 Applied Midterm - Q2

## ViewModel + Unidirectional Data Flow

This project refactors a counter screen so that state is managed by a `ViewModel` instead of directly inside the composable.

## Features

Counter state is stored in `CounterViewModel`
The composable reads state from the ViewModel
Button presses call a ViewModel function
The UI recomposes automatically when the state changes

## Components

`CounterViewModel`
`CounterScreen`

## Technologies Used

Kotlin
Jetpack Compose
Android ViewModel
Unidirectional Data Flow

## How It Works

`CounterViewModel` stores the counter value
`CounterScreen` displays the current count
Pressing **Increment** calls `increment()` in the ViewModel
When the state changes, Compose recomposes the UI automatically

## How to Run

1. Open the project in Android Studio
2. Run the app on an emulator or Android device
3. Tap the **Increment** button to update the counter

## Author

Wenhao Wang
