# SafeVault.sol

## Bug 1: Arbitrary-account withdrawal via parameter mix-up
### Lines: 129–135
#### Issue: 
withdraw(token, shares, receiver) calls _internalWithdraw(token, shares, receiver, msg.sender), swapping owner and receiver. _burnShares(shares, owner) then burns the provided address’s shares and pays out to receiver = msg.sender.
#### Impact/Severity: Critical 
direct theft of another user’s shares/underlying.
#### Exploit: 
Attacker calls withdraw(token, victimShares, victimAddress) and receives the proceeds while burning the victim’s shares.

## Bug 2: ETH deposit swaps entire WETH balance
### Lines: 199–206, especially 203
#### Issue: 
After wrapping ETH, it sets amountInWETH = weth.balanceOf(address(this)), i.e., total contract WETH, not just the amount for this deposit.
#### Impact/Severity: High 
fund loss/mis-accounting. One depositor can unintentionally/strategically swap previous users’ WETH.
#### Exploit: 
Deposit tiny ETH with swapOn=true; contract swaps all WETH (including others’) and attributes shares based on that path.

## Bug 3: 
### Lines: 275-276
        _userAccounts[owner].balances[token] -=
            (swapOn ? amountInUnderlying : amountInOriginalToken); // Update user balance
#### Issue:
When `swapOn` is `false` and `token == address(underlyingToken)`, this line reduces 0.
#### Recommendation:
Add `amountInOriginalToken = amountInUnderlying` below line 267.

## Bug 4: Receiver ignored on ETH withdrawals
### Lines: 334–337
#### Issue:
_handleETHWithdrawal always transfers ETH to msg.sender, ignoring the receiver argument.
#### Impact/Severity: High 
misdirected payouts / griefing.
#### Exploit:
Call withdraw(..., receiver=someoneElse) and still receive the ETH yourself.
#### Recommendation:
Use receiver consistently for ETH transfers.

## Bug 5: Oracle math uses single-price instead of ratio
### Lines: 211–214, 269–273
### Issue:
Converts values using only price(token) instead of price(token)/price(underlying).
#### Impact/Severity: High 
mint/withdraw mispricing, value extraction.
#### Exploit:
Choose a token with misaligned/misconfigured feed to mint excess shares or withdraw more assets.
#### Recommendation:
Compute amountInUnderlying = amount * price(token) / price(underlying) with proper decimals.

## Bug 6: Uniswap V3 price direction not handled
### Lines: 356–37
#### Issue:
Squares sqrtPriceX96 without checking whether token is pool’s token0 or token1.
#### Impact/Severity: Medium 
poor slippage bounds / failed swaps / value loss.
#### Exploit:
If token ordering opposite, minAmountOut is wrong, causing revert or bad pricing.
#### Recommendation:
Check token0/token1 and use reciprocal if needed, or query quoter contract.

## Bug 7: depositWithPermit allows ETH path
### Lines: 116–126
#### Issue:
Calls IERC20Permit(token).permit(...) unconditionally. If token == address(0) or non-2612 token, reverts.
#### Impact/Severity: Medium 
DoS / unexpected reverts.
#### Exploit:
Passing ETH or non-permit token breaks deposit.
#### Recommendation:
Restrict to valid ERC20Permit tokens only; block address(0).

## Bug 8: Reentrancy surface on flashLoan
### Lines: 138–163
#### Issue:
flashLoan not marked nonReentrant; callback can reenter deposit/withdraw/collect.
#### Impact/Severity: High 
state manipulation / theft.
#### Recommendation:
Add nonReentrant modifier to flashLoan.

# SafeLock.sol

## Bug 1: Anyone can withdraw ETH via “fee collection”
### Lines: 183–186
#### Issue:
collectFlashloanFee is public with no access control, transfers ETH to caller.
#### Impact/Severity: Critical 
ETH drain.
#### Exploit:
Call repeatedly to drain all ETH not counted in totalRewards.
#### Recommendation:
Restrict to onlyOwner and properly track/decrement rewards.

## Bug 2: Rewards ignore stake size & pool balance
### Lines: 141–149 
#### Issue:
Rewards depend only on duration, not stake amount; totalRewards never decremented.
#### Impact/Severity: High 
reward overpayment/insolvency.
#### Exploit:
Lock 1 wei for max duration -> claim near-max reward regardless of funding.
#### Recommendation:
Pro-rate rewards by stake size and cap by available pool balance.

## Bug 3: Flash loan has no fee and weak repayment invariant
### Lines: 151–176 (SafeLock.sol)
#### Issue:
No pro-rata fee applied; repayment check is require(msg.value >= FLASHLOAN_FEE, "Incorrect fee amount") without considering flashloan amount.
#### Impact/Severity: Medium 
free loans / accounting manipulation.
#### Exploit:
Borrow, reenter, manipulate state to satisfy invariant with fewer shares returned.
#### Recommendation:
Charge explicit pro-rata fee and enforce repayment of amount + fee(considering flash loaned amount).

## Bug 4: Lock reward time cast & single-lock constraint quirks
### Lines: 22–26, 60–73, 75–88 (SafeLock.sol)
#### Issue:
expiry cast to uint32 → overflows after year 2106; single active lock per user blocks topping up/extending.
#### Impact/Severity: Low 
edge-case correctness/UX.
#### Exploit:
No theft, but users can be griefed (no extend/compound).
#### Recommendation:
Use uint64 for timestamps and allow lock extension logic.