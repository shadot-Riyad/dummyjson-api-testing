# 🧪 DummyJSON Manual API Testing

![Postman](https://img.shields.io/badge/Postman-FF6C37?logo=postman&logoColor=white)
![Testing](https://img.shields.io/badge/Testing-Manual_API-0F766E)
![Result](https://img.shields.io/badge/Requests-5_tested-brightgreen)

Manual testing of the [DummyJSON](https://dummyjson.com) Products API using Postman.

## 📋 Test Summary

| # | Method | Endpoint | Expected | Actual | Status |
|---|---|---|---|---|---|
| 1 | `GET` | `/products/1` | 200, title and price | 200 OK | ✅ Pass |
| 2 | `POST` | `/products/add` | 201, data echoed back | 201 Created, id 195 | ✅ Pass |
| 3 | `PUT` | `/products/1` | 200, updated title | 200 OK | ✅ Pass |
| 4 | `DELETE` | `/products/1` | 200, isDeleted true | 200 OK | ✅ Pass |
| 5 | `GET` | `/products/1` | Original data | Original data returned | ⚠️ Anomaly |

## 🔍 Key Observation

> After PUT and DELETE, the product still had its original data.
> DummyJSON only **simulates** changes and does not save them.

## 📸 Screenshots

<details>
<summary><b>1. GET product</b></summary>

![GET](screenshots/01-get.png)
</details>

<details>
<summary><b>2. POST add product</b></summary>

![POST](screenshots/02-post.png)
</details>

<details>
<summary><b>3. PUT update product</b></summary>

![PUT](screenshots/03-put.png)
</details>

<details>
<summary><b>4. DELETE product</b></summary>

![DELETE](screenshots/04-delete.png)
</details>

<details>
<summary><b>5. GET again</b></summary>

![GET again](screenshots/05-get-again.png)
</details>

## 🚀 How to Run

1. Download `DummyJSON.postman_collection.json`
2. In Postman, click **Import** and select the file
3. Open each request and click **Send**

## 👤 Tester

**Shadot Hossan Riyad** · SQA learner
