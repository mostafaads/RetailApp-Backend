# Mobile App API Endpoints Documentation

This document lists all mobile API endpoints currently implemented under `api/mobile/*`.

## General API Contract

- **Base URL**: `https://<your-domain>/api/mobile`
- **Content-Type**: `application/json`
- **Response wrapper** (all endpoints):

```json
{
  "isSuccess": true,
  "data": {},
  "message": "..."
}
```

- Error responses use the same wrapper with `isSuccess: false`.

## Social Authentication

Google/Facebook mobile login uses SDK tokens, not client-sent profile fields. The mobile app obtains the Google ID token or Facebook access token from the official SDK, sends it to `/api/mobile/auth/social-login`, and the backend verifies it with the provider before issuing the project JWT.

See:

- `SOCIAL_AUTH.md`
- `SOCIAL_AUTH_API.md`

## How to Call from Mobile App (General)

### JavaScript/TypeScript (`fetch`)

```ts
const response = await fetch(`${BASE_URL}/wallet/user/5`, {
  method: "GET",
  headers: {
    "Content-Type": "application/json"
  }
});

const result = await response.json();
if (result.isSuccess) {
  // use result.data
}
```

### Flutter (`http` package)

```dart
final res = await http.get(
  Uri.parse('$baseUrl/wallet/user/5'),
  headers: {'Content-Type': 'application/json'},
);
final body = jsonDecode(res.body);
```

### Native (Android/iOS)
Use your HTTP client (Retrofit/OkHttp/URLSession/Alamofire) with:
- URL = `BASE_URL + endpointRoute`
- JSON body for `POST`/`PUT`
- Query params for filters/paging

---

# 1) Wallet API (`/wallet`)

## 1.1 Get wallet by user ID
- **API Name**: Get Wallet By User ID
- **Method/Route**: `GET /api/mobile/wallet/user/{userId}`
- **Input**: `userId` (path)
- **Output**: `WalletDto { id, userId, userName, balance }`
- **Mobile call**: `GET /wallet/user/15`

## 1.2 Get wallet by wallet ID
- **API Name**: Get Wallet By ID
- **Method/Route**: `GET /api/mobile/wallet/{id}`
- **Input**: `id` (path)
- **Output**: `WalletDto`
- **Mobile call**: `GET /wallet/7`

## 1.3 Get wallet balance by user ID
- **API Name**: Get Wallet Balance
- **Method/Route**: `GET /api/mobile/wallet/user/{userId}/balance`
- **Input**: `userId` (path)
- **Output**: `{ walletId, balance, userId }`
- **Mobile call**: `GET /wallet/user/15/balance`

## 1.4 Get wallet transactions
- **API Name**: Get Wallet Transactions
- **Method/Route**: `GET /api/mobile/wallet/{walletId}/transactions`
- **Input**:
  - Path: `walletId`
  - Query (optional): `page`, `pageSize`, `transactionTypeId`, `dateFrom`, `dateTo`
- **Output**:
  - `transactions: WalletTransactionDto[]`
  - `currentBalance`, `totalCount`, `page`, `pageSize`, `totalPages`
- **Mobile call**: `GET /wallet/7/transactions?page=1&pageSize=20`

## 1.5 Get wallet transactions by user ID
- **API Name**: Get User Wallet Transactions
- **Method/Route**: `GET /api/mobile/wallet/user/{userId}/transactions`
- **Input**: `userId` (path), `page`, `pageSize` (query)
- **Output**: paged wallet transactions
- **Mobile call**: `GET /wallet/user/15/transactions?page=1&pageSize=10`

## 1.6 Create wallet
- **API Name**: Create Wallet
- **Method/Route**: `POST /api/mobile/wallet`
- **Input Body**:

```json
{
  "userId": 15,
  "initialBalance": 100.0,
  "transactionTypeId": 1
}
```

- **Output**: `{ walletId, balance }`
- **Mobile call**: `POST /wallet` with JSON body

## 1.7 Add funds to wallet by wallet ID
- **API Name**: Add Funds
- **Method/Route**: `POST /api/mobile/wallet/{walletId}/add-funds`
- **Input Body**:

```json
{
  "amount": 50.0,
  "transactionTypeId": 1,
  "transactionId": null,
  "reason": "Top up",
  "supportReferenceId": null
}
```

- **Output**: `{ walletId, newBalance, amountAdded, transactionId }`
- **Mobile call**: `POST /wallet/7/add-funds`

## 1.8 Deduct funds from wallet by wallet ID
- **API Name**: Deduct Funds
- **Method/Route**: `POST /api/mobile/wallet/{walletId}/deduct-funds`
- **Input Body**:

```json
{
  "amount": 20.0,
  "transactionTypeId": 2,
  "transactionId": 300,
  "reason": "Order payment",
  "supportReferenceId": null
}
```

- **Output**: `{ walletId, newBalance, amountDeducted, transactionId }`
- **Mobile call**: `POST /wallet/7/deduct-funds`

## 1.9 Add funds by user ID
- **API Name**: Add Funds By User ID
- **Method/Route**: `POST /api/mobile/wallet/user/{userId}/add-funds`
- **Input**: `userId` + `AddFundsDto` body
- **Output**: same as Add Funds
- **Mobile call**: `POST /wallet/user/15/add-funds`

## 1.10 Deduct funds by user ID
- **API Name**: Deduct Funds By User ID
- **Method/Route**: `POST /api/mobile/wallet/user/{userId}/deduct-funds`
- **Input**: `userId` + `DeductFundsDto` body
- **Output**: same as Deduct Funds
- **Mobile call**: `POST /wallet/user/15/deduct-funds`

## 1.11 Get wallet transaction types
- **API Name**: Get Wallet Transaction Types
- **Method/Route**: `GET /api/mobile/wallet/transaction-types`
- **Input**: none
- **Output**: `WalletTransactionTypeDto[] { id, name }`
- **Mobile call**: `GET /wallet/transaction-types`

