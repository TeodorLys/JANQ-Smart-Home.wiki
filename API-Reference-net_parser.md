# SETUP
## register_local_listener(String name, String default_state = "NULL")
Pushes a listeners name and default state into a buffer for later UDP message. use [change_local_listener](https://github.com/TeodorLys/JANQ-Smart-Home/wiki/API-Reference-net_parser#change_local_listenerstring-name-string-state-voidustring-int) to send a change request to the server(or to any device really)

````C++  
  void setup() {
     parser.add_parameter("Servo");
     net.set_request_form(parser.get_formatted_request_form());
     net.connect();
     parser.register_local_listener("current_servo_state", "0");
  }
````

## add_parameter(String p, int v = 0)
Pushes a user parameter to the buffer(SEE: [set_default_parameter](https://github.com/TeodorLys/JANQ-Smart-Home/wiki/API-Reference-net_parser#set_default_parameterstring-name-int-v) for library defined parameters). These will be added to the[ request form](https://github.com/TeodorLys/JANQ-Smart-Home/wiki/API-Reference-net_parser#get_formatted_request_form) 
````C++  
  void setup() {
     parser.add_parameter("Servo");
     net.set_request_form(parser.get_formatted_request_form());
     net.connect();
  }
````

## set_default_parameter(String name, int v)
This function is the same as [add_parameter](https://github.com/TeodorLys/JANQ-Smart-Home/wiki/API-Reference-net_parser/_edit#add_parameterstring-p-int-v--0), with the difference that this will not be added to the[ request form](https://github.com/TeodorLys/JANQ-Smart-Home/wiki/API-Reference-net_parser#get_formatted_request_form) 

````C++  
  void setup() {
     parser.set_default_parameter("ovreS", 0);
     parser.add_parameter("Servo");
     net.set_request_form(parser.get_formatted_request_form());
     net.connect();
  }
````

# LOOP

## clear_buffer


## parse_header(String header, void(*u)(String, int) = nullptr)


## get_parameter(String name)


## get_parameter_array(String name)


## get_formatted_request_form


## set_assigned_name(String name)


## get_assigned_name


## get_string_parameter(String name)


## get_parameter_exists(String name)


## change_local_listener(String name, String state, void(*u)(String, int))
Changes the preregistered listener to the given state, if `u` is `nullptr`
the function will just return or if the listener wasnt found in the buffer, the function will return.

````C++  
  void loop() {
     if(net.new_client_connected()){
       parser.parse_header(net.get_header());
       if(parser.get_parameter("Servo") > 0){
          change_local_listener("current_servo_state", String(parser.get_parameter("Servo")));
       }
    }
 }
````