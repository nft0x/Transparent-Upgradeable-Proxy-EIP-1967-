# Transparent-Upgradeable-Proxy-EIP-1967-
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/proxy/transparent/TransparentUpgradeableProxy.sol";
import "@openzeppelin/contracts/proxy/transparent/ProxyAdmin.sol";

// Logic contract (deploy separately)
contract LogicV1 is Initializable {
    uint256 public value;

    function initialize(uint256 _value) public initializer {
        value = _value;
    }

    function setValue(uint256 _newValue) public {
        value = _newValue;
    }
}

// To deploy: First deploy LogicV1, then ProxyAdmin, then TransparentUpgradeableProxy
// (Use Remix or script for full proxy setup)