## 1.12 Get wallet summary
- **API Name**: Get Wallet Summary
- **Method/Route**: `GET /api/mobile/wallet/{walletId}/summary`
- **Input**: `walletId`
- **Output**: `{ walletId, currentBalance, totalTransactions, totalCredits, totalDebits, lastTransactionDate }`
- **Mobile call**: `GET /wallet/7/summary`

## 1.13 Check if user can afford amount
- **API Name**: Can Afford
- **Method/Route**: `GET /api/mobile/wallet/user/{userId}/can-afford?amount={amount}`
- **Input**: `userId`, `amount`
- **Output**: `{ canAfford, currentBalance, requestedAmount, shortfall }`
- **Mobile call**: `GET /wallet/user/15/can-afford?amount=45.5`

---

# 2) Transactions API (`/transactions`)

## 2.1 Get all transactions
- **Method/Route**: `GET /api/mobile/transactions`
- **Input Query (optional)**: `page`, `pageSize`, `userId`, `orderId`, `transactionTypeId`, `transactionStatusId`, `dateFrom`, `dateTo`
- **Output**: paged `TransactionDto[]`
- **Mobile call**: `GET /transactions?page=1&pageSize=20&userId=15`

## 2.2 Get transaction by ID
- **Method/Route**: `GET /api/mobile/transactions/{id}`
- **Output**: `TransactionDetailDto`

## 2.3 Get transactions by user ID
- **Method/Route**: `GET /api/mobile/transactions/user/{userId}`
- **Input Query**: `page`, `pageSize`
- **Output**: paged `TransactionDto[]`

## 2.4 Get transactions by order ID
- **Method/Route**: `GET /api/mobile/transactions/order/{orderId}`
- **Output**: `TransactionDto[]`

## 2.5 Create transaction
- **Method/Route**: `POST /api/mobile/transactions`
- **Input Body (`CreateTransactionDto`)**:

```json
{
  "userId": 15,
  "orderId": 9001,
  "transactionTypeId": 1,
  "transactionStatusId": 1,
  "paymentMethodId": 2,
  "paymentStatusId": 1,
  "cardPaymentId": null,
  "totalAmount": 150.0,
  "isShared": false,
  "canBeRefunded": true,
  "canBeCancelled": true
}
```

- **Output**: `{ transactionId, totalAmount }`

## 2.6 Update transaction status
- **Method/Route**: `PUT /api/mobile/transactions/{id}/status`
- **Input Body**:

```json
{
  "transactionStatusId": 2,
  "paymentStatusId": 2,
  "isCompleted": true
}
```

- **Output**: success message

## 2.7 Refund transaction
- **Method/Route**: `POST /api/mobile/transactions/{id}/refund`
- **Input Body**: `{ "reason": "Customer request" }` (optional)
- **Output**: success message

## 2.8 Cancel transaction
- **Method/Route**: `POST /api/mobile/transactions/{id}/cancel`
- **Input Body**: `{ "reason": "Duplicate" }` (optional)
- **Output**: success message

## 2.9 Get transaction types
- **Method/Route**: `GET /api/mobile/transactions/types`
- **Output**: `TransactionTypeDto[]`

## 2.10 Get transaction statuses
- **Method/Route**: `GET /api/mobile/transactions/statuses`
- **Output**: `TransactionStatusDto[]`

## 2.11 Get payment methods
- **Method/Route**: `GET /api/mobile/transactions/payment-methods`
- **Output**: `PaymentMethodDto[]`

## 2.12 Get user transaction summary
- **Method/Route**: `GET /api/mobile/transactions/user/{userId}/summary`
- **Output**: `{ totalTransactions, totalAmount, completedTransactions, refundedTransactions, pendingTransactions }`

---

# 3) Support Tickets API (`/supporttickets`)

## 3.1 Get all tickets
- **Method/Route**: `GET /api/mobile/supporttickets`
- **Input Query**: `page`, `pageSize`, `userId`, `categoryId`, `statusId`, `priorityId`, `searchTerm`, `dateFrom`, `dateTo`
- **Output**: paged `SupportTicketDto[]`

## 3.2 Get ticket by ID
- **Method/Route**: `GET /api/mobile/supporttickets/{id}`
- **Output**: `SupportTicketDetailDto` (includes messages)

## 3.3 Get tickets by user
- **Method/Route**: `GET /api/mobile/supporttickets/user/{userId}`
- **Query**: `page`, `pageSize`, `statusId`
- **Output**: paged `SupportTicketDto[]`

## 3.4 Get ticket by number
- **Method/Route**: `GET /api/mobile/supporttickets/number/{ticketNumber}`
- **Output**: `SupportTicketDto`

## 3.5 Create ticket
- **Method/Route**: `POST /api/mobile/supporttickets`
- **Input Body (`CreateSupportTicketDto`)**:

```json
{
  "userId": 15,
  "categoryId": 1,
  "statusId": 1,
  "priorityId": 2,
  "subject": "Issue with payment",
  "description": "Payment was deducted twice",
  "orderId": 9001,
  "transactionId": 3001
}
```

- **Output**: `{ ticketId, ticketNumber, subject }`

## 3.6 Update ticket
- **Method/Route**: `PUT /api/mobile/supporttickets/{id}`
- **Input Body**: `UpdateSupportTicketDto`
- **Output**: success message

## 3.7 Update ticket status
- **Method/Route**: `PUT /api/mobile/supporttickets/{id}/status`
- **Input Body**:

```json
{
  "statusId": 3,
  "statusName": "Resolved"
}
```

- **Output**: success message

## 3.8 Add message to ticket
- **Method/Route**: `POST /api/mobile/supporttickets/{ticketId}/messages`
- **Input Body**:

