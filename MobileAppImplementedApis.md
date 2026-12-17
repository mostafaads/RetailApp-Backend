# Mobile APIs - Implemented Endpoints Reference

This file documents implemented endpoints under `api/mobile/*` based on the current controller code.

## Common Contract

- **Response wrapper**: all endpoints return `ApiResponse<T>` with:
  - `isSuccess`
  - `data`
  - `message`
- **Authentication**: `Auth` means JWT bearer token required. `Anon` means `[AllowAnonymous]`.
- **Authorization header** (for `Auth`): `Authorization: Bearer <token>`
- **Pagination pattern** (where applicable): `page`, `pageSize` query parameters and paged object in `data`.
- **Null request normalization**: on mobile endpoints, null request payload values are normalized to empty values by `MobileNullRequestNormalizationFilter`.

## Endpoint Catalog

### Addresses

| Method | Route | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/api/mobile/Addresses` | Auth | `[FromQuery] int page = 1, [FromQuery] int pageSize = 10, [FromQuery] string? searchTerm = null` | `ApiResponse` from action `GetAllAddresses` |
| POST | `/api/mobile/Addresses` | Auth | `[FromBody] CreateAddressDto request` | `ApiResponse` from action `CreateAddress` |
| DELETE | `/api/mobile/Addresses/{id}` | Auth | `int id` | `ApiResponse` from action `DeleteAddress` |
| GET | `/api/mobile/Addresses/{id}` | Auth | `int id` | `ApiResponse` from action `GetAddressById` |
| PUT | `/api/mobile/Addresses/{id}` | Auth | `int id, [FromBody] UpdateAddressDto request` | `ApiResponse` from action `UpdateAddress` |
| POST | `/api/mobile/Addresses/{id}/set-default` | Auth | `int id` | `ApiResponse` from action `SetDefaultAddress` |
| GET | `/api/mobile/Addresses/{id}/validate` | Auth | `int id` | `ApiResponse` from action `ValidateAddress` |
| GET | `/api/mobile/Addresses/city/{city}` | Auth | `string city` | `ApiResponse` from action `GetAddressesByCity` |
| GET | `/api/mobile/Addresses/count` | Auth | `None` | `ApiResponse` from action `GetUserAddressCount` |
| GET | `/api/mobile/Addresses/default` | Auth | `None` | `ApiResponse` from action `GetDefaultAddress` |

### Auth

| Method | Route | Auth | Request | Response |
|---|---|---|---|---|
| POST | `/api/mobile/auth/forgot-password` | Anon | `[FromBody] ForgotPasswordRequest request` | `ApiResponse` from action `ForgotPassword` |
| POST | `/api/mobile/auth/login` | Anon | `[FromBody] MobileLoginRequest request` | `ApiResponse` from action `Login` |
| POST | `/api/mobile/auth/login/phone` | Anon | `[FromBody] PhoneLoginRequest request` | `ApiResponse` from action `PhoneLogin` |
| POST | `/api/mobile/auth/logout` | Auth | `[FromBody] RefreshTokenRequest request` | `ApiResponse` from action `Logout` |
| POST | `/api/mobile/auth/me` | Auth | `None` | `ApiResponse` from action `Me` |
| POST | `/api/mobile/auth/refresh` | Anon | `[FromBody] RefreshTokenRequest request` | `ApiResponse` from action `Refresh` |
| POST | `/api/mobile/auth/register` | Anon | `[FromBody] MobileRegisterRequest request` | `ApiResponse` from action `Register` |
| POST | `/api/mobile/auth/resend-otp` | Anon | `[FromBody] PhoneLoginRequest request` | `ApiResponse` from action `ResendOtp` |
| POST | `/api/mobile/auth/reset-password` | Anon | `[FromBody] ResetPasswordRequest request` | `ApiResponse` from action `ResetPassword` |
| GET | `/api/mobile/auth/social-providers` | Anon | `None` | Configured Google/Facebook public provider settings |
| POST | `/api/mobile/auth/social-login` | Anon | `[FromBody] SocialLoginRequest request` | Verified Google/Facebook login/register and JWT response |
| POST | `/api/mobile/auth/social/google` | Anon | `[FromBody] GoogleLoginRequest request` | `ApiResponse` from action `GoogleLogin` |
| POST | `/api/mobile/auth/link-social-login` | Auth | `[FromBody] SocialLoginRequest request` | Verify provider token and link it to current user |
| DELETE | `/api/mobile/auth/social-login/{provider}` | Auth | `provider` | Unlink Google/Facebook login if another login method remains |
| POST | `/api/mobile/auth/verify-otp` | Anon | `[FromBody] VerifyOtpRequest request` | `ApiResponse` from action `VerifyOtp` |

### Cart

| Method | Route | Auth | Request | Response |
|---|---|---|---|---|
| DELETE | `/api/mobile/cart` | Auth | `None` | `ApiResponse` from action `ClearCart` |
| GET | `/api/mobile/cart` | Auth | `None` | `ApiResponse` from action `GetCurrentUserCart` |
| POST | `/api/mobile/cart/import/{shareCode}` | Auth | `string shareCode` | `ApiResponse` from action `ImportCart` |
| POST | `/api/mobile/cart/items` | Auth | `[FromBody] AddCartItemRequest request` | `ApiResponse` from action `AddItem` |
| DELETE | `/api/mobile/cart/items/{cartItemId}` | Auth | `int cartItemId` | `ApiResponse` from action `RemoveCartItem` |
| PUT | `/api/mobile/cart/items/{cartItemId}` | Auth | `int cartItemId, [FromBody] UpdateCartItemRequest request` | `ApiResponse` from action `UpdateCartItem` |
| POST | `/api/mobile/cart/share` | Auth | `None` | `ApiResponse` from action `ShareCart` |
| GET | `/api/mobile/cart/summary` | Auth | `None` | `ApiResponse` from action `GetSummary` |

### Carts

| Method | Route | Auth | Request | Response |
|---|---|---|---|---|
| POST | `/api/mobile/Carts` | Auth | `[FromBody] CartCreateDto request` | `ApiResponse` from action `CreateCart` |
| DELETE | `/api/mobile/Carts/{cartId}` | Auth | `int cartId` | `ApiResponse` from action `ClearCart` |
| POST | `/api/mobile/Carts/{cartId}/items` | Auth | `int cartId, [FromBody] CartItemAddDto request` | `ApiResponse` from action `AddItemToCart` |
| POST | `/api/mobile/Carts/{cartId}/share` | Auth | `int cartId, [FromBody] CartShareDto request` | `ApiResponse` from action `ShareCart` |
| GET | `/api/mobile/Carts/{cartId}/total` | Auth | `int cartId` | `ApiResponse` from action `GetCartTotal` |
| GET | `/api/mobile/Carts/{id}` | Auth | `int id` | `ApiResponse` from action `GetCartById` |
| DELETE | `/api/mobile/Carts/items/{itemId}` | Auth | `int itemId` | `ApiResponse` from action `RemoveCartItem` |
| PUT | `/api/mobile/Carts/items/{itemId}` | Auth | `int itemId, [FromBody] CartItemUpdateDto request` | `ApiResponse` from action `UpdateCartItem` |
| GET | `/api/mobile/Carts/user` | Auth | `[FromQuery] int page = 1, [FromQuery] int pageSize = 10, [FromQuery] bool? isActive = null` | `ApiResponse` from action `GetUserCarts` |

### CreditCards

| Method | Route | Auth | Request | Response |
|---|---|---|---|---|
| POST | `/api/mobile/CreditCards` | Auth | `[FromBody] AddPaymentCardDto request` | `ApiResponse` from action `AddPaymentCard` |
| DELETE | `/api/mobile/CreditCards/{id}` | Auth | `int id` | `ApiResponse` from action `DeletePaymentCard` |
| GET | `/api/mobile/CreditCards/{id}` | Auth | `int id` | `ApiResponse` from action `GetPaymentCardById` |
| PUT | `/api/mobile/CreditCards/{id}` | Auth | `int id, [FromBody] UpdatePaymentCardDto request` | `ApiResponse` from action `UpdatePaymentCard` |
| GET | `/api/mobile/CreditCards/user` | Auth | `[FromQuery] int page = 1, [FromQuery] int pageSize = 10` | `ApiResponse` from action `GetUserPaymentCards` |
| GET | `/api/mobile/CreditCards/user/default` | Auth | `None` | `ApiResponse` from action `GetDefaultPaymentCard` |

### Customers

| Method | Route | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/api/mobile/Customers` | Auth | `[FromQuery] int page = 1, [FromQuery] int pageSize = 10, [FromQuery] string? searchTerm = null, [FromQuery] int? restaurantId = null` | `ApiResponse` from action `GetAllCustomers` |
| POST | `/api/mobile/Customers` | Auth | `[FromBody] CreateCustomerDto request` | `ApiResponse` from action `CreateCustomer` |
| DELETE | `/api/mobile/Customers/{id}` | Auth | `int id` | `ApiResponse` from action `DeleteCustomer` |
| GET | `/api/mobile/Customers/{id}` | Auth | `int id` | `ApiResponse` from action `GetCustomerById` |
| PUT | `/api/mobile/Customers/{id}` | Auth | `int id, [FromBody] UpdateCustomerDto request` | `ApiResponse` from action `UpdateCustomer` |
| GET | `/api/mobile/Customers/email/{email}` | Auth | `string email` | `ApiResponse` from action `GetCustomerByEmail` |
| GET | `/api/mobile/Customers/orders` | Auth | `[FromQuery] int page = 1, [FromQuery] int pageSize = 10` | `ApiResponse` from action `GetCustomerOrders` |
| GET | `/api/mobile/Customers/phone/{phone}` | Auth | `string phone` | `ApiResponse` from action `GetCustomerByPhone` |
| GET | `/api/mobile/Customers/user` | Auth | `None` | `ApiResponse` from action `GetCustomerByUserId` |

