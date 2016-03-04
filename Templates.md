#Introduction
Despite the fact that this addon is inclined towards the logic brick system, it can be extended using a network template, where Python is required. 

![Screen of template layout](TEMP_main.PNG)

#Mixins And Inheritance
Network templates can be used as mixins and inherited from as Python classes, as long as they can be resolved in by the python MRO. 

The final class is built and inspected for parameters within the GUI (see template attributes)

#Example template
```python
from actors import SCAActor
from game_system.coordinates import Vector

class Movable(SCAActor):

    def __init__(self, scene, unique_id, id_is_explicit=False):
        super().__init__(scene, unique_id, id_is_explicit)

        scene.messenger.subscribe("tick", self.on_tick)
        
    def move(self):
        """Callable method (using message subject "#move" on a network object with the Movable class template)"""
        # Update world position of object
        self.transform.world_position += Vector((0, 0.1, 0))
        
    def on_tick(self):
        # Read value of game property
        prop_value = self.get_property("prop")

        print("Tick!", prop_value)
```