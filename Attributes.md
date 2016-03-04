#Introduction
GameObject properties can be replicated from server to client using network attributes. Any game property which is enabled for replication using this method cannot be replicated using rpc calls (to avoid unwanted feedback loops).
Only primitive Python types can be replicated using this panel. If the value type of a property is modified from Python, then this may cause replication errors, and will not be considered good practice.


#Interface
![Interface](ATTR_main.PNG)
* The "speaker" icon indicates whether a property is enabled for replication.
* The "back" icon indicates whether a property may replicate to its owner.
* The "..." icon indicates whether a property may replicate after its initial replication.
* ~~The "i" icon indicates whether a property should send a "NOTIFY" message when the client receives an update for this property (if it is replicated).~~ **REMOVED**