### Discounts

| Method | Route | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/api/mobile/Discounts/active` | Anon | `[FromQuery] int? restaurantId = null` | `ApiResponse` from action `GetActiveDiscounts` |
| POST | `/api/mobile/Discounts/calculate` | Anon | `[FromBody] CalculateDiscountsRequestDto request` | `ApiResponse` from action `CalculateDiscounts` |

### Favorites

| Method | Route | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/api/mobile/Favorites` | Auth | `[FromQuery] int page = 1, [FromQuery] int pageSize = 10` | `ApiResponse` from action `GetUserFavorites` |
| POST | `/api/mobile/Favorites` | Auth | `[FromBody] AddFavoriteDto request` | `ApiResponse` from action `AddFavorite` |
| DELETE | `/api/mobile/Favorites/{menuItemId}` | Auth | `int menuItemId` | `ApiResponse` from action `RemoveFavorite` |
| GET | `/api/mobile/Favorites/check/{menuItemId}` | Auth | `int menuItemId` | `ApiResponse` from action `CheckFavorite` |
| POST | `/api/mobile/Favorites/check-bulk` | Auth | `[FromBody] FavoritesCheckBulkDto request` | `ApiResponse` from action `CheckBulkFavorites` |
| GET | `/api/mobile/Favorites/ids` | Auth | `None` | `ApiResponse` from action `GetFavoriteIds` |

