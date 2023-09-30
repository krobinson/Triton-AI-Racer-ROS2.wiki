I need to capture control and image data. After that I need to train up my model on that captured data.

Presently we have a data capture where we have a VehicleControl message and an Image which is stored to the sqlite database.

When we read the data reader each message is loaded into memory. An open question is how much. A further question is whether the function of opening a file should sit in a node or as library used in a node.

The training occurs
