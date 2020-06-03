### UDP Slave Packet(Port 4123)
A packet to a server(UDP) can look something like this:

`00:00:00:00:00;192.168.0.0;100;Curtain;0;Curtain moved down, 16 rotations`

The request have to include a few pieces of information for the parser to accept it.
Mac address, sender IP, status code, sender name, auth(Host/Slave), message

### UDP Host Packet(Port 4133)
Looks alot like the Slave packet only difference are the "1" after the Name
which indicate if the sender are a host(1) or slave(0).
The message in this case are a request to the server. The server have a record of all names and corresponding request form

`00:00:00:00:00;192.168.0.0;100;Teodor;1;Curtain{1, 16}`

### Device Request Form
`192.168.0.1/actionpage.php?Servo=$&Speed$&`

This is what the server saves and uses for future requests

### Request Parser
The parser only looks for predefined variables from the initialize function, any nondefined variables will be disgarded.

_**STRING and INT:**_ There are no check whether the variable type are int or string. if the request are `/actionpage.php?Servo=420` you can get it as a INT(420) or a STRING("420").

_**ARRAY:**_ You can send a array to a device if you format it correctly. _For now_ you can only pass integer arrays, formatted with an "A" as the identifier and a "+" as a seperator ex. `A1+2+3+4+5A`