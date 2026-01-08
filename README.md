``` python
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from mpl_toolkits.mplot3d import Axes3D

# ===== 1. Membuat variabel random multivariat (3 dimensi) =====
# Mean dan kovarians
mean = [0, 0, 0]
cov = [
    [1.0, 0.8, 0.6],  # X terhadap Y, Z
    [0.8, 1.0, 0.7],  # Y terhadap X, Z
    [0.6, 0.7, 1.0]   # Z terhadap X, Y
]

# Menghasilkan data (1000 sampel, 3 variabel)
data = np.random.multivariate_normal(mean, cov, 1000)

# Pisahkan menjadi X, Y, Z
X = data[:, 0]
Y = data[:, 1]
Z = data[:, 2]

# ===== 2. Statistik dasar =====
corr_matrix = np.corrcoef(data.T)
print("=== Matriks Korelasi (Pearson) ===")
print(corr_matrix)
print("-" * 40)

# ===== 3. Scatter Plot 3D =====
fig = plt.figure(figsize=(10, 7))
ax = fig.add_subplot(111, projection='3d')

ax.scatter(X, Y, Z, c=Z, cmap='viridis', s=30, alpha=0.6, edgecolor='black')
ax.set_title("Variabel Random Multivariat (3 Dimensi)")
ax.set_xlabel("X")
ax.set_ylabel("Y")
ax.set_zlabel("Z")
plt.show()

# ===== 4. Heatmap Korelasi =====
plt.figure(figsize=(6, 5))
sns.heatmap(corr_matrix, annot=True, cmap="coolwarm", xticklabels=["X", "Y", "Z"],
            yticklabels=["X", "Y", "Z"])
plt.title("Heatmap Korelasi Antar Variabel (X, Y, Z)")
plt.show()
```

# Scatter Plot 3D 
<img width="953" height="795" alt="image" src="https://github.com/user-attachments/assets/7f0993c1-ed2e-4ef4-b3c6-9f111dfd0868" />

# Heatmap Korelasi 
<img width="1646" height="888" alt="image" src="https://github.com/user-attachments/assets/93c3033b-7260-4e02-a3d3-dc3dbd9a574f" />


