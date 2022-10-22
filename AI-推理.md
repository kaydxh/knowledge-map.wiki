## Pytorch to Libtorch
### 属性
| pytorch      | libtorch   | description |
| -----------  | ----------- | ---- |
| x.shape      | x.sizes()   | 获取矩形形状|
| len(x.shape) | x.dim()   | 获取矩阵维度 |
| x.shape[i]   | x.size(i)  | 获取矩阵第i维数据|
| x.dtype      | x.dtype()  | 回去矩阵类型|
