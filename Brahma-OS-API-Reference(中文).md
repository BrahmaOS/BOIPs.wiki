# 1. Wallet Library
Wallet SDK 库封装于 Framework 中，为开发者提供了丰富的接入以太坊和比特币区块链网络的 API。

## *1.1 brahmaos.app.WalletManager*

**WalletManager** 提供了创建、备份、导入等等涉及到比特币和以太坊钱包的大部分管理功能。

### **1.1.1 公共方法**

#### **createWallet**

为brahama系统支持的所有区块链分别创建一个钱包。我们会将钱包数据保存在`WalletData`类中。        
<font color="#FF0000">该函数有耗时操作，需要在新线程中处理。</font>

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| name | String | 钱包名称。 |
| password | String | 用户密码，用于加密助记词、加密私钥以及生成以太坊钱包的助记词。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
||List<`WalletData`>| 为brahama系统支持的区块链创建的所有钱包信息对象列表。 |

#### **createEthereumWallet**
  
创建以太坊钱包。我们会将钱包数据保存在`WalletData`类中。    
<font color="#FF0000">该函数有耗时操作，需要在新线程中处理。</font>

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| name | String | 钱包名称。 |
| password | String | 用户密码，用于加密助记词、加密私钥以及生成以太坊钱包的助记词。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
||WalletData|所创建的以太坊钱包的信息对象。 |

#### **deleteWalletByAddress**

删除指定钱包地址的钱包信息。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| address | String | 以太坊钱包地址（0x开头的。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
||int|定义在`WalletManager`中的错误码。 |

#### **updateWalletNameForAddress**

更新指定地址钱包的名称。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| newName | String | 新名称的字串。 |
| address | String | 以太坊钱包地址（0x开头的）。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
||int|定义在`WalletManager`中的错误码。 |

#### **updateWalletAvatarForAddress**

更新指定地址钱包的头像。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| newAvatar | String | 新头像的路径。 |
| address | String | 以太坊钱包地址（0x开头的）。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
||int|定义在`WalletManager`中的错误码。 |

#### **updateEthereumWalletPassword**
 
更新指定地址以太坊钱包的密码。    
<font color="#FF0000">该函数有耗时操作，需要在新线程中处理。</font>

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| address | String | 以太坊钱包地址（0x开头的）。 |
| oldPassword | String | 该钱包的旧密码。 |
| newPassword | String | 该钱包的新密码。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
||int|定义在`WalletManager`中的错误码。 |

#### **importEthereumWallet**

导入钱包的方法，以太坊钱包支持私钥、助剂词或者keyStore导入。导入的钱包信息保存在`WalletData`类中。    
<font color="#FF0000">该函数有耗时操作，需要在新线程中处理。</font>

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| name | String | 钱包的名称。 |
| password | String | 私钥或助剂词导入时密码可以是新定义的；keystore导入时需要输入对应的正确密码。 |
| data | String | 对应的私钥字串，或助剂词字串，或keystore字串。 |
| dataType | int | 该参数指出是哪种类型的导入方式，整数值定义在`WalletManager`，如下：`IMPORT_BY_PRIVATE_KEY, IMPORT_BY_MNEMONICS, IMPORT_BY_KEYSTORE`. |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
||WalletData| 返回导入成功的钱包的信息类。 |

#### **getAllWallets**

获取`WalletManager`中管理的所有的钱包的信息。    
无参数。    
| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
||List<`WalletData`>| 钱包信息类的列表。|

#### **getWalletsForChainType**

获取`WalletManager`中管理的指定区块链类型的钱包信息。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| chainType | String  | 指定brahma系统中支持的区块链钱包的类型，定义在 `WalletManager`，如下：`WALLET_CHAIN_TYPE_BTC, WALLET_CHAIN_TYPE_ETH`.  |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
||List<`WalletData`>| 获取到的钱包信息类的列表。 |

#### **getWalletDataByAddress**

