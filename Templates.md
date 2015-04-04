#Introduction
Despite the fact that this addon is inclined towards the logic brick system, it can be extended using network templates, where Python is required. Provided by default is the ability to run logic from a method without defining a controller to call such a method. 

![Screen of template layout](TEMP_main.PNG)

#Mixins And Inheritance
Network templates can be used as mixins and inherited from as Python classes, as long as they can be resolved in by the python MRO. 

The final class is built and inspected for parameters within the GUI (see template attributes)

#Example template
```python
from game_system.signals import *
from game_system.entities import *
from network.replicable import Replicable
from mathutils import *

class Movable(Actor):
    
    def move(self):
        """Callable method (using message subject "CALL_move" on a network object with the Movable class template)"""
        # Update world position of object
        self.transform.world_position += Vector((0, 0.1, 0))

        # Read value of game property
        prop_value = self.bge_interface.get_property("prop")
        
    @LogicUpdateSignal.on_global
    def on_update(self, delta_time):
        print(delta_time)
```