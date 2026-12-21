# Merchant API endpoint inventory

This inventory lists the merchant API routes documented for secret-key access. Send your merchant secret key in the `x-api-key` request header.

| Method | Endpoint | API area |
|---|---|---|
| POST | `/api/v1/corporate/beneficiaries` | Corporate |
| GET | `/api/v1/corporate/beneficiaries` | Corporate |
| GET | `/api/v1/corporate/beneficiaries/mesta` | Corporate |
| GET | `/api/v1/corporate/beneficiaries/:beneficiaryId` | Corporate |
| PATCH | `/api/v1/corporate/beneficiaries/:beneficiaryId` | Corporate |
| DELETE | `/api/v1/corporate/beneficiaries/:beneficiaryId` | Corporate |
| POST | `/api/v1/corporate/payouts/quote` | Corporate |
| POST | `/api/v1/corporate/payouts/make-direct-payout` | Corporate |
| GET | `/api/v1/corporate/payouts/transactions/:transactionId` | Corporate |
| POST | `/api/v1/corporate/payouts/make-payout` | Corporate |
| POST | `/api/v1/corporate/payouts/make-recipient-payout` | Corporate |
| GET | `/api/v1/corporate/payment-methods` | Corporate |
| GET | `/api/v1/corporate/payment-currency/:paymentMethodId` | Corporate |
| POST | `/api/v1/corporate/senders/:customerId/bank-account` | Corporate |
| GET | `/api/v1/corporate/dashboard/sender/stat` | Corporate |
| GET | `/api/v1/corporate/dashboard/beneficiary/stat` | Corporate |
| GET | `/api/v1/corporate/dashboard/balance` | Corporate |
| GET | `/api/v1/corporate/dashboard/transactions/latest` | Corporate |
| GET | `/api/v1/corporate/dashboard/transactions` | Corporate |
| GET | `/api/v1/corporate/senders/progress` | Corporate |
| PATCH | `/api/v1/corporate/senders/progress` | Corporate |
| POST | `/api/v1/corporate/senders` | Corporate |
| PATCH | `/api/v1/corporate/senders/:senderId` | Corporate |
| POST | `/api/v1/corporate/senders/associates` | Corporate |
| POST | `/api/v1/corporate/senders/:senderId/documents` | Corporate |
| DELETE | `/api/v1/corporate/senders/:senderId/documents/:documentId` | Corporate |
| POST | `/api/v1/corporate/senders/ubo` | Corporate |
| PATCH | `/api/v1/corporate/senders/:senderId/ubos/:uboId` | Corporate |
| DELETE | `/api/v1/corporate/senders/:senderId/ubos/:uboId` | Corporate |
| PATCH | `/api/v1/corporate/senders/:senderId/associates/:associateId` | Corporate |
| POST | `/api/v1/corporate/senders/:senderId/verify` | Corporate |
| GET | `/api/v1/corporate/senders` | Corporate |
| GET | `/api/v1/corporate/senders/mesta` | Corporate |
| GET | `/api/v1/corporate/senders/:senderId/balances` | Corporate |
| GET | `/api/v1/corporate/senders/:senderId/transactions` | Corporate |
| GET | `/api/v1/corporate/senders/:senderId/virtual-bank-accounts/:currency` | Corporate |
| POST | `/api/v1/corporate/senders/:senderId/virtual-bank-accounts/:currency/setup-request` | Corporate |
| GET | `/api/v1/corporate/senders/:senderId/virtual-bank-accounts/:currency/setup-request` | Corporate |
| GET | `/api/v1/corporate/senders/:senderId/source-wallet-addresses` | Corporate |
| GET | `/api/v1/corporate/senders/:senderId/ubos/:uboId` | Corporate |
| GET | `/api/v1/corporate/senders/:senderId/verification-links` | Corporate |
| GET | `/api/v1/corporate/senders/:senderId/bank-information` | Corporate |
| GET | `/api/v1/corporate/senders/:senderId` | Corporate |
| POST | `/api/v1/corporate/senders/get-or-create-onboarding` | Corporate |
| POST | `/api/v1/corporate/senders/:customerId/create-sender` | Corporate |
| POST | `/api/v1/corporate/senders/:customerId/upload-address-document` | Corporate |
| POST | `/api/v1/corporate/senders/:customerId/upload-business-registration` | Corporate |
| POST | `/api/v1/corporate/senders/:customerId/create-ubos` | Corporate |
| POST | `/api/v1/corporate/senders/:customerId/verify-documents` | Corporate |
| POST | `/api/v1/corporate/senders/:customerId/complete-onboarding` | Corporate |
| POST | `/api/v1/customers/register-customer` | Customer |
| GET | `/api/v1/customers/:customerId/transactions` | Customer |
| PATCH | `/api/v1/customers/:customerId` | Customer |
| POST | `/api/v1/payment-link` | Payment Link |
| POST | `/api/v1/payment-link/merchant/send-interac-request-email` | Payment Link |
| GET | `/api/v1/payment-link/merchant/:paymentLinkId` | Payment Link |
| POST | `/api/v1/payouts/nomba/requery` | Payout |
| POST | `/api/v1/payouts/make-payout` | Payout |
| POST | `/api/v1/payouts/create-quote` | Payout |
| POST | `/api/v1/payouts/validate-customer-beneficiary` | Payout |
| GET | `/api/v1/payouts/get-currency-exchange-rate` | Payout |
| GET | `/api/v1/payouts/get-issuer-code` | Payout |
| GET | `/api/v1/payouts/:payoutId` | Payout |
| GET | `/api/v1/payouts/reference/:merchantReference` | Payout |
| POST | `/api/v1/recipients` | Recipient |
| PUT | `/api/v1/recipients/:recipientId` | Recipient |
| GET | `/api/v1/recipients` | Recipient |
| GET | `/api/v1/recipients/list` | Recipient |
| POST | `/api/v1/sub-wallets` | Sub Wallet |
| GET | `/api/v1/sub-wallets/:customerEmail/funding-details` | Sub Wallet |
| GET | `/api/v1/sub-wallets/:customerEmail` | Sub Wallet |
| GET | `/api/v1/sub-wallets/:customerEmail/:currency` | Sub Wallet |
| POST | `/api/v1/sub-wallet-payment-intents` | Sub Wallet Payment Intent |
| PATCH | `/api/v1/sub-wallet-payment-intents/:subWalletPaymentIntentId` | Sub Wallet Payment Intent |
| GET | `/api/v1/sub-wallet-payment-intents/reference/:referenceNumber` | Sub Wallet Payment Intent |
| GET | `/api/v1/transactions` | Transaction |
| GET | `/api/v1/transactions/:transactionId` | Transaction |
| GET | `/api/v1/transaction-limits` | Transaction Limit |
| GET | `/api/v1/wallets/funding-details` | Wallet |
| GET | `/api/v1/wallets` | Wallet |
| GET | `/api/v1/wallets/consumer-app/available-currencies` | Wallet |
| POST | `/api/v1/wallets/validate-transfer` | Wallet |
| POST | `/api/v1/wallets/transfer` | Wallet |
| POST | `/api/v1/wallets/validate-cross-currency-transfer` | Wallet |
| POST | `/api/v1/wallets/cross-currency-transfer` | Wallet |
| GET | `/api/v1/wallets/:walletId` | Wallet |
| GET | `/api/v1/wallets/:walletId/transactions` | Wallet |
| POST | `/api/v1/wallet-payment-intents` | Wallet Payment Intent |
| GET | `/api/v1/wallet-payment-intents` | Wallet Payment Intent |
| GET | `/api/v1/wallet-payment-intents/:reference` | Wallet Payment Intent |
| PATCH | `/api/v1/wallet-payment-intents/:walletPaymentIntentId` | Wallet Payment Intent |
