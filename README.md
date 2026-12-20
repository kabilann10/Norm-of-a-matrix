# Norm of a matrix
## Aim
To write a program to find the 1-norm, 2-norm and infinity norm of the matrix and display the result in two decimal places.
## Equipment’s required:
1.	Hardware – PCs
2.	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
	1. Get the input matrix using np.array()   
    2. Find the 2-norm of the matrix using np.linalg.norm()
	3. Print the norm of the matrix in two decimal places.
## Program:
```Python
# Register No:26010850
# Developed By:kabilan S
# 1-Norm of a Matrix
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
A=np.array(eval(input()))
norm=np.linalg.norm(A,np.inf)
print(norm)
# 2-Norm of a Matrix
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
A=np.array(eval(input()))
norm1=np.linalg.norm(A,2)
norm=f"{norm1:.2f}"
print(norm)



# Infinity Norm of a Matrix
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
A=np.array(eval(input()))
norm=np.linalg.norm(A,np.inf)
print(norm)




```
## Output:
### 1-Norm of a Matrix
<br>
<br>
<br>
<img width="1272" height="648" alt="image" src="https://github.com/user-attachments/assets/b3da44b7-15cf-4ced-a378-b997e3f95da0" />

### 2-Norm of a Matrix
<br>
<br>
<br>
<img width="1355" height="666" alt="image" src="https://github.com/user-attachments/assets/1490f680-75d3-4813-8d7f-ef34183f65e4" />

### Infinity Norm of a Matrix
<br>
<br>
<br>
<img width="1350" height="643" alt="image" src="https://github.com/user-attachments/assets/8d9a0dbd-9264-4e3d-b49f-7fd8ec18693f" />

## Result
Thus the program for 1-norm, 2-norm and Infinity norm of a matrix are written and verified.
