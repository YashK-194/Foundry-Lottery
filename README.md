# 🎰 Foundry Lottery (Raffle) Smart Contract

A decentralized, provably fair lottery system built with Solidity and Foundry, utilizing Chainlink VRF (Verifiable Random Function) for cryptographically secure randomness and Chainlink Automation for automated winner selection.

## 📋 Table of Contents

-   [Overview](#overview)
-   [Features](#features)
-   [Project Structure](#project-structure)
-   [File Descriptions](#file-descriptions)
-   [Prerequisites](#prerequisites)
-   [Installation](#installation)
-   [Configuration](#configuration)
-   [Usage](#usage)
-   [Testing](#testing)
-   [Deployment](#deployment)
-   [Architecture](#architecture)
-   [Security Considerations](#security-considerations)
-   [Contributing](#contributing)
-   [License](#license)

## 🎯 Overview

This project implements a trustless lottery smart contract where:

-   Players can enter by paying an entrance fee
-   A winner is automatically selected after a specified time interval
-   Winner selection uses Chainlink VRF for provable randomness
-   The entire prize pool is transferred to the winner
-   The lottery automatically resets for the next round

The project follows best practices for smart contract development, including comprehensive testing, modular architecture, and integration with Chainlink decentralized oracle services.

## ✨ Features

-   **Provably Fair Randomness**: Uses Chainlink VRF V2.5 for verifiable random winner selection
-   **Automated Execution**: Integrates with Chainlink Automation (formerly Keepers) for autonomous operation
-   **Multi-Network Support**: Deployable on Ethereum Sepolia testnet and local Anvil network
-   **Comprehensive Testing**: Includes unit tests, integration tests, and fuzz testing
-   **Gas Optimized**: Efficient error handling with custom errors instead of require strings
-   **CEI Pattern**: Follows Checks-Effects-Interactions pattern for reentrancy protection
-   **Event-Driven**: Emits events for all critical state changes
-   **Modular Design**: Separated deployment, configuration, and interaction logic

## 📁 Project Structure

```
foundry-lottery/
├── src/                          # Source contracts
│   └── Raffle.sol               # Main lottery contract
├── script/                       # Deployment and interaction scripts
│   ├── DeployRaffle.s.sol       # Deployment script
│   ├── HelperConfig.s.sol       # Network configuration
│   └── Interactions.s.sol       # Scripts for VRF subscription management
├── test/                         # Test files
│   ├── unit/                    # Unit tests
│   │   └── RaffleTest.t.sol    # Core functionality tests
│   ├── integration/             # Integration tests
│   │   └── Interactions.t.sol  # Placeholder for integration tests
│   └── mocks/                   # Mock contracts
│       └── LinkToken.sol        # Mock LINK token for testing
├── lib/                          # External dependencies
│   ├── forge-std/               # Foundry standard library
│   ├── chainlink-brownie-contracts/  # Chainlink contracts
│   ├── foundry-devops/          # Deployment utilities
│   └── solmate/                 # Gas-optimized contracts
├── broadcast/                    # Deployment artifacts
├── cache/                        # Build cache
├── foundry.toml                 # Foundry configuration
└── Makefile                     # Build and deployment commands
```

## 📄 File Descriptions

### Core Contracts

#### **`src/Raffle.sol`**

The main lottery smart contract that manages the entire raffle system.

**Key Components:**

-   **State Variables:**

    -   `i_entranceFee`: Immutable entrance fee to participate
    -   `i_interval`: Time interval between lottery draws
    -   `s_players`: Dynamic array of participant addresses
    -   `s_raffleState`: Current state (OPEN or CALCULATING)
    -   `s_recentWinner`: Address of the most recent winner
    -   `s_lastTimestamp`: Timestamp of last winner selection

-   **Main Functions:**

    -   `enterRaffle()`: Allows users to enter the lottery by paying the entrance fee
    -   `checkUpkeep()`: View function for Chainlink Automation to check if upkeep is needed
    -   `performUpkeep()`: Triggers the random number request when conditions are met
    -   `fulfillRandomWords()`: Callback function that receives random number and selects winner
    -   Getter functions for retrieving contract state

-   **Custom Errors:**

    -   `Raffle__SendMoreToEnter()`: Insufficient entrance fee
    -   `Raffle_TransferFailed()`: Prize transfer to winner failed
    -   `Raffle__RaffleNotOpen()`: Raffle not accepting entries
    -   `Raffle__UpkeepNotNeeded()`: Conditions for upkeep not met

-   **Events:**
    -   `RaffleEntered(address indexed player)`: Emitted when a player enters
    -   `WinnerPicked(address indexed winner)`: Emitted when winner is selected
    -   `RequestedRaffleWinner(uint256 indexed requestId)`: Emitted when random number is requested

**Design Patterns:**

-   Inherits from `VRFConsumerBaseV2Plus` for Chainlink VRF integration
-   Follows CEI (Checks-Effects-Interactions) pattern to prevent reentrancy
-   Uses enum `RaffleState` for state management
-   Implements custom errors for gas efficiency

### Deployment Scripts

#### **`script/DeployRaffle.s.sol`**

Main deployment script that orchestrates the entire deployment process.

**Functionality:**

-   Creates new `HelperConfig` instance to get network-specific parameters
-   Checks if VRF subscription exists, creates one if needed
-   Funds the VRF subscription with LINK tokens
-   Deploys the `Raffle` contract with appropriate parameters
-   Adds the deployed contract as a consumer to the VRF subscription
-   Returns deployed contract instances for verification

**Key Function:**

-   `deployContract()`: Main deployment logic that handles all steps

#### **`script/HelperConfig.s.sol`**

Network configuration manager that provides environment-specific settings.

**Components:**

-   **CodeConstants (Abstract Contract):**

    -   Defines constants for VRF mock configuration
    -   `MOCK_BASE_FEE`, `MOCK_GAS_PRICE_LINK`, `MOCK_WEI_PER_UNIT_LINK`
    -   Chain ID constants for Sepolia and local networks

-   **NetworkConfig Struct:**
    -   `entranceFee`: Cost to enter the raffle
    -   `interval`: Time between lottery draws (in seconds)
    -   `vrfCoordinator`: Chainlink VRF Coordinator address
    -   `gasLane`: Key hash for VRF request
    -   `subscriptionId`: VRF subscription ID
    -   `callbackGasLimit`: Gas limit for VRF callback
    -   `link`: LINK token address
    -   `account`: Deployer account address

**Key Functions:**

-   `getConfig()`: Returns configuration for current chain
-   `getConfigByChainId()`: Returns configuration for specific chain
-   `getSepoliaConfig()`: Returns Sepolia testnet configuration
-   `getOrCreateAnvilEthConfig()`: Creates or returns local network config with deployed mocks

#### **`script/Interactions.s.sol`**

Contains helper scripts for managing Chainlink VRF subscriptions.

**Contracts:**

1. **CreateSubscription:**

    - Creates a new VRF subscription on the coordinator
    - `createSubscriptionUsingConfig()`: Uses HelperConfig to get parameters
    - `createSubscription()`: Core logic to create subscription
    - Returns subscription ID and coordinator address

2. **FundSubscription:**

    - Funds VRF subscription with LINK tokens
    - `fundSubscriptionUsingConfig()`: Uses HelperConfig to get parameters
    - `fundSubscription()`: Core logic to fund subscription
    - Different logic for local (mock) vs. testnet/mainnet
    - Funds with 3 LINK tokens (300 LINK for local mock)

3. **AddConsumer:**
    - Adds raffle contract as consumer to VRF subscription
    - `addConsumerUsingConfig()`: Uses HelperConfig and DevOpsTools
    - `addConsumer()`: Core logic to add consumer
    - Uses `DevOpsTools` to find most recently deployed contract

### Test Files

#### **`test/unit/RaffleTest.t.sol`**

Comprehensive unit test suite for the Raffle contract.

**Test Coverage:**

1. **Initialization Tests:**

    - `testRaffleInitializesInOpenState()`: Verifies initial state is OPEN

2. **Enter Raffle Tests:**

    - `testRaffleRevertsWhenYouDontPayEnough()`: Tests entrance fee validation
    - `testRaffleRecordsPlayersWhenTheyEnter()`: Verifies player registration
    - `testEnteringRaffleEmitsEvent()`: Tests event emission
    - `testDontAllowPlayersToEnterWhileRaffleIsCalculating()`: Tests state-based entry restriction

3. **Check Upkeep Tests:**

    - Tests all conditions for upkeep (time, state, players, balance)

4. **Perform Upkeep Tests:**

    - `testPerformUpkeepUpdatesRaffleStateAndEmitsRequestId()`: Tests state transition and event
    - Tests that upkeep fails when conditions aren't met

5. **Fulfill Random Words Tests:**
    - `testFulfillRandomWordsCanOnlyBeCalledAfterPerformUpkeep()`: Fuzz test for invalid requests
    - `testFullfillRandomWordsPicksAWinnerResetsAndSendsMoney()`: End-to-end winner selection test

**Test Utilities:**

-   `raffleEntered` modifier: Sets up raffle with one player and elapsed time
-   `skipFork` modifier: Skips tests on forked networks
-   Uses Foundry cheatcodes: `vm.prank`, `vm.deal`, `vm.warp`, `vm.roll`, `vm.recordLogs`
-   `hoax` function: Combines prank and deal for convenience

#### **`test/integration/Interactions.t.sol`**

Placeholder file for future integration tests. Currently contains notes about testing strategies:

-   Unit tests
-   Integration tests
-   Forked tests
-   Staging tests
-   Fuzzing (stateful and stateless)
-   Formal verification

#### **`test/mocks/LinkToken.sol`**

Mock ERC20 LINK token for local testing.

**Features:**

-   Implements ERC677 standard with `transferAndCall` function
-   Initial supply: 1,000,000 LINK (with 18 decimals)
-   `mint()` function for creating additional tokens in tests
-   Compatible with Chainlink VRF subscription funding mechanism
-   Uses Solmate's gas-optimized ERC20 implementation

### Configuration Files

#### **`foundry.toml`**

Foundry framework configuration.

**Settings:**

-   `src`, `out`, `libs`: Directory structure configuration
-   **Remappings:**
    -   `@chainlink/contracts/`: Chainlink contract imports
    -   `@solmate`: Solmate library imports
-   **File System Permissions:**
    -   Read access to `./broadcast` (deployment artifacts)
    -   Read access to `./reports` (test reports)
-   **Fuzz Testing:**
    -   256 runs for fuzz tests

#### **`Makefile`**

Build automation and deployment commands.

**Key Targets:**

-   **Setup Commands:**

    -   `make install`: Install all dependencies (forge-std, chainlink, devops, solmate)
    -   `make clean`: Clean build artifacts
    -   `make remove`: Remove all git modules
    -   `make update`: Update dependencies
    -   `make build`: Compile contracts

-   **Testing Commands:**

    -   `make test`: Run all tests
    -   `make snapshot`: Create gas snapshots
    -   `make format`: Format code with forge fmt

-   **Local Development:**

    -   `make anvil`: Start local Anvil node with mnemonic and block time

-   **Deployment Commands:**
    -   `make deploy`: Deploy Raffle contract
        -   Local: Uses Anvil default key
        -   Sepolia: Uses environment variables and Etherscan verification
    -   `make createSubscription`: Create VRF subscription
    -   `make addConsumer`: Add consumer to subscription
    -   `make fundSubscription`: Fund VRF subscription with LINK

**Environment Variables:**

-   `SEPOLIA_RPC_URL`: Sepolia RPC endpoint
-   `PRIVATE_KEY`: Deployer private key
-   `ETHERSCAN_API_KEY`: For contract verification

### Dependencies (lib/)

#### **`lib/forge-std/`**

Foundry Standard Library - Testing utilities and base contracts.

**Key Files:**

-   `Test.sol`: Base test contract with assertions and cheatcodes
-   `Script.sol`: Base script contract for deployments
-   `console.sol` / `console2.sol`: Console logging
-   `Vm.sol`: Cheatcode interface definitions
-   `StdCheats.sol`: Common testing cheatcodes
-   `StdUtils.sol`: Utility functions for tests

#### **`lib/chainlink-brownie-contracts/`**

Chainlink smart contract implementations.

**Provides:**

-   VRF Coordinator contracts and interfaces
-   `VRFConsumerBaseV2Plus`: Base contract for VRF consumers
-   `VRFV2PlusClient`: Library for VRF request structures
-   `VRFCoordinatorV2_5Mock`: Mock coordinator for testing
-   Chainlink token contracts and interfaces

#### **`lib/foundry-devops/`**

Deployment utilities and helpers.

**Key Features:**

-   `DevOpsTools`: Utilities to find most recent deployments
-   Helps with contract interaction scripts
-   Simplifies deployment artifact management

#### **`lib/solmate/`**

Gas-optimized contract implementations.

**Used For:**

-   Gas-efficient ERC20 implementation in LinkToken mock
-   Other gas-optimized primitives

### Artifacts Directories

#### **`broadcast/`**

Contains deployment transaction data and receipts.

**Structure:**

-   Organized by script name and chain ID
-   `run-latest.json`: Most recent deployment
-   `run-[timestamp].json`: Historical deployments
-   Includes transaction hashes, gas used, contract addresses

#### **`cache/`**

Build cache and compilation artifacts.

**Contains:**

-   `solidity-files-cache.json`: Compiler cache
-   `test-failures`: Failed test information
-   Fuzz test failure data for regression testing

## 🔧 Prerequisites

-   [Foundry](https://book.getfoundry.sh/getting-started/installation) (forge, anvil, cast)
-   [Git](https://git-scm.com/)
-   [Node.js](https://nodejs.org/) (optional, for additional tooling)

## 📦 Installation

1. **Clone the repository:**

    ```bash
    git clone <repository-url>
    cd foundry-lottery
    ```

2. **Install dependencies:**

    ```bash
    make install
    ```

    Or manually:

    ```bash
    forge install cyfrin/foundry-devops@0.2.2
    forge install smartcontractkit/chainlink-brownie-contracts@1.1.1
    forge install foundry-rs/forge-std@v1.8.2
    forge install transmissions11/solmate@v6
    ```

3. **Build the project:**
    ```bash
    make build
    ```

## ⚙️ Configuration

### Environment Variables

Create a `.env` file in the project root:

```bash
# Sepolia Testnet Configuration
SEPOLIA_RPC_URL=https://eth-sepolia.g.alchemy.com/v2/YOUR_API_KEY
PRIVATE_KEY=your_private_key_here
ETHERSCAN_API_KEY=your_etherscan_api_key

# Optional: For funding subscriptions
LINK_TOKEN_ADDRESS=0x779877A7B0D9E8603169DdbD7836e478b4624789
```

**Important:** Never commit your `.env` file to version control!

### Network Configuration

Network-specific parameters are defined in `script/HelperConfig.s.sol`:

**Sepolia Testnet:**

-   Entrance Fee: 0.01 ETH
-   Interval: 30 seconds
-   VRF Coordinator: `0x9DdfaCa8183c41ad55329BdeeD9F6A8d53168B1B`
-   Gas Lane: `0x787d74...` (500 gwei Key Hash)
-   Callback Gas Limit: 500,000 gas

**Local Anvil:**

-   Entrance Fee: 0.01 ETH
-   Interval: 30 seconds
-   Uses deployed mocks for VRF and LINK

## 🚀 Usage

### Running a Local Blockchain

```bash
make anvil
```

This starts an Anvil node with:

-   Test mnemonic for consistent addresses
-   1-second block time
-   Step tracing enabled

### Deploying Locally

In a new terminal:

```bash
make deploy
```

This will:

1. Deploy mock VRF Coordinator and LINK token
2. Create and fund a VRF subscription
3. Deploy the Raffle contract
4. Add Raffle as a consumer

### Deploying to Sepolia

```bash
make deploy ARGS="--network sepolia"
```

This will:

1. Use Sepolia configuration from HelperConfig
2. Deploy to Sepolia testnet
3. Verify contract on Etherscan

### Managing VRF Subscriptions

**Create Subscription:**

```bash
make createSubscription ARGS="--network sepolia"
```

**Fund Subscription:**

```bash
make fundSubscription ARGS="--network sepolia"
```

**Add Consumer:**

```bash
make addConsumer ARGS="--network sepolia"
```

### Interacting with the Contract

Using `cast` (Foundry's command-line tool):

**Enter the raffle:**

```bash
cast send <RAFFLE_ADDRESS> "enterRaffle()" \
  --value 0.01ether \
  --rpc-url $SEPOLIA_RPC_URL \
  --private-key $PRIVATE_KEY
```

**Check entrance fee:**

```bash
cast call <RAFFLE_ADDRESS> "getEntranceFee()" \
  --rpc-url $SEPOLIA_RPC_URL
```

**Get recent winner:**

```bash
cast call <RAFFLE_ADDRESS> "getRecentWinner()" \
  --rpc-url $SEPOLIA_RPC_URL
```

**Get raffle state:**

```bash
cast call <RAFFLE_ADDRESS> "getRaffleState()" \
  --rpc-url $SEPOLIA_RPC_URL
```

## 🧪 Testing

### Run All Tests

```bash
make test
```

### Run Tests with Verbosity

```bash
forge test -vvvv
```

Verbosity levels:

-   `-v`: Shows test results
-   `-vv`: Shows test results and logs
-   `-vvv`: Shows test results, logs, and stack traces
-   `-vvvv`: Shows test results, logs, stack traces, and setup traces
-   `-vvvvv`: Shows all traces including internal calls

### Run Specific Test

```bash
forge test --match-test testRaffleInitializesInOpenState -vvvv
```

### Run Tests for Specific Contract

```bash
forge test --match-contract RaffleTest -vvvv
```

### Gas Snapshots

```bash
make snapshot
```

This creates `.gas-snapshot` file with gas usage for all tests.

### Coverage Report

```bash
forge coverage
```

### Fuzz Testing

The project includes fuzz tests that automatically run with random inputs:

```solidity
function testFulfillRandomWordsCanOnlyBeCalledAfterPerformUpkeep(
    uint256 randomRequestId
) public raffleEntered skipFork {
    // Foundry will run this with many random values for randomRequestId
}
```

Configure fuzz runs in `foundry.toml`:

```toml
[fuzz]
runs = 256
```

## 🌐 Deployment

### Deployment Flow

1. **Configure Network:**

    - Set up `.env` with RPC URLs and keys
    - Verify network configuration in `HelperConfig.s.sol`

2. **Deploy Contracts:**

    ```bash
    make deploy ARGS="--network sepolia"
    ```

3. **Verify on Etherscan:**
   (Automatic with Makefile if `ETHERSCAN_API_KEY` is set)

    Or manually:

    ```bash
    forge verify-contract <CONTRACT_ADDRESS> \
      src/Raffle.sol:Raffle \
      --chain-id 11155111 \
      --etherscan-api-key $ETHERSCAN_API_KEY \
      --constructor-args $(cast abi-encode "constructor(uint256,uint256,address,bytes32,uint256,uint32)" <ARGS>)
    ```

4. **Set Up Chainlink Automation:**
    - Go to [Chainlink Automation](https://automation.chain.link/)
    - Register new upkeep
    - Use your deployed contract address
    - Fund with LINK tokens

### Deployment Addresses

After deployment, contract addresses are saved in:

-   `broadcast/<ScriptName>/<ChainID>/run-latest.json`

## 🏗️ Architecture

### Smart Contract Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     Raffle Contract                      │
│  ┌──────────────────────────────────────────────────┐  │
│  │  State: OPEN / CALCULATING                       │  │
│  │  Players: [address1, address2, ...]             │  │
│  │  Balance: accumulated ETH from entrance fees      │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
           ↓                    ↑                ↑
           ↓                    ↑                ↑
    ┌──────────┐         ┌──────────┐    ┌──────────┐
    │  Players │         │ Chainlink│    │ Chainlink│
    │  Enter   │         │    VRF   │    │Automation│
    └──────────┘         └──────────┘    └──────────┘
                              ↑                ↑
                              └────────────────┘
                         Decentralized Oracle Network
```

### Lottery Lifecycle

1. **OPEN State:**

    - Players enter by sending ETH (>= entrance fee)
    - Players array grows
    - Contract accumulates prize pool

2. **Trigger Conditions Met:**

    - Time interval has passed
    - At least one player
    - Contract has balance
    - State is OPEN

3. **CALCULATING State:**

    - Chainlink Automation calls `performUpkeep()`
    - State changes to CALCULATING
    - VRF request is sent
    - No new entries allowed

4. **Winner Selection:**

    - Chainlink VRF calls `fulfillRandomWords()`
    - Random number modulo players.length = winner index
    - Prize transferred to winner
    - State reset to OPEN
    - Players array cleared

5. **Reset:**
    - New lottery round begins automatically

### Integration with Chainlink Services

**Chainlink VRF (Verifiable Random Function):**

-   Provides cryptographically secure random numbers
-   Two-step process: request → fulfillment
-   Prevents manipulation of randomness
-   Subscription-based model (funded with LINK)

**Chainlink Automation:**

-   Monitors `checkUpkeep()` off-chain
-   Automatically calls `performUpkeep()` when conditions are met
-   Eliminates need for manual lottery triggering
-   Decentralized keeper network

## 🔒 Security Considerations

### Implemented Security Measures

1. **Reentrancy Protection:**

    - Follows CEI (Checks-Effects-Interactions) pattern
    - State changes before external calls

2. **Access Control:**

    - `fulfillRandomWords()` can only be called by VRF Coordinator
    - Enforced by `VRFConsumerBaseV2Plus` base contract

3. **State Management:**

    - RaffleState enum prevents entries during calculation
    - Atomic state transitions

4. **Custom Errors:**

    - Gas-efficient error handling
    - Clear, descriptive error messages

5. **Input Validation:**
    - Entrance fee validation
    - Upkeep conditions validation

### Best Practices

-   ✅ Use immutable variables for constants
-   ✅ Emit events for all state changes
-   ✅ Indexed event parameters for efficient filtering
-   ✅ Comprehensive testing including edge cases
-   ✅ Fuzz testing for unexpected inputs
-   ✅ Clear code comments and documentation

### Potential Risks

⚠️ **VRF Subscription Management:**

-   Subscription must remain funded with LINK
-   Monitor LINK balance to prevent service interruption

⚠️ **Gas Limits:**

-   `callbackGasLimit` must be sufficient for `fulfillRandomWords()`
-   Monitor gas costs on different networks

⚠️ **Front-running:**

-   Players can observe pending transactions
-   Mitigated by VRF randomness (unpredictable at entry time)

## 📚 Additional Resources

-   [Foundry Book](https://book.getfoundry.sh/)
-   [Chainlink VRF Documentation](https://docs.chain.link/vrf)
-   [Chainlink Automation Documentation](https://docs.chain.link/chainlink-automation)
-   [Solidity Documentation](https://docs.soliditylang.org/)
-   [Cyfrin Updraft](https://updraft.cyfrin.io/)

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines

-   Write comprehensive tests for new features
-   Follow existing code style and conventions
-   Update documentation for any changes
-   Ensure all tests pass before submitting PR
-   Add gas snapshots for gas-sensitive changes

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 🎓 Educational Purpose

This project was created as part of the [Cyfrin Updraft](https://updraft.cyfrin.io/) curriculum and serves as a comprehensive example of:

-   Smart contract development with Foundry
-   Integration with Chainlink oracle services
-   Professional testing practices
-   Deployment automation
-   Secure smart contract patterns

## 📞 Support

For questions or issues:

1. Check existing issues on GitHub
2. Review Foundry and Chainlink documentation
3. Create a new issue with detailed description

---

**Note:** This is a learning project. Always conduct thorough audits before deploying similar contracts to mainnet with real funds.
