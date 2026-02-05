# 鲸发卡 MVP（Django + Vue）

快速开始（本地一键运行）：

1. 复制 .env.example 为 .env 并调整（数据库密码等）。
2. 启动：
   docker-compose up --build
3. 进入 backend 容器创建 superuser 并迁移：
   docker-compose exec backend python manage.py migrate
   docker-compose exec backend python manage.py createsuperuser
4. 导入卡密（示例）：
   docker-compose exec backend python manage.py import_cards --product 1 path/to/cards.csv
5. 访问：
   - 后端 API: http://localhost:8000/api/
   - 管理后台: http://localhost:8000/admin/
   - 前端: http://localhost:3000/

主要功能：
- 管理端：商品/卡密/订单（使用 Django Admin）
- 用户端：商品浏览、下单、查看订单
- 模拟支付回调：POST /api/payments/notify/ （参见下文)