获取指定钱包地址的钱包信息。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| address | String | 以太坊钱包地址（0x开头）。|

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
|| `WalletData`| 获取到的钱包信息，如果不存在则为null。|

#### **getEthereumBalanceByAddress**
**`public void getEthereumBalanceByAddress(String address, String tokenAddress, OnETHBlanceGetListener listener)`**

获取以太坊钱包指定地址的钱包余额。默认从主网获取：  https://mainnet.infura.io/Gy3Csyt4bzKIGsctm3g0.

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| address | String | 系统中的某个以太坊钱包的地址（0x开头）。|
| tokenAddress | String | 想要获取的Token的地址，如果为空，则获取以太币余额；如果不为空，则获取Token余额。 |
| listener | IOnETHBlanceGetListener | 回调函数用来监听从网络返回的钱包余额。|

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
| |void| |

#### **getEthereumBalanceByAddress**
**`public void getEthereumBalanceByAddress(String networkUrl, String address, String tokenAddress, OnETHBlanceGetListener listener)`**

获取以太坊钱包指定地址的钱包余额。从参数`networkUrl`指定的网络中获取。    
和函数 `getEthereumBalanceByAddress(String address, String tokenAddress, OnETHBlanceGetListener listener)`相似。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| networkUrl | String | 此处可以输入测试网络便于调试。如果输空值，则会默认从以太坊主网获取以太坊钱包余额。|
| address | String | 系统中的某个以太坊钱包的地址（0x开头）。|
| tokenAddress | String | 想要获取的Token的地址，如果为空，则获取以太币余额；如果不为空，则获取Token余额。|
| listener | IOnETHBlanceGetListener | 回调函数用来监听从网络返回的钱包余额。|

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
| |void| |

#### **getEthereumGasPrice**
**`public String getEthereumGasPrice()`**

获取以太坊交易的gas值，返回值单位是"`GWEI`"。默认从主网获取： https://mainnet.infura.io/Gy3Csyt4bzKIGsctm3g0.    
<font color="#FF0000">该函数有耗时操作，需要在新线程中处理。</font>

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| | String | 从网络上获取的当前交易gas，单位是"`GWEI`"。|

#### **getEthereumGasPrice**
**`public String getEthereumGasPrice(String networkUrl)`**

获取以太坊交易的gas值，返回值单位是"`GWEI`"。从参数`networkUrl`指定的网络中获取。    
和函数`public String getEthereumGasPrice()`相似。    
<font color="#FF0000">该函数有耗时操作，需要在新线程中处理。</font>

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| networkUrl | String | 此处可以输入测试网络便于调试。如果输空值，则会默认从以太坊主网获取交易gas。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| | String | 从网络上获取的当前交易gas，单位是"`GWEI`"。|

#### **transferEthereum**
**`public String transferEthereum(String accountAddress, String tokenAddress, String password, String destinationAddress, double amount, double gasPrice, long gasLimit, String remark)`**

以太坊钱包交易，在主网上进行： https://mainnet.infura.io/Gy3Csyt4bzKIGsctm3g0.    
<font color="#FF0000">该函数有耗时操作，需要在新线程中处理。</font>

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| accountAddress | String | 以太坊钱包地址（0x开头）。|
| tokenAddress | String | Token的地址，如果为空，则获取以太币余额；如果不为空，则获取Token余额。|
| password | String | 转账的以太坊钱包的密码。 |
| destinationAddress| String | 接收方的以太坊钱包地址（0x开头）。|
| amount | double | 转账的金额。 |
| gasPrice | double | 以太坊钱包交易的gas值，单位是`Gwei`。可以从网络获取，也可以用户传入自定义的。|
| gasLimit | long | 用户设定的最大交易gas值。|
| remark | String | 交易备注。|

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
|| String | 如果交易成功则返回交易hash字串，如果交易失败则返回空值。|

#### **transferEthereum**
**`public String transferEthereum(String networkUrl, String accountAddress, String tokenAddress, String password, String destinationAddress, double amount, double gasPrice, long gasLimit, String remark)`**

