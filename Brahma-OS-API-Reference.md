# 1. Wallet Library

## *1.1 brahmaos.app.WalletManager*

**WalletManager** can create, backup, and manage your bitcoin and ethereum wallets.

### **1.1.1 Public Methods**

#### **createWallet**
 
Create wallet for every chain path supported by brahma os. In this way, we will save keyStore and the encrypted mnemonics.    
<font color="#FF0000">This function better call in new Thread.</font>

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| name | String | Wallet name. |
| password | String | Password for encrypt mnemonics that generate ethereum keyStore. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
||List<`WalletData`>|The List of Ethereum wallet information created for each chain path supported by brahma os. |

#### **createEthereumWallet**
  
Create ethereum wallet with name and password. In this way, we will save keyStore and the encrypted mnemonics.    
<font color="#FF0000">This function better call in new Thread.</font>

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| name | String | Wallet name. |
| password | String | Password for encrypt mnemonics and generate ethereum keyStore. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
||WalletData|Information about the created Ethereum wallet. |

#### **createBitcoinWallet**
  
Create bitcoin wallet with name and password. It will broadcast download progress of chain blocks with actions `BrahmaIntent.ACTION_WALLETAPPKIT_SETUP_COMPLETE, BrahmaIntent.ACTION_CHAIN_DOWNLOAD_STARTED, BrahmaIntent.ACTION_CHAIN_DOWNLOAD_PROGRESS, BrahmaIntent.ACTION_START_DOWNLOAD, BrahmaIntent.ACTION_DONE_DOWNLOAD` to the GUI.    
<font color="#FF0000">This function better call in new Thread.</font>

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| name | String | Wallet name. |
| password | String | Password for encrypt mnemonics. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
|| WalletData | Information about the created bitcoin wallet. |

#### **checkPasswordForWallet**

Validate the password of the exist wallet.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| walletData | WalletData | Wallet information which should be exist in the system. |
| password | String | The password set for this wallet. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
|| boolean | true means password is right, false means faild to validate. |

#### **deleteWalletByAddress**

Delete wallet with wallet address if it exists on the phone. Default wallet can not be deleted.    
<font color="#FF0000">This function better call in new Thread.</font>

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| address | String | Ethereum wallet address should be start with prefix 0x, and bitcoin wallet should be base-58 encoded String representation of the main address. |
| password | String | Password used to validate the wallet. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
||int|Returns error code defines in `WalletManager`. |

#### **updateWalletNameForAddress**

Update the wallet's name.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| newName | String | String of the new name. |
| address | String | Ethereum wallet address should be start with prefix 0x, and bitcoin wallet should be base-58 encoded String representation of the main address. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
||int|Returns error code defines in WalletManager. |

#### **updateWalletAvatarForAddress**

Update the wallet's avatar.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| newAvatar | String | Path of the new avatar. |
| address | String | Ethereum wallet address should be start with prefix 0x, and bitcoin wallet should be base-58 encoded String representation of the main address. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
||int|Returns error code defines in WalletManager. |

#### **updateWalletPasswordForAddress**
 
Update the wallet's password.    
<font color="#FF0000">This function better call in new Thread.</font>

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| address | String | Ethereum wallet address should be start with prefix 0x, and bitcoin wallet should be base-58 encoded String representation of the main address |
| oldPassword | String | Old password used to verify the wallet. |
| newPassword | String | New password used to regenerate the wallet's keyStore for ethereum and encrypt the mnemonics of the new `WalletData` . |

| Return | Type | Description |
|:-------:|:-------:|:------:|
||int|Returns error code defines in `WalletManager`. |

#### **importEthereumWallet**

Import Ethereum wallet by private key or mnemonics or keyStore string.        
<font color="#FF0000">This function better call in new Thread.</font>

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| name | String | Wallet name. |
| password | String | Password to generate ethereum keyStore. |
| data | String | Private key or mnemonics or keyStore string to generate wallet. |
| dataType | int | Point the way to import ethereume wallet,  defined in `WalletManager`, such as `IMPORT_BY_PRIVATE_KEY, IMPORT_BY_MNEMONICS, IMPORT_BY_KEYSTORE`. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
||WalletData|Information about the imported Ethereum wallet. |

