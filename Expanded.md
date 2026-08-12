import numpy as np
arr=np.array([10,20,30,40])
expanded=np.expand_dims(arr,axis=1)
print("Original Array:",arr)
print("Shape:",arr.shape)
print("\nExpanded Array:",expanded)
print("Shape:",expanded.shape)
