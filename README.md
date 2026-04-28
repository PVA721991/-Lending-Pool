# Lending-Pool
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

contract SimpleLendingPool {
    mapping(address => uint256) public deposits;
    mapping(address => uint256) public borrows;

    uint256 public totalDeposits;
    uint256 public collateralFactor = 70; // 70%

    error InsufficientCollateral();
    error InsufficientLiquidity();

    event Deposited(address user, uint256 amount);
    event Borrowed(address user, uint256 amount);

    function deposit() public payable {
        deposits[msg.sender] += msg.value;
        totalDeposits += msg.value;
        emit Deposited(msg.sender, msg.value);
    }

    function borrow(uint256 amount) public {
        uint256 maxBorrow = (deposits[msg.sender] * collateralFactor) / 100;
        if (amount > maxBorrow) revert InsufficientCollateral();
        if (amount > address(this).balance - totalDeposits + deposits[msg.sender]) revert InsufficientLiquidity();

        borrows[msg.sender] += amount;
        payable(msg.sender).transfer(amount);
        emit Borrowed(msg.sender, amount);
    }