#### **importBitcoinWallet**

Import bitcoin wallet. For now we only support import by mnemonics. It will broadcast download progress of chain blocks with actions `BrahmaIntent.ACTION_WALLETAPPKIT_SETUP_COMPLETE, BrahmaIntent.ACTION_CHAIN_DOWNLOAD_STARTED, BrahmaIntent.ACTION_CHAIN_DOWNLOAD_PROGRESS, BrahmaIntent.ACTION_START_DOWNLOAD, BrahmaIntent.ACTION_DONE_DOWNLOAD` to the GUI.    
<font color="#FF0000">This function better call in new Thread.</font>

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| name | String | Wallet name. |
| password | String | Password for the wallet. |
| data | String | The mnemonics string to generate wallet. |
| dataType | int | We only support import by `IMPORT_BY_MNEMONICS` defined in `WalletManager`. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
||WalletData| Information about the imported bitcoin wallet. |

#### **exportEthereumWalletPrivateKey**

Export the ethereum wallet's private key string.    
<font color="#FF0000">This function better call in new Thread.</font>

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| address | String | Ethereum wallet address which should be start with prefix 0x. |
| password | String | The right password of this wallet. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
|| String | Return the private key string got by this ethereum wallet's keystore and the right password. If return null, means there is error. |

#### **getBitcoinPrivateKeysCount**

Used to get the total private keys count of this bitcoin wallet.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| address | String | Bitcoin wallet's address which should be base-58 encoded String representation of the main address. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
|| int | The count of private keys, and -1 means has error such as wallet not exist or fail to get kit etc. |

#### **getBitcoinLastBlockSeenHeight**

Used to get the last block seen height of this bitcoin wallet.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| address | String | Bitcoin wallet's address which should be base-58 encoded String representation of the main address. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
|| int | The height of the last seen block, and -1 means has error such as wallet not exist or fail to get kit etc. |

#### **getBitcoinLastBlockSeenTime**

Used to get the string value of last block seen time of this bitcoin wallet.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| address | String | Bitcoin wallet's address which should be base-58 encoded String representation of the main address. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
|| String | The time string value of the last seen block, and null means error. |

#### **getBitcoinCurrentReceiveAddress**

Used to get the current receive address of this bitcoin wallet.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| address | String | Bitcoin wallet's address which should be base-58 encoded String representation of the main address. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
|| String | The base58 string of current receive address of the bitcoin wallet. |

#### **checkBitcoinDoneDownloaded**

Used to check whether has done downloaded the chain blocks for bitcoin.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| address | String | Bitcoin wallet's address which should be base-58 encoded String representation of the main address. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
|| boolean | true means has done downloaded, false means has not done. |

#### **getAllWallets**

Get the imformations list of all wallets which have been created or imported.

| Return | Type | Description |
|:-------:|:-------:|:------:|
||List<`WalletData`>|The imformations list of all wallets which have been created or imported.|

#### **getWalletsForChainType**

Get the imformations list of given chain type wallets which have been created or imported.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| chainType | String  | Chain path supported by brahma os, defined in `WalletManager`. such as `WALLET_CHAIN_TYPE_BTC, WALLET_CHAIN_TYPE_ETH`.  |

| Return | Type | Description |
|:-------:|:-------:|:------:|
||List<`WalletData`>|The imformations list of given chain type wallets which have been created or imported. Maybe null if wallets with this chain type do not exist now. |

#### **getWalletDataByAddress**

Get the wallet's imformation by the wallet's address.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| address | String | Ethereum wallet address should be start with prefix 0x, and bitcoin wallet should be base-58 encoded String representation of the main address. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
|| `WalletData`| The information object of the found wallet. It can be null if not exits.|

#### **getEthereumBalanceStringByAddress**
**`public String getEthereumBalanceStringByAddress(String address, String tokenAddress)`**

Get blance of the ethereum wallet from the default url:  https://mainnet.infura.io/Gy3Csyt4bzKIGsctm3g0.    
<font color="#FF0000">This function better call in new Thread.</font>

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| address | String | The ETH account address of one ethereum wallet exist on the phone. |
| tokenAddress | String | The token address of one ethereum wallet exist on the phone. It can be null, if transfer ETH account. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
| |String| the String value of `wei` of the balance. If null, means failed to get the balance. |

