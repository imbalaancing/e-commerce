# E-commerce App — Data Model

## 1. Назначение документа

Документ описывает основные сущности данных MVP интернет-магазина, их атрибуты и связи.

Модель данных сформирована на основе:
- Discovery Notes;
- Business Rules;
- Requirements;
- User Stories MVP;
- Order State Diagram;
- BPMN;
- Sequence Diagram.

---

## 2. Основные сущности

### 2.1 Customer

Назначение:

Customer — клиент интернет-магазина, который просматривает каталог, добавляет товары в корзину, оформляет и оплачивает заказ.

Атрибуты:
- id
- firstName
- lastName
- email
- phone
- passwordHash
- createdAt
- status

Связи:
- Customer 1:N CustomerAddress
- Customer 1:N Cart
- Customer 1:N Order

---

### 2.2 CustomerAddress

Назначение:

CustomerAddress — адрес доставки клиента, который используется при оформлении заказа.

Атрибуты:
- id
- customerId
- city
- street
- house
- flat
- entrance
- floor
- comment
- createdAt

Связи:
- CustomerAddress N:1 Customer
- CustomerAddress 1:N Order

---

### 2.3 Category

Назначение:

Category — категория товаров в каталоге интернет-магазина.

Атрибуты:
- id
- name
- parentCategoryId
- status
- createdAt

Связи:
- Category 1:N Product
- Category может иметь родительскую Category через parentCategoryId

---

### 2.4 Product

Назначение:

Product — товар в каталоге интернет-магазина. Хранит карточку товара: название, описание, характеристики, цену, фотографии и статус активности.

Атрибуты:
- id
- categoryId
- name
- description
- brand
- model
- price
- status
- imageUrl
- createdAt
- updatedAt

Связи:
- Product N:1 Category
- Product 1:1 Inventory
- Product 1:N CartItem
- Product 1:N OrderItem
- Product 1:N ReservationItem

---

### 2.5 Inventory

Назначение:

Inventory — данные по остатку товара. Используется для проверки наличия и резервирования товара при оформлении заказа.

Атрибуты:
- id
- productId
- availableQuantity
- reservedQuantity
- updatedAt

Связи:
- Inventory 1:1 Product

---

### 2.6 Cart

Назначение:

Cart — корзина клиента до оформления заказа. В корзине клиент хранит товары, которые планирует купить.

Атрибуты:
- id
- customerId
- status
- createdAt
- updatedAt

Связи:
- Cart N:1 Customer
- Cart 1:N CartItem

---

### 2.7 CartItem

Назначение:

CartItem — товарная позиция в корзине клиента.

Атрибуты:
- id
- cartId
- productId
- quantity
- addedAt

Связи:
- CartItem N:1 Cart
- CartItem N:1 Product

---

### 2.8 Order

Назначение:

Order — заказ клиента, созданный после оформления корзины. Order хранит жизненный цикл заказа и его текущий статус.

Атрибуты:
- id
- customerId
- customerAddressId
- status
- totalAmount
- currency
- reservationExpiresAt
- createdAt
- paidAt
- canceledAt
- shippedAt
- deliveredAt

Связи:
- Order N:1 Customer
- Order N:1 CustomerAddress
- Order 1:N OrderItem
- Order 1:N Payment
- Order 1:1 Reservation
- Order 1:1 Delivery

---

### 2.9 OrderItem

Назначение:

OrderItem — товарная позиция внутри созданного заказа. В отличие от CartItem, OrderItem фиксирует данные товара на момент оформления заказа.

Атрибуты:
- id
- orderId
- productId
- productName
- unitPrice
- quantity
- itemTotal

Связи:
- OrderItem N:1 Order
- OrderItem N:1 Product

---

### 2.10 Reservation

Назначение:

Reservation — резерв товаров под конкретный заказ. Резерв нужен, чтобы товар не был продан другому клиенту, пока текущий клиент оплачивает заказ.

Атрибуты:
- id
- orderId
- status
- expiresAt
- createdAt
- releasedAt
- confirmedAt

Связи:
- Reservation 1:1 Order
- Reservation 1:N ReservationItem

---

### 2.11 ReservationItem

Назначение:

ReservationItem — конкретная товарная позиция в рамках резерва.

Атрибуты:
- id
- reservationId
- productId
- quantity

Связи:
- ReservationItem N:1 Reservation
- ReservationItem N:1 Product

---

### 2.12 Payment

Назначение:

Payment — попытка оплаты заказа через платежного провайдера.

Атрибуты:
- id
- orderId
- providerPaymentId
- status
- amount
- currency
- paymentUrl
- createdAt
- paidAt
- failedAt
- failureReason

