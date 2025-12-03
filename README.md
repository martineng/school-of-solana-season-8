![School of Solana](https://github.com/Ackee-Blockchain/school-of-solana/blob/master/.banner/banner.png?raw=true)

# School of Solana (Season 8) - Portfolio

This repository contains coursework, coding challenges, and final graduation project for the **Ackee Blockchain School of Solana (Season 8)**. The curriculum progressed from Rust fundamentals to complex Anchor program development and security auditing.

## 🚀 Final Graduation Project

**mVote - Decentralized Voting Application**  
*mVote is a decentralized voting platform built on Solana where users purchase mVote SPL tokens to create and participate in polls. The platform introduces token-based voting mechanics with anti-spam measures (daily purchase limits) and flexible poll configurations. Users can create polls with two different voting modes: Fair Vote (1 vote per wallet for democratic decisions) or Holding Vote (stake tokens to show conviction). The dApp demonstrates Solana program development concepts including PDAs, SPL token minting/burning, and on-chain state management.*

* **Program:** Rust & Anchor Framework
* **Frontend:** TypeScript & Next.js
* **Solana Program ID:** `5BWRzdnfyupL8h4MpdHVgZT5bibUeLq85qrDUsu7QVmZ`
* **Key Features:**
    - **mVote Token Purchase**: Users buy mVote tokens using SOL at a rate of $1 USD worth of SOL = 1 mVote
    - **Daily Purchase Limit**: 100 mVote per wallet per day, resetting at 00:00 SGT (UTC+8) to prevent whale accumulation
    - **Poll Creation**: Create polls for 10 mVote with customizable options, duration, and voting mode
    - **Fair Vote Mode**: Each wallet can vote once, costing 1 mVote - ideal for democratic decisions
    - **Holding Vote Mode**: Users stake any amount of mVote to vote - votes are weighted by tokens spent
    - **Binary & Multiple Choice**: Support for Yes/No polls or up to 4 options
    - **Timed Polls**: Duration from 10 minutes to 24 hours
    - **Real-time Results**: View vote distribution and statistics as votes are cast
* **Live Demo:** [https://program-martineng.vercel.app/](https://program-martineng.vercel.app/)

---

## 📂 Course Curriculum & Tasks

| Directory | Topic | Description |
| :--- | :--- | :--- |
| **task1-martineng** | **Solana Theory** | Exploration of the Solana ecosystem, CLI tools, and theoretical core concepts including account model, PDAs, and transaction structure. |
| **task2-martineng** | **Rust Fundamentals** | Implementation of geometric shapes with validation and trait implementations, plus a Calculator with arithmetic operations, history tracking, and overflow/underflow handling. |
| **task3-martineng** | **On-Chain Vault** | A secure Vault program demonstrating **PDAs**, **CPIs**, state management, and deposit/withdraw logic with lock/unlock functionality. |
| **task4-martineng** | **Decentralized Twitter** | A complex social dApp allowing users to tweet, like/dislike, and comment. Features unique PDA seeds for data relationships and content hash-based addressing. |
| **program-martineng** | **Final Project** | Decentralized Voting Application - the graduation project showcasing learned concepts in production. |

## 📊 Key Concepts Demonstrated

- **Program Derived Addresses (PDAs)** - Deterministic account generation
- **Cross-Program Invocations (CPIs)** - Calling other programs on-chain
- **Account Validation** - Secure account ownership and signer verification
- **State Management** - On-chain data storage and updates
- **Error Handling** - Custom error types and proper error propagation
- **Event Emission** - Logging important state changes
- **Rent Exemption** - Account lifecycle and lamport management
- **Security Best Practices** - Anchor constraints and runtime validations

## 🎓 Learning Outcomes

- Deep understanding of Solana's account model and programming paradigm
- Proficiency in Rust programming for blockchain development
- Hands-on experience with Anchor framework for rapid dApp development
- Knowledge of common security vulnerabilities and mitigation strategies
- Full-stack blockchain development from smart contracts to user interfaces

---

## 📝 License

Educational project completed as part of the Ackee Blockchain School of Solana (Season 8).

## 🔗 Useful Links

- [Ackee Blockchain](https://ackee.xyz/)
- [School of Solana](https://github.com/Ackee-Blockchain/school-of-solana)
- [Solana Documentation](https://docs.solana.com/)
- [Anchor Documentation](https://www.anchor-lang.com/)