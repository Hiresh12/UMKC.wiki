source code : https://github.com/Hiresh12/UMKC/tree/master/CSEE5590%20-%20AI%20Cyber%20Security/ICP6/Source

# Federated Learning:
Federated Learning is a method in deep learning where we will train a model on data, which is not accessible to us.

## PySyft:
PySyft is a tool which enables us to used deep learning on remote machine

## Code to install PySyft:

![](https://github.com/Hiresh12/UMKC/blob/master/CSEE5590%20-%20AI%20Cyber%20Security/ICP6/Documents/1.png)

## Initiating Tensor:

![](https://github.com/Hiresh12/UMKC/blob/master/CSEE5590%20-%20AI%20Cyber%20Security/ICP6/Documents/2.png)

## Arithmetic operation on tensor:

![](https://github.com/Hiresh12/UMKC/blob/master/CSEE5590%20-%20AI%20Cyber%20Security/ICP6/Documents/3.png)

## Importing Syft and creating instance of a tensor with syft

![](https://github.com/Hiresh12/UMKC/blob/master/CSEE5590%20-%20AI%20Cyber%20Security/ICP6/Documents/4.png)

## Creating a remote machine called bob

![](https://github.com/Hiresh12/UMKC/blob/master/CSEE5590%20-%20AI%20Cyber%20Security/ICP6/Documents/5.png)

## Sending data to the remote machine bob

![](https://github.com/Hiresh12/UMKC/blob/master/CSEE5590%20-%20AI%20Cyber%20Security/ICP6/Documents/6.png)

Code to get location of pointer created by syft, location of the pointer, owner of the tensor x 

![](https://github.com/Hiresh12/UMKC/blob/master/CSEE5590%20-%20AI%20Cyber%20Security/ICP6/Documents/7.png)

Code to get the data from the remote machine bob

![](https://github.com/Hiresh12/UMKC/blob/master/CSEE5590%20-%20AI%20Cyber%20Security/ICP6/Documents/8.png)

Creating another remote machine alice

![](https://github.com/Hiresh12/UMKC/blob/master/CSEE5590%20-%20AI%20Cyber%20Security/ICP6/Documents/9.png)

Sending tensor to multiple remote machine and creating multi-pointers

![](https://github.com/Hiresh12/UMKC/blob/master/CSEE5590%20-%20AI%20Cyber%20Security/ICP6/Documents/10.png)

Code to get data from the machines and doing addition on the results.

![](https://github.com/Hiresh12/UMKC/blob/master/CSEE5590%20-%20AI%20Cyber%20Security/ICP6/Documents/11.png)

## Arithmetic operation in remote machine 

Sending tensor data to bob and creating two pointers x and y

![](https://github.com/Hiresh12/UMKC/blob/master/CSEE5590%20-%20AI%20Cyber%20Security/ICP6/Documents/12.png)

Adding both the tensors 
![](https://github.com/Hiresh12/UMKC/blob/master/CSEE5590%20-%20AI%20Cyber%20Security/ICP6/Documents/13.png)
Creating simple linear model on remote machine,
For that first we need to send the inputs, weights and outputs to the remote machine

![](https://github.com/Hiresh12/UMKC/blob/master/CSEE5590%20-%20AI%20Cyber%20Security/ICP6/Documents/14.png)

Now we have data in remote machine ‘bob’

Now we need to train a linear model on the remote machine, by calculating the matrix multiplication of inputs  and weights and calculating the mean squared loss (Y-y)^2.

Backtrack and update weights with a learning rate of 0.2

![](https://github.com/Hiresh12/UMKC/blob/master/CSEE5590%20-%20AI%20Cyber%20Security/ICP6/Documents/15.png)

## Output:

![](https://github.com/Hiresh12/UMKC/blob/master/CSEE5590%20-%20AI%20Cyber%20Security/ICP6/Documents/16.png)