#### **getEthereumBalanceStringByAddress**
**`public String getEthereumBalanceStringByAddress(String networkUrl, String address, String tokenAddress)`**

Get blance of the ethereum wallet from the networkUrl set by caller. It could be **TEST** network url of ethereum.    
Similar to `getEthereumBalanceStringByAddress(String address, String tokenAddress)`    
<font color="#FF0000">This function better call in new Thread.</font>

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| networkUrl | String | User can set test network url to get ethereum wallet blance. It can be null, if user want to get balance from the main network of ethereum.|
| address | String | The ETH account address of one ethereum wallet exist on the phone. |
| tokenAddress | String | The token address of one ethereum wallet exist on the phone. It can be null, if transfer ETH account. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
| |String| the String value of `wei` of the balance. If null, means failed to get the balance. |

#### **getEthereumGasPrice**
**`public String getEthereumGasPrice()`**

Get ethereum gas price which returned with the unit "`GWEI`" from the default url:  https://mainnet.infura.io/Gy3Csyt4bzKIGsctm3g0.    
<font color="#FF0000">This function better call in new Thread.</font>

| Return | Type | Description |
|:-------:|:-------:|:-------:|
| | String | The gas price got from the network with unit "`GWEI`"|

#### **getEthereumGasPrice**
**`public String getEthereumGasPrice(String networkUrl)`**

Get ethereum gas price which returned with the unit "`GWEI`" from the network Url set by caller. It could be **TEST** network url of ethereum.    
Similar to `public String getEthereumGasPrice()`.    
<font color="#FF0000">This function better call in new Thread.</font>

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| networkUrl | String | User can set test network url to get ethereum gas price. It can be null, if user want to get from the main network of ethereum. |

| Return | Type | Description |
|:-------:|:-------:|:-------:|
| | String | The gas price got from the network with unit "`GWEI`"|

#### **transferEthereum**
**`public String transferEthereum(String accountAddress, String tokenAddress, String password, String destinationAddress, double amount, double gasPrice, long gasLimit, String remark)`**

Transfer ethereum between ETH account of token account by ethereum mainnet url https://mainnet.infura.io/Gy3Csyt4bzKIGsctm3g0.    
<font color="#FF0000">This function better call in new Thread.</font>

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| accountAddress | String | The address start with 0x of ethereum wallet account. |
| tokenAddress | String | The address start with 0x of ethereum token. |
| password | String | The password of the ethereum wallet. |
| destinationAddress| String | The address start with 0x of reveiver's ethereum wallet. |
| amount | double | The amount you want to transfer. |
| gasPrice | double | The transfer gas price which can get from the network or set by yourself. Unit is Gwei here.|
| gasLimit | long | The maximum gas volume for this transaction set by user.|
| remark | String | Remark string for this transacation set by user.|

| Return | Type | Description |
|:-------:|:-------:|:------:|
|| String | Return the transaction hash if successed, otherwise null.|

#### **transferEthereum**
**`public String transferEthereum(String networkUrl, String accountAddress, String tokenAddress, String password, String destinationAddress, double amount, double gasPrice, long gasLimit, String remark)`**

Transfer ethereum between ETH account of token account by the networkUrl. It could be **TEST** network url of ethereum.    
Similar to `public String transferEthereum(String accountAddress, String tokenAddress, String password, String destinationAddress, double amount, double gasPrice, long gasLimit, String remark)`    
<font color="#FF0000">This function better call in new Thread.</font>

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| networkUrl | String | User can set test network url to transfer ethereum. It can be null, if user want to transfer from the main network of ethereum.|
| accountAddress | String | The address start with 0x of ethereum wallet account. |
| tokenAddress | String | The address start with 0x of ethereum token. |
| password | String | The password of the ethereum wallet. |
| destinationAddress| String | The address start with 0x of reveiver's ethereum wallet. |
| amount | double | The amount you want to transfer. |
| gasPrice | double | The transfer gas price which can get from the network or set by yourself. Unit is Gwei here.|
| gasLimit | long | The maximum gas volume for this transaction set by user.|
| remark | String | Remark string for this transacation set by user.|

