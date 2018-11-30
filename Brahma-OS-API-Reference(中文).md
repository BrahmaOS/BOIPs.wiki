# 1. Wallet Library

**Wallet** SDK 库封装于 Framework 中，为开发者提供了丰富的接入以太坊和比特币区块链网络的 API。

## *1.1 brahmaos.app.WalletManager*

**WalletManager** 提供了创建、备份、导入等等涉及到比特币和以太坊钱包的大部分管理功能。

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

#### **deleteWalletByAddress**

Delete wallet with wallet address if it exists on the phone.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| address | String | Address of the wallet which wants to be deleted from the phone. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
||int|Returns error code defines in `WalletManager`. |

#### **updateWalletNameForAddress**

Update the wallet's name.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| newName | String | String of the new name. |
| address | String | Address of the wallet which wants to be updated. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
||int|Returns error code defines in WalletManager. |

#### **updateWalletAvatarForAddress**

Update the wallet's avatar.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| newAvatar | String | Path of the new avatar. |
| address | String | Address of the wallet which wants to be updated. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
||int|Returns error code defines in WalletManager. |

#### **updateEthereumWalletPassword**
 
Update the Ethereum wallet's password.    
<font color="#FF0000">This function better call in new Thread.</font>

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| address | String | Address of the wallet which wants to be updated. |
| oldPassword | String | Old password used to verify the wallet. |
| newPassword | String | New password used to regenerate the wallet's keyStore. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
||int|Returns error code defines in `WalletManager`. |

#### **importEthereumWallet**

Import Ethereum wallet by private key or mnemonics or keyStore string. In this way, we will save keyStore string.    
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
| address | String | String of the wallet's address.|

| Return | Type | Description |
|:-------:|:-------:|:------:|
|| `WalletData`| The information object of the found wallet. It can be null if not exits.|

#### **getEthereumBalanceByAddress**
**`public void getEthereumBalanceByAddress(String address, String tokenAddress, OnETHBlanceGetListener listener)`**

Get blance of the ethereum wallet from the default url:  https://mainnet.infura.io/Gy3Csyt4bzKIGsctm3g0.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| address | String | The ETH account address of one ethereum wallet exist on the phone. |
| tokenAddress | String | The token address of one ethereum wallet exist on the phone. It can be null, if transfer ETH account. |
| listener | IOnETHBlanceGetListener | Callback object used to send the result to the caller of this function. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
| |void| |

#### **getEthereumBalanceByAddress**
**`public void getEthereumBalanceByAddress(String networkUrl, String address, String tokenAddress, OnETHBlanceGetListener listener)`**

Get blance of the ethereum wallet from the networkUrl set by caller. It could be **TEST** network url of ethereum.    
Similar to `getEthereumBalanceByAddress(String address, String tokenAddress, OnETHBlanceGetListener listener)`

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| networkUrl | String | User can set test network url to get ethereum wallet blance. It can be null, if user want to get balance from the main network of ethereum.|
| address | String | The ETH account address of one ethereum wallet exist on the phone. |
| tokenAddress | String | The token address of one ethereum wallet exist on the phone. It can be null, if transfer ETH account. |
| listener | IOnETHBlanceGetListener | Callback object used to send the result to the caller of this function. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
||void||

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



# 2. Account Library

# 3. DSN Library

**DSN** SDK 封装于 Framework 层中，为开发者提供了接入 IPFS 等去中心化存储网络的 API。

## *3.1 brahmaos.app.DSNManager*

### **3.1.1 Public Methods**

#### **addFile** ####

client call the function to add file to DSN，callback to client when scuess, faliure and other status。

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| path | String | (Required) Absolute path of file that will be stored to DSN. |
| password | String | (Option) Password for encrypt the file. Do not encrypt if null.|
| AddFileCallbackListener | AddFileCallbackListener | callback to client when scuess,faliure, process and other status |

##### **AddFileCallbackListener** #####

- *onUploadProcess*

callback  rate of progress to client when upload file 。​

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| filesize | long | the file size .unit is byte. |
| uploadsize | long | file has upload size.unit is byte.|

- *onCompleted*

callback to client when upload file has complete.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| status | String | if file has upload to smart contract,callback to client|

- *OnError*

callback to client when upload file occur error。

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| status | String | an error occurred when upload file to smart contract.callback to client |

- *onNext*

callback to client when upload file occur some information.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| status | String | callback to client when upload file to smart contract  |

- *onCallbackCompleted*

callback status to client when success or failure。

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

callback  rate of progress to client when upload file 。

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| filesize | long | the file size .unit is byte. |
| uploadsize | long | file has upload size.unit is byte.|

- *onCallbackCompleted*

callback status to client when success or failure。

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

callback to client when get file metaobject from smart constarts 。

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| status | String | callback to client when get file metaobject from smart constarts|

- *OnError*

callback error information to client when get file metaobject from smart constarts。

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| status | String | an error occurred when upload file to smart contract.callback to client |

- *onNext*

callback DSNMateObjectData to client when get file mateobject from smart constarts

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| mateObjectData | DSNMateObjectData | callback DSNMateObjectData to client  |

- *onCallbackCompleted*

callback status to client when success or failure。

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| status | boolean | the callback completed has success or failure |​
