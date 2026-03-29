# SimpleEvent.sol
Deploy a contract on Base SimpleEvent.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleEvent {
    event Action(address user, uint value);

    function trigger(uint _value) public {
        emit Action(msg.sender, _value);
    }
}
