# What is TwinCAT OPC UA Server?

This is a server to take the place of the Beckhoff OPC-UA server and fix some of the issues it has.

## Problems
- Enumerations can't be set to be represented by their underlying type (e.g. INT).  This causes issues for some OPC-UA Clients, like Process Simulate, which incorrectly handle enumerations.
- Recompiling of the PLC is required to add new OPC-UA available variables.  You will need to either recompile the PLC with the correct attributes applied to the variable or set the OPC-UA server to serve all variables in the PLC.
- You can not write a function block or structures with pointers directly because it will mess up the pointers.

## Solution

This project will:

- Expose the PLC variables with the same attributes the Beckhoff server uses, but add the ability to add and remove served variables via a UI (including variables not marked for serving).  These changes will be saved to a file, overriding the settings inside the PLC.
- Have a global, and per variable override, for enumerations being represented by their underlying type.
- Use an ADS interface which automatically handles writing structures and function blocks with pointers, without messing up the pointers.
- Support the existing OPC attributes from the Beckhoff OPC-UA server
