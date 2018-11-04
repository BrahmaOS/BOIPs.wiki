# 1. Wallet Library

## *1.1 brahmaos.app.WalletManager*

**WalletManager** can create, backup, and manage your bitcoin and ethereum wallets.

### **1.1.1 Public Methods**

- **createWallet**    
Create wallet for every chain path supported by brahma os.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| name | String | Wallet name. |
| password | String | Password for encrypt mnemonics that generate ethereum keyStore. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
||List<`WalletData`>|The List of Ethereum wallet information created for each chain path supported by brahma os. |

- **createEthereumWallet**    
Create ethereum wallet with name and password.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| name | String | Wallet name. |
| password | String | Password for encrypt mnemonics and generate ethereum keyStore. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
||WalletData|Information about the created Ethereum wallet. |

- **deleteWalletByAddress**    
Delete wallet with wallet address.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| address | String | Address of the wallet which wants to be deleted. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
||int|Returns error code defines in `WalletManager`. |

- **updateWalletNameForAddress**    
Update the wallet's name.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| newName | String | String of the new name. |
| address | String | Address of the wallet which wants to be updated. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
||int|Returns error code defines in WalletManager. |

- **updateWalletAvatarForAddress**    
Update the wallet's avatar.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| newAvatar | String | Path of the new avatar. |
| address | String | Address of the wallet which wants to be updated. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
||int|Returns error code defines in WalletManager. |

- **updateEthereumWalletPassword**    
Update the Ethereum wallet's password.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| address | String | Address of the wallet which wants to be updated. |
| oldPassword | String | Old password used to verify the wallet. |
| newPassword | String | String of new password to update keyStore. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
||int|Returns error code defines in `WalletManager`. |

- **importEthereumWallet**    
Import Ethereum wallet by private key or mnemonics or keyStore string.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| name | String | Wallet name. |
| password | String | Password to generate ethereum keyStore. |
| data | String | Private key or mnemonics or keyStore string to generate wallet. |
| dataType | String | String of import type defined in `WalletManager`, such as `IMPORT_BY_PRIVATE_KEY, IMPORT_BY_MNEMONICS, IMPORT_BY_KEYSTORE`. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
||WalletData|Information about the imported Ethereum wallet. |

- **getEthereumAccountBalanceByAddress**    
Get blance of the Ethereum wallet.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| address | String | The address of one Ethereum wallet. |
| listener | IOnETHBlanceGetListener | Callback object used to send the result to the caller of this function. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
||void||

- **getAllWallets**    
Get the imformations list of all wallets which have been created or imported.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
|   |   |  |

| Return | Type | Description |
|:-------:|:-------:|:------:|
||List<`WalletData`>|The imformations list of all wallets which have been created or imported. |

- **getWalletsForChainType**    
Get the imformations list of given chain type wallets which have been created or imported.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| chainType | String  | Chain path supported by brahma os, defined in `WalletManager`. such as `WALLET_CHAIN_TYPE_BTC, WALLET_CHAIN_TYPE_ETH`.  |

| Return | Type | Description |
|:-------:|:-------:|:------:|
||List<`WalletData`>|The imformations list of given chain type wallets which have been created or imported. |

- **setEthereumNetworkUrl**    
Set the Url used to get blance of ethereum wallet.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| networkUrl | String  | String of the network Url. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
| |void| |

- **decryptMnemonics**    
To decrypt the given mnemonics.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| mnemonicHexStr | String  | Hex string of encrypted mnemonics without prefix 0x. |
| password | String | Used to decrypted the given mnemonics crypto string. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
| | String | String of decrypted mnemonics. |

- **decryptPrivateKey**    
To decrypt the given mnemonics.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| privateKeyHexStr | String  | Hex string of encrypted private key without prefix 0x. |
| password | String | Used to decrypted the given private key crypto string. |

| Return | Type | Description |
|:-------:|:-------:|:------:|
| | String | String of decrypted private key. |


# 2. Account Library

# 3. DSN Library

## *3.1 brahmaos.app.DSNManager*

### **3.1.1 Public Methods**

- **addFile**

添加/上传文件至 DSN，并且在成功或失败上传的情况下能够回调至调用方。

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| path | String | (Required) Absolute path of file that will be stored to DSN. |
| password | String | (Option) Password for encrypt the file. Do not encrypt if null.|
| AddFileCallbackListener | AddFileCallbackListener | (Option) 在调用成功、失败、进度时能够回调调用方 |

  - *AddFileCallbackListener*

    - **onUploadProcess**

callback  rate of progress to client when upload file 。​

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| filesize | long | the file size .unit is byte. |
| uploadsize | long | file has upload size.unit is byte.|

    - **onCompleted**

callback to client when upload file has complete.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| status | String | if file has upload to smart contract,callback to client|

    - **OnError**

callback to client when upload file occur error。

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| status | String | an error occurred when upload file to smart contract.callback to client |

    - **onNext**

callback to client when upload file occur some information.

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| status | String | callback to client when upload file to smart contract  |

    - **onCallbackCompleted**

callback status to client when success or failure。

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| status | boolean | the callback completed has success or failure |
| resultMap | Map | callback file detailed information to clien |

- **getFile**

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| cid | String | (Required) CID of file that will be restored from DSN. |
| password | String | (Option) Password for decrypt the file. Do not decrypt if null. |
| GetFileCallbackListener | Callback | (Option) 在调用成功、失败、进度时能够回调调用方 |

  - *GetFileCallbackListener*

    - **onUploadProcess**

callback  rate of progress to client when upload file 。

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| filesize | long | the file size .unit is byte. |
| uploadsize | long | file has upload size.unit is byte.|

    - **onCallbackCompleted**

callback status to client when success or failure。

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| status | boolean | the callback completed has success or failure |

- **listFiles**

加载指定 CID 的目录下的文件和目录列表，不需要递归。

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| cid | String | (Required) CID of directory that will be loaded from blockchain. |
| page | Integer | (Option) 分页加载的页号，缺省为 0 |
| count | Integer | (Option) 分页加载每次加载的 文件/目录 数，缺省为 20 |
| ListFileCallbackListener |Callback| 返回从智能合约中获得的相关账户下文件信息列表 |

  - *ListFileCallbackListener*

    - **onCompleted**

callback to client when get file metaobject from smart constarts 。

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| status | String | callback to client when get file metaobject from smart constarts|

    - **OnError**

callback error information to client when get file metaobject from smart constarts。

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| status | String | an error occurred when upload file to smart contract.callback to client |

    - **onNext**

callback DSNMateObjectData to client when get file mateobject from smart constarts

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| mateObjectData | DSNMateObjectData | callback DSNMateObjectData to client  |

    - **onCallbackCompleted**

callback status to client when success or failure。

| Param | Type | Description |
|:-------:|:-------:|:-------:|
| status | boolean | the callback completed has success or failure |​
