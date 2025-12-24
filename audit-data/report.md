---
title: BriVault Audit Report
author: Samuel JBN
date: Novemver 13, 2025
header-includes:
  - \usepackage{titling}
  - \usepackage{graphicx}
---

\begin{titlepage}
    \centering
    \begin{figure}[h]
        \centering
        \includegraphics[width=0.5\textwidth]{logo.pdf} 
    \end{figure}
    \vspace*{2cm}
    {\Huge\bfseries Protocol Audit Report\par}
    \vspace{1cm}
    {\Large Version 1.0\par}
    \vspace{2cm}
    {\Large\itshape Samuel\par}
    \vfill
    {\large \today\par}
\end{titlepage}

\maketitle

<!-- Your report starts here! -->

Prepared by: [Samuel JBN]
Lead Security Auditor: 
- Samuel JBN

# Table of Contents
- [Table of Contents](#table-of-contents)
- [Protocol Summary](#protocol-summary)
- [Disclaimer](#disclaimer)
- [Risk Classification](#risk-classification)
- [Audit Details](#audit-details)
  - [Scope](#scope)
  - [Roles](#roles)
- [Executive Summary](#executive-summary)
  - [Issues found](#issues-found)
- [Findings](#findings)
  - [High](#high)
    - [\[H-1\] Missing participation guard in `BriVault::joinEvent` causes inaccurate cccounting and reward manipulation](#h-1-missing-participation-guard-in-brivaultjoinevent-causes-inaccurate-cccounting-and-reward-manipulation)
  - [Medium](#medium)
    - [\[M-1\] Overwriting `stakedAsset` in `BriVault::deposit` Causes Loss of Previous Deposits and Inaccurate Share Accounting](#m-1-overwriting-stakedasset-in-brivaultdeposit-causes-loss-of-previous-deposits-and-inaccurate-share-accounting)
    - [\[M-2\] Ignoring receiver in `BriVault::deposit` causes misaligned share allocation and inaccurate accounting](#m-2-ignoring-receiver-in-brivaultdeposit-causes-misaligned-share-allocation-and-inaccurate-accounting)

# Protocol Summary

BriVault is a protocol that implements a tournament betting vault using the ERC4626 tokenized vault standard. It allows users to deposit an ERC20 asset to bet on a team. After the tournament ends and the winning team is determined by the contract owner, users who bet on the correct team can withdraw their share of the total pooled assets. The protocol is designed to manage team-based bets and distribute rewards proportionally to deposits.

# Disclaimer

The team, Samuel, made every effort to identify potential vulnerabilities in the code within the allocated time. However, Samuel holds no responsibility for the findings presented in this document. This security audit does not constitute an endorsement of the underlying business or product. The audit was time-boxed, and the review focused solely on the security aspects of the Solidity contract implementations.

# Risk Classification

|            |        | Impact |        |     |
| ---------- | ------ | ------ | ------ | --- |
|            |        | High   | Medium | Low |
|            | High   | H      | H/M    | M   |
| Likelihood | Medium | H/M    | M      | M/L |
|            | Low    | M      | M/L    | L   |

We use the [CodeHawks](https://docs.codehawks.com/hawks-auditors/how-to-evaluate-a-finding-severity) severity matrix to determine severity. See the documentation for more details.

# Audit Details 

## Scope
```
./src/
-- briTechToken.sol
-- briVault.sol
```
## Roles

- Owner: Only the owner can set the winner after the event ends.  
- Users: Users must deposit assets and pay the participation fee.  
  - Users cannot deposit once the event has started.  
  - Users can only join events after making a deposit.

# Executive Summary

This audit was conducted independently over a period of four days using Foundry as the primary testing and analysis tool. The review focused on the security, correctness, and best practices of the smart contracts under examination. All findings presented in this report reflect the vulnerabilities and observations identified during this period, without implying endorsement of the underlying project or its business model.

## Issues found

| Severity | Number of issues found |
| -------- | ---------------------- |
| High     | 1                      |
| Medium   | 2                      |
| Low      | 0                      |
| Info     | 0                      |
| Total    | 3                      |

# Findings
## High

### [H-1] Missing participation guard in `BriVault::joinEvent` causes inaccurate cccounting and reward manipulation

**Description:**
The `BriVault::joinEvent` function does not prevent repeated participation by the same user. Each call appends the same address to `usersAddress`, increments `numberOfParticipants`, and adds their existing `participantShares` to `totalParticipantShares` without a new deposit. The function also overwrites `userToCountry[msg.sender]` and `userSharesToCountry[msg.sender][countryId]` without removing the previous entry, allowing cumulative inflation of participation metrics.

**Impact:**
A user can call `joinEvent()` multiple times to inflate `numberOfParticipants` and `totalParticipantShares` without increasing their deposit. This breaks ERC4626 accounting, distorts team statistics, and enables manipulation of reward distribution, directly affecting vault fairness and financial accuracy.

**Proof of Concept:**
The following Foundry test demonstrates the issue. A single user joins the event three times, resulting in inflated totals despite no additional deposits.

<details> <summary>Proof of Code</summary>

```js
function test_joinEventMultipleCallsInflateTotalShares() public {
    vm.startPrank(user1);
    mockToken.approve(address(briVault), 5 ether);
    briVault.deposit(5 ether, user1);

    // Multiple joins before the event start
    briVault.joinEvent(0);
    briVault.joinEvent(1);
    briVault.joinEvent(2);
    vm.stopPrank();

    uint256 participantCount = briVault.numberOfParticipants();
    uint256 totalShares = briVault.totalParticipantShares();
    uint256 userShares = briVault.balanceOf(user1);

    console.log("Participant Count:", participantCount);
    console.log("Total Participant Shares:", totalShares);
    console.log("User Shares:", userShares);

    assertEq(participantCount, 3, "Duplicate joins counted as new participants");
    assertEq(totalShares, userShares * 3, "Total shares inflated by multiple joins");
}
```
</details>
Observed Output:
```
Participant Count: 3
Total Participant Shares: 30
User Shares: 10
```

This confirms that repeated joinEvent calls artificially multiply a user’s share contribution.

**Recommended Mitigation:**

Option 1 – Disallow Multiple Joins
Prevent repeated participation by tracking user entries and reverting on subsequent calls.
```diff
+ error alreadyJoined();
+ mapping(address => bool) private hasJoined;

function joinEvent(uint256 countryId) public {
    if (stakedAsset[msg.sender] == 0) revert noDeposit();
    if (countryId >= teams.length) revert invalidCountry();
    if (block.timestamp > eventStartDate) revert eventStarted();
+   if (hasJoined[msg.sender]) revert alreadyJoined();

+   hasJoined[msg.sender] = true;

    userToCountry[msg.sender] = teams[countryId];
    uint256 participantShares = balanceOf(msg.sender);
    userSharesToCountry[msg.sender][countryId] = participantShares;

    usersAddress.push(msg.sender);
    numberOfParticipants++;
    totalParticipantShares += participantShares;

    emit joinedEvent(msg.sender, countryId);
}
```

Option 2 – Allow Safe Team Switching
If team switching is required before the event begins, update accounting correctly when users change teams.
```diff
+ error alreadyJoined();
+ mapping(address => bool) private hasJoined;
+ mapping(address => uint256) private userCountryId;

function joinEvent(uint256 countryId) public {
    if (stakedAsset[msg.sender] == 0) revert noDeposit();
    if (countryId >= teams.length) revert invalidCountry();
    if (block.timestamp > eventStartDate) revert eventStarted();

    uint256 participantShares = balanceOf(msg.sender);

+   if (hasJoined[msg.sender]) {
+       uint256 previousCountryId = userCountryId[msg.sender];
+       totalParticipantShares -= userSharesToCountry[msg.sender][previousCountryId];
+       userSharesToCountry[msg.sender][previousCountryId] = 0;
+   } else {
+       hasJoined[msg.sender] = true;
        usersAddress.push(msg.sender);
        numberOfParticipants++;
    }

+   userCountryId[msg.sender] = countryId;
    userToCountry[msg.sender] = teams[countryId];
    userSharesToCountry[msg.sender][countryId] = participantShares;
    totalParticipantShares += participantShares;

    emit joinedEvent(msg.sender, countryId);
}
```

## Medium

### [M-1] Overwriting `stakedAsset` in `BriVault::deposit` Causes Loss of Previous Deposits and Inaccurate Share Accounting

**Description:**
The `BriVault::deposit` function overwrites a participant’s previous stake when they make multiple deposits. Specifically, the line
```
stakedAsset[receiver] = stakeAsset;
```
replaces any existing value in stakedAsset instead of adding to it. As a result, if a user deposits multiple times, only the latest deposit is recorded, while prior deposits are effectively ignored in the vault’s internal accounting.

**Impact:**
Overwriting `stakedAsset` on multiple deposits causes undercounted user stakes, inaccurate share calculations, and incorrect reward distributions.

**Proof of Concept:**
A Foundry test confirms that multiple deposits overwrite the previous stakedAsset value instead of accumulating it, leading to inaccurate accounting.

<details> <summary>Proof of Code</summary>

```js
function test_depositOverwrite() public {
    vm.startPrank(user1);
    mockToken.approve(address(briVault), 10 ether);

    briVault.deposit(1 ether, user1);
    uint256 firstDeposit = briVault.stakedAsset(user1);

    briVault.deposit(1 ether, user1);
    uint256 SecondDeposit = briVault.stakedAsset(user1);

    briVault.deposit(1 ether, user1);
    uint256 afterThirdDeposit = briVault.stakedAsset(user1);

    vm.stopPrank();

    console.log("First deposit recorded:", firstDeposit);
    console.log("Second deposit recorded:", SecondDeposit);
    console.log("After third deposit recorded:", afterThirdDeposit);

    assertEq(afterThirdDeposit, firstDeposit, "Previous deposit was incorrectly accumulated");
}
```
</details>

When executed, Foundry outputs:
```
First deposit recorded: 0.985 ether
Second deposit recorded: 0.985 ether
After third deposit recorded: 0.985 ether
```
This demonstrates that even after three consecutive deposits of 1 ETH each, the vault’s recorded stake remains at 0.985 ETH. This confirms that the `stakedAsset` mapping is overwritten on each deposit rather than accumulating.

**Recommended Mitigation:**

To ensure accurate accounting and prevent overwriting of previous deposits, the `BriVault::deposit` function should accumulate a user’s total stake instead of replacing it.

Replace this line:
```
stakedAsset[receiver] = stakeAsset;
```

With the corrected accumulation logic:
```
stakedAsset[receiver] += stakeAsset;
```

This change ensures that each new deposit adds to the user’s existing stake rather than overwriting it.

If you also want to protect against potential overflow (for future-proofing against large token amounts, even though uint256 is safe in practice), you can use OpenZeppelin’s SafeMath pattern or Solidity 0.8+ built-in checked arithmetic:
```
stakedAsset[receiver] = stakedAsset[receiver] + stakeAsset;
```

Additionally, to improve accounting accuracy across all related mappings and totals:

Ensure that any logic using `totalAssets()` or `totalParticipantShares` reflects this accumulation.

Consider emitting an event that records cumulative deposit updates for transparency, for example:

`emit DepositUpdated(receiver, stakedAsset[receiver]);`

This fix guarantees that repeated deposits are correctly tracked, preserving ERC4626 accounting integrity and ensuring fair and accurate reward distribution.

### [M-2] Ignoring receiver in `BriVault::deposit` causes misaligned share allocation and inaccurate accounting

**Description:**
The `BriVault::deposit` function accepts a `receiver` parameter intended to specify the account for which the deposit is made. However, when minting vault shares, the function ignores `receiver` and instead mints shares to `msg.sender`. As a result, the address that receives the ERC4626 shares may not match the address for which the stake is recorded in `stakedAsset`, creating a disconnect between the recorded deposit and the allocated shares.

**Impact:**
Deposited shares may be allocated to the wrong address, causing misaligned rewards, inaccurate accounting, and potential misuse.

**Proof of Concept:**
A simple test demonstrates that depositing for another address mints shares to the caller instead of the intended receiver:

<details> <summary>Proof of Code</summary>

```js
function test_depositForAnotherUser() public {
    vm.startPrank(user1);
    mockToken.approve(address(briVault), 5 ether);

    // Attempt to deposit on behalf of user2
    uint256 shares = briVault.deposit(1 ether, user2);

    vm.stopPrank();

    // Verify minted shares
    uint256 user1Shares = briVault.balanceOf(user1);
    uint256 user2Shares = briVault.balanceOf(user2);

    console.log("User1 shares:", user1Shares);
    console.log("User2 shares:", user2Shares);

    // PoC check: shares are incorrectly minted to user1, not user2
    assertGt(user1Shares, 0, "User1 should have received shares");
    assertEq(user2Shares, 0, "User2 should not have received shares");
}
```
</details>

Observed Output:
```
User1 shares: 985000000000000000
User2 shares: 0
```
This confirms that shares are minted to the caller (msg.sender) instead of the receiver, proving the misallocation issue.

**Recommended Mitigation:**
To ensure shares are correctly allocated to the intended account, update the `_mint` call to use the `receiver` parameter instead of `msg.sender`:
```
_mint(receiver, participantShares);
```
Alternatively, if the design should disallow depositing on behalf of others, enforce that the caller must be the `receiver`:
```
require(msg.sender == receiver, "Cannot deposit on behalf of another address");
```
This ensures that the minted ERC4626 shares always match the recorded stake in stakedAsset, maintaining accurate accounting and preventing misallocation of rewards.


