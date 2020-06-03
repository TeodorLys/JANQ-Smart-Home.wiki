# SETUP
## initialize(int param_count, const char* c, ...)
Pass all the variables you want to use in this device. In this function we load from EEPROM, passes the parser all of the given variables and connect to a network, loaded or predefined SEE: set_wifi_credentials

This function always need to be called at the end of the setup function!

````C++  
 void setup() {
    net_api api;
    api.initialize(3, "Red", "Green", "Blue");
 }
````

##  set_wifi_credentials(String _ssid, String, _pass, bool _force = false)
Set a predefined network to use. If this is called and `_force `is TRUE the code will halt until a connection is reached with the entered network. Otherwise, FALSE, the written code will continue, the connection will be tried every 10sec

````C++  
 void setup() {
    net_api api;
    api.set_wifi_credentials("rhettmc", "frydaddy1976");
 }
````

## set_connect_function(void(*func)())
Pass a function to this and this will be called continously when connecting to a network. The connect loop has a built in 250ms delay between each try. So the function below, will be called every 250ms

````C++  
 void setup() {
    net_api api;
    pinMode(0, OUTPUT);
    api.set_connect_function([]{
       static bool b = true;
       if(b) 
          digitalWrite(0, 1);
       else
          digitalWrite(0, 0);
       b = !b;
    })
 }
````
## set_device_name(String _name)
assigns the internal name for the device. This name is what a server can use to easily send a request without knowing the IP address(like MDNS... future feature)

````C++  
 void setup() {
    net_api api;
    api.set_device_name("testing_device");
 }
````

# LOOP
## got_request()
Handle all requests from devices and serves up a page/response to sender. 

### Returns
boolean: true if a request was received

````C++  
 void loop() {
    if(api.got_request()){
       /*...DO STUFF..*/
    }
 }
````

## parameter(String name, *RETURN TYPE*)
Returns given parameters parsed from the _got_request_ call.
This has a few different return types: GET_STRING, GET_INT, GET_EXISTANCE and...

_**GET_ARRAY:**_
This one needs alittle more! SEE: [Protocol Reference](https://github.com/TeodorLys/JANQ-Smart-Home/wiki/Protocol-Reference)

````C++  
 void loop() {
    if(api.got_request()){
       int age = 0;
       String name = ""
       std::vector<int> fictive_friend_ages;
       if(api.parameter("Age", GET_EXISTANCE)){
          r = api.parameter("Red", GET_INT);
       }  // You get the point...
       name = api.parameter("Name", GET_STRING);
       fictive_friend_ages = api.parameter("Fake_Friends", GET_ARRAY);
    }
 }
````

## push_message_to_server(String s, int status = 200) 
Sends out a packet to a global ip address (255.255.255.255).
Use set_server_ip to change this! 
SEE [status_codes.h](https://github.com/TeodorLys/JANQ-Smart-Home/blob/master/src_wifi_devices/Status_codes.h) for status code meaning

````C++  
 void loop() {
    if(api.got_request()){
       api.push_message_to_server("HA! look a request! what inconceivable fun!");
    }
 }
````