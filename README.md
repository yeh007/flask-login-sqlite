# flask-login-sqlite

SQLite 資料庫儲存帳號密碼

太好了！我們來升級你的 Flask 登入系統，使用 SQLite 資料庫儲存帳號密碼，讓它更接近真實應用。這個版本會包含：

    建立 SQLite 資料庫

    使用 SQLAlchemy 操作資料

    登入驗證帳號密碼

🔧 專案結構
程式碼

flask-login-sqlite/
├── app.py
├── models.py
├── requirements.txt
└── users.db  ← 自動建立

1. requirements.txt
txt

flask
flask_sqlalchemy

安裝依賴：
bash

pip install -r requirements.txt

2. models.py：定義使用者模型
python

from flask_sqlalchemy import SQLAlchemy

db = SQLAlchemy()

class User(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(80), unique=True, nullable=False)
    password = db.Column(db.String(120), nullable=False)
3. app.py：主程式
python

from flask import Flask, request, redirect, url_for
from models import db, User

app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///users.db'
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False
db.init_app(app)

# 建立資料庫
with app.app_context():
    db.create_all()
    # 預設帳號（只建立一次）
    if not User.query.filter_by(username='admin').first():
        db.session.add(User(username='admin', password='1234'))
        db.session.commit()

@app.route('/')
def home():
    return redirect(url_for('login'))

@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        user = request.form['username']
        pwd = request.form['password']
        found = User.query.filter_by(username=user, password=pwd).first()
        if found:
            return redirect(url_for('hello'))
             else:
            return "登入失敗，請重試！"
    return '''
        <form method="post">
            使用者名稱: <input type="text" name="username"><br>
            密碼: <input type="password" name="password"><br>
            <input type="submit" value="登入">
        </form>
    '''

@app.route('/hello')
def hello():
    return "Hello, World!"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8000)

✅ 測試流程

    啟動 Flask：python app.py
        開啟瀏覽器 → http://localhost:8000/login

    輸入帳號 admin、密碼 1234 → 顯示 Hello World

🔒 延伸方向（可選）

    密碼加密（使用 werkzeug.security）

    使用 Flask-Login 管理 Session

    註冊頁面與帳號新增功能

    使用者權限管理（admin/user）

要不要我幫你加上 密碼加密 + 註冊功能，讓整個系統更安全、更完整？或者我幫你畫一張「資料流架構圖」，清楚呈現「表單 → Flask → SQLite → 驗證 → Hello World」的流程？



    
