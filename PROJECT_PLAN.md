# Bitcoin-to-RWF Platform

> A secure, fast, affordable, and convenient bridge between Bitcoin and the Rwandan financial ecosystem.

## Overview

This project is a web-based fintech platform designed to enable individuals, diaspora recipients, businesses, visitors, and other eligible users to convert **Bitcoin (BTC) into Rwandan francs (RWF)** and access the converted funds through authorized local payment channels such as mobile money and bank accounts.

The platform brings Bitcoin conversion, transparent pricing, secure processing, local settlement, transaction tracking, and automatic transaction recording into one simple system.

## Problem

Rwanda's growing digital economy and cross-border money flows create a strong need for faster and more convenient access to local currency:

- **Remittances:** Rwanda received approximately **US$517M in personal remittances in 2024, equal to 3.42% of GDP**, highlighting strong cross-border money flows.
- **Digital adoption:** **92% formal financial inclusion** and **77% registered mobile-money usage** create a strong digital-payment foundation.
- **Conversion gaps:** Bitcoin users can face high fees, delays, unclear exchange rates, intermediaries, security concerns, and fragmented conversion processes when accessing RWF.
- **Real-world needs:** Users need fast and affordable RWF access for family support, property, education, healthcare, business, and emergency payments.

## Solution

The platform provides a secure, fast, and affordable BTC-to-RWF web experience that allows eligible users to:

1. Securely create and manage an account.
2. Complete identity verification where required.
3. Initiate a Bitcoin deposit.
4. View a real-time BTC-to-RWF conversion quote.
5. See applicable fees and the expected RWF amount before confirmation.
6. Convert Bitcoin into RWF through integrated financial infrastructure.
7. Receive RWF through supported bank or mobile-money payout channels.
8. Track the transaction from initiation to completion.
9. Automatically maintain a transparent transaction history and financial record.

## Key Benefits

- **Fast:** Streamlines Bitcoin-to-RWF conversion and local settlement.
- **Low-cost:** Designed to offer competitive and transparent fees.
- **Secure:** Uses authentication, verification, encryption, access controls, monitoring, and security best practices.
- **Transparent:** Shows rates, fees, amounts, references, and transaction status.
- **Convenient:** Provides one web platform for conversion, payout, and transaction management.
- **Traceable:** Automatically records transactions for users, reconciliation, accountability, and compliance.
- **Locally integrated:** Connects digital assets with Rwanda-focused payment infrastructure.

## Core Functionalities

### 1. Secure User Registration and KYC

- Account creation and authentication
- Identity verification
- MFA/OTP support
- User profiles and transaction limits

### 2. Bitcoin Wallet and Deposit

- Bitcoin deposit address management
- Incoming transaction monitoring
- Blockchain transaction verification
- Balance tracking

### 3. Real-Time BTC-to-RWF Conversion

- Live BTC/RWF exchange rates
- Conversion calculator
- Time-limited quotes
- Automatic RWF calculation

### 4. Transparent and Low-Cost Fees

- Platform fee calculation
- Network and liquidity cost visibility
- Clear total cost before confirmation
- Transparent amount-to-receive display

### 5. RWF Payout and Settlement

- Bank-account payouts
- Mobile-money payouts
- Payout status monitoring
- Provider reference tracking

### 6. Transaction Tracking and Automatic Records

- Unique transaction references
- Real-time status updates
- Transaction history
- Automatic financial records
- Exportable statements

### 7. Security, Fraud, and Compliance

- Encryption and secure communication
- Role-based access control
- MFA
- Transaction monitoring
- Fraud and risk controls
- KYC/AML workflows
- Audit logs

### 8. User and Admin Dashboards

**User dashboard**

- BTC balance
- Conversion
- RWF payouts
- Recipients
- Transaction history
- Notifications
- Account and security settings

**Admin dashboard**

- Users
- Transactions
- Liquidity
- Payouts
- KYC and compliance
- Risk alerts
- Fees
- Analytics
- System monitoring

## Technology Stack

### Frontend

- Next.js / React.js
- TypeScript
- Tailwind CSS
- shadcn/ui
- Framer Motion
- Recharts

### Backend

- Django
- Django REST Framework
- Flask
- Python

### Data and Processing

- PostgreSQL as the primary database
- Redis for caching and fast state management
- Celery for background and asynchronous processing

### Bitcoin and Financial Integrations

- Bitcoin infrastructure / Bitcoin Core where appropriate
- Bitnob API for Bitcoin and financial infrastructure integration
- Airtel Money API for local mobile-money payout integration
- Bank APIs for RWF settlement and bank transfers
- FX and liquidity APIs for exchange-rate and liquidity support
- KYC/AML APIs for identity and compliance workflows

### Infrastructure and DevOps

- Docker
- GitHub Actions
- Cloudflare
- AWS, Azure, or Google Cloud
- Sentry, Prometheus, and Grafana for monitoring

### Testing

- Pytest
- Django testing framework
- Jest
- Playwright
- API and integration testing

## System Architecture

```text
                         WEB PLATFORM
                 Next.js + React + TypeScript
                              |
                              v
                    Django REST API
                              |
             +----------------+----------------+
             |                |                |
             v                v                v
          Users          Transactions        Admin
             |                |
             +----------------+
                              |
                              v
                       Flask Services
                              |
             +----------------+----------------+
             |                |                |
             v                v                v
        Bitcoin           Liquidity            FX
        Service           Service            Service
             |                |                |
             +----------------+----------------+
                              |
                              v
                       RWF Payout Service
                              |
                    +---------+---------+
                    |                   |
                    v                   v
                  Banks            Mobile Money
```

## Suggested Delivery Phases

1. **Foundation:** Confirm regulatory scope, user roles, supported payout providers, data model, and security boundaries.
2. **Account and compliance:** Implement registration, authentication, KYC/AML workflows, MFA, roles, limits, and audit logging.
3. **Bitcoin deposits:** Add wallet integration, deposit addresses, blockchain monitoring, confirmations, and balance accounting.
4. **Quotes and conversion:** Add rate and liquidity integrations, fee calculation, expiring quotes, confirmation, and ledger entries.
5. **RWF settlement:** Integrate bank and mobile-money payouts, provider references, idempotency, retries, and reconciliation.
6. **Dashboards and operations:** Deliver customer and admin workflows, notifications, search, reporting, risk tools, and monitoring.
7. **Validation and launch:** Complete API, integration, end-to-end, security, and operational testing before a staged rollout.

## Important Constraints

- Regulatory and licensing requirements must be confirmed before handling customer funds.
- Integrations should use sandbox credentials and test environments until operational approval is complete.
- Every money movement needs an auditable, immutable ledger entry and an idempotency strategy.
- Secrets and credentials must remain outside source control and be managed through a secure secret store.
