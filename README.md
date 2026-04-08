# 🏦 Simple Bank System (C)

Professional console-based banking system written in C.

## Features

- ✅ Account creation with PIN authentication
- ✅ Deposit / Withdraw operations
- ✅ Check balance with security
- ✅ View all accounts
- ✅ Persistent data storage (accounts.dat)
- ✅ Modular architecture
- ✅ Makefile build system

## Project Structure

```
Simple-Bank-System/
├── src/
│   ├── main.c      # Main program & menu
│   ├── bank.c      # Banking operations
│   └── utils.c     # Utility functions
├── include/
│   ├── bank.h      # Bank declarations
│   └── utils.h     # Utils declarations
├── data/
│   └── accounts.dat # Account storage
├── build/          # Compiled binaries
├── Makefile        # Build configuration
├── README.md       # This file
├── LICENSE         # MIT License
└── .gitignore      # Git ignore rules
```

## Quick Start

### Build
```bash
make
```

### Run
```bash
make run
```

### Clean
```bash
make clean
```

## Usage

1. Run the program with `make run`
2. Choose from the menu:
   - **1**: Create Account
   - **2**: Deposit Money
   - **3**: Withdraw Money
   - **4**: Check Balance
   - **5**: View All Accounts
   - **6**: Exit

## Author

**Ansen Bless**

## License

MIT License - Copyright (c) 2026