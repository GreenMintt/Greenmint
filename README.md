# GreenMint

**A Stellar-powered environmental recovery platform that rewards people for collecting and submitting recyclable materials, with verified collection records and XLM rewards distributed through the Stellar Network.**
GreenMint connects individuals, households, businesses, independent collection partners and recycling companies through a community-powered plastic recovery system. Contributors can submit recyclable materials through designated drop-off points or scheduled pickups, have their materials inspected and weighed, and receive XLM rewards based on the actual quantity accepted.
Built on Stellar, GreenMint aims to make environmental contributions financially rewarding through transparent, traceable payments. Soroban smart contracts will support controlled reward distribution and verifiable reward records, while the application manages collection operations, material verification and stakeholder coordination.

## What is GreenMint?
GreenMint is a community-powered environmental recovery platform designed to make recycling more accessible while creating financial incentives for responsible waste disposal.
In many communities, recyclable materials such as pure water sachets, plastic bottles and flexible packaging are discarded with general waste. Individuals often lack convenient collection options, while recycling companies and independent waste collectors face difficulties accessing consistent supplies of properly sorted materials.GreenMint addresses this problem by connecting material contributors with verified collection partners and recycling companies, while using Stellar to facilitate transparent XLM reward payments.

| Gap in today's recycling ecosystem | GreenMint's approach |
|---|---|
| People lack convenient ways to submit recyclable materials | Scheduled pickups and designated drop-off locations |
| Contributors do not know which materials are accepted | Clearly defined material categories and acceptance guidelines |
| Independent collectors struggle to coordinate collections | A dedicated collection partner dashboard and organised requests |
| Recycling companies need properly sorted materials | Category-based inventory, inspection and weight verification |
| Contributors have little financial incentive to recycle | XLM rewards based on verified accepted weights |
| Reward calculations and payments can be difficult to track | Transparent reward records and Stellar transaction references |
| Collection activities are difficult to audit | Collection evidence, verification records and payment history |

---

## Core Features
### Community Recycling and Collection
- Contributor profiles for individuals, households and businesses.
- Material submission through scheduled pickups or designated drop-off points.
- Separate material categories with individual acceptance guidelines.
- Estimated quantity and material photo submission.
- Pickup location selection and preferred collection times.
- Collection request tracking and status notifications.
- Collection history showing accepted and rejected materials.

### Collection Partner Management
- Independent collection partner registration and verification.
- Dedicated partner dashboard for managing collection activities.
- Available collection requests with material categories, estimated quantities and locations.
- Ability to accept or decline collection requests.
- Recording actual material weights after inspection.
- Uploading weighing evidence and collection photographs.
- Separate inventory records for different material categories.
- Recycler delivery and transaction records.

### XLM Rewards and Stellar Integration
| Feature | What it does |
|---|---|
| **Stellar Wallet Registration** | Allows contributors to register a Stellar wallet address for receiving rewards |
| **XLM Reward Calculation** | Calculates rewards using verified accepted weights and category-specific rates |
| **Reward Approval** | Ensures eligible collections are verified before payments are authorised |
| **XLM Distribution** | Transfers approved rewards from the funded GreenMint treasury |
| **Reward History** | Displays earned XLM, collection references and payment statuses |
| **Transaction Verification** | Records Stellar transaction hashes for payment verification |
| **Duplicate Payment Protection** | Prevents the same verified collection reward from being paid more than once |

### Recycler Management

- Recycler profiles and verification.
- Material acceptance requirements and specifications.
- Material category and quality requirements.
- Minimum purchase quantities.
- Buying prices and delivery arrangements.
- Inventory and material delivery records.
- Tracking of quantities accepted or rejected by recycling companies.

### Administration and Operations

- Contributor and collection partner management.
- Collection request monitoring.
- Partner approval and verification.
- Material category and reward-rate management.
- Collection verification and dispute management.
- Reward approval and transaction monitoring.
- Recycler relationship management.
- Operational and environmental performance reporting.

---

## Unique Features
### Unique Feature 1: Verified Collection-to-XLM Rewards
GreenMint connects physical recycling activities with traceable digital payments.
When a contributor submits materials, the collection partner inspects and weighs them. The actual accepted weight is recorded separately for each material category.
The backend calculates the corresponding reward using the applicable reward rate. Once the collection is verified and authorised, the reward service initiates an XLM payment through Stellar.
Each successful payment is associated with its collection reference and Stellar transaction hash.
This creates a verifiable connection between an environmental contribution and its financial reward.