Связи:
- Payment N:1 Order

---

### 2.13 Delivery

Назначение:

Delivery — заявка на доставку заказа во внешнюю службу доставки.

Атрибуты:
- id
- orderId
- deliveryProvider
- providerDeliveryId
- status
- createdAt
- shippedAt
- deliveredAt
- failureReason

Связи:
- Delivery 1:1 Order

---

### 2.14 StaffUser

Назначение:

StaffUser — сотрудник магазина, который работает с админ-панелью или складским интерфейсом.

Атрибуты:
- id
- firstName
- lastName
- email
- role
- status
- createdAt

Связи:
- StaffUser может выполнять действия по управлению товарами
- StaffUser может выполнять действия по складской обработке заказов

---

### 2.15 EmailNotification

Назначение:

EmailNotification — запись об отправке Email-уведомления клиенту по заказу.

Атрибуты:
- id
- orderId
- customerId
- template
- status
- sentAt
- failedAt
- failureReason

Связи:
- EmailNotification N:1 Order
- EmailNotification N:1 Customer

---

## 3. Связи между сущностями

- Customer 1:N CustomerAddress — один клиент может иметь несколько адресов доставки.
- Customer 1:N Cart — один клиент может иметь несколько корзин за время использования системы.
- Cart 1:N CartItem — одна корзина может содержать несколько товарных позиций.
- Product 1:N CartItem — один товар может быть добавлен в корзины разных клиентов.
- Category 1:N Product — одна категория содержит много товаров.
- Product 1:1 Inventory — у каждого товара есть запись об остатках.
- Customer 1:N Order — один клиент может оформить много заказов.
- CustomerAddress 1:N Order — один адрес может использоваться в разных заказах клиента.
- Order 1:N OrderItem — один заказ содержит несколько товарных позиций.
- Product 1:N OrderItem — один товар может входить в разные заказы.
- Order 1:N Payment — один заказ может иметь несколько попыток оплаты.
- Order 1:1 Reservation — один заказ имеет один активный резерв.
- Reservation 1:N ReservationItem — один резерв содержит несколько товарных позиций.
- Product 1:N ReservationItem — один товар может участвовать в разных резервах.
- Order 1:1 Delivery — один заказ имеет одну заявку на доставку в рамках MVP.
- Order 1:N EmailNotification — по одному заказу может быть несколько уведомлений.
- Customer 1:N EmailNotification — один клиент может получить несколько уведомлений.

---

## 4. Статусы

### 4.1 Статусы клиента

- active
- blocked
- deleted

### 4.2 Статусы товара

- active
- inactive
- out_of_stock

### 4.3 Статусы корзины

- active
- converted_to_order
- abandoned

### 4.4 Статусы заказа

- awaiting_payment
- paid
- assembling
- ready_for_delivery
- shipped
- delivered
- canceled

### 4.5 Статусы резерва

- active
- confirmed
- released
- expired

### 4.6 Статусы платежа

- created
- pending
- paid
- failed
- canceled

### 4.7 Статусы доставки

- created
- shipped
- delivered
- failed

### 4.8 Статусы Email-уведомления

- pending
- sent
- failed

### 4.9 Роли сотрудников

- admin
- warehouse_employee
- support

---

## 5. Важные правила модели данных

- CartItem не резервирует товар и не уменьшает доступный остаток.
- Резервирование товара выполняется только после создания заказа.
- OrderItem должен хранить цену товара на момент оформления заказа.
- Order.totalAmount рассчитывается системой на основе OrderItem.
- Payment хранит попытку оплаты, но не хранит данные банковской карты клиента.
- Данные банковской карты хранятся и обрабатываются на стороне платежного провайдера.
- Reservation.expiresAt фиксирует время окончания резерва.
- Если заказ не оплачен в течение 30 минут, резерв должен быть снят.
- Если оплата успешна, заказ переводится в статус paid.
- Если заявка на доставку успешно создана, заказ переводится в статус shipped.
- EmailNotification не влияет на жизненный цикл заказа: ошибка отправки Email не должна блокировать изменение статуса заказа.
- Физическое удаление Product нежелательно; для скрытия товара используется статус inactive.

---

## 6. Открытые вопросы по модели данных

- Нужно ли хранить историю изменения цен товара?
- Нужно ли хранить историю изменения статусов заказа отдельной таблицей?
- Нужно ли поддерживать несколько доставок для одного заказа?
- Нужно ли поддерживать несколько складов в MVP или достаточно общего остатка?
- Нужно ли хранить полный адрес доставки в Order как снимок на момент оформления заказа?
- Нужно ли хранить историю действий сотрудников в админ-панели?