```json
{
  "senderUserId": 15,
  "isAdminReply": false,
  "message": "Any update?",
  "isInternal": false
}
```

- **Output**: `{ messageId, ticketId }`

## 3.9 Get ticket messages
- **Method/Route**: `GET /api/mobile/supporttickets/{ticketId}/messages`
- **Output**: `SupportTicketMessageDto[]`

## 3.10 Close ticket
- **Method/Route**: `POST /api/mobile/supporttickets/{id}/close`
- **Input Body**: `{ "reason": "Resolved by user" }` (optional)
- **Output**: success message

## 3.11 Get categories
- **Method/Route**: `GET /api/mobile/supporttickets/categories`
- **Output**: `SupportTicketCategoryDto[]`

## 3.12 Get statuses
- **Method/Route**: `GET /api/mobile/supporttickets/statuses`
- **Output**: `SupportTicketStatusDto[]`

## 3.13 Get priorities
- **Method/Route**: `GET /api/mobile/supporttickets/priorities`
- **Output**: `SupportTicketPriorityDto[]`

## 3.14 Get user ticket summary
- **Method/Route**: `GET /api/mobile/supporttickets/user/{userId}/summary`
- **Output**: `{ totalTickets, openTickets, closedTickets, resolvedTickets, lastTicketDate }`

---

# 4) Orders API (`/Orders`)

## 4.1 Get all orders
- **Method/Route**: `GET /api/mobile/Orders`
- **Query**: `page`, `pageSize`, `searchTerm`, `restaurantId`, `status`, `dateFrom`, `dateTo`
- **Output**: paged `OrderDto[]`

## 4.2 Get my orders
- **Method/Route**: `GET /api/mobile/Orders/my-orders`
- **Query**: `page`, `pageSize`, `status`
- **Output**: paged `OrderDto[]`

## 4.3 Get order by ID
- **Method/Route**: `GET /api/mobile/Orders/{id}`
- **Output**: `OrderDetailDto`
- Order responses include charge snapshots: `itemSubtotal`, `discountTotal`, `deliveryCharge`, `serviceCharge`, `taxTotal`, `taxInclusive`, and `totalAmount`.
- `orderItems[]` now includes:
  - `menuItemVariantId`
  - `stockItemVariantLineId`
  - `variantCodeSnapshot`
  - `variantNameSnapshot`

## 4.4 Get order status logs
- **Method/Route**: `GET /api/mobile/Orders/{orderId}/status-logs`
- **Output**: `OrderStatusLogDto[]`

## 4.5 Download order PDF
- **Method/Route**: `GET /api/mobile/Orders/{orderId}/pdf?lang=en`
- **Output**: direct `application/pdf` file named `order-{trackingCode-or-id}.pdf`
- Response includes `Cache-Control: private, no-store`.
- Errors use the normal `ApiResponse<T>` wrapper.
- Access follows the existing mobile order ownership rule.

## 4.6 Download delivery location QR
- **Method/Route**: `GET /api/mobile/Orders/{orderId}/location-qr?size=300&format=png`
- **Output**: direct `image/png` file named `order-{orderId}-location-qr.png`
- QR content is a Google Maps URL with latitude/longitude only.
- `size` is clamped to `128..1024`; only `format=png` is supported.
- Missing coordinates returns `ORDER_LOCATION_COORDINATES_MISSING`.

## 4.7 Get navigation info
- **Method/Route**: `GET /api/mobile/Orders/{orderId}/navigation`
- **Output**: `OrderNavigationInfoDto` with latitude, longitude, address text, maps URL, and QR endpoint URL.

## 4.8 Create order
- **Method/Route**: `POST /api/mobile/Orders`
- **Input Body (`CreateOrderDto`)** includes:
  - `restaurantId`, `branchId`, `customerId`, `currencyId`, `totalAmount`, delivery fields
  - `orderItems: CreateOrderItemDto[]`
- Server-side restaurant charge settings are applied before saving the order. See `RESTAURANT_CHARGES_AND_TAXES.md`.
- `CreateOrderItemDto` supports optional `menuItemVariantId` (required when item stock mode uses variant lines)
- If `deliveryAddressId` is used, saved address `latitude` and `longitude` are copied to the order unless explicit `deliveryLatitude` and `deliveryLongitude` are sent.
- Latitude and longitude must be sent together. Latitude range is `-90..90`; longitude range is `-180..180`.
- **Example Body**:

```json
{
  "restaurantId": 1,
  "branchId": 2,
  "customerId": 15,
  "currencyId": 1,
  "totalAmount": 200.0,
  "notes": "No onions",
  "deliveryName": "John",
  "deliveryPhone": "0100000000",
  "deliveryAddress": "Street 1",
  "deliveryLatitude": 30.123,
  "deliveryLongitude": 31.456,
  "orderItems": [
    {
      "menuItemId": 10,
      "menuItemVariantId": 1001,
      "quantity": 2,
      "basePrice": 80,
      "customizationsPrice": 10,
      "finalPrice": 90,
      "titleSnapshot": "Burger",
      "descriptionSnapshot": "Beef burger",
      "notes": "Well done"
    }
  ]
}
```

- **Output**: `{ orderId, trackingCode }`
- **Validation/Error semantics**:
  - `OrderVariant_NotFoundForMenuItem`: selected variant does not belong to the requested menu item
  - `OrderVariant_RequiredForVariantLinesMode`: variant is required for items using variant-line stock mode
  - `OrderVariant_LineUnavailable`: selected variant line is inactive/unavailable
  - `OrderVariant_InsufficientStock`: selected variant line does not have enough quantity
  - `ORDER_DELIVERY_COORDINATES_INVALID`: delivery coordinates are partial or out of range

## 4.9 Update order status
- **Method/Route**: `PUT /api/mobile/Orders/{orderId}/status`
- **Input Body**:

