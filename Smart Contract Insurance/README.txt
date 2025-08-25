# SafeFi — Smart Contract Insurance on ICP (Rust)

MVP: contract registry, premium quote, buy policy, file claim, committee voting, payout.

## Quickstart

```bash
# Start local replica
dfx start --background

# Set up two committee identities (optional but recommended)
dfx identity new committee1 || true
dfx identity new committee2 || true
COM1=$(dfx identity --identity committee1 get-principal)
COM2=$(dfx identity --identity committee2 get-principal)

# Deploy (2-of-2 approvals, 30-day default duration)
dfx deploy --argument "(vec {principal \"$COM1\"; principal \"$COM2\"}, 2:nat32, 30:nat32)"
SAFEFI_ID=$(dfx canister id safefi)
ASSETS_ID=$(dfx canister id safefi_assets)
echo $SAFEFI_ID
echo $ASSETS_ID
