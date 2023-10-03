I need to capture control and image data. After that I need to train up my model on that captured data.

Presently we have a data capture where we have a VehicleControl message and an Image which is stored to the sqlite database.

When we read the data reader each message is loaded into memory. An open question is how much. A further question is whether the function of opening a file should sit in a node or as library used in a node.

The training occurs in the trainer node.

Changes in the model are then written to ?

Options:

1. Training Node starts. Reads in file to a data structure. And trains it. And writes model to a file.
2. Training Node starts along with Reader Node. This would involve sending messages from the reader node to the trainer node. The results are put in a writer node.