```json
{
  "newStatus": "Confirmed",
  "note": "Confirmed by restaurant",
  "changedBy": "Mobile App",
  "changedByUserId": "15"
}
```

- **Output**: success message

## 4.10 Cancel order
- **Method/Route**: `POST /api/mobile/Orders/{orderId}/cancel`
- **Input Body**: `{ "reason": "Changed my mind", "customerId": 15 }`
- **Output**: success message

## 4.8 Get order statuses
- **Method/Route**: `GET /api/mobile/Orders/statuses`
- **Output**: `OrderStatusDto[]`

---

# 5) Customers API (`/customers`)

## 5.1 Get all customers
- **Method/Route**: `GET /api/mobile/customers`
- **Query**: `page`, `pageSize`, `searchTerm`, `restaurantId`
- **Output**: paged `CustomerDto[]`

## 5.2 Get customer by ID
- **Method/Route**: `GET /api/mobile/customers/{id}`
- **Output**: `CustomerDetailDto`

## 5.3 Get customer by phone
- **Method/Route**: `GET /api/mobile/customers/phone/{phone}`
- **Output**: `CustomerDto`

## 5.4 Get customer by email
- **Method/Route**: `GET /api/mobile/customers/email/{email}`
- **Output**: `CustomerDto`

## 5.5 Get customer by user ID
- **Method/Route**: `GET /api/mobile/customers/user/{userId}`
- **Output**: `CustomerDto`

## 5.6 Create customer
- **Method/Route**: `POST /api/mobile/customers`
- **Input Body**:

```json
{
  "restaurantId": 1,
  "externalRef": "APP-1001",
  "name": "John Doe",
  "phone": "0100000000",
  "email": "john@example.com",
  "notes": "VIP",
  "userId": "15"
}
```

- **Output**: `{ customerId, name }`

## 5.7 Update customer
- **Method/Route**: `PUT /api/mobile/customers/{id}`
- **Input Body**: `UpdateCustomerDto`
- **Output**: success message

## 5.8 Delete customer
- **Method/Route**: `DELETE /api/mobile/customers/{id}`
- **Output**: success message

## 5.9 Get customer orders
- **Method/Route**: `GET /api/mobile/customers/{customerId}/orders`
- **Query**: `page`, `pageSize`
- **Output**: paged list of lightweight order objects (`orderId`, `orderStatus`, `totalAmount`, etc.)

---

# 6) Addresses API (`/Addresses`)

## 6.1 Get all addresses
- **Method/Route**: `GET /api/mobile/Addresses`
- **Query**: `page`, `pageSize`, `searchTerm`
- **Output**: paged `AddressDto[]`

## 6.2 Get address by ID
- **Method/Route**: `GET /api/mobile/Addresses/{id}`
- **Output**: `AddressDto`

## 6.3 Get default address
- **Method/Route**: `GET /api/mobile/Addresses/default`
- **Output**: `AddressDto`

## 6.4 Get address count
- **Method/Route**: `GET /api/mobile/Addresses/count`
- **Output**: `{ addressCount }`

## 6.5 Create address
- **Method/Route**: `POST /api/mobile/Addresses`
- **Input Body (`CreateAddressDto`)**:

```json
{
  "userId": 15,
  "label": "Home",
  "city": "Cairo",
  "area": "Nasr City",
  "street": "Street 10",
  "building": "12",
  "floor": "3",
  "apartment": "9",
  "zipCode": "12345",
  "mapUrl": "https://maps...",
  "latitude": 30.0444,
  "longitude": 31.2357,
  "isDefault": true
}
```

- **Output**: `{ addressId, label, isDefault }`
- Latitude and longitude must be provided together. Invalid values return `ADDRESS_COORDINATES_INVALID`.

## 6.6 Update address
- **Method/Route**: `PUT /api/mobile/Addresses/{id}`
- **Input Body (`UpdateAddressDto`)** includes optional `latitude` and `longitude`
- **Output**: success message

## 6.7 Delete address (soft delete)
- **Method/Route**: `DELETE /api/mobile/Addresses/{id}`
- **Output**: success message

## 6.8 Set address as default
- **Method/Route**: `POST /api/mobile/Addresses/{id}/set-default`
- **Output**: success message

## 6.9 Get addresses by city
- **Method/Route**: `GET /api/mobile/Addresses/city/{city}`
- **Output**: `AddressDto[]`

## 6.10 Validate address completeness
- **Method/Route**: `GET /api/mobile/Addresses/{id}/validate`
- **Output**: `{ isComplete, missingFields, hasCoordinates, isMapNavigationReady, addressId }`

---

# 7) Carts API (`/carts`)

## 7.1 Get user carts
- **API Name**: Get User Carts
- **Method/Route**: `GET /api/mobile/carts/user/{userId}`
- **Input Query (optional)**: `page`, `pageSize`, `isActive`
- **Output**: paged `CartDto[]` with items and shared users
- **Mobile call**: `GET /carts/user/15?page=1&pageSize=10`
- **Response Example**:
```json
{
  "isSuccess": true,
  "data": {
    "carts": [
      {
        "id": 1,
        "ownerUserId": 15,
        "ownerUserName": "John Doe",
        "isShared": false,
        "isActive": true,
        "isCheckedOut": false,
        "subTotal": 100.0,
        "discountAmount": 10.0,
        "totalAmount": 90.0,
        "createdAt": "2024-03-15T10:30:00Z",
        "cartItems": []
      }
    ],
    "totalCount": 1,
    "page": 1,
    "pageSize": 10,
    "totalPages": 1
  },
  "message": "Carts retrieved successfully"
}
```

## 7.2 Get cart by ID
- **API Name**: Get Cart By ID
- **Method/Route**: `GET /api/mobile/carts/{id}`
- **Output**: `CartDto` with all items and shared users
- **Mobile call**: `GET /carts/1`

