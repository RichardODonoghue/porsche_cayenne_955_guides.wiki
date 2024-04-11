# Requirements
* A 955 or 957 E1 PYA Porsche Cayenne
* A copy of VCDS and a Hex V2 Interface
* A modified OBD2 extension cable (see https://github.com/RichardODonoghue/porsche_cayenne_955_guides/wiki/How-to-connect-to-your-Porsche-Cayenne-with-VCDS)

# Procedure
1. Open up VCDS and connect your Hex V2 interface and extension cable to the car's OBD2 port
2. Insert the key and turn to ignition (do not turn on the car). 
2. Click on **Select Control Module**
3. Click on **17 - Instruments**
4. Click on **10 - Adaption**
5. Open the following channels and set the following values. (To apply changes you will need to click **Test** followed by **Save**)
   *  Channel 40 -> 0
   * Channel 41 -> 0
   * Channel 43 -> 100
   * Channel 44 -> 365
6. Remove the key and then reinsert. 

The service warning should now be reset.
