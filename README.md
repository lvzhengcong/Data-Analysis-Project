# Data-Analysis-Project
电商用户行为数据分析项目
项目背景：
本项目基于阿里云天池公开的淘宝用户行为数据集，利用Python进行数据清洗、时间戳转换与特征工程，计算用户购买转化率并分析活跃时段，为电商运营提供支持）
技术栈：
Python,Pandas,Jupyter Notebook
实现过程与核心代码：
1.数据读取：使用Pandas读取本地CSV数据源
2.特征工程：将原始Unix时间戳（behavior_time)转换为标准Datetime格式，并提取“小时（hour）”作为衍生特征
3.指标计算：使用value_counts()统计用户行为(pv/cart/fav/buy)分布；计算购买转化率（购买率/浏览数）；利用idxmax（）定位用户活跃度最高的时段
分析结论：
通过代码验证了数据处理全链路，成功个输出了用户行为分布、转化率以及活跃时段峰值（13时），证明了利用Pandas处理用户行为数据的有效性