**Example:**

| Collection detail | Value |
|---|---|
| Collection ID | `GM-0001` |
| Material | PET plastic bottles |
| Estimated quantity | 6 kg |
| Actual accepted weight | 5 kg |
| Illustrative reward rate | 0.20 XLM/kg |
| Approved reward | 1.00 XLM |
| Payment status | Completed |

The example rate is illustrative and does not represent a confirmed GreenMint reward rate.

### Unique Feature 2: Material Verification and Recovery Records

Different plastic materials have different sorting, quality and processing requirements.

GreenMint maintains separate collection and inventory records for each material category rather than treating all plastic waste as one material.

Initial proposed categories:
1. **Pure water sachets:** Used sachets from packaged drinking water.
2. **Other plastic sachets:** Selected plastic sachets and flexible packaging.
3. **Plastic bottles:** Used water, soft drink and other accepted plastic bottles.
4. **Biscuit wrappers:** Flexible packaging accepted only where a suitable processing partner exists.

Each category can have its own:

- Acceptance requirements.
- Cleanliness and sorting standards.
- Minimum collection quantities.
- Recycling partner requirements.
- Buying prices.
- XLM reward rates.

Materials will only be activated for collection where suitable recycling arrangements have been established.

### Unique Feature 3: Transparent Collection and Reward Verification

GreenMint separates estimated quantities from actual accepted weights.

A contributor may estimate that they have 8 kg of recyclable materials, but rewards are calculated using the actual quantity accepted after inspection and weighing.

The verification process records:

- Collection identification.
- Contributor identification.
- Collection partner identification.
- Material categories.
- Estimated quantities.
- Actual accepted weights.
- Rejected quantities and reasons.
- Weighing evidence.
- Reward calculation.
- Approval status.
- Stellar payment reference.

This helps reduce inaccurate weight records, duplicate reward claims and disputes between contributors and collection partners.

### Unique Feature 4: GreenMint Environmental Impact Tracking

GreenMint will track the environmental contribution of its collection network.

Potential measurements include:

- Total kilograms of accepted materials recovered.
- Material recovery by category.
- Number of completed collections.
- Number of active contributors.
- Number of verified collection partners.
- Quantity of materials delivered to recycling companies.
- Recycler acceptance rates.
- Total XLM distributed as environmental rewards.

The platform will distinguish between materials collected, materials accepted and materials confirmed as delivered to recycling partners. This avoids overstating environmental impact.

---

## Monorepo Structure

GreenMint will use a monorepo to organise the mobile application, web dashboards, backend services, Stellar integrations and Soroban smart contracts.

```text
greenmint/
├── apps/
│   ├── mobile/              # Flutter contributor application
│   └── web/                 # Web dashboards (Next.js)
│
├── services/
│   ├── api/                 # Backend REST API
│   ├── rewards/             # Reward calculation and payment service
│   ├── verification/        # Collection verification service
│   └── notifications/       # Notifications and status updates
│
├── packages/
│   ├── shared/              # Shared types and utilities
│   ├── stellar/             # Stellar SDK integration
│   └── config/              # Shared configuration
│
├── contracts/
│   └── soroban/             # Soroban smart contracts (Rust)
│
├── docs/
│   ├── architecture.md
│   ├── reward-model.md
│   ├── collection-workflow.md
│   ├── api-documentation.md
│   ├── security.md
│   └── deployment.md
│
├── infrastructure/
│   ├── docker/
│   └── deployment/
│
├── scripts/
│   ├── testnet-bootstrap/
│   ├── deployment/
│   └── seed-data/
│
├── audits/                  # Security and audit reports
├── tests/                   # Integration and end-to-end tests
├── pnpm-workspace.yaml
├── turbo.json
├── package.json
└── README.md
```



The service will ensure that only authorised and verified collection records can enter the reward approval process.

### @greenmint/mobile

The Flutter application for contributors.

| Route / Screen | Description |
|---|---|
| `/onboarding` | Introduction and account registration |
| `/login` | Contributor authentication |
| `/home` | Dashboard showing points-equivalent XLM rewards and collection activity |
| `/materials` | Accepted material categories and preparation instructions |
| `/pickup` | Submit and manage pickup requests |
| `/drop-off` | Find and use designated drop-off locations |
| `/collections` | Collection history and status |
| `/wallet` | Stellar wallet registration and XLM balance |
| `/rewards` | Reward history and payment details |
| `/profile` | Contributor profile and saved locations |

