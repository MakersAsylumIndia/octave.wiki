# **Solution Overview**

Our project is a music-to-haptics system designed to transform songs into immersive vibration feedback. The setup uses an ESP32-C3 microcontroller to read audio files stored on an SD card and process them in real time. By running Fast Fourier Transform (FFT), the system analyzes different frequency bands of the music and separates bass, mids, and treble.

Each frequency band is mapped to a dedicated vibration motor, driven by SmartElex DRV2605L haptic drivers. These drivers provide precise control using built-in vibration effect libraries, ensuring rich and varied tactile responses rather than simple buzzing. The ESP32 communicates with the drivers over I²C, while a compact LiPo battery with charging and boost circuitry powers the entire design, making it portable.

This solution enables music to be experienced not only through sound but also through touch, creating a multi-sensory experience where rhythms and beats are physically felt in real time.