# ERC20-with-Tax-Reflection
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract TaxToken is ERC20, Ownable {
    uint256 public taxFee = 5; // 5%
    uint256 public burnFee = 2; // 2%
    address public marketingWallet;

    constructor(address _marketingWallet) ERC20("TaxBase Token", "TBT") Ownable(msg.sender) {
        marketingWallet = _marketingWallet;
        _mint(msg.sender, 1000000000 * 10 ** decimals());
    }

    function _transfer(address sender, address recipient, uint256 amount) internal override {
        uint256 taxAmount = (amount * taxFee) / 100;
        uint256 burnAmount = (amount * burnFee) / 100;
        uint256 sendAmount = amount - taxAmount - burnAmount;

        super._transfer(sender, marketingWallet, taxAmount);
        _burn(sender, burnAmount);
        super._transfer(sender, recipient, sendAmount);
    }

    function setTaxFee(uint256 newTax) public onlyOwner {
        taxFee = newTax;
    }
}