| Return | Type | Description |
|:-------:|:-------:|:------:|
|| String | Return the transaction hash if successed, otherwise null.|

#### **getEthereumTransactionByHash**
**`public String getEthereumTransactionByHash(String transactionHash)`**    
Return json string of response class `Transaction` getting from main net url by the transactionHash.    
<font color="#FF0000">This function better call in new Thread.</font>

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| transactionHash | String  | Hex string start with 0x of one transaction on ethereum. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
| | String | json string of response class `Transaction`. |
|| String | Return the transaction hash if successed, otherwise null.|

#### **getEthereumTransactionByHash**
**`public String getEthereumTransactionByHash(String networkUrl, String transactionHash)`**    
Return json string of response class `Transaction` getting from the network url by the transactionHash. It could be **TEST** network url of ethereum.    
Similar to `public String getEthereumTransactionByHash(String transactionHash)`    
<font color="#FF0000">This function better call in new Thread.</font>

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| networkUrl | String | User can set test network url to get transaction. It can be null, if user want to get transaction from the main network.|
| transactionHash | String  | Hex string start with 0x of one transaction on ethereum. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
| | String | json string of response class `Transaction`. |

#### **getExpectedRate**
**`public List<String> getExpectedRate(String src, String dest)`**    
Get the expected rate and slippage rate of exchanging form source to destination.    
<font color="#FF0000">This function better call in new Thread.</font>

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| src | String | the String value of source ERC20 token contract address. |
| dest | String | the String value of destination ERC20 token contract address. |

| Return | Type | Description|
|:-------:|:-------:|:-------:|
|| List<`String`> | the String value of 'wei' amount of expected exchange rate and slippage rate. |

#### **getExpectedRate**
**`public List<String> getExpectedRate(String networkUrl, String src, String dest)`**    
Get the expected rate and slippage rate of exchanging form source to destination from the network url. It could be **TEST** network url of ethereum.    
Similar to `public List<String> getExpectedRate(String src, String dest)`    
<font color="#FF0000">This function better call in new Thread.</font>

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| networkUrl | String | User can set test network url to get exchange rate. It can be null, if user want to get exchange from the main network.|
| src | String | the String value of source ERC20 token contract address. |
| dest | String | the String value of destination ERC20 token contract address. |

| Return | Type | Description|
|:-------:|:-------:|:-------:|
|| List<`String`> | the String value of 'wei' amount of expected exchange rate and slippage rate. |

#### **exchangeToken** 
**`public String exchangeToken(String src, String dest, double amount, String walletAddress, String maxReceiveAmount, String minConversionRate, String password, double gasPrice, long gasLimit)`**    
Used to exchange between tokens.    
<font color="#FF0000">This function better call in new Thread.</font>

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| src | String | the String value of source ERC20 token contract address |
| dest | String | the String value of destination ERC20 token contract address |
| amount | double | 'ether' amount of source ERC20 token |
| walletAddress | String | the String value of recipient address for destination ERC20 token |
| maxReceiveAmount | String | limit on the 'wei' amount of destination tokens |
| minConversionRate | String | minimum conversion rate with unit 'wei'; trade is canceled if actual rate is lower
| password | String | the password of the wallet |
| gasPrice | double | 'gwei' amount of this transaction |
| gasLimit | long | the limit 'wei' amount for this transaction |

| Return | Type | Description|
|:-------:|:-------:|:-------:|
|| String | the transaction hash of this exchange |

#### **exchangeToken** 
**`public String exchangeToken(String networkUrl, String src, String dest, double amount, String walletAddress, String maxReceiveAmount, String minConversionRate, String password, double gasPrice, long gasLimit)`**    
Used to exchange between tokens on the network url. It could be **TEST** network url of ethereum.    
Similar to `public String exchangeToken(String src, String dest, double amount, String walletAddress, String maxReceiveAmount, String minConversionRate, String password, double gasPrice, long gasLimit)`
<font color="#FF0000">This function better call in new Thread.</font>

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| networkUrl | String | User can set test network url to exchange token. It can be null, if user want to exchange on the main network.|
| src | String | the String value of source ERC20 token contract address |
| dest | String | the String value of destination ERC20 token contract address |
| amount | double | 'ether' amount of source ERC20 token |
| walletAddress | String | the String value of recipient address for destination ERC20 token |
| maxReceiveAmount | String | limit on the 'wei' amount of destination tokens |
| minConversionRate | String | minimum conversion rate with unit 'wei'; trade is canceled if actual rate is lower
| password | String | the password of the wallet |
| gasPrice | double | 'gwei' amount of this transaction |
| gasLimit | long | the limit 'wei' amount for this transaction |