### Menu

| Method | Route | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/api/mobile/menu/bundles` | Auth | `[FromQuery] int restaurantId, [FromQuery] string? lang = null` | `ApiResponse` from action `GetBundles` |
| GET | `/api/mobile/menu/bundles/{id}` | Auth | `int id, [FromQuery] string? lang = null` | `ApiResponse` from action `GetBundleDetails` |
| GET | `/api/mobile/menu/categories` | Auth | `[FromQuery] int restaurantId, [FromQuery] string? lang = null` | `ApiResponse` from action `GetCategories` |
| GET | `/api/mobile/menu/items/{id}` | Auth | `int id, [FromQuery] string? lang = null` | `ApiResponse` from action `GetItemDetails` |
| GET | `/api/mobile/menu/items/{id}/ingredients` | Auth | `int id, [FromQuery] string? lang = null` | `ApiResponse` from action `GetItemIngredients` |
| GET | `/api/mobile/menu/items/{id}/modifiers` | Auth | `int id, [FromQuery] string? lang = null` | `ApiResponse` from action `GetItemModifiers` |
| GET | `/api/mobile/menu/search` | Auth | `[FromQuery] string query, [FromQuery] int restaurantId, [FromQuery] string? lang = null` | `ApiResponse` from action `SearchMenu` |

### Notifications

| Method | Route | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/api/mobile/Notifications` | Auth | `[FromQuery] int page = 1, [FromQuery] int pageSize = 10` | `ApiResponse` from action `GetMyNotifications` |
| PUT | `/api/mobile/Notifications/{id:long}/read` | Auth | `long id` | `ApiResponse` from action `MarkAsRead` |
| PUT | `/api/mobile/Notifications/read-all` | Auth | `None` | `ApiResponse` from action `MarkAllAsRead` |
| POST | `/api/mobile/Notifications/register-device` | Auth | `[FromBody] RegisterDeviceTokenDto request` | `ApiResponse` from action `RegisterDevice` |
| GET | `/api/mobile/Notifications/unread-count` | Auth | `None` | `ApiResponse` from action `GetUnreadCount` |

