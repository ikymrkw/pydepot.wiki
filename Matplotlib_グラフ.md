```python
# sin曲線の表示
%matplotlib inline
import numpy as np
import matplotlib.pyplot as plt

X = np.linspace(-6, 6)
Y = np.sin(X)

plt.plot(X, Y)
plt.show()
```
