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
<div align="center">

### 📂 Repository
<h5><a href="https://github.com/shadot-Riyad/dummyjson-api-testing">github.com/shadot-Riyad/dummyjson-api-testing</a> </h5>

<h3 align="center">🤝 Let’s Connect</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/shadot-riyad7"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2ZmZiIgZD0iTTQuOTggMy41YTIuNSAyLjUgMCAxIDEgMCA1IDIuNSAyLjUgMCAwIDEgMC01ek0zIDkuNzVoNFYyMUgzek05LjUgOS43NWgzLjgzdjEuNTRoLjA1Yy41My0xIDEuODQtMi4wNiAzLjc5LTIuMDYgNC4wNSAwIDQuOCAyLjY3IDQuOCA2LjEzVjIxaC00di01YzAtMS4xOS0uMDItMi43Mi0xLjY2LTIuNzItMS42NiAwLTEuOTEgMS4zLTEuOTEgMi42M1YyMWgtNHoiLz48L3N2Zz4%3D&logoColor=white" alt="LinkedIn"></a>
  <a href="https://www.facebook.com/Shadot.Riyad"><img src="https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white" alt="Facebook"></a>
  <a href="https://shadot-riyad.github.io/"><img src="https://img.shields.io/badge/Portfolio-0D9488?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"></a>
</p>

<p align="center"><sub>Shadot Hossan Riyad</sub></p>

