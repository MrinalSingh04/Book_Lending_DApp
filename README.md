# 📚 BookRental DApp – Decentralized Book Rental Platform

![BookRental](https://img.shields.io/badge/BookRental-DApp-blue)
![Solidity](https://img.shields.io/badge/Solidity-0.8.24-green)
![Web3.js](https://img.shields.io/badge/Web3.js-1.7.0-orange)
![License](https://img.shields.io/badge/License-MIT-yellow)

A decentralized application (DApp) for renting books built on the Ethereum blockchain. The platform enables book owners to list books for rent and allows readers to rent them with **secure on-chain deposit management**.

---

## 🚀 Live Demo
- **Contract Address:** `0xfad916cA4287989415a1Ec8689e6800bBBBA4FF9`
- **Network:** Ethereum Sepolia Testnet  
- **Live DApp:** _(https://booklendingdapp.vercel.app/)_

---

## ✨ Features

### 📖 Core Functionalities
- Book Listing with custom rental fee and deposit  
- Book Rental via smart contract escrow  
- Automated Book Return with late penalty calculation  
- Secure withdrawal of rental earnings  
- Book update and unlisting support  

---

### 🛡️ Security Features
- Reentrancy Protection  
- Ownership-based access control  
- Emergency pause mechanism  
- Escrow-based deposit handling  
- Automated late penalties  

---

### 🎨 User Experience
- Responsive UI (desktop & mobile)  
- Real-time blockchain updates  
- Tabbed views: Available Books, My Books, My Rentals  
- Modal-based book details  
- MetaMask wallet integration  

---

## 🏗️ Architecture

### Smart Contract Stack
BookRental.sol uses OpenZeppelin modules:
- Ownable
- Pausable
- ReentrancyGuard

Includes book lifecycle management, escrow handling, and financial logic.

---

### Frontend Stack
- HTML5  
- CSS3 (Flexbox & Grid)  
- JavaScript (ES6+)  
- Web3.js  
- Font Awesome  
- Google Fonts  

---

## 🧩 Smart Contract Details

### Data Structures
```solidity
struct Book {
    string title;
    address owner;
    uint96 deposit;
    uint96 rentFee;
    bool listed;
}

struct Rental {
    address renter;
    uint64 dueDate;
    bool returned;
}
```

---

### Key Functions
- listBook()
- rentBook()
- returnBook()
- updateBook()
- unlistBook()
- withdraw()

---

### Configuration
- Rental Duration: 7 days  
- Late Penalty: 0.001 ETH/day  
- Max Late Days: 30  

---

## 🖥️ Installation & Setup

### Prerequisites
- Node.js (v14+)  
- MetaMask  
- Test ETH  

---


## 📱 Usage Guide

### Book Owners
- Connect wallet  
- List books  
- Manage rentals  
- Withdraw earnings  

### Readers
- Browse books  
- Rent with deposit  
- Return on time  
- Get refunded deposit  

---

## 🔧 Network Details
- Chain ID: 11155111 (Sepolia)  
- RPC: https://rpc.sepolia.org  
- Currency: ETH  

---

## 🚨 Security Notes
- Verify contract address  
- Track due dates  
- Audit before mainnet deployment  

---

## 📄 License
MIT License

---

## 🌟 Support
If this project helped you, please ⭐ the repository.

Built with ❤️ by [Mrinal Singh]










const CONTRACT_ABI = [
  {
    "type": "constructor",
    "inputs": [],
    "stateMutability": "nonpayable"
  },
  {
    "type": "function",
    "name": "bookCount",
    "inputs": [],
    "outputs": [
      {
        "name": "",
        "type": "uint256",
        "internalType": "uint256"
      }
    ],
    "stateMutability": "view"
  },
  {
    "type": "function",
    "name": "books",
    "inputs": [
      {
        "name": "",
        "type": "uint256",
        "internalType": "uint256"
      }
    ],
    "outputs": [
      {
        "name": "title",
        "type": "string",
        "internalType": "string"
      },
      {
        "name": "owner",
        "type": "address",
        "internalType": "address"
      },
      {
        "name": "deposit",
        "type": "uint96",
        "internalType": "uint96"
      },
      {
        "name": "rentFee",
        "type": "uint96",
        "internalType": "uint96"
      },
      {
        "name": "listed",
        "type": "bool",
        "internalType": "bool"
      }
    ],
    "stateMutability": "view"
  },
  {
    "type": "function",
    "name": "latePenaltyPerDay",
    "inputs": [],
    "outputs": [
      {
        "name": "",
        "type": "uint256",
        "internalType": "uint256"
      }
    ],
    "stateMutability": "view"
  },
  {
    "type": "function",
    "name": "listBook",
    "inputs": [
      {
        "name": "title",
        "type": "string",
        "internalType": "string"
      },
      {
        "name": "rentFee",
        "type": "uint96",
        "internalType": "uint96"
      },
      {
        "name": "deposit",
        "type": "uint96",
        "internalType": "uint96"
      }
    ],
    "outputs": [],
    "stateMutability": "nonpayable"
  },
  {
    "type": "function",
    "name": "maxLateDays",
    "inputs": [],
    "outputs": [
      {
        "name": "",
        "type": "uint256",
        "internalType": "uint256"
      }
    ],
    "stateMutability": "view"
  },
  {
    "type": "function",
    "name": "owner",
    "inputs": [],
    "outputs": [
      {
        "name": "",
        "type": "address",
        "internalType": "address"
      }
    ],
    "stateMutability": "view"
  },
  {
    "type": "function",
    "name": "pause",
    "inputs": [],
    "outputs": [],
    "stateMutability": "nonpayable"
  },
  {
    "type": "function",
    "name": "paused",
    "inputs": [],
    "outputs": [
      {
        "name": "",
        "type": "bool",
        "internalType": "bool"
      }
    ],
    "stateMutability": "view"
  },
  {
    "type": "function",
    "name": "pendingWithdrawals",
    "inputs": [
      {
        "name": "",
        "type": "address",
        "internalType": "address"
      }
    ],
    "outputs": [
      {
        "name": "",
        "type": "uint256",
        "internalType": "uint256"
      }
    ],
    "stateMutability": "view"
  },
  {
    "type": "function",
    "name": "renounceOwnership",
    "inputs": [],
    "outputs": [],
    "stateMutability": "nonpayable"
  },
  {
    "type": "function",
    "name": "rentBook",
    "inputs": [
      {
        "name": "bookId",
        "type": "uint256",
        "internalType": "uint256"
      }
    ],
    "outputs": [],
    "stateMutability": "payable"
  },
  {
    "type": "function",
    "name": "rentalDuration",
    "inputs": [],
    "outputs": [
      {
        "name": "",
        "type": "uint256",
        "internalType": "uint256"
      }
    ],
    "stateMutability": "view"
  },
  {
    "type": "function",
    "name": "rentals",
    "inputs": [
      {
        "name": "",
        "type": "uint256",
        "internalType": "uint256"
      }
    ],
    "outputs": [
      {
        "name": "renter",
        "type": "address",
        "internalType": "address"
      },
      {
        "name": "dueDate",
        "type": "uint64",
        "internalType": "uint64"
      },
      {
        "name": "returned",
        "type": "bool",
        "internalType": "bool"
      }
    ],
    "stateMutability": "view"
  },
  {
    "type": "function",
    "name": "returnBook",
    "inputs": [
      {
        "name": "bookId",
        "type": "uint256",
        "internalType": "uint256"
      }
    ],
    "outputs": [],
    "stateMutability": "nonpayable"
  },
  {
    "type": "function",
    "name": "transferOwnership",
    "inputs": [
      {
        "name": "newOwner",
        "type": "address",
        "internalType": "address"
      }
    ],
    "outputs": [],
    "stateMutability": "nonpayable"
  },
  {
    "type": "function",
    "name": "unlistBook",
    "inputs": [
      {
        "name": "bookId",
        "type": "uint256",
        "internalType": "uint256"
      }
    ],
    "outputs": [],
    "stateMutability": "nonpayable"
  },
  {
    "type": "function",
    "name": "unpause",
    "inputs": [],
    "outputs": [],
    "stateMutability": "nonpayable"
  },
  {
    "type": "function",
    "name": "updateBook",
    "inputs": [
      {
        "name": "bookId",
        "type": "uint256",
        "internalType": "uint256"
      },
      {
        "name": "newRentFee",
        "type": "uint96",
        "internalType": "uint96"
      },
      {
        "name": "newDeposit",
        "type": "uint96",
        "internalType": "uint96"
      }
    ],
    "outputs": [],
    "stateMutability": "nonpayable"
  },
  {
    "type": "function",
    "name": "withdraw",
    "inputs": [],
    "outputs": [],
    "stateMutability": "nonpayable"
  },
  {
    "type": "event",
    "name": "BookListed",
    "inputs": [
      {
        "name": "bookId",
        "type": "uint256",
        "indexed": true,
        "internalType": "uint256"
      },
      {
        "name": "title",
        "type": "string",
        "indexed": false,
        "internalType": "string"
      }
    ],
    "anonymous": false
  },
  {
    "type": "event",
    "name": "BookRented",
    "inputs": [
      {
        "name": "bookId",
        "type": "uint256",
        "indexed": true,
        "internalType": "uint256"
      },
      {
        "name": "renter",
        "type": "address",
        "indexed": true,
        "internalType": "address"
      },
      {
        "name": "dueDate",
        "type": "uint256",
        "indexed": false,
        "internalType": "uint256"
      }
    ],
    "anonymous": false
  },
  {
    "type": "event",
    "name": "BookReturned",
    "inputs": [
      {
        "name": "bookId",
        "type": "uint256",
        "indexed": true,
        "internalType": "uint256"
      },
      {
        "name": "renter",
        "type": "address",
        "indexed": true,
        "internalType": "address"
      },
      {
        "name": "penalty",
        "type": "uint256",
        "indexed": false,
        "internalType": "uint256"
      }
    ],
    "anonymous": false
  },
  {
    "type": "event",
    "name": "BookUnlisted",
    "inputs": [
      {
        "name": "bookId",
        "type": "uint256",
        "indexed": true,
        "internalType": "uint256"
      }
    ],
    "anonymous": false
  },
  {
    "type": "event",
    "name": "BookUpdated",
    "inputs": [
      {
        "name": "bookId",
        "type": "uint256",
        "indexed": true,
        "internalType": "uint256"
      },
      {
        "name": "newRentFee",
        "type": "uint96",
        "indexed": false,
        "internalType": "uint96"
      },
      {
        "name": "newDeposit",
        "type": "uint96",
        "indexed": false,
        "internalType": "uint96"
      }
    ],
    "anonymous": false
  },
  {
    "type": "event",
    "name": "OwnershipTransferred",
    "inputs": [
      {
        "name": "previousOwner",
        "type": "address",
        "indexed": true,
        "internalType": "address"
      },
      {
        "name": "newOwner",
        "type": "address",
        "indexed": true,
        "internalType": "address"
      }
    ],
    "anonymous": false
  },
  {
    "type": "event",
    "name": "Paused",
    "inputs": [
      {
        "name": "account",
        "type": "address",
        "indexed": false,
        "internalType": "address"
      }
    ],
    "anonymous": false
  },
  {
    "type": "event",
    "name": "Unpaused",
    "inputs": [
      {
        "name": "account",
        "type": "address",
        "indexed": false,
        "internalType": "address"
      }
    ],
    "anonymous": false
  },
  {
    "type": "event",
    "name": "Withdrawal",
    "inputs": [
      {
        "name": "user",
        "type": "address",
        "indexed": true,
        "internalType": "address"
      },
      {
        "name": "amount",
        "type": "uint256",
        "indexed": false,
        "internalType": "uint256"
      }
    ],
    "anonymous": false
  },
  {
    "type": "error",
    "name": "EnforcedPause",
    "inputs": []
  },
  {
    "type": "error",
    "name": "ExpectedPause",
    "inputs": []
  },
  {
    "type": "error",
    "name": "OwnableInvalidOwner",
    "inputs": [
      {
        "name": "owner",
        "type": "address",
        "internalType": "address"
      }
    ]
  },
  {
    "type": "error",
    "name": "OwnableUnauthorizedAccount",
    "inputs": [
      {
        "name": "account",
        "type": "address",
        "internalType": "address"
      }
    ]
  },
  {
    "type": "error",
    "name": "ReentrancyGuardReentrantCall",
    "inputs": []
  }
];
