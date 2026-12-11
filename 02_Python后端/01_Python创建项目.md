# 01 Python 创建项目

-  初始化python环境： `python3 -m venv .venv`
	- 会生成一个.venv的文件
- 激活python虚拟环境  `source .venv/bin/activate`   
	- 使用命令行进入这个py虚拟环境
-  **fastapi**  项目创建
	- 安装 **fastapi**: `pip install fastapi` 
	- 安装启动项目的工具 **uvicorn**: `pip install "uvicorn[standard]"`
	- 将现在的所有依赖记录到 `requiredments.txt`
		- `pip freeze > requirements.txt` 
	- **以后运行项目的时候 `pip install -r requirements.txt`** 
	
- **启动项目** 
	- `uvicorn app.main:app --reload --host 0.0.0.0 --port 8000`
- 添加路由
	- 创建路由文件  从fastapi中引入`APIRouter`
- [连接数据库](./02_数据库连接.md) 
- [数据的 CRUD](./03_数据库CRUD.md)
- [路由参数处理（Annotated / Schema / Depends）](./04_路由参数处理.md)
- 