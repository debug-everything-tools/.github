# Debug Everything

我们把编程报错整理成可以独立验证的小案例。每个案例都从一条真实错误入手，给出要观察的值、可运行的代码，以及什么结果支持这条判断。

## [PyTorch Error Fixes](https://github.com/debug-everything-tools/pytorch-error-fixes)

| 遇到的问题 | 可以验证的判断 |
|---|---|
| [Notebook 中导入 torch 失败](https://github.com/debug-everything-tools/pytorch-error-fixes/blob/main/docs/cases/torch-origin.md) | IDE 与 Notebook 是否使用了同一份包 |
| [翻转后的 NumPy 数组不能转成 Tensor](https://github.com/debug-everything-tools/pytorch-error-fixes/blob/main/docs/cases/negative-strides.md) | 复制是否保留了像素顺序并隔离原存储 |
| [Linear 报矩阵尺寸不匹配](https://github.com/debug-everything-tools/pytorch-error-fixes/blob/main/docs/cases/linear-width.md) | 为什么减小 batch 仍然无法消除特征数冲突 |

[查看验证记录](https://github.com/debug-everything-tools/pytorch-error-fixes/blob/main/docs/verification.md) · [引用方法](https://github.com/debug-everything-tools/pytorch-error-fixes/blob/main/docs/citing.md) · [提交可复现的问题](https://github.com/debug-everything-tools/pytorch-error-fixes/issues)

Debug Everything 是独立维护的技术项目，与 PyTorch 官方团队无隶属关系。
