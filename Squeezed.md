import numpy as np
arr=np.array([[10,20,30,40]])
print("Original Array:",arr)
print("Shape:",arr.shape)
squeezed=np.squeeze(arr)
print("squeezed array:",squeezed)
print("Shape:",squeezed.shape)
