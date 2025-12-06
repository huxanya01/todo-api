# ToDo API

Java Spring Boot ToDo API，支援 CRUD 功能，使用 H2 內存資料庫。

---

## 功能

| 功能             | HTTP 方法 | 路徑           | 描述                         |
|-----------------|-----------|---------------|------------------------------|
| 建立 Todo       | POST      | /todos        | 新增待辦事項                  |
| 取得 Todo 列表  | GET       | /todos        | 取得所有待辦事項              |
| 取得單一 Todo   | GET       | /todos/{id}   | 根據 ID 取得單一待辦事項      |
| 更新 Todo       | PUT       | /todos/{id}   | 修改 title, description, status |
| 刪除 Todo       | DELETE    | /todos/{id}   | 刪除指定待辦事項              |

---

## Todo 資料欄位

- `id`: Long (自動生成)
- `title`: String
- `description`: String
- `status`: String (`pending` / `done`)
- `createdAt`: LocalDateTime
- `updatedAt`: LocalDateTime

---

## 環境

- Java 25 LTS
- Spring Boot 4.0.0
- H2 Database (內存 DB, 無需額外安裝)
- Maven
- IntelliJ IDEA

---

## 使用方法

1. Clone 專案
```bash
git clone https://github.com/huxanya01/todo-api.git
cd todo-api