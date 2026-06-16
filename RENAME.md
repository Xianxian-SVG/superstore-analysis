# Superstore Sales Analysis

用 Kaggle 的 Sample Superstore 数据集（9994条订单记录）做的完整分析项目。

## 分析问题
1. 折扣和利润的关系——是不是折扣越高越亏？
2. 哪个品类/子类在亏钱？
3. 哪个地区表现最差？
4. 哪种客户类型贡献最多利润？

## 主要发现
- 折扣超过 20% 利润转负，折扣越高亏损越大
- 家具品类中 Tables 和 Bookcases 是亏损主力
- Central 地区利润最低，仅为 West 的三分之一
- Consumer 客户贡献最多利润，三类客户均无整体亏损

## 工具
Python / pandas / matplotlib / Jupyter Notebook

## 文件
- `superstore_analysis.ipynb`：完整分析过程
- `Sample_ Superstore.csv`：原始数据集（来源：Kaggle）