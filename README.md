![Solidity](https://img.shields.io/badge/Solidity-0.8.20-blue)
![License: MIT](https://img.shields.io/badge/License-MIT-green)
![Network: Sepolia](https://img.shields.io/badge/Network-Sepolia-orange)

# KipuBank Smart Contract

## 🇪🇸 Español

### 📖 Descripción
**KipuBank** es un contrato inteligente escrito en Solidity que simula un banco descentralizado donde los usuarios pueden **depositar y retirar ETH** dentro de límites seguros definidos en el momento del despliegue.  
El contrato mantiene un registro individual de balances, cuenta la cantidad de depósitos y retiros, y emite eventos en cada operación exitosa.

Este proyecto forma parte del **Trabajo Final del Módulo 2 (Fundamentos de Solidity)** del Bootcamp EDP-HENRY | ETHKIPU. 
Cumple con las buenas prácticas de seguridad y documentación recomendadas en Solidity.

---

### ⚙️ Funcionalidades principales
- Los usuarios pueden **depositar ETH** en su propia bóveda (vault).
- Pueden **retirar ETH** hasta un límite máximo por transacción (`withdrawLimit`).
- Existe un **límite global de depósitos (`bankCap`)** establecido al momento del despliegue.
- Emite **eventos** en depósitos y retiros exitosos.
- Utiliza **errores personalizados** en lugar de mensajes de `require`.
- Mantiene contadores de cantidad de depósitos y retiros.
- Incluye funciones `external`, `private` y `view`.

---

### 🔒 Buenas prácticas implementadas
- Uso de **custom errors** (`ZeroDeposit`, `ExceedsWithdrawLimit`, `BankCapReached`, etc.).
- Patrón **checks-effects-interactions** para evitar vulnerabilidades.
- **Uso de modifiers** para validar condiciones previas.
- Manejo seguro de envíos de ETH.
- **NatSpec comments** en cada variable, función y error.
- Nombres de variables claros y descriptivos.

---

### 🧱 Variables principales
| Tipo | Nombre | Descripción |
|------|---------|-------------|
| `immutable` | `withdrawLimit` | Monto máximo de retiro permitido por transacción. |
| `immutable` | `bankCap` | Tope global de depósitos del banco. |
| `mapping(address => uint)` | `balances` | Almacena el saldo de cada usuario. |
| `uint` | `depositCount`, `withdrawalCount` | Contadores de operaciones. |

---

### 🚀 Despliegue
- **Red:** Sepolia Testnet  
- **Herramienta:** Remix IDE  
- **Wallet:** MetaMask  
- **Dirección del contrato:**  
  [`0x798Ba1cac315BA68584e899e302e4c49866e7a5B`](https://testnet.routescan.io/address/0x798Ba1cac315BA68584e899e302e4c49866e7a5B/contract/11155111/code)

Verificado en:
- ✅ **Sourcify:** Código fuente verificado automáticamente.  
- ✅ **Routescan:** [Ver contrato en Routescan](https://testnet.routescan.io/address/0x798Ba1cac315BA68584e899e302e4c49866e7a5B/contract/11155111/code)

---

### 🧪 Cómo interactuar
1. Abrir Remix y conectar MetaMask a la red **Sepolia**.  
2. En la pestaña “Deploy & Run”, ingresar los parámetros:
   - `bankCap` (por ejemplo: `100000000000000000000` → 100 ETH)
   - `withdrawLimit` (por ejemplo: `1000000000000000000` → 1 ETH)
3. Desplegar el contrato.  
4. Probar funciones:
   - `deposit()` → enviar ETH desde el campo **Value** (en wei o ETH enteros, sin decimales como 0.5).  
   - `withdraw(uint256)` → ingresar cantidad en wei menor o igual a `withdrawLimit`.  
   - `balanceOf(address)` → ver saldo de una cuenta.  
   - `depositCount()` y `withdrawalCount()` → consultar contadores.

---

### 👩‍💻 Autoría
Proyecto desarrollado por **Daniela Silvana Tochi**  
Para el **Módulo 2**  
**Bootcamp:** EDP-HENRY | ETHKIPU  
**Año:** 2025

---

## 🇬🇧 English

### 📖 Description
**KipuBank** is a Solidity smart contract that simulates a decentralized bank.  
Users can **deposit and withdraw ETH** within secure limits defined during deployment.  
The contract keeps track of balances, deposit and withdrawal counts, and emits events for every successful operation.

This project is part of the **Module 2 Final Project** for the Bootcamp EDP-HENRY | ETHKIPU, following Solidity best practices for security and documentation.

---

### ⚙️ Main Features
- Users can **deposit ETH** into their personal vault.
- Users can **withdraw ETH** up to a fixed per-transaction limit (`withdrawLimit`).
- The bank has a **global deposit cap (`bankCap`)** set at deployment.
- Emits **events** on successful deposits and withdrawals.
- Uses **custom errors** instead of `require` messages.
- Keeps counters for total deposits and withdrawals.
- Includes `external`, `private`, and `view` functions.

---

### 🔒 Security Practices
- **Custom errors** for better gas efficiency and clarity.
- **Checks-Effects-Interactions** pattern applied.
- **Modifiers** to validate conditions.
- Safe ETH transfers.
- **NatSpec documentation** on all functions and variables.
- Clean and descriptive naming conventions.

---

### 🧱 Key Variables
| Type | Name | Description |
|------|------|-------------|
| `immutable` | `withdrawLimit` | Maximum amount allowed per withdrawal. |
| `immutable` | `bankCap` | Total deposit limit for the bank. |
| `mapping(address => uint)` | `balances` | Tracks user balances. |
| `uint` | `depositCount`, `withdrawalCount` | Operation counters. |

---

### 🚀 Deployment
- **Network:** Sepolia Testnet  
- **Tool:** Remix IDE  
- **Wallet:** MetaMask  
- **Contract Address:**  
  [`0x798Ba1cac315BA68584e899e302e4c49866e7a5B`](https://testnet.routescan.io/address/0x798Ba1cac315BA68584e899e302e4c49866e7a5B/contract/11155111/code)

Verified on:
- ✅ **Sourcify** – Automatic source verification.  
- ✅ **Routescan:** [View on Routescan](https://testnet.routescan.io/address/0x798Ba1cac315BA68584e899e302e4c49866e7a5B/contract/11155111/code)

---

### 🧪 How to Interact
1. Open Remix and connect MetaMask to **Sepolia testnet**.  
2. In “Deploy & Run” tab, enter:
   - `bankCap` (e.g. `100000000000000000000` → 100 ETH)  
   - `withdrawLimit` (e.g. `1000000000000000000` → 1 ETH)
3. Deploy the contract.  
4. Test functions:
   - `deposit()` → send ETH using the **Value** field (in wei, no decimals like 0.5).  
   - `withdraw(uint256)` → withdraw up to `withdrawLimit`.  
   - `balanceOf(address)` → check a user’s balance.  
   - `depositCount()` and `withdrawalCount()` → check operation counters.

---

### 👩‍💻 Author
Developed by **Daniela Silvana Tochi**  
**Module 2 – EDP-HENRY | ETHKIPU**  
**Year:** 2025
