# 糕點訂購網站

[![Python](https://img.shields.io/badge/Python-3-3776AB)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-Framework-092E20)](https://www.djangoproject.com/)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--3.5-412991)](https://openai.com/)

111學年度第2學期「資訊管理專題」（MI651G）專題競賽初賽成果展示。

## 專案目的

本專案的主要目的是利用 **gpt-3.5-turbo** (未使用 **gpt-3.5-turbo-16k**) 自行生成一個完整的電商購物網站系統。這個系統將展示如何利用 GPT-3.5 模型自動生成可運行的網站框架與功能，並以糕點訂購為主題，讓顧客可以在線選擇與訂購糕點。

## 專案目標

利用 **gpt-3.5-turbo** 根據提供的 Prompt，自動生成可運行的電商購物網站，包含基礎的購物車、商品展示、登入/註冊功能等。最終目的是展示如何利用現代人工智能技術進行快速的網站開發。

## 預期功能

1. **商品展示**：顯示所有可選擇的糕點商品。
2. **購物車功能**：用戶可以將商品加入購物車並進行結帳。
3. **會員系統**：用戶可以註冊帳戶、登入和管理個人資料。
4. **訂單管理**：用戶可以查看過去的訂單並追蹤其狀態。目前只有 `view_order/<id>/` 路由，它要用的頁面 `templates/view_order.html` 還沒完成，開啟會出現找不到模板的錯誤；也還沒有列出所有訂單的頁面。

## 備註

- 該專案中的資料夾內的資料僅供展示使用，並不代表實際的生產資料庫。
- 本專案是展示如何運用 AI 工具來自動化開發過程，並以糕點電商為主題。

## 系統設計

### 購物流程

```
註冊（建立 User + Member + 一張未結帳訂單）
  └─▶ 瀏覽商品（首頁／菜單）
        └─▶ 加入購物車：取得或建立「未結帳」訂單，累加 OrderItem 數量與小計
              └─▶ 購物車：檢視、移除品項，顯示總金額
                    └─▶ 結帳：確認聯絡資訊後，將訂單狀態改為已結帳
```

### 資料模型

| Model | 欄位 | 說明 |
|-------|------|------|
| `Pastry` | 名稱、分類（cake／pie／cookie）、介紹、價格、圖片 | 商品，圖片存放於 `media/images/` |
| `Member` | 對應 Django `User`（一對一）、聯絡電話 | 擴充會員資料 |
| `Order` | 會員、日期、狀態（是否已結帳）、總金額 | 每位會員同時只有一張未結帳訂單，作為購物車 |
| `OrderItem` | 訂單、商品、數量、小計 | 訂單明細 |

### 主要頁面

| 網址（`/pastry/` 之下） | 功能 |
|------|------|
| `/`、`menu/` | 首頁與商品菜單 |
| `register/`、`login/`、`logout/` | 註冊、登入、登出（使用 Django 內建驗證） |
| `add_to_cart/`、`cart/`、`remove_from_cart/<id>/` | 加入、檢視、移除購物車品項 |
| `checkout/` | 結帳 |
| `edit_profile/` | 修改姓名、Email 與聯絡電話（帳號名稱不能改） |
| `view_order/<id>/` | 查看單筆訂單（已有路由，頁面尚未完成） |

購物車、結帳與修改資料都以 `@login_required` 保護；後台（`/admin/`）用來管理商品。

## 專案結構

```
GPT_Pastry/
├── src/
│   ├── manage.py               # Django 管理指令
│   ├── Project/                # Django 專案設定
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   ├── pastry/                 # 糕點 App
│   │   ├── admin.py
│   │   ├── forms.py
│   │   ├── models.py
│   │   ├── urls.py
│   │   ├── views.py
│   │   └── migrations/
│   ├── static/                 # 靜態資源（Bootstrap 4、jQuery、CSS、Logo）
│   ├── templates/              # 模板
│   └── media/                  # 商品圖片
│       └── images/
├── database/
│   └── product-descriptions.docx  # 初賽展示用的商品名稱與介紹
├── requirements.txt
├── .gitignore
└── README.md
```

## 快速開始

需要 Python 3.10 以上（Django 5.2 的要求）。

```bash
pip install -r requirements.txt
cd src
python manage.py migrate
python manage.py createsuperuser   # 建立後台帳號，用來新增商品
python manage.py runserver
```

- 前台：<http://127.0.0.1:8000/pastry/>
- 後台：<http://127.0.0.1:8000/admin/>，新增商品時圖片可選 `src/media/images/` 裡的檔案，名稱與介紹可參考 `database/product-descriptions.docx`。
- 第一次執行請先 `migrate`，再到後台新增商品。
- `SECRET_KEY` 會先讀環境變數 `DJANGO_SECRET_KEY`，沒設定時使用 `settings.py` 裡僅供開發用的金鑰。部署到正式環境時一定要設定這個環境變數（例如 `export DJANGO_SECRET_KEY='一串夠長的隨機字串'`），並把 `settings.py` 的 `DEBUG` 改成 `False`、在 `ALLOWED_HOSTS` 填入網域。