### OrderRatings

| Method | Route | Auth | Request | Response |
|---|---|---|---|---|
| POST | `/api/mobile/ratings/order` | Auth | `[FromBody] OrderRatingCreateDto request` | `ApiResponse` from action `RateOrder` |
| GET | `/api/mobile/ratings/order/{orderId:long}` | Auth | `long orderId` | `ApiResponse` from action `GetOrderRating` |
| GET | `/api/mobile/ratings/order/{orderId:long}/items` | Auth | `long orderId` | `ApiResponse` from action `GetOrderItemRatings` |
| PUT | `/api/mobile/ratings/order/{ratingId:int}` | Auth | `int ratingId, [FromBody] OrderRatingUpdateDto request` | `ApiResponse` from action `UpdateOrderRating` |
| POST | `/api/mobile/ratings/order-item` | Auth | `[FromBody] OrderItemRatingCreateDto request` | `ApiResponse` from action `RateOrderItem` |
| GET | `/api/mobile/ratings/reasons` | Anon | `[FromQuery] int? branchId = null` | `ApiResponse` from action `GetRatingReasons` |

### Orders

| Method | Route | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/api/mobile/Orders` | Auth | `[FromQuery] int page = 1, [FromQuery] int pageSize = 10, [FromQuery] string? searchTerm = null, [FromQuery] int? restaurantId = null, [FromQuery] string? status = null, [FromQuery] DateTime? dateFrom = null, [FromQuery] DateTime? dateTo = null` | `ApiResponse` from action `GetAllOrders` |
| POST | `/api/mobile/Orders` | Auth | `[FromBody] CreateOrderDto request` | `ApiResponse` from action `CreateOrder` |
| GET | `/api/mobile/Orders/{id}` | Auth | `long id` | `ApiResponse` from action `GetOrderById` |
| POST | `/api/mobile/Orders/{orderId}/cancel` | Auth | `long orderId, [FromBody] CancelOrderDto? request` | `ApiResponse` from action `CancelOrder` |
| PUT | `/api/mobile/Orders/{orderId}/status` | Auth | `long orderId, [FromBody] UpdateOrderStatusDto request` | `ApiResponse` from action `UpdateOrderStatus` |
| GET | `/api/mobile/Orders/{orderId}/status-logs` | Auth | `long orderId` | `ApiResponse` from action `GetOrderStatusLogs` |
| GET | `/api/mobile/Orders/my-orders` | Auth | `[FromQuery] int page = 1, [FromQuery] int pageSize = 10, [FromQuery] string? status = null` | `ApiResponse` from action `GetMyOrders` |
| GET | `/api/mobile/Orders/statuses` | Auth | `None` | `ApiResponse` from action `GetOrderStatuses` |

Orders payload compatibility notes:
- `CreateOrderItemDto` supports `menuItemVariantId` and validates menu-item ownership.
- `OrderDetailDto.orderItems[]` returns `menuItemVariantId`, `stockItemVariantLineId`, `variantCodeSnapshot`, and `variantNameSnapshot`.
- Create-order variant errors are surfaced via stable keys:
  - `OrderVariant_NotFoundForMenuItem`
  - `OrderVariant_RequiredForVariantLinesMode`
  - `OrderVariant_LineUnavailable`
  - `OrderVariant_InsufficientStock`

### Referrals

| Method | Route | Auth | Request | Response |
|---|---|---|---|---|
| POST | `/api/mobile/Referrals/apply` | Anon | `[FromBody] ApplyReferralCodeDto request` | `ApiResponse` from action `ApplyReferralCode` |
| GET | `/api/mobile/Referrals/code` | Auth | `None` | `ApiResponse` from action `GetReferralCode` |
| GET | `/api/mobile/Referrals/stats` | Auth | `None` | `ApiResponse` from action `GetReferralStats` |

### Restaurants

| Method | Route | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/api/mobile/restaurants` | Auth | `None` | `ApiResponse` from action `GetRestaurants` |
| GET | `/api/mobile/restaurants/{id}` | Auth | `int id` | `ApiResponse` from action `GetRestaurantById` |
| GET | `/api/mobile/restaurants/{id}/branches` | Auth | `int id` | `ApiResponse` from action `GetRestaurantBranches` |

