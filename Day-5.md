Objectives:

* Troubleshoot why the prototype circuit was not functioning.
* Test alternative hardware options to ensure the system runs reliably.
* Begin planning the layout for a more permanent build on a Zero PCB.

What we did:

* Faced difficulties identifying the root cause of the malfunctioning circuit. Possible issues included the I2C chip, the Xiao board lacking sufficient processing power or something else.
* Switched from the Xiao board to an ESP32 Devkit board. After making several adjustments and additions to the code, the circuit finally began working successfully.
* Retested with the Xiao board using the updated code, but the issue persisted.
* Decided to compromise on how compact it is, and continue with the ESP32 Devkit for this prototype despite its larger size, as it offered reliable performance.
* Began sketching and planning the layout for soldering components onto a Zero PCB for a more stable version of the circuit.

Notes:

* The Xiao board’s compact form factor would have been ideal, but its limitations (or compatibility issues) prevented stable operation.
* The ESP32 Devkit provided more power and flexibility, but increased the overall size of the prototype.
* Careful planning of the Zero PCB layout will be essential to avoid wiring errors during soldering.

Next Steps:

* Finalize the Zero PCB layout and begin soldering components.
* Optimize the code further to ensure stable communication between components.
* Explore future ways to miniaturize the design while keeping performance reliable.
* Finish the CAD model and begin 3D printing the casing