| Return | Type | Description|
|:-------:|:-------:|:-------:|
|| String | the transaction hash of this exchange |

#### **approveKyberNetwork**
**`public String approveKyberNetwork(String src, double amount, String walletAddress, String password, double gasPrice, long gasLimit)`**    
Used to approve the kyber network contract transfer value of 'ether' amount from the source token account. If source is ETH, no need to approve.    
<font color="#FF0000">This function better call in new Thread.</font>

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| src | String | the String value of source ERC20 token contract address |
| amount | double | the 'ether' value of allowance |
| walletAddress | String | the String value of recipient address for destination ERC20 token |
| password | String | the password of this wallet |
| gasPrice | double | 'gwei' amount of this transaction |
| gasLimit | long | the limit 'wei' amount for this transaction |

| Return | Type | Description|
|:-------:|:-------:|:-------:|
|| String | the transaction hash of this approve transaction |

#### **approveKyberNetwork**
**`public String approveKyberNetwork(String networkUrl, String src, double amount, String walletAddress, String password, double gasPrice, long gasLimit)`**    
Used to approve the kyber network contract transfer value of 'ether' amount from the source token account on the network url. It could be **TEST** network url of ethereum. If source is ETH, no need to approve.    
Similar to `public String approveKyberNetwork(String src, double amount, String walletAddress, String password, double gasPrice, long gasLimit)`    
<font color="#FF0000">This function better call in new Thread.</font>

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| networkUrl | String | User can set test network url to approve. It can be null, if user want to approve on the main network.|
| src | String | the String value of source ERC20 token contract address |
| amount | double | the 'ether' value of allowance |
| walletAddress | String | the String value of recipient address for destination ERC20 token |
| password | String | the password of this wallet |
| gasPrice | double | 'gwei' amount of this transaction |
| gasLimit | long | the limit 'wei' amount for this transaction |

| Return | Type | Description|
|:-------:|:-------:|:-------:|
|| String | the transaction hash of this approve transaction |

#### **getContractAllowance**
**`public String getContractAllowance(String walletAddress, String src)`**    
Used to get the allowance of 'wei' amount of the source token contract.    
<font color="#FF0000">This function better call in new Thread.</font>

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| walletAddress | String | the String value of wallet address for the ERC20 token |
| src | String | the String value of source ERC20 token contract address |

| Return | Type | Description|
|:-------:|:-------:|:-------:|
|| String | the String value of 'wei' amount of allowance |

#### **getContractAllowance**
**`public String getContractAllowance(String networkUrl, String walletAddress, String src)`**    
Used to get the allowance of 'wei' amount of the source token contract on the network url. It could be **TEST** network url of ethereum.    
Similar to `public String getContractAllowance(String walletAddress, String src)`    
<font color="#FF0000">This function better call in new Thread.</font>

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| networkUrl | String | User can set test network url to get allowance. It can be null, if user want to get allowance on the main network.|
| walletAddress | String | the String value of wallet address for the ERC20 token |
| src | String | the String value of source ERC20 token contract address |

| Return | Type | Description|
|:-------:|:-------:|:-------:|
|| String | the String value of 'wei' amount of allowance |

#### **getBitcoinBalance**

Get the number of Satoshis of this monetary value.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| address | String  | It should be base-58 encoded String representation of the main address of bitcoin wallet. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
| | long | the number of Satoshis of this monetary value. |

#### **getBitcoinPendingTxAmount**

Get the number of Satoshis of this bitcoin wallet's pending value.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| address | String  | It should be base-58 encoded String representation of the main address of bitcoin wallet. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
| | long | the number of Satoshis of this bitcoin wallet's pending value. |

#### **transferBitcoin**

