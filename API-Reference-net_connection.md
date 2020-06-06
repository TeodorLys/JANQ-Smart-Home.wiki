# SETUP
## set_request_form(String req)
The response page that the ESP produces contains a reference to the request form needed for the device. The form contains all of the variables, ex. `/actionpage.php?Servo=$&`

````C++  
 void setup() {
    parser.add_parameter("Servo");
    net.set_request_form(parser.get_formatted_request_form());
    net.connect();
 }
````

## connect(String __ssid = "", String __pass = "", void(func*)() = nullptr)
This function does, in order, configure wifi settings, loads credentials from EEPROM memory, tries to connect to wifi and if unsuccessful it will start an AP. The function parameters does NOT need to be used. __ssid and __pass will override the credentials loaded from EEPROM, and directly connect to that WiFi. The func* variable is a function pointer for connect loop SEE: [net_api-set_connect_function](https://github.com/TeodorLys/JANQ-Smart-Home/wiki/API-Reference---net_api#set_connect_functionvoidfunc)

````C++  
 void setup() {
    pinMode(0, OUTPUT);
    parser.add_parameter("Servo");
    net.set_request_form(parser.get_formatted_request_form());
    net.connect();
    //OR
    //net.connect("rhettmc", "frydaddy1976", []{
    //   static bool b = true;
    //   if(b) 
    //      digitalWrite(0, 1);
    //   else
    //      digitalWrite(0, 0);
    //   b = !b;
    //})
 }
````

## set_server_ip(String ip)
The server ip are by default a global ip, `255.255.255.255`, but for security reasons you might not want to send a response or message to all devices in a network. so you can change it to the server ip, hence the name...

````C++  
 void setup() {
    parser.add_parameter("Servo");
    net.set_request_form(parser.get_formatted_request_form());
    net.set_server_ip("192.168.0.199");
    net.connect();
 }
````

## set_caller_type(String type)
By default an ESP are a `SLAVE(0)` device, but with this function you can change it to a `HOST("1")`. This feature are for your own server or parser to check this. This library does not have a check for this

````C++  
 void setup() {
    parser.add_parameter("Servo");
    net.set_request_form(parser.get_formatted_request_form());
    net.set_caller_type("1");
    net.connect();
 }
````

## set_normal_name(String _n) // TODO: Change the name!
Just sets the name of the device and saves it in the EEPROM
````C++  
 void setup() {
    parser.add_parameter("Servo");
    net.set_request_form(parser.get_formatted_request_form());
    net.set_normal_name("sweet_ass_name");
    net.connect();
 }
````

## disable_static
By default the library saves the IP address from the last wifi connection, and sets a static IP if the device restarts.
But this function disables that, and will go back to DHCP.

````C++  
 void setup() {
    parser.add_parameter("Servo");
    net.set_request_form(parser.get_formatted_request_form());
    net.disable_static();
    net.connect();
 }
````
 
## enable_mdns
By default MDNS are disabled. MDNS uses the saved name from EEPROM, if no name are saved `UNASSIGNED` will be the name.

````C++  
 void setup() {
    parser.add_parameter("Servo");
    net.set_request_form(parser.get_formatted_request_form());
    net.enable_mdns();
    net.connect();
 }
````

# LOOP

## get_packet
This function returns a reference to the current UDP packet SEE: TODO: add struct references

````C++  
 void setup() {
    parser.add_parameter("Servo");
    net.set_request_form(parser.get_formatted_request_form());
    net.get_packet()._server_ip; // DEF: "255.255.255.255"
    net.connect();
 }
````

## new_client_connected
When a request comes in to the device this function will parse the request and push the message to a header variable.
which gets parsed by `parser.parse_header(net.get_header())`(parser(todo add refernce)).

````C++ 
 void loop() {
    if(net.new_client_connected()){
       parser.parse_header(net.get_header());
       if(parser.get_parameter("Servo") > 0){
          net.send_status_to_server("DID A THING -> " + String(parser.get_parameter("Servo")));
       }
    }
 }
````
## send_status_to_server(String message, int status = 200)
Pushes a message out to the UDP port. [status_codes.h](https://github.com/TeodorLys/JANQ-Smart-Home/blob/master/src_wifi_devices/Status_codes.h)

````C++ 
 void loop() {
    if(net.new_client_connected()){
       parser.parse_header(net.get_header());
       if(parser.get_parameter("Servo") > 0){
          net.send_status_to_server("I HAVE FAILED YOU! -> " + String(parser.get_parameter("Servo")), STATUS_FAILED);
       }
    }
 }
````