**Stack:** Flutter, Dart, backend REST API, Stellar SDK integration

### @greenmint/web

The web application for collection partners, administrators and recycling companies.

| Route | Description |
|---|---|
| `/partner/dashboard` | Collection partner overview |
| `/partner/requests` | Available collection requests |
| `/partner/collections` | Accepted and completed collections |
| `/partner/inventory` | Separate material inventory records |
| `/partner/deliveries` | Recycler delivery records |
| `/admin/dashboard` | Operational overview |
| `/admin/users` | Contributor management |
| `/admin/partners` | Partner verification and management |
| `/admin/rewards` | Reward approvals and payment monitoring |
| `/admin/materials` | Material categories and reward rates |
| `/recycler/dashboard` | Recycler overview |
| `/recycler/materials` | Material requirements and accepted quantities |
| `/recycler/deliveries` | Incoming material deliveries |

**Stack:** Next.js, TypeScript, Tailwind CSS, `@stellar/stellar-sdk`

---

## How It Works

```text
Contributor             GreenMint Backend             Collection Partner
    │                          │                              │
    ├── Submit materials ─────▶│                              │
    │   and pickup request     │                              │
    │                          │                              │
    │                          ├── Make request available ───▶│
    │                          │                              │
    │◀── Request confirmation ─┤◀── Accept request ──────────┤
    │                          │                              │
    │                          │◀── Inspect and weigh ───────┤
    │                          │    accepted materials        │
    │                          │                              │
    │                          ├── Record verified weights   │
    │                          │                              │
    │                          ├── Calculate XLM reward      │
    │                          │                              │
    │                          ├── Approve eligible reward   │
    │                          │                              │
    │                          ▼                              │
    │                    Stellar Network                       │
    │                          │                              │
    │◀──── XLM payment ────────┤                              │
    │                          │                              │
    ├── View transaction ─────▶│                              │
    │    and collection history│                              │
    │                          │                              │
    └── Collection completed ─┘                              │
```

### Collection and Reward Lifecycle

1. A contributor registers and provides a Stellar wallet address.
2. The contributor submits materials through a pickup request or designated drop-off point.
3. GreenMint makes the request available to eligible collection partners.
4. A collection partner accepts the request.
5. The partner inspects, sorts and weighs the submitted materials.
6. The partner records the accepted weight for each material category and uploads evidence.
7. The backend validates the collection record and calculates the eligible XLM reward.
8. An authorised process approves the reward.
9. The reward service initiates the XLM payment through Stellar.
10. GreenMint records the transaction hash and updates the contributor's reward history.
11. The contributor receives confirmation of the completed payment.

If materials are rejected, the rejection reason and rejected quantity are recorded. No reward is issued for rejected materials.

---

## Why Stellar?

GreenMint uses Stellar because its payment infrastructure is suitable for transferring small-value rewards efficiently.

- **Low transaction costs:** Makes frequent, small-value XLM reward payments more practical.
- **Fast settlement:** Contributors can receive payment confirmation without relying on lengthy traditional payment processes.
- **Native XLM support:** GreenMint can distribute Stellar's native asset without introducing a proprietary cryptocurrency.
- **Soroban smart contracts:** Provides programmable on-chain functionality for reward authorisation and auditable distribution.
- **Transparent transactions:** Stellar transaction hashes allow users and administrators to independently verify successful payments.
- **Accessible wallet ecosystem:** Contributors can receive XLM through compatible Stellar wallets.
- **Open infrastructure:** GreenMint can build on public Stellar infrastructure rather than operating a separate blockchain.

GreenMint will keep operational information such as personal details, collection photographs and location information off-chain. Stellar will be used for the necessary financial transactions and relevant verifiable reward records.

---

## Reward Economics

GreenMint will not introduce a proprietary token. Environmental rewards will be distributed using native XLM.

The reward model will be based on the actual accepted weight of each material category.

### Illustrative reward model

| Material | Example reward rate |
|---|---:|
| PET plastic bottles | 0.20 XLM/kg |
| Pure water sachets | 0.10 XLM/kg |
| Other plastic sachets | To be determined |
| Biscuit wrappers | To be determined |

These rates are examples for illustrating the reward calculation. Actual rates will be established after recycler pricing, collection expenses, transportation costs and reward funding have been validated.

### Reward calculation

```text
Material Reward = Accepted Weight × Material Reward Rate

Total Reward = Sum of Eligible Material Rewards
```