### Rewards

| Method | Route | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/api/mobile/Rewards` | Auth | `[FromQuery] int page = 1, [FromQuery] int pageSize = 10, [FromQuery] bool? isActive = true` | `ApiResponse` from action `GetAllRewards` |
| GET | `/api/mobile/Rewards/available` | Auth | `[FromQuery] int? restaurantId, [FromQuery] int page = 1, [FromQuery] int pageSize = 10` | `ApiResponse` from action `GetAvailableRewards` |
| GET | `/api/mobile/Rewards/balance` | Auth | `None` | `ApiResponse` from action `GetUserPointsBalance` |
| GET | `/api/mobile/Rewards/history` | Auth | `[FromQuery] int page = 1, [FromQuery] int pageSize = 10` | `ApiResponse` from action `GetPointsHistory` |
| POST | `/api/mobile/Rewards/redeem` | Auth | `[FromBody] RedeemRewardDto request` | `ApiResponse` from action `RedeemReward` |
| GET | `/api/mobile/Rewards/referral/user` | Auth | `None` | `ApiResponse` from action `GetUserReferralCode` |
| GET | `/api/mobile/Rewards/summary` | Auth | `None` | `ApiResponse` from action `GetUserRewardsSummary` |
| GET | `/api/mobile/Rewards/user` | Auth | `[FromQuery] int page = 1, [FromQuery] int pageSize = 10` | `ApiResponse` from action `GetUserEarnedRewards` |
| GET | `/api/mobile/Rewards/user/vouchers` | Auth | `[FromQuery] int page = 1, [FromQuery] int pageSize = 10` | `ApiResponse` from action `GetUserVouchers` |
| POST | `/api/mobile/Rewards/vouchers/apply` | Auth | `[FromBody] ApplyVoucherDto request` | `ApiResponse` from action `ApplyVoucher` |
| POST | `/api/mobile/Rewards/vouchers/validate` | Auth | `[FromBody] ValidateVoucherDto request` | `ApiResponse` from action `ValidateVoucher` |

### StockNotifications

| Method | Route | Auth | Request | Response |
|---|---|---|---|---|
| DELETE | `/api/mobile/StockNotifications/{menuItemId:int}` | Auth | `int menuItemId, [FromQuery] string? variantName = null` | `ApiResponse` from action `Unsubscribe` |
| GET | `/api/mobile/StockNotifications/check/{menuItemId:int}` | Auth | `int menuItemId, [FromQuery] string? variantName = null` | `ApiResponse` from action `CheckSubscription` |
| GET | `/api/mobile/StockNotifications/my-subscriptions` | Auth | `[FromQuery] int page = 1, [FromQuery] int pageSize = 10` | `ApiResponse` from action `GetMySubscriptions` |
| POST | `/api/mobile/StockNotifications/subscribe` | Auth | `[FromBody] StockNotificationSubscribeDto request` | `ApiResponse` from action `Subscribe` |

### SupportTickets

| Method | Route | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/api/mobile/SupportTickets` | Auth | `[FromQuery] int page = 1, [FromQuery] int pageSize = 10, [FromQuery] int? categoryId = null, [FromQuery] int? statusId = null, [FromQuery] string? searchTerm = null` | `ApiResponse` from action `GetMyTickets` |
| POST | `/api/mobile/SupportTickets` | Auth | `[FromBody] CreateSupportTicketDto request` | `ApiResponse` from action `CreateTicket` |
| GET | `/api/mobile/SupportTickets/{id}` | Auth | `int id` | `ApiResponse` from action `GetTicketById` |
| PUT | `/api/mobile/SupportTickets/{id}` | Auth | `int id, [FromBody] UpdateSupportTicketDto request` | `ApiResponse` from action `UpdateTicket` |
| POST | `/api/mobile/SupportTickets/{id}/close` | Auth | `int id, [FromBody] CloseTicketDto? request` | `ApiResponse` from action `CloseTicket` |
| PUT | `/api/mobile/SupportTickets/{id}/status` | Auth | `int id, [FromBody] UpdateTicketStatusDto request` | `ApiResponse` from action `UpdateTicketStatus` |
| GET | `/api/mobile/SupportTickets/{ticketId}/attachments` | Auth | `int ticketId` | `ApiResponse` from action `GetTicketAttachments` |
| POST | `/api/mobile/SupportTickets/{ticketId}/attachments` | Auth | `int ticketId, [FromForm] UploadSupportTicketAttachmentDto request` | `ApiResponse` from action `UploadAttachment` |
| GET | `/api/mobile/SupportTickets/{ticketId}/messages` | Auth | `int ticketId` | `ApiResponse` from action `GetTicketMessages` |
| POST | `/api/mobile/SupportTickets/{ticketId}/messages` | Auth | `int ticketId, [FromBody] AddTicketMessageDto request` | `ApiResponse` from action `AddMessage` |
| GET | `/api/mobile/SupportTickets/all` | Auth | `[FromQuery] int page = 1, [FromQuery] int pageSize = 10, [FromQuery] int? userId = null, [FromQuery] int? categoryId = null, [FromQuery] int? statusId = null, [FromQuery] int? priorityId = null, [FromQuery] string? searchTerm = null, [FromQuery] DateTime? dateFrom = null, [FromQuery] DateTime? dateTo = null` | `ApiResponse` from action `GetAllTickets` |
| GET | `/api/mobile/SupportTickets/categories` | Anon | `None` | `ApiResponse` from action `GetCategories` |
| GET | `/api/mobile/SupportTickets/number/{ticketNumber}` | Auth | `string ticketNumber` | `ApiResponse` from action `GetTicketByNumber` |
| GET | `/api/mobile/SupportTickets/priorities` | Anon | `None` | `ApiResponse` from action `GetPriorities` |
| GET | `/api/mobile/SupportTickets/statuses` | Anon | `None` | `ApiResponse` from action `GetStatuses` |
| GET | `/api/mobile/SupportTickets/summary` | Auth | `None` | `ApiResponse` from action `GetMyTicketSummary` |
| GET | `/api/mobile/SupportTickets/user` | Auth | `[FromQuery] int page = 1, [FromQuery] int pageSize = 10, [FromQuery] int? statusId = null` | `ApiResponse` from action `GetTicketsByUserId` |
| GET | `/api/mobile/SupportTickets/user/summary` | Auth | `None` | `ApiResponse` from action `GetUserTicketSummary` |