## 7.3 Create cart
- **API Name**: Create Cart
- **Method/Route**: `POST /api/mobile/carts`
- **Input Body (`CartCreateDto`)**:
```json
{
  "ownerId": 15,
  "name": "My Shopping Cart"
}
```
- **Output**: `{ id, ownerId, isShared, isActive, totalAmount }`
- **Mobile call**: `POST /carts`

## 7.4 Add item to cart
- **API Name**: Add Item To Cart
- **Method/Route**: `POST /api/mobile/carts/{cartId}/items`
- **Input Body (`CartItemAddDto`)**:
```json
{
  "itemId": 5,
  "quantity": 2,
  "addedByUserId": 15
}
```
- **Output**: Updated `CartDto` with new item
- **Mobile call**: `POST /carts/1/items`

## 7.5 Update cart item quantity
- **API Name**: Update Cart Item
- **Method/Route**: `PUT /api/mobile/carts/items/{itemId}`
- **Input Body (`CartItemUpdateDto`)**:
```json
{
  "cartItemId": 10,
  "quantity": 3
}
```
- **Output**: Updated `CartDto`
- **Mobile call**: `PUT /carts/items/10`

## 7.6 Remove item from cart
- **API Name**: Remove Cart Item
- **Method/Route**: `DELETE /api/mobile/carts/items/{itemId}`
- **Output**: Updated `CartDto` without the item
- **Mobile call**: `DELETE /carts/items/10`

## 7.7 Share cart with another user
- **API Name**: Share Cart
- **Method/Route**: `POST /api/mobile/carts/{cartId}/share`
- **Input Body (`CartShareDto`)**:
```json
{
  "cartId": 1,
  "userId": 20
}
```
- **Output**: `{ cartId, sharedWithUserId }`
- **Mobile call**: `POST /carts/1/share`

## 7.8 Get cart total
- **API Name**: Get Cart Total
- **Method/Route**: `GET /api/mobile/carts/{cartId}/total`
- **Output**: `{ cartId, subTotal, discountAmount, deliveryCharge, serviceCharge, taxTotal, taxInclusive, totalAmount, itemCount, chargeBreakdown }`
- **Mobile call**: `GET /carts/1/total`

## 7.9 Clear cart
- **API Name**: Clear Cart
- **Method/Route**: `DELETE /api/mobile/carts/{cartId}`
- **Output**: success message
- **Mobile call**: `DELETE /carts/1`

---

# 8) Credit Cards API (`/creditcards`)

## 8.1 Get user payment cards
- **API Name**: Get User Payment Cards
- **Method/Route**: `GET /api/mobile/creditcards/user/{userId}`
- **Input Query (optional)**: `page`, `pageSize`
- **Output**: paged `UserPaymentCardDto[]`
- **Mobile call**: `GET /creditcards/user/15?page=1&pageSize=10`
- **Response Example**:
```json
{
  "isSuccess": true,
  "data": {
    "cards": [
      {
        "id": 1,
        "userId": 15,
        "last4Digits": "1234",
        "brand": "Visa",
        "expiryMonth": 12,
        "expiryYear": 2025,
        "isExpired": false,
        "isDefault": true,
        "createdAt": "2024-01-10T14:30:00Z"
      }
    ],
    "totalCount": 1,
    "page": 1,
    "pageSize": 10,
    "totalPages": 1
  },
  "message": "Payment cards retrieved successfully"
}
```

## 8.2 Get payment card by ID
- **API Name**: Get Payment Card By ID
- **Method/Route**: `GET /api/mobile/creditcards/{id}`
- **Output**: `UserPaymentCardDto`
- **Mobile call**: `GET /creditcards/1`

## 8.3 Get default payment card
- **API Name**: Get Default Payment Card
- **Method/Route**: `GET /api/mobile/creditcards/user/{userId}/default`
- **Output**: `UserPaymentCardDto`
- **Mobile call**: `GET /creditcards/user/15/default`

## 8.4 Add payment card
- **API Name**: Add Payment Card
- **Method/Route**: `POST /api/mobile/creditcards?userId={userId}`
- **Input Body (`AddPaymentCardDto`)**:
```json
{
  "cardToken": "tok_1234567890",
  "last4Digits": "5678",
  "brand": "MasterCard",
  "expiryMonth": 6,
  "expiryYear": 2026,
  "setAsDefault": false
}
```
- **Output**: `UserPaymentCardDto`
- **Mobile call**: `POST /creditcards?userId=15`

## 8.5 Update payment card
- **API Name**: Update Payment Card
- **Method/Route**: `PUT /api/mobile/creditcards/{id}`
- **Input Body (`UpdatePaymentCardDto`)**:
```json
{
  "cardId": 1,
  "isDefault": true
}
```
- **Output**: `UserPaymentCardDto`
- **Mobile call**: `PUT /creditcards/1`

## 8.6 Delete payment card
- **API Name**: Delete Payment Card
- **Method/Route**: `DELETE /api/mobile/creditcards/{id}`
- **Output**: success message
- **Mobile call**: `DELETE /creditcards/1`

---

# 9) Wishlists API (`/wishlists`)

## 9.1 Get user wishlists
- **API Name**: Get User Wishlists
- **Method/Route**: `GET /api/mobile/wishlists/user/{userId}`
- **Input Query (optional)**: `page`, `pageSize`, `isActive`
- **Output**: paged `WishlistDto[]`
- **Mobile call**: `GET /wishlists/user/15?page=1&pageSize=10`
- **Response Example**:
```json
{
  "isSuccess": true,
  "data": {
    "wishlists": [
      {
        "id": 1,
        "userId": 15,
        "name": "My Favorites",
        "isActive": true,
        "createdAt": "2024-02-20T08:15:00Z",
        "updatedAt": "2024-03-15T10:30:00Z"
      }
    ],
    "totalCount": 1,
    "page": 1,
    "pageSize": 10,
    "totalPages": 1
  },
  "message": "Wishlists retrieved successfully"
}
```

