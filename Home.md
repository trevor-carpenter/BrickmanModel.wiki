# Welcome to the BrickmanModel wiki!

##  Usage
After downloading the matlab source place the top level directory and sub-directories onto the matlab path. The folder BrickmanModelDrivers contains a script BrickmanModelDriver.m. The script contains the standard set up of the model as given in (1). To run the model type 
`BrickmanModelDriver`
at the matlab command line.
Running BrickmanModelDriver will create a struct in the workspace brickmanModel - type 
`help BrickmanModelHelper`
at the matlab command line for more details.

BrickmanModelDriver is currently set to use ode45 to obtain particle positions. This can be altered by removing the comments for the desired method and commenting the **two** lines for ode45. For example to use the Euler method:

```Matlab
%%solution method (uncomment PAIRS as required)

%%Euler method
method='EULER';
options = [];

%%fixed Runge-Kutta 4
%method='RK4'; 
%options = [];

%%adaptive Runge-Kutta 4
%method='ODE45'; 
%options = odeset('RelTol',1e-4,'AbsTol',[1e-4 1e-4]);
```
The functions used in the calculations are in the BrickmanModelFunctions directory.

## References
(1) Manual of recommended practices for modelling physical – biological interactions during fish early life. pg 9-16 ICES COOPERATIVE RESEARCH REPORT N0.295