### Transactions

| Method | Route | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/api/mobile/Transactions` | Auth | `[FromQuery] int page = 1, [FromQuery] int pageSize = 10, [FromQuery] int? transactionTypeId = null, [FromQuery] int? transactionStatusId = null, [FromQuery] DateTime? dateFrom = null, [FromQuery] DateTime? dateTo = null` | `ApiResponse` from action `GetMyTransactions` |
| POST | `/api/mobile/Transactions` | Auth | `[FromBody] CreateTransactionDto request` | `ApiResponse` from action `CreateTransaction` |
| GET | `/api/mobile/Transactions/{id}` | Auth | `int id` | `ApiResponse` from action `GetTransactionById` |
| POST | `/api/mobile/Transactions/{id}/cancel` | Auth | `int id, [FromBody] CancelTransactionDto? request` | `ApiResponse` from action `CancelTransaction` |
| POST | `/api/mobile/Transactions/{id}/refund` | Auth | `int id, [FromBody] RefundTransactionDto? request` | `ApiResponse` from action `RefundTransaction` |
| PUT | `/api/mobile/Transactions/{id}/status` | Auth | `int id, [FromBody] UpdateTransactionStatusDto request` | `ApiResponse` from action `UpdateTransactionStatus` |
| GET | `/api/mobile/Transactions/all` | Auth | `[FromQuery] int page = 1, [FromQuery] int pageSize = 10, [FromQuery] int? userId = null, [FromQuery] int? orderId = null, [FromQuery] int? transactionTypeId = null, [FromQuery] int? transactionStatusId = null, [FromQuery] DateTime? dateFrom = null, [FromQuery] DateTime? dateTo = null` | `ApiResponse` from action `GetAllTransactions` |
| GET | `/api/mobile/Transactions/order/{orderId}` | Auth | `int orderId` | `ApiResponse` from action `GetTransactionsByOrderId` |
| GET | `/api/mobile/Transactions/payment-methods` | Anon | `None` | `ApiResponse` from action `GetPaymentMethods` |
| GET | `/api/mobile/Transactions/statuses` | Anon | `None` | `ApiResponse` from action `GetTransactionStatuses` |
| GET | `/api/mobile/Transactions/summary` | Auth | `None` | `ApiResponse` from action `GetMyTransactionSummary` |
| GET | `/api/mobile/Transactions/types` | Anon | `None` | `ApiResponse` from action `GetTransactionTypes` |
| GET | `/api/mobile/Transactions/user` | Auth | `[FromQuery] int page = 1, [FromQuery] int pageSize = 10` | `ApiResponse` from action `GetTransactionsByUserId` |
| GET | `/api/mobile/Transactions/user/summary` | Auth | `None` | `ApiResponse` from action `GetUserTransactionSummary` |

### UserProfiles

| Method | Route | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/api/mobile/UserProfiles/{id}/statistics` | Auth | `int id` | `ApiResponse` from action `GetUserProfileStatistics` |
| PUT | `/api/mobile/UserProfiles/language` | Auth | `[FromBody] UpdatePreferredLanguageDto request` | `ApiResponse` from action `UpdatePreferredLanguage` |
| GET | `/api/mobile/UserProfiles/me` | Auth | `None` | `ApiResponse` from action `GetUserProfile` |
| PUT | `/api/mobile/UserProfiles/me` | Auth | `[FromBody] UpdateUserProfileDto request` | `ApiResponse` from action `UpdateUserProfile` |
| GET | `/api/mobile/UserProfiles/me/details` | Auth | `None` | `ApiResponse` from action `GetUserProfileDetails` |
| GET | `/api/mobile/UserProfiles/orders` | Auth | `[FromQuery] int page = 1, [FromQuery] int pageSize = 10, [FromQuery] string? status = null` | `ApiResponse` from action `GetUserOrderHistory` |
| PUT | `/api/mobile/UserProfiles/profile-image` | Auth | `[FromBody] UpdateProfileImageDto request` | `ApiResponse` from action `UpdateProfileImage` |

