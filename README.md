# INVERSE-OF-A-MATRIX
## Aim:
To write a python program to find the inverse of a matrix
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
### Step1 : Start the program and import the NumPy library.
### Step 2:Define the given 3×3 matrix using numpy.array().
### Step 3:Find the inverse of the matrix using numpy.linalg.inv().
### Step 4:Display the inverse matrix and stop the program.

## Program:
```
#Program to find the inverse of a matrix.
#Developed by: AISHWARYA R
#RegisterNumber:212225040013
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
a=np.array([[6,2,3],[3,1,1],[10,3,4]])
b=np.linalg.inv(a)
print(b)
```

## Output:
<img width="1337" height="261" alt="image" src="https://github.com/user-attachments/assets/c5192a79-1e87-4efa-8eaf-35556e7d7c9f" />

## Result:
Thus the inverse of given matrix is successfully solved using python program