## 9.2 Get wishlist by ID
- **API Name**: Get Wishlist By ID
- **Method/Route**: `GET /api/mobile/wishlists/{id}`
- **Output**: `WishlistDetailDto` with items and groups
- **Mobile call**: `GET /wishlists/1`
- **Response Example**:
```json
{
  "isSuccess": true,
  "data": {
    "id": 1,
    "userId": 15,
    "name": "My Favorites",
    "isActive": true,
    "items": [
      {
        "id": 10,
        "itemId": 5,
        "itemName": "Burger",
        "itemCode": "BRG-001",
        "basePrice": 29.99,
        "isAvailable": true,
        "addedAt": "2024-03-15T10:30:00Z"
      }
    ],
    "groups": [
      {
        "id": 1,
        "name": "Fast Food",
        "itemCount": 5
      }
    ]
  },
  "message": "Wishlist retrieved successfully"
}
```

## 9.3 Create wishlist
- **API Name**: Create Wishlist
- **Method/Route**: `POST /api/mobile/wishlists?userId={userId}&name={name}`
- **Output**: `WishlistDto`
- **Mobile call**: `POST /wishlists?userId=15&name=My Favorites`

## 9.4 Add item to wishlist
- **API Name**: Add Item To Wishlist
- **Method/Route**: `POST /api/mobile/wishlists/{wishlistId}/items?itemId={itemId}`
- **Output**: Updated `WishlistDetailDto`
- **Mobile call**: `POST /wishlists/1/items?itemId=5`

## 9.5 Remove item from wishlist
- **API Name**: Remove Item From Wishlist
- **Method/Route**: `DELETE /api/mobile/wishlists/items/{itemId}`
- **Output**: Updated `WishlistDetailDto`
- **Mobile call**: `DELETE /wishlists/items/10`

## 9.6 Get wishlist groups/categories
- **API Name**: Get Wishlist Groups
- **Method/Route**: `GET /api/mobile/wishlists/{wishlistId}/groups`
- **Output**: `WishlistItemGroupDto[]`
- **Mobile call**: `GET /wishlists/1/groups`

## 9.7 Create wishlist group
- **API Name**: Create Wishlist Group
- **Method/Route**: `POST /api/mobile/wishlists/{wishlistId}/groups?name={name}`
- **Output**: `WishlistItemGroupDto`
- **Mobile call**: `POST /wishlists/1/groups?name=Fast Food`

## 9.8 Get wishlist item count
- **API Name**: Get Wishlist Item Count
- **Method/Route**: `GET /api/mobile/wishlists/{wishlistId}/items/count`
- **Output**: `{ wishlistId, itemCount }`
- **Mobile call**: `GET /wishlists/1/items/count`

---

# 10) Order Ratings API (`/orderratings`)

## 10.1 Get order ratings
- **API Name**: Get Order Ratings
- **Method/Route**: `GET /api/mobile/orderratings/order/{orderId}`
- **Input Query (optional)**: `page`, `pageSize`
- **Output**: paged `OrderRatingDto[]`
- **Mobile call**: `GET /orderratings/order/9001?page=1&pageSize=10`
- **Response Example**:
```json
{
  "isSuccess": true,
  "data": {
    "ratings": [
      {
        "id": 1,
        "userId": 15,
        "orderId": 9001,
        "branchId": 1,
        "ratingStars": 5,
        "ratingReasonId": 1,
        "ratingReasonName": "Excellent Service",
        "comment": "Great experience!",
        "createdAt": "2024-03-15T10:30:00Z"
      }
    ],
    "totalCount": 1,
    "page": 1,
    "pageSize": 10,
    "totalPages": 1
  },
  "message": "Order ratings retrieved successfully"
}
```

## 10.2 Get user ratings
- **API Name**: Get User Ratings
- **Method/Route**: `GET /api/mobile/orderratings/user/{userId}`
- **Input Query (optional)**: `page`, `pageSize`, `stars`
- **Output**: paged `OrderRatingDto[]`
- **Mobile call**: `GET /orderratings/user/15?page=1&pageSize=10&stars=5`

## 10.3 Get rating by ID
- **API Name**: Get Rating By ID
- **Method/Route**: `GET /api/mobile/orderratings/{id}`
- **Output**: `OrderRatingDto`
- **Mobile call**: `GET /orderratings/1`

## 10.4 Create order rating
- **API Name**: Create Order Rating
- **Method/Route**: `POST /api/mobile/orderratings`
- **Input Body (`OrderRatingCreateDto`)**:
```json
{
  "userId": 15,
  "orderId": 9001,
  "branchId": 1,
  "ratingStars": 5,
  "ratingReasonId": 1,
  "comment": "Excellent service and fast delivery!"
}
```
- **Output**: `OrderRatingDto`
- **Mobile call**: `POST /orderratings`
- **Notes**: Rating must be 1-5 stars

## 10.5 Get rating reasons
- **API Name**: Get Rating Reasons
- **Method/Route**: `GET /api/mobile/orderratings/reasons/all`
- **Output**: `RatingReasonDto[]`
- **Mobile call**: `GET /orderratings/reasons/all`
- **Response Example**:
```json
{
  "isSuccess": true,
  "data": [
    {
      "id": 1,
      "reason": "Excellent Service",
      "isActive": true
    },
    {
      "id": 2,
      "reason": "Fast Delivery",
      "isActive": true
    }
  ],
  "message": "Rating reasons retrieved successfully"
}
```

