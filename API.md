All methods are present in `crypt_example.php`.

The script works with the following networks:
* `test` Test network with the ability to create an address with a balance
* `dev` Test network
* `main` main network

#### generate
Generate MH address

Example:
```shell
php crypt_example.php method=generate
```

#### fetch-balance
Get balance for MH address

Params:
- net - network
- address - MH address

Example:
```shell
php crypt_example.php method=fetch-balance net=test address=0x003d3b27f544d1dc03d6802e6379fdcfc25e0b73272b62496b
```
#### fetch-history
Get history for MH address

Params:
- net - network
- address - MH address

Example:
```shell
php crypt_example.php method=fetch-history net=test address=0x003d3b27f544d1dc03d6802e6379fdcfc25e0b73272b62496b
```

#### get-tx
Get transaction information by hash

Params:
- net - network
- hash - transaction hash

Example:
```shell
php crypt_example.php method=get-tx net=test hash=ee0e11b793ff5a5b0d6954f0da4964ceb53f9887480e9a5e42608830ed401963
```

#### send-tx
Create and send transaction

Params:
- net - network
- address - MH address (from created addresses)
- to - MH address
- value

Example:
```shell
php crypt_example.php method=send-tx net=test address=0x003d3b27f544d1dc03d6802e6379fdcfc25e0b73272b62496b to=0x00525d3f6326549b8974ef669f8fced6153109ba60d52d547d value=1000 
```