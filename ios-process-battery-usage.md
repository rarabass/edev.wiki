App process is divided into 3 main categories: on-die, on-chip, and off-chip.

On-Die : Process that runs within Processor

On-Chip : Process that runs in Chip, especially RAM

Off-Chip : Process that runs using other hardware, such as Bluetooth, Modem, Storage, etc

Battery Consumption : On-Die < On-Chip < Off-Chip

For NSTimer, it will run in On-Die & On-Chip, that will spend rather small amount of battery. Depends on what is running in each timer loop, battery usage varies.

welcome to discuss.
