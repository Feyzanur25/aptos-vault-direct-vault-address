# aptos-vault-direct-vault-address[README.md](https://github.com/user-attachments/files/22060073/README.md)
# Aptos Vault – Direct `vault_address` Version

This project is a modified version of the Aptos Vault smart contract.  
It improves efficiency by directly using the `vault_address` instead of deriving it from the admin address.

## ✨ Key Changes
- Removed `get_vault_address`
- All functions now accept `vault_address` directly
- Admin checks use the `admin` field stored inside the `Vault` resource
- Added bonus function `transfer_admin` to allow ownership transfer

## 📦 Project Structure
- `Move.toml` → Project manifest and dependencies
- `sources/vault.move` → The vault smart contract

## 🚀 Deployment (Remix + WELLDONE Wallet)
1. Install [WELLDONE Wallet](https://welldone.studio) and switch to Aptos Devnet/Testnet
2. Import this project into Remix IDE with the WELLDONE Code plugin
3. Update `Deployer` address in `Move.toml` to your wallet address
4. Build and publish the package
5. Call `init_module(admin, seed)` to create a vault

## 🧪 Testing Scenarios
- **Deposit**: Admin deposits AptosCoin → `total_balance` increases  
- **Allocate**: Admin allocates tokens to user  
- **Claim**: User claims allocated tokens → balance transfers correctly  
- **Withdraw**: Admin withdraws unallocated tokens  
- **Access Control**: Non-admin attempts fail with `E_NOT_ADMIN`  
- **Bonus**: Ownership transfer with `transfer_admin`

## 🔒 Security Notes
- Only the current `admin` can allocate or withdraw
- Vault always verifies that its signer capability matches the correct vault address
- Events are emitted for all major actions (deposit, allocate, claim, withdraw, transfer_admin)
