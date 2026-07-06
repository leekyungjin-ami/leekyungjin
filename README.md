import sqlite3

# 데이터베이스 생성
conn = sqlite3.connect("kiosk.db")
cur = conn.cursor()

# 메뉴 테이블 생성
cur.execute("""
CREATE TABLE IF NOT EXISTS Menu(
    MenuID INTEGER PRIMARY KEY AUTOINCREMENT,
    MenuName TEXT,
    Price INTEGER
)
""")

# 주문 테이블 생성
cur.execute("""
CREATE TABLE IF NOT EXISTS Orders(
    OrderID INTEGER PRIMARY KEY AUTOINCREMENT,
    MenuName TEXT,
    Quantity INTEGER,
    TotalPrice INTEGER
)
""")

# 메뉴 등록
cur.execute("INSERT INTO Menu(MenuName, Price) VALUES('아메리카노',3000)")
cur.execute("INSERT INTO Menu(MenuName, Price) VALUES('카페라떼',4000)")
cur.execute("INSERT INTO Menu(MenuName, Price) VALUES('바닐라라떼',4500)")

conn.commit()
for row in cur.execute("SELECT * FROM Menu"):
    print(row)
    (1, '아메리카노', 3000)
(2, '카페라떼', 4000)
(3, '바닐라라떼', 4500)
menu = "아메리카노"
qty = 2
price = 3000
total = qty * price

cur.execute("""
INSERT INTO Orders(MenuName, Quantity, TotalPrice)
VALUES(?,?,?)
""", (menu, qty, total))

conn.commit()
for row in cur.execute("SELECT * FROM Orders"):
    print(row)