### Vouchers

| Method | Route | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/api/mobile/Vouchers/{id}` | Auth | `int id` | `ApiResponse` from action `GetVoucherById` |
| POST | `/api/mobile/Vouchers/apply` | Auth | `[FromBody] ApplyMobileVoucherRequest request` | `ApiResponse` from action `ApplyVoucher` |
| GET | `/api/mobile/Vouchers/user` | Auth | `None` | `ApiResponse` from action `GetUserVouchers` |
| POST | `/api/mobile/Vouchers/validate` | Auth | `[FromBody] ValidateVoucherRequest request` | `ApiResponse` from action `ValidateVoucher` |

### Wallet

| Method | Route | Auth | Request | Response |
|---|---|---|---|---|
| POST | `/api/mobile/Wallet` | Auth | `[FromBody] CreateWalletDto request` | `ApiResponse` from action `CreateWallet` |
| GET | `/api/mobile/Wallet/{id}` | Auth | `int id` | `ApiResponse` from action `GetWalletById` |
| POST | `/api/mobile/Wallet/{walletId}/add-funds` | Auth | `int walletId, [FromBody] AddFundsDto request` | `ApiResponse` from action `AddFunds` |
| POST | `/api/mobile/Wallet/{walletId}/deduct-funds` | Auth | `int walletId, [FromBody] DeductFundsDto request` | `ApiResponse` from action `DeductFunds` |
| GET | `/api/mobile/Wallet/{walletId}/summary` | Auth | `int walletId` | `ApiResponse` from action `GetWalletSummary` |
| GET | `/api/mobile/Wallet/{walletId}/transactions` | Auth | `int walletId, [FromQuery] int page = 1, [FromQuery] int pageSize = 10, [FromQuery] int? transactionTypeId = null, [FromQuery] DateTime? dateFrom = null, [FromQuery] DateTime? dateTo = null` | `ApiResponse` from action `GetWalletTransactions` |
| POST | `/api/mobile/Wallet/add-funds` | Auth | `[FromBody] AddFundsDto request` | `ApiResponse` from action `AddFundsToMyWallet` |
| GET | `/api/mobile/Wallet/balance` | Auth | `None` | `ApiResponse` from action `GetMyWalletBalance` |
| GET | `/api/mobile/Wallet/can-afford` | Auth | `[FromQuery] decimal amount` | `ApiResponse` from action `CanAfford` |
| POST | `/api/mobile/Wallet/deduct-funds` | Auth | `[FromBody] DeductFundsDto request` | `ApiResponse` from action `DeductFundsFromMyWallet` |
| GET | `/api/mobile/Wallet/summary` | Auth | `None` | `ApiResponse` from action `GetMyWalletSummary` |
| GET | `/api/mobile/Wallet/transactions` | Auth | `[FromQuery] int page = 1, [FromQuery] int pageSize = 10, [FromQuery] int? transactionTypeId = null, [FromQuery] DateTime? dateFrom = null, [FromQuery] DateTime? dateTo = null` | `ApiResponse` from action `GetMyWalletTransactions` |
| GET | `/api/mobile/Wallet/transaction-types` | Auth | `None` | `ApiResponse` from action `GetWalletTransactionTypes` |
| GET | `/api/mobile/Wallet/user` | Auth | `None` | `ApiResponse` from action `GetMyWallet` |

### Wishlists

| Method | Route | Auth | Request | Response |
|---|---|---|---|---|
| GET | `/api/mobile/Wishlists` | Auth | `None` | `ApiResponse` from action `GetUserWishlist` |
| GET | `/api/mobile/Wishlists/groups` | Auth | `None` | `ApiResponse` from action `GetWishlistGroups` |
| POST | `/api/mobile/Wishlists/groups` | Auth | `[FromBody] CreateWishlistGroupRequest request` | `ApiResponse` from action `CreateWishlistGroup` |
| GET | `/api/mobile/Wishlists/ids` | Auth | `None` | `ApiResponse` from action `GetWishlistItemIds` |
| POST | `/api/mobile/Wishlists/items` | Auth | `[FromBody] AddWishlistItemRequest request` | `ApiResponse` from action `AddItemToWishlist` |
| DELETE | `/api/mobile/Wishlists/items/{itemId}` | Auth | `int itemId` | `ApiResponse` from action `RemoveItemFromWishlist` |

## Notes

- For exact request/response DTO properties, refer to the DTO classes used in each action signature.
- Routes are shown as implemented (including parameter constraints like `{id:int}` where present).

## Marketing placement APIs

- `GET /api/mobile/restaurants/{restaurantId}/marketing/offers`
- `GET /api/mobile/restaurants/{restaurantId}/marketing/banners`
- `GET /api/mobile/restaurants/{restaurantId}/marketing/popups`

These endpoints return eligible menu items and bundles and respect the restaurant-level `OffersEnabled`, `BannersEnabled`, and `PopupsEnabled` Store Permissions.