For example:

| Material | Accepted weight | Example rate | Reward |
|---|---:|---:|---:|
| PET bottles | 5 kg | 0.20 XLM/kg | 1.00 XLM |
| Pure water sachets | 3 kg | 0.10 XLM/kg | 0.30 XLM |
| **Total** | **8 kg** | | **1.30 XLM** |

### Reward funding

XLM rewards will be funded through a dedicated GreenMint reward treasury.

Potential funding sources include:

- Revenue from selling recovered materials to recycling companies.
- Environmental sustainability sponsorships.
- Corporate recycling partnerships.
- Grants and environmental impact funding.

GreenMint will monitor the relationship between recycling revenue, collection expenses, sorting, transportation and reward distributions to ensure the reward model is financially sustainable.

The application will clearly distinguish between pending rewards, approved rewards and successfully transferred XLM.

---

## Getting Started

The project is intended to be developed incrementally. Some packages and integrations may not be available until their corresponding development milestones are completed.

### Prerequisites

- Git
- Node.js 20 or later
- pnpm 9 or later
- Flutter SDK
- Dart SDK
- Rust stable
- Stellar CLI
- PostgreSQL
- Docker (recommended for local infrastructure)
- A funded Stellar Testnet account

### Clone the repository

```bash
git clone https://github.com/YOUR_ORG/greenmint.git

cd greenmint
```

### Install dependencies

```bash
pnpm install
```

### Configure environment variables

```bash
cp .env.example .env
```

Configure the required database, API, Stellar network and application settings.

Never commit private keys, secret credentials or production treasury signing keys to the repository.

### Set up the Flutter application

```bash
cd apps/mobile

flutter pub get

flutter run
```

### Run the backend

```bash
cd services/api

pnpm install

pnpm dev
```

### Build and test Soroban contracts

```bash
cd contracts/soroban

stellar contract build
```

Run the Rust contract tests:

```bash
cargo test
```

### Run project tests

From the repository root:

```bash
pnpm turbo test
pnpm turbo lint
```

Flutter tests:

```bash
cd apps/mobile

flutter test
```

### Deploy contracts to Testnet

```bash
cd contracts/soroban

stellar contract deploy \
  --wasm target/wasm32v1-none/release/reward_distributor.wasm \
  --source-account YOUR_TESTNET_ACCOUNT \
  --network testnet
```

The deployment process and contract initialisation parameters will be documented as the contracts are implemented.

---

## Roadmap

| Phase | Milestone |
|---|---|
| 1 | Project foundation, repository setup, architecture documentation and Stellar Testnet integration |
| 2 | Contributor registration, Stellar wallet registration and material category management |
| 3 | Collection requests, partner registration, partner dashboard and collection verification |
| 4 | Reward calculation, approval workflows and XLM payment integration |
| 5 | Soroban reward contracts, duplicate payment protection and transaction tracking |
| 6 | Recycler dashboard, material inventory and delivery management |
| 7 | Security testing, operational validation and community pilot |
| 8 | Mainnet deployment, verified recycling partnerships and geographical expansion |

The roadmap is subject to implementation priorities, partner availability and successful validation of the collection and reward model.

---

## Security

GreenMint handles financial transactions and operational records, so security is an important part of the project.

The following principles will guide development:

- Collection partners must be verified before receiving access to collection operations.
- Only authorised users can approve collection records and rewards.
- Rewards must be calculated from actual accepted weights, not estimated quantities.
- Duplicate reward payments must be prevented.
- Treasury signing credentials must never be exposed in the mobile or web applications.
- Payment operations must maintain auditable records.
- Personal information, collection photographs and precise user locations must remain off-chain.
- Failed payments must be reconciled without creating duplicate payouts.
- Soroban contracts must undergo appropriate testing and security review before Mainnet deployment.
- Reward distribution must support appropriate emergency controls.

**Contract audit:** Pending.

**Network:** Stellar Testnet during initial development.

**Security reports:** To be published in `audits/`.

Security vulnerabilities should be reported privately through the repository's security reporting process.

---

## Contributing

GreenMint is intended to be an open-source project. Contributions from developers, designers, testers and environmental technology enthusiasts are welcome.

Areas where contributors can help include:

- Flutter mobile development.
- Next.js dashboard development.
- Backend API development.
- Stellar payment integration.
- Soroban smart contract development.
- Database design.
- Testing and security.
- Documentation.
- User experience and accessibility.

