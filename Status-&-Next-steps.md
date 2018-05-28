# Status

I am currently working on a Proof of Concept. I have developed prototypes for most components. The first goal is get the full stack up and running with a couple of demo project (gardening watering, lights and alarm).
The initialisation is working now. All CCU components are communicating correctly and the DCU can connect through the CCU-RU to the system. All queues are set up, and the shared memory gets filled from values stored in the database. Also, the DCU - MCU communication is up and running.
I am missing the MCU discoverer, and all the front end (including the CCU Rest Engine to provide the APIs for the front end).


# Next steps

* Code hardening (and clean up)
* Integrate new devices and its commands
* Build the web interface
* Create a plugin and front end for a complex device
* Port the full system to ARM platform (eliminating the PostgreSQL database)
* Deploy a cloud-based solution
* Create a VM and a raspberry image
* Build the MCU discoverer
* Build the manufacturer and device specific repository
* Grafana integration
