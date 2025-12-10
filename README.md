# base1
Reading ERC-20 Balances From Base Python
contract = w3.eth.contract(address=token, abi=erc20_abi)
balance = contract.functions.balanceOf(wallet).call()
Java
Function f = new Function("balanceOf",
    Arrays.asList(new Address(wallet)),
    Arrays.asList(new TypeReference<Uint256>() {}));
