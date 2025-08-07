去哪儿旅游 · 用户协同过滤模块 README

1. 功能概述

   本模块基于 用户协同过滤（User-Based Collaborative Filtering） 思想，为去哪儿旅游 App 的用户提供个性化景点推荐。

   核心流程：  
   - 读取数据库中所有用户的历史评分（`TravelInfo.comments`）。  
   - 计算目标用户与其他用户的余弦相似度。  
   - 选出最相似的 N 位用户，合并他们评分过、而目标用户尚未评分的景点，作为推荐结果返回。  

2. 运行环境  
   - Python ≥ 3.8  
   - Django ≥ 3.2（需加载项目配置）  
   - NumPy ≥ 1.21  
   - scikit-learn ≥ 1.0  

   
```bash
   pip install numpy scikit-learn django
   ```

3. 目录结构（仅列出与本模块相关文件）  
   
```
   recommend/
   ├── README.md                 # 本文档
   ├── user_cf.py                # 协同过滤核心代码
   └── …                         # 其他项目文件
   ```

4. 接口与配置  
   - Django settings

     在运行脚本前，需保证项目根目录的 `DJANGO_SETTINGS_MODULE` 指向正确。  
     
```python
     os.environ.setdefault('DJANGO_SETTINGS_MODULE',
                           '去哪儿旅游数据分析推荐系统.settings')
     django.setup()
     ```

5. 核心函数说明  

   
函数	作用	
`getUser_ratings()`	从 `TravelInfo` 表中拉取所有用户评分，返回形如 `{'userId': {'景点A': 5, '景点B': 3}, ...}` 的字典。	
`user_bases_collaborative_filtering(user_id, user_ratings, top_n=3)`	根据 `user_id` 计算协同过滤推荐。参数：• `user_id`：目标用户 ID（与数据库中 `userId` 保持一致）• `user_ratings`：由 `getUser_ratings()` 生成的字典• `top_n`：选取最相似的 N 位用户的景点，默认 3	

6. 快速开始  

   
```python
   # 在项目根目录下执行
   python recommend/user_cf.py
   ```

   控制台将打印目标用户（示例中为 `user_id = 1`）的推荐景点列表。

   如需对其他用户推荐，只需修改 `user_id` 即可。

7. 使用示例（交互式）  

   
```python
   >>> from recommend.user_cf import getUser_ratings, user_bases_collaborative_filtering
   >>> ratings = getUser_ratings()
   >>> user_bases_collaborative_filtering(42, ratings, top_n=5)
   ['亚龙湾热带天堂森林公园', '天涯海角游览区', '鹿回头风景区']
   ```

8. 常见问题（FAQ）  

   - Q: 运行时报 `ImproperlyConfigured: Requested setting INSTALLED_APPS…`

     A: 请确保 `DJANGO_SETTINGS_MODULE` 指向正确，并已在项目根目录执行 `django.setup()`。

   - Q: 推荐结果为空？

     A: 目标用户可能已对所有热门景点打分，或相似用户过少。可尝试降低 `top_n`，或引入基于物品的协同过滤/矩阵分解策略。

9. 后续扩展  

   - 将余弦相似度替换为皮尔逊相关系数，提升评分偏差场景下的准确性。  
   - 引入 冷启动 策略：对新用户默认推荐热门景点或基于内容推荐。  
   - 使用 矩阵分解（如 SVD、ALS）或 深度学习 模型进一步提升效果。  

10. License  

本项目仅供学习与演示使用，遵循去哪儿旅游内部开源协议。