## 10.6 Get average order rating
- **API Name**: Get Order Average Rating
- **Method/Route**: `GET /api/mobile/orderratings/order/{orderId}/average`
- **Output**: `{ orderId, averageRating, totalRatings }`
- **Mobile call**: `GET /orderratings/order/9001/average`

---

# 11) Rewards & Vouchers API (`/rewards`)

## 11.1 Get all available rewards
- **API Name**: Get All Rewards
- **Method/Route**: `GET /api/mobile/rewards`
- **Input Query (optional)**: `page`, `pageSize`, `isActive`
- **Output**: paged `RewardSummaryDto[]`
- **Mobile call**: `GET /rewards?page=1&pageSize=10&isActive=true`
- **Response Example**:
```json
{
  "isSuccess": true,
  "data": {
    "rewards": [
      {
        "id": 1,
        "name": "Free Burger",
        "description": "Get a free burger",
        "pointsRequired": 500,
        "monetaryValue": 25.0,
        "rewardType": "Item",
        "startDate": "2024-01-01T00:00:00Z",
        "expiryDate": "2024-12-31T23:59:59Z",
        "isExpired": false,
        "isActive": true
      }
    ],
    "totalCount": 5,
    "page": 1,
    "pageSize": 10,
    "totalPages": 1
  },
  "message": "Rewards retrieved successfully"
}
```

## 11.2 Get user reward summary
- **API Name**: Get User Reward Summary
- **Method/Route**: `GET /api/mobile/rewards/user/{userId}/summary`
- **Output**: `UserRewardsSummaryDto`
- **Mobile call**: `GET /rewards/user/15/summary`
- **Response Example**:
```json
{
  "isSuccess": true,
  "data": {
    "userId": 15,
    "totalPoints": 750,
    "activeRewards": [
      {
        "id": 1,
        "rewardId": 1,
        "pointsEarned": 250,
        "isRedeemed": false
      }
    ],
    "redeemedRewards": [
      {
        "id": 2,
        "rewardId": 2,
        "pointsEarned": 500,
        "isRedeemed": true,
        "redeemedAt": "2024-02-15T10:30:00Z"
      }
    ],
    "activeVouchers": [
      {
        "id": 1,
        "name": "Summer Discount",
        "code": "SUMMER20",
        "voucherValue": 20.0
      }
    ]
  },
  "message": "User rewards summary retrieved successfully"
}
```

## 11.3 Validate voucher
- **API Name**: Validate Voucher
- **Method/Route**: `POST /api/mobile/rewards/vouchers/validate`
- **Input Body (`ValidateVoucherDto`)**:
```json
{
  "code": "SUMMER20",
  "cartTotal": 100.0
}
```
- **Output**: `VoucherValidationResultDto`
- **Mobile call**: `POST /rewards/vouchers/validate`
- **Response Example**:
```json
{
  "isSuccess": true,
  "data": {
    "isValid": true,
    "message": "Voucher is valid",
    "voucher": {
      "id": 1,
      "name": "Summer Discount",
      "code": "SUMMER20",
      "voucherValue": 20.0,
      "isActive": true,
      "isExpired": false
    },
    "applicableValue": 20.0
  },
  "message": "Voucher is valid"
}
```

## 11.4 Apply voucher to user
- **API Name**: Apply Voucher
- **Method/Route**: `POST /api/mobile/rewards/vouchers/apply`
- **Input Body (`ApplyVoucherDto`)**:
```json
{
  "userId": 15,
  "voucherCode": "SUMMER20"
}
```
- **Output**: `{ voucherId, code }`
- **Mobile call**: `POST /rewards/vouchers/apply`

## 11.5 Get user vouchers
- **API Name**: Get User Vouchers
- **Method/Route**: `GET /api/mobile/rewards/user/{userId}/vouchers`
- **Input Query (optional)**: `page`, `pageSize`
- **Output**: paged `VoucherDto[]`
- **Mobile call**: `GET /rewards/user/15/vouchers?page=1&pageSize=10`

## 11.6 Get referral code
- **API Name**: Get User Referral Code
- **Method/Route**: `GET /api/mobile/rewards/referral/user/{userId}`
- **Output**: `ReferralCodeDto`
- **Mobile call**: `GET /rewards/referral/user/15`
- **Response Example**:
```json
{
  "isSuccess": true,
  "data": {
    "id": 1,
    "userId": 15,
    "code": "REF-JOHN-2024",
    "isActive": true,
    "referralCount": 5,
    "totalRewardEarned": 100.0,
    "createdAt": "2024-01-10T08:00:00Z"
  },
  "message": "User referral code retrieved successfully"
}
```

---

# 12) User Profiles API (`/userprofiles`)

## 12.1 Get user profile
- **API Name**: Get User Profile
- **Method/Route**: `GET /api/mobile/userprofiles/{id}`
- **Output**: `UserProfileDto`
- **Mobile call**: `GET /userprofiles/15`
- **Response Example**:
```json
{
  "isSuccess": true,
  "data": {
    "id": 15,
    "fullName": "John Doe",
    "preferredLanguage": "en",
    "isActive": true,
    "createdAt": "2023-06-10T12:00:00Z",
    "updatedAt": "2024-03-15T10:30:00Z"
  },
  "message": "User profile retrieved successfully"
}
```

## 12.2 Get user profile details
- **API Name**: Get User Profile Details
- **Method/Route**: `GET /api/mobile/userprofiles/{id}/details`
- **Output**: `UserProfileDetailDto`
- **Mobile call**: `GET /userprofiles/15/details`
- **Response Example**:
```json
{
  "isSuccess": true,
  "data": {
    "id": 15,
    "fullName": "John Doe",
    "preferredLanguage": "en",
    "isActive": true,
    "totalOrders": 12,
    "totalPoints": 1500,
    "lastOrderDate": "2024-03-10T14:30:00Z",
    "createdAt": "2023-06-10T12:00:00Z"
  },
  "message": "User profile details retrieved successfully"
}
```

