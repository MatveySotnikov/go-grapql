# Практическая работа №11  
## Создание GraphQL API с использованием gqlgen. Запросы и мутации  

**Выполнил:** студент группы ЭФМО-01-25 Сотников М.Е.  

---

## Цель работы  
Освоить разработку GraphQL API на языке Go с применением библиотеки **gqlgen**:  
- описать GraphQL-схему для сущности Task,  
- автоматически сгенерировать серверный каркас,  
- реализовать резолверы для запросов (Query) и мутаций (Mutation),  
- протестировать API через встроенный Playground.  

---
**Создание проекта и установка gqlgen**

```bash
go mod init example.com/pz11-graphql
go get github.com/99designs/gqlgen
```
После этого инициализируем базовый каркас:

`go run github.com/99designs/gqlgen init`


<img width="756" height="375" alt="image" src="https://github.com/user-attachments/assets/c221a057-d650-429a-8adc-b0d4e4383b09" />

<img width="308" height="361" alt="image" src="https://github.com/user-attachments/assets/1a92ac2b-ca64-4c3d-89ee-4e6fbbcd8205" />

GraphQL‑схема (`graph/schema.graphqls`)  

```graphql
type Task {
  id: ID!
  title: String!
  description: String
  done: Boolean!
}

type Query {
  tasks: [Task!]!
  task(id: ID!): Task
}

type Mutation {
  createTask(input: CreateTaskInput!): Task!
  updateTask(id: ID!, input: UpdateTaskInput!): Task!
  deleteTask(id: ID!): Boolean!
}

input CreateTaskInput {
  title: String!
  description: String
}

input UpdateTaskInput {
  title: String
  description: String
  done: Boolean
}
```


**Тестирование через Playground**

<img width="1280" height="832" alt="image" src="https://github.com/user-attachments/assets/f47b890b-638c-4893-bdd8-eca7ceb07b12" />

Все задачи:

<img width="911" height="633" alt="image" src="https://github.com/user-attachments/assets/e054abab-f707-44bc-b630-ce66ba845313" />

Задача по id:

<img width="962" height="633" alt="image" src="https://github.com/user-attachments/assets/c2c0df63-6dbc-417e-9f17-328668a0abf9" />

Создание:

<img width="1044" height="646" alt="image" src="https://github.com/user-attachments/assets/80553702-14b7-48a2-b895-8672ceb9b1d2" />

Изменение:

<img width="1280" height="632" alt="image" src="https://github.com/user-attachments/assets/888f9400-412d-40ce-ae4c-aa1ce22c175e" />

Удаление: 

<img width="1155" height="623" alt="image" src="https://github.com/user-attachments/assets/cc358dc5-6ae1-47a1-a740-7134b73130f4" />

---

**Что такое GraphQL и в чём его основное отличие от REST API?**

GraphQL — это язык запросов к API, позволяющий клиенту запрашивать только нужные поля.

**Для чего используется GraphQL-схема?**

Схема определяет типы данных, запросы и мутации, выступая контрактом между клиентом и сервером. 
Она используется для автоматической генерации кода, валидации входящих запросов и документирования API.

**Чем Query отличается от Mutation?**

Query выполняет операции чтения без побочных эффектов, возвращая данные. Mutation изменяет состояние системы (создание, обновление, удаление) и может возвращать изменённые объекты.

**Что такое резолвер и какую роль он выполняет?**

Резолвер — это функция, которая получает или изменяет данные для конкретного поля в схеме. Он связывает GraphQL‑слой с реальной бизнес‑логикой, базой данных или внешними сервисами.

**Почему GraphQL позволяет уменьшить over-fetching данных?**
Клиент сам перечисляет нужные ему поля в запросе и сервер возвращает только их, а не всю сущность целиком. Это исключает передачу лишних данных, снижая нагрузку на сеть.


**Для чего используется библиотека gqlgen в Go-проекте?**

gqlgen по описанию GraphQL‑схемы генерирует каркас сервера: модели, интерфейсы резолверов, HTTP‑обработчик. Разработчику остаётся реализовать только прикладную логику, что ускоряет и стандартизирует разработку.

**Какие преимущества даёт Playground при тестировании API?**

Playground предоставляет интерактивную среду с автодополнением, документацией и возможностью передавать переменные. Это ускоряет отладку запросов и изучение схемы без внешних инструментов.
