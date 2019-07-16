Assign vs retain
Core data migration
Urlsessionmanager
AFNetworking vs ALamofire
AppId vs bundleId
TeamId
How Reference store inside a memory?
Can you inherit structure?
UIButton hierarchy
APNS steps
ABI stability
Whats new in swift5
Interface in swift used or not? If not whats in place of them is used?
If I don’t want to send data through delegates method than what is use of protocols apart from that?
How shared extension is used
When a json Is parsed and stored in array how much retain count increases. ANS:- Number of objects in json array

Google maps current version in use
Google maps method
—————————
Struct A {                |
var  n: String?	       |
}			       | **Incorrect as struct can’t be of let type i.e.  let obj = A() should be var type**
let obj = A()	       |
obj.n = “ABC”	       |
—————————|
Class B {
var n: String?
}
let obj = B()
obj.n = “ABC”

**It is correct as class can be of let type i.e.  let obj = B() beacon class holds reference but struct holds value**