## 12.3 Update user profile
- **API Name**: Update User Profile
- **Method/Route**: `PUT /api/mobile/userprofiles/{id}`
- **Input Body (`UpdateUserProfileDto`)**:
```json
{
  "userId": 15,
  "fullName": "John Smith",
  "preferredLanguage": "en"
}
```
- **Output**: `UserProfileDto`
- **Mobile call**: `PUT /userprofiles/15`

## 12.4 Get user profile statistics
- **API Name**: Get User Profile Statistics
- **Method/Route**: `GET /api/mobile/userprofiles/{id}/statistics`
- **Output**: Statistics object
- **Mobile call**: `GET /userprofiles/15/statistics`
- **Response Example**:
```json
{
  "isSuccess": true,
  "data": {
    "userId": 15,
    "totalOrders": 12,
    "completedOrders": 10,
    "totalPoints": 1500,
    "walletBalance": 75.50,
    "savedAddresses": 3,
    "savedPaymentMethods": 2,
    "accountCreatedDate": "2023-06-10T12:00:00Z"
  },
  "message": "User profile statistics retrieved successfully"
}
```

## 12.5 Get user order history
- **API Name**: Get User Order History
- **Method/Route**: `GET /api/mobile/userprofiles/{userId}/orders`
- **Input Query (optional)**: `page`, `pageSize`, `status`
- **Output**: paged order list
- **Mobile call**: `GET /userprofiles/15/orders?page=1&pageSize=10&status=completed`

---

## Notes for Mobile Team

1. **Authentication**: All endpoints require valid JWT Bearer token in the Authorization header.
2. **Response Format**: All responses follow the standardized ApiResponse wrapper format.
3. **Pagination**: For paged endpoints, always check `totalPages` before requesting next page.
4. **Timestamps**: All dates/times are in ISO 8601 UTC format. Convert to local timezone on client.
5. **Error Handling**: Always check `isSuccess` flag before accessing `data`. Use `message` field for user-facing errors.
6. **Rate Limiting**: Recommended to implement client-side rate limiting to avoid API throttling.
7. **Caching**: Consider caching frequently accessed data (rewards, rating reasons) for offline support.
8. **Soft Deletes**: Deleted items are not returned by the API (IsDeleted flag is handled server-side).

### Quick Integration Checklist

- [ ] Create a shared API service layer to handle all HTTP calls
- [ ] Implement proper error handling and retry logic
- [ ] Cache static data (rating reasons, transaction types, etc.)
- [ ] Handle JWT token refresh/expiry
- [ ] Implement offline-first strategy where applicable
- [ ] Test pagination with various page sizes
- [ ] Validate all input before sending to API
- [ ] Log API errors for debugging (without sensitive data)
- [ ] Handle network timeouts gracefully
- [ ] Display user-friendly error messages from the API response
## Marketing placement

Authenticated mobile clients can request restaurant-scoped promotional sections:

- `GET /api/mobile/restaurants/{restaurantId}/marketing/offers?take=20&lang=en`
- `GET /api/mobile/restaurants/{restaurantId}/marketing/banners?take=10&lang=en`
- `GET /api/mobile/restaurants/{restaurantId}/marketing/popups?take=10&lang=en`

Each response contains separate `items` and `bundles` arrays. Results are limited to the requested restaurant, matching placement flag, active/available records, and non-deleted records. Menu item and bundle payloads include `isOffer`, `isBanner`, and `isPopup`. Translation selection uses the requested language, restaurant default language, then the first available translation.

When the restaurant disables the requested feature, the endpoint returns HTTP `403`:

```json
{
  "isSuccess": false,
  "errorCode": "FEATURE_DISABLED",
  "feature": "Offers",
  "restaurantId": 1,
  "message": "Offers are disabled for this restaurant."
}
```
# Shared Cart / Group Cart

See `SHARED_CART_API.md` for full request/response examples.

- `POST /api/mobile/shared-carts`
- `GET /api/mobile/shared-carts/{cartId}`
- `GET /api/mobile/shared-carts/me`
- `POST /api/mobile/shared-carts/join`
- `POST /api/mobile/shared-carts/{cartId}/leave`
- `POST /api/mobile/shared-carts/{cartId}/participants/{userId}/remove`
- `POST /api/mobile/shared-carts/{cartId}/items`
- `PUT /api/mobile/shared-carts/{cartId}/items/{itemId}`
- `DELETE /api/mobile/shared-carts/{cartId}/items/{itemId}`
- `POST /api/mobile/shared-carts/{cartId}/my-voucher`
- `DELETE /api/mobile/shared-carts/{cartId}/my-voucher`
- `GET /api/mobile/shared-carts/{cartId}/my-share`
- `POST /api/mobile/shared-carts/{cartId}/payments`
- `POST /api/mobile/shared-carts/{cartId}/payments/{paymentId}/confirm`
- `POST /api/mobile/shared-carts/{cartId}/submit-order`
- `POST /api/mobile/shared-carts/{cartId}/cancel`
---

# Support Types API (`/support-types`)

Detailed docs:

- `SUPPORT_TYPES.md`
- `SUPPORT_TYPES_API.md`

## List support types

- **Method/Route**: `GET /api/mobile/support-types?restaurantId=1`
- **Auth**: Bearer token required
- **Output**: Nested parent/child support type tree.

## Get child support types

- **Method/Route**: `GET /api/mobile/support-types/{parentId}/children?restaurantId=1`
- **Auth**: Bearer token required
- **Output**: Direct children for a parent support type.

## Create official support type

- **Method/Route**: `POST /api/mobile/support-types`
- **Auth**: Bearer token with `Admin`, `SuperUser`, or `Manager`
- **Output**: Created support type.

Ticket creation continues to accept `categoryId`; new clients may send `supportTypeId` as an alias.