Transfer bitcoins bｅｔｗｅｅｎ bitcoin wallets. It will broadcast `BrahmaIntent.ACTION_TRANSACTION_BROADCAST_COMPLETE` and `BrahmaIntent.ACTION_TRANSACTION_CONFIDENCE_CHANGED` to GUI.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| address | String  | It should be base-58 encoded String representation of the main address of bitcoin wallet. |
| receiveAddress | String  | The receive address of one bitcoin wallet. |
| password | String | Used to validate the sender wallet. |
| amount | double | Number of **BTC** of the transfer amount. |
| fee | long | Number of Satoshi per byte of the transfer fee. |
| remark | String | Remark for the transaction. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
|| String | The hash string of this transaction. |

#### **getBitcoinTransactionsByTime**

To get the transaction details list by time for one Bitcoin wallet.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| address | String  | It should be base-58 encoded String representation of the main address of bitcoin wallet. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
|| List<`TransactionDetails`> | List of transaction details. `TransactionDetails` is custom designed data class contains the detail information of each bitcoin transaction. |

#### **decryptMnemonics**

To decrypt the given mnemonics.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| mnemonicHexStr | String  | Hex string of encrypted mnemonics without prefix 0x. |
| password | String | Used to decrypted the given mnemonics crypto string. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
| | String | String of decrypted mnemonics. |

#### **decryptPrivateKey**

To decrypt the given mnemonics.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| privateKeyHexStr | String  | Hex string of encrypted private key without prefix 0x. |
| password | String | Used to decrypted the given private key crypto string. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
| | String | String of decrypted private key. |

#### **isValidAddress**
Validate the wallet address for different chain type.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| address | String  | The wallet address. |
| chainType | String | Chain path supported by brahma os, defined in `WalletManager`. such as `WALLET_CHAIN_TYPE_BTC, WALLET_CHAIN_TYPE_ETH`.  |

| Return | Type | Description |
|:-------:|:-------:|:------:|
| | boolean | True means the address string is valid, otherwise is invalid. |

### **1.1.２ Public Broadcasts**

#### **brahmaos.content.BrahmaIntent.ACTION_WALLETAPPKIT_SETUP_COMPLETE**
This action means WalletAppKit of the Bitcoin wallet has setup completed.

| Extra | Type | Description |
|:-------:|:-------:|:-------:|
| BrahmaIntent.EXTRA_WALLET_FILE_NAME | String | The wallet file name of the bitcoin wallet which has been setting up. |

#### **BrahmaIntent.ACTION_CHAIN_DOWNLOAD_STARTED**
Send when the Bitcoin wallet starts chain downloading.    

| Extra | Type | Description |
|:-------:|:-------:|:-------:|
| BrahmaIntent.EXTRA_WALLET_FILE_NAME | String | The wallet file name of the bitcoin wallet which has been setting up. |
| BrahmaIntent.EXTRA_PEER | String | The string value of `org.bitcoinj.core.Peer`. |
| BrahmaIntent.EXTRA_BLOCKS_LEFT | int | The remain blocks count need to download. |

#### **BrahmaIntent.ACTION_CHAIN_DOWNLOAD_PROGRESS**
Send when download progress of the Bitcoin wallet is made.   

| Extra | Type | Description |
|:-------:|:-------:|:-------:|
| BrahmaIntent.EXTRA_WALLET_FILE_NAME | String | The wallet file name of the bitcoin wallet which has been setting up. |
| BrahmaIntent.EXTRA_PCT | double | The percentage of chain downloaded, estimated. |
| BrahmaIntent.EXTRA_BLOCKS_SO_FAR | int | The blocks count remain downloading so far. |
| BrahmaIntent.EXTRA_DATE_STRING | String | The date string of the last block downloaded. |

#### **BrahmaIntent.ACTION_START_DOWNLOAD**
Send when chain download is initiated.

| Extra | Type | Description |
|:-------:|:-------:|:-------:|
| BrahmaIntent.EXTRA_WALLET_FILE_NAME | String | The wallet file name of the bitcoin wallet which has been setting up. |
| BrahmaIntent.EXTRA_BLOCKS | int | The number of blocks to download, estimated. |

#### **BrahmaIntent.ACTION_DONE_DOWNLOAD**
Send when chain download has been done.