以太坊钱包交易，在参数`networkUrl`指定的网络中进行。    
和函数`public String transferEthereum(String accountAddress, String tokenAddress, String password, String destinationAddress, double amount, double gasPrice, long gasLimit, String remark)`相似。    
<font color="#FF0000">此函数有耗时操作，需要在新线程中处理。</font>

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| networkUrl | String | 此处可以输入测试网络便于调试。如果输空值，则会默认从以太坊主网获取以太坊钱包余额。|
| accountAddress | String | 以太坊钱包地址（0x开头）。|
| tokenAddress | String | Token的地址，如果为空，则获取以太币余额；如果不为空，则获取Token余额。|
| password | String | 转账的以太坊钱包的密码。 |
| destinationAddress| String | 接收方的以太坊钱包地址（0x开头）。|
| amount | double | 转账的金额。 |
| gasPrice | double | 以太坊钱包交易的gas值，单位是`Gwei`。可以从网络获取，也可以用户传入自定义的。|
| gasLimit | long | 用户设定的最大交易gas值。|
| remark | String | 交易备注。|

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
|| String | 如果交易成功则返回交易hash字串，如果交易失败则返回空值。|

#### **getEthereumTransactionByHash**
**`public String getEthereumTransactionByHash(String transactionHash)`**    
从网络获取该笔交易的详情，返回的是`Transaction`类对应的json字串，默认从主网获取。     
<font color="#FF0000">该函数有耗时操作，需要在新线程中处理。</font>

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| transactionHash | String  | 以太坊交易hash。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
| | String | `Transaction`类对应的json字串 |

#### **decryptMnemonics**

用于解密用钱包密码对称加密的助剂词。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| mnemonicHexStr | String  | 待解密的加密助剂词字串。 |
| password | String | 用于解密的密码，是该钱包对应的密码。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
| | String | 解密后的助剂词明文。 |

#### **decryptPrivateKey**

用于解密用钱包密码对称加密的私钥。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| privateKeyHexStr | String  | 待解密的加密私钥字串。 |
| password | String | 用于解密的密码，是该钱包对应的密码。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
| | String | 解密后的私钥明文。 |

#### **isValidAddress**
验证密码是否有效。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| address | String  | 以太坊钱包地止（0x开头）。 |
| chainType | String | 指定brahma系统中支持的区块链钱包的类型，定义在 `WalletManager`，如下：`WALLET_CHAIN_TYPE_BTC, WALLET_CHAIN_TYPE_ETH`.  |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
| | boolean | true表示密码有效；false表示密码无效。 |

# 2. Account Library

# 3. DSN Library

**DSN** SDK 封装于 Framework 层中，为开发者提供了接入 IPFS 等去中心化存储网络的 API。

## *3.1 brahmaos.app.DSNManager*

### **3.1.1 Public Methods**

#### **addFile** ####

客户端可以调用此函数添加文件到DSN中，回调给客户端成功，失败，进度和其他状态信息。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| path | String |（要求）将被存到DSN中文件的绝对路径。|
| password | String |（可选项）使用系统私钥加密文件时候用户帐号密码，如果为空则不需要加密。|
| AddFileCallbackListener | AddFileCallbackListener | 返回成功，处理进度和其他状态信息给客户端。|

##### **AddFileCallbackListener** #####

- *onUploadProcess*

当调用AddFile上传文件时，返回进度和文件的上传比例。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| filesize | long | 文件的大小，单位是 byte. |
| uploadsize | long | 文件已经上传的大小.单位是 byte.|

- *onCompleted*

当上传文件完成后，返回给客户端状态。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| status | String | 如果文件的元信息已经上传到智能合约中，回调给客户端|

- *OnError*

当上传文件产生错误时候返回给客户端。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| status | String | 当上传文件到智能合约中发生错误，回调给客户端。|

- *onNext*

当上传文件从服务端返回信息提供给回调者。

| 参数 | 类型 | 描述 |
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
