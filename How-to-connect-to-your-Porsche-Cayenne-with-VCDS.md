## Requirements:
* Porsche Cayenne 955 or 957(E1 9PA) - Years 2002 - 2010
* VCDS Software and Hex V2 USB to OBD2 interface (Can be purchased from https://www.ross-tech.com/)
* soldered heatshrink
* Electrical tape or heatshrink
* Heat gun or lighter
* Wire cutters and strippers
* OBD2 extension cable (https://www.amazon.com.au/Duttek-Extension-16-pin-Scanners-Equipment/dp/B0CGHDVNKV/ref=sr_1_5?dib=eyJ2IjoiMSJ9.P6956awEueuvq6YlfEAP7_38MiRUaTSX_u3L0rYbPbjkqdrNlkhEUCiJAht3RiHu9TblNugHy_hJzMMNNQhctbDUEj5Y2qun-hhbHbuAOc7OP0yLOt7R03JabwK1e3k0VTlmCfWF3tLzFS-Gk-VG9_YzIne9TawOsRh5uHFpICD1CGz3u2GSeSTJ7h6P3FrEAvenT_lQEVPvIeJQhuU8J9nhw1l2NaxhZSj2gPqwdqN2C9_Q1ZihFKs43r6KUpPYbrTuyDY8-1pvUbcC53W9eIszQrM9R81hswbKT6St9xg.5gYTuwPXi1SnjsS4G60WaFLLXc1WVez-QKE3Or_kAJI&dib_tag=se&keywords=obd2%2Bextension%2Bcable&qid=1712866336&sr=8-5&th=1)

## Making a VCDS adapter for your car
The Cayenne is based on the same platform as the VW Tourareg and Audi Q7. Essentially all of the modules within the car are VW group parts and talk the same language. The problem is the Cayenne OBD2 port is wired up differently to talk to Porsche's own diagnostic tooling. 

The best way to get VCDS working is by purchasing an inexpensive OBD2 extension cable, cutting it open and bridging the data pins. 
With the extension I chose, it was easier to cut the entire extension in half and rejoin all wires. 

The wires that need to be bridged together are pins 3, 7 and 15.
This diagram below shows the ordering of pins in an OBD2 connector. You can validate this with a multimeter in continuity mode. 

![image](https://github.com/RichardODonoghue/porsche_cayenne_955_VCDS/assets/1446236/e5b79c40-d486-4be6-bc09-42286caccca0)

Once you have rejoined the wires and have bridged pins 3,7 and 15 I recommend testing with a multimeter to ensure you have joined the correct pins. 

![image](https://github.com/RichardODonoghue/porsche_cayenne_955_VCDS/assets/1446236/30766cf6-5dd1-4de6-af5c-c26c5f7679c5)

After this, plug the extension into the HEX V2 interface and the other end into the car's OBD2 port. 

You should now be able to start up VCDS and scan modules on the car. 
![image](https://github.com/RichardODonoghue/porsche_cayenne_955_VCDS/assets/1446236/3c72a437-8768-4085-9962-052d337acd0a)

// TODO: Get autoscan working