| Extra | Type | Description |
|:-------:|:-------:|:-------:|
| BrahmaIntent.EXTRA_WALLET_FILE_NAME | String | The wallet file name of the bitcoin wallet which has been setting up. |

#### **BrahmaIntent.ACTION_TRANSACTION_BROADCAST_COMPLETE**
Send when the Bitcoin wallet has changed, it'll get auto saved shortly or when the app shuts down.

| Extra | Type | Description |
|:-------:|:-------:|:-------:|
| BrahmaIntent.EXTRA_TRANSACTION_HASH | String | The transaction hash string.|

#### **BrahmaIntent.ACTION_TRANSACTION_CONFIDENCE_CHANGED**
Send when there are confirm blocks within 6 for this Bitcoin transaction.

| Extra | Type | Description |
|:-------:|:-------:|:-------:|
| BrahmaIntent.EXTRA_TRANSACTION_HASH | String | The transaction hash string.|
| BrahmaIntent.EXTRA_DEPTH_IN_BLOCKS | int | The count of confirmed blocks for this transaction.|

# 2. Account Library

# 3. DSN Library

## *3.1 brahmaos.app.DSNManager*

### **3.1.1 Public Methods**

#### **getDSNManagerStatus**

Client can call the function to get IPFS service status,if the IPFS service is not start,can start the service 
according settings 

| Return | Type | Description |
|:-------:|:-------:|:------:|
|| int | 0  the IPFS service is close, 1 the IPFS service is open |

## *3.2 brahmaos.app.DSNManagerController*

### **3.2.1 Public Methods**

#### **addFile** ####

Client call the function to add file to DSN，callback to client when scuess, faliure and other status。

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| path | String | (Required) Absolute path of file that will be stored to DSN. |
| password | String | (Option) Password for encrypt the file. Do not encrypt if null.|
| AddFileCallbackListener | AddFileCallbackListener | callback to client when scuess,faliure, process and other status |

##### **AddFileCallbackListener** #####

- *onUploadProcess*

Callback  rate of progress to client when upload file 。​

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| filesize | long | the file size .unit is byte. |
| uploadsize | long | file has upload size.unit is byte.|

- *onCompleted*

Callback to client when upload file has complete.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| status | String | if file has upload to smart contract,callback to client|

- *OnError*

Callback to client when upload file occur error。

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| status | String | an error occurred when upload file to smart contract.callback to client |

- *onNext*

Callback to client when upload file occur some information.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| status | String | callback to client when upload file to smart contract  |

- *onCallbackCompleted*

Callback status to client when success or failure。

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| status | boolean | the callback completed has success or failure |
| resultMap | Map | callback file detailed information to clien |

#### **getFile** ####

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| cid | String | (Required) CID of file that will be restored from DSN. |
| password | String | (Option) Password for decrypt the file. Do not decrypt if null. |
| GetFileCallbackListener | Callback | callback to client when scuess,falure,process and other status |

##### **GetFileCallbackListener** #####

- *onUploadProcess*

Callback  rate of progress to client when upload file 。

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| filesize | long | the file size .unit is byte. |
| uploadsize | long | file has upload size.unit is byte.|

- *onCallbackCompleted*

Callback status to client when success or failure。

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| status | boolean | the callback completed has success or failure |

#### **listFiles** ####

Load the list of files under the default account.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| cid | String | (Required) CID of directory that will be loaded from blockchain. |
| page | Integer | (Option) Paging loading's page number,the default is 0 |
| count | Integer | (Option) paging loading's file number, the default is 20 |
| ListFileCallbackListener |Callback| callback to client when get file metaobject from smart constarts |

##### **ListFileCallbackListener** #####

- *onCompleted*

Callback to client when get file metaobject from smart constarts 。

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| status | String | callback to client when get file metaobject from smart constarts|

- *OnError*

Callback error information to client when get file metaobject from smart constarts。

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| status | String | an error occurred when upload file to smart contract.callback to client |

- *onNext*

Callback DSNMateObjectData to client when get file mateobject from smart constarts

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| json | String | callback json String to client  |

- *onCallbackCompleted*

Callback status to client when success or failure。

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| status | boolean | the callback completed has success or failure |​
