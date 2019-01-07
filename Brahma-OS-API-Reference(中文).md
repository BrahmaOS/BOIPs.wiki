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
| password | String | 用户密码，用于生成keystore以及加密助记词。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
||WalletData|所创建的以太坊钱包的信息对象。 |

#### **createBitcoinWallet**
  
创建比特币钱包。我们会将钱包数据保存在`WalletData`类中。会发送关于同步链区块的进度的广播，给需要的应用更新界面：`BrahmaIntent.ACTION_WALLETAPPKIT_SETUP_COMPLETE, BrahmaIntent.ACTION_CHAIN_DOWNLOAD_STARTED, BrahmaIntent.ACTION_CHAIN_DOWNLOAD_PROGRESS, BrahmaIntent.ACTION_START_DOWNLOAD, BrahmaIntent.ACTION_DONE_DOWNLOAD`    
<font color="#FF0000">该函数有耗时操作，需要在新线程中处理。</font>

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| name | String | 钱包名称。 |
| password | String | 用户密码，用于加密助记词。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
||WalletData|所创建的比特币钱包的信息对象。 |

#### **checkPasswordForWallet**

验证钱包密码是否正确。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| walletData | WalletData | 钱包信息类对象。|
| password | String | 对应的钱包密码。|

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
|| boolean | true表示密码正确，false表示验证失败。 |

#### **deleteWalletByAddress**

删除指定钱包地址的钱包信息。默认钱包不能被删除。    
<font color="#FF0000">该函数有耗时操作，需要在新线程中处理。</font>

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| address | String | 以太坊钱包地址是（0x)开头的，　比特币钱包地址是符合base-58格式的。 |
| password | String | 钱包的密码。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
||int|定义在`WalletManager`中的错误码。 |

#### **updateWalletNameForAddress**

更新指定地址钱包的名称。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| newName | String | 新名称的字串。 |
| address | String | 以太坊钱包地址是（0x)开头的，　比特币钱包地址是符合base-58格式的。 |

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

#### **updateWalletPasswordForAddress**
 
更新指定地址钱包的密码。    
<font color="#FF0000">该函数有耗时操作，需要在新线程中处理。</font>

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| address | String | 以太坊钱包地址是（0x)开头的，　比特币钱包地址是符合base-58格式的。|
| oldPassword | String | 该钱包的旧密码。 |
| newPassword | String | 该钱包的新密码。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
||int|定义在`WalletManager`中的错误码。 |

#### **importEthereumWallet**

导入以太坊钱包的方法，以太坊钱包支持私钥、助剂词或者keyStore导入。导入的钱包信息保存在`WalletData`类中。    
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

#### **importBitcoinWallet**

导入比特币钱包，目前仅支持助剂词导入。导入的钱包信息保存在`WalletData`类中。会发送关于同步链区块的进度的广播，给需要的应用更新界面：`BrahmaIntent.ACTION_WALLETAPPKIT_SETUP_COMPLETE, BrahmaIntent.ACTION_CHAIN_DOWNLOAD_STARTED, BrahmaIntent.ACTION_CHAIN_DOWNLOAD_PROGRESS, BrahmaIntent.ACTION_START_DOWNLOAD, BrahmaIntent.ACTION_DONE_DOWNLOAD`    
<font color="#FF0000">该函数有耗时操作，需要在新线程中处理。</font>

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| name | String | 钱包的名称。 |
| password | String |　设置钱包的密码。 |
| data | String | 助剂词字串。 |
| dataType | int | 该参数指出是哪种类型的导入方式，整数值定义在`WalletManager`，目前仅支持`IMPORT_BY_MNEMONICS`. |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
||WalletData| 返回导入成功的钱包的信息类。 |

#### **exportEthereumWalletPrivateKey**

导出以太坊钱包的私钥字串。    
<font color="#FF0000">该函数有耗时操作，需要在新线程中处理。</font>

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| address | String | 以太坊钱包地址是（0x)开头的。 |
| password | String | 钱包的密码，用于根据现有的keystore文件生成私钥。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
|| String | 如果密码正确则返回获取到的私钥，如有任何错误则返回nｕｌｌ。 |

#### **getBitcoinPrivateKeysCount**

获取比特币钱包当前所有私钥个数。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| address | String | 满足base-58加密格式的比特币钱包主地址。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
|| int | 返回私钥个数，如果钱包信息在系统中查不到，则返回-1。 |

#### **getBitcoinLastBlockSeenHeight**

获取比特币钱包已下载的最新区块的高度。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| address | String | 满足base-58加密格式的比特币钱包主地址。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
|| int | 返回已下载的最新区块的高度，如果钱包信息在系统中查不到，则返回-1。 |

#### **getBitcoinLastBlockSeenTime**

获取比特币钱包已下载的最新区块的时间。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| address | String | 满足base-58加密格式的比特币钱包主地址。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
|| String | 已下载的最新区块的时间，如果出现错误，则返回ｎｕｌｌ。 |

#### **getBitcoinCurrentReceiveAddress**

获取比特币钱包的当前收款地址。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| address | String | 满足base-58加密格式的比特币钱包主地址。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
|| String | 返回比特币钱包当前收快地址的base58加密格式的字串。 |

#### **checkBitcoinDoneDownloaded**

用于判断该钱包是否已经下载完成链上区块。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| address | String | 满足base-58加密格式的比特币钱包主地址。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
|| boolean | 返回true表示下载完成，否则表示未完成。 |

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
| address | String | 以太坊钱包地址（0x开头），比特币钱包是满足base-58加密格式的钱包主地址。|

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
|| `WalletData`| 获取到的钱包信息，如果不存在则为null。|

#### **getEthereumBalanceStringByAddress**
**`public String getEthereumBalanceStringByAddress(String address, String tokenAddress)`**

获取以太坊钱包指定地址的钱包余额。默认从主网获取：  https://mainnet.infura.io/Gy3Csyt4bzKIGsctm3g0.   
<font color="#FF0000">该函数有耗时操作，需要在新线程中处理。</font>

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| address | String | 系统中的某个以太坊钱包的地址（0x开头）。|
| tokenAddress | String | 想要获取的Token的地址，如果为空，则获取以太币余额；如果不为空，则获取Token余额。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
| |String| 单位为`wei`的钱包余额，如果为null，则表示获取余额失败。|

#### **getEthereumBalanceStringByAddress**
**`public String getEthereumBalanceStringByAddress(String networkUrl, String address, String tokenAddress)`**

获取以太坊钱包指定地址的钱包余额。从参数`networkUrl`指定的网络中获取。    
和函数 `getEthereumBalanceStringByAddress(String address, String tokenAddress)`相似。   
<font color="#FF0000">该函数有耗时操作，需要在新线程中处理。</font>

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| networkUrl | String | 此处可以输入测试网络便于调试。如果输空值，则会默认从以太坊主网获取以太坊钱包余额。|
| address | String | 系统中的某个以太坊钱包的地址（0x开头）。|
| tokenAddress | String | 想要获取的Token的地址，如果为空，则获取以太币余额；如果不为空，则获取Token余额。|

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
| |String| 单位为`wei`的钱包余额，如果为null，则表示获取余额失败。|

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

#### **getEthereumTransactionByHash**
**`public String getEthereumTransactionByHash(String networkUrl, String transactionHash)`**    
从networkUrl网络获取该笔交易的详情，返回的是`Transaction`类对应的json字串，如果networkUrl为空，则默认从主网获取。     
<font color="#FF0000">该函数有耗时操作，需要在新线程中处理。</font>

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| networkUrl | String | 此处可以输入测试网络便于调试。如果输空值，则会默认从以太坊主网获取交易详情。|
| transactionHash | String  | 以太坊交易hash。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
| | String | `Transaction`类对应的json字串 |

#### **getExpectedRate**
**`public List<String> getExpectedRate(String src, String dest)`**    
获取以太坊代币间闪兑汇率。    
<font color="#FF0000">该函数有耗时操作，需要在新线程中处理。</font>

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| src | String | 源ERC20 token的合约地址 |
| dest | String | 目标ERC20 token的合约地址 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
|| List<`String`> | 以'wei'为单位的闪兑汇率，包括预期汇率和滑动汇率 |

#### **getExpectedRate**
**`public List<String> getExpectedRate(String networkUrl, String src, String dest)`**    
获取以太坊代币间在指定网络上的闪兑汇率。 可以指定测试网络。    
和函数`public List<String> getExpectedRate(String src, String dest)`相似。    
<font color="#FF0000">该函数有耗时操作，需要在新线程中处理。</font>

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| networkUrl | String | 此处可以输入测试网络便于调试。如果输空值，则会默认从以太坊主网获取汇率　|
| src | String | 源ERC20 token的合约地址 |
| dest | String | 目标ERC20 token的合约地址 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
|| List<`String`> | 以'wei'为单位的闪兑汇率，包括预期汇率和滑动汇率 |

#### **exchangeToken** 
**`public String exchangeToken(String src, String dest, double amount, String walletAddress, String maxReceiveAmount, String minConversionRate, String password, double gasPrice, long gasLimit)`**    
用于将一种以太坊代币转换成另一种以太坊代币。    
<font color="#FF0000">该函数有耗时操作，需要在新线程中处理。</font>

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| src | String | 源ERC20 token的合约地址 |
| dest | String | 目标ERC20 token的合约地址 |
| amount | double | 要兑换的金额，单位是'ether' |
| walletAddress | String | 该代币所属钱包的钱包地址 |
| maxReceiveAmount | String | 可兑换成的目标代币的最大值，单位是'wei'　|
| minConversionRate | String | 指定两种代币间兑换的最小汇率，单位是'wei'； 如果实际汇率更小，则取消兑换 |
| password | String | 钱包的密码 |
| gasPrice | double | 交易需要花费的ｇａｓ，单位是'gwei' |
| gasLimit | long | 交易所能花费的最大gas，单位是'wei' |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
|| String | 兑换交易的ｈａｓｈ字串 |

#### **exchangeToken** 
**`public String exchangeToken(String networkUrl, String src, String dest, double amount, String walletAddress, String maxReceiveAmount, String minConversionRate, String password, double gasPrice, long gasLimit)`**    
用于将一种以太坊代币转换成另一种以太坊代币。可以在测试网络上进行。    
和函数`public String exchangeToken(String src, String dest, double amount, String walletAddress, String maxReceiveAmount, String minConversionRate, String password, double gasPrice, long gasLimit)`相似。    
<font color="#FF0000">该函数有耗时操作，需要在新线程中处理。</font>

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| networkUrl | String | 此处可以输入测试网络便于调试。如果输空值，则会默认在以太坊主网上闪兑　|
| src | String | 源ERC20 token的合约地址 |
| dest | String | 目标ERC20 token的合约地址 |
| amount | double | 要兑换的金额，单位是'ether' |
| walletAddress | String | 该代币所属钱包的钱包地址 |
| maxReceiveAmount | String | 可兑换成的目标代币的最大值，单位是'wei'　|
| minConversionRate | String | 指定两种代币间兑换的最小汇率，单位是'wei'； 如果实际汇率更小，则取消兑换 |
| password | String | 钱包的密码 |
| gasPrice | double | 交易需要花费的ｇａｓ，单位是'gwei' |
| gasLimit | long | 交易所能花费的最大gas，单位是'wei' |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
|| String | 兑换交易的ｈａｓｈ字串 |

#### **approveKyberNetwork**
**`public String approveKyberNetwork(String src, double amount, String walletAddress, String password, double gasPrice, long gasLimit)`**    
用于设定当前账户向kyber network合约账户允许转账量值，单位是'ether'。如果是将ETH兑换成指定代币，则不需要调用该函数设置允许量值。    
<font color="#FF0000">该函数有耗时操作，需要在新线程中处理。</font>

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| src | String | 源ERC20 token的合约地址 |
| amount | double | 要设置的允许金额，单位是'ether' |
| walletAddress | String | 该代币所属钱包的钱包地址 |
| password | String | 钱包密码 |
| gasPrice | double | 交易需要花费的ｇａｓ，单位是'gwei' |
| gasLimit | long | 交易所能花费的最大gas，单位是'wei' |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
|| String | 该笔交易的hash |

#### **approveKyberNetwork**
**`public String approveKyberNetwork(String networkUrl, String src, double amount, String walletAddress, String password, double gasPrice, long gasLimit)`**    
用于设定当前账户向kyber network合约账户允许转账量值，单位是'ether'。可以在测试网络上进行。如果是将ETH兑换成指定代币，则不需要调用该函数设置允许量值。    
和函数`public String approveKyberNetwork(String src, double amount, String walletAddress, String password, double gasPrice, long gasLimit)`相似。    
<font color="#FF0000">该函数有耗时操作，需要在新线程中处理。</font>

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| networkUrl | String | 此处可以输入测试网络便于调试。如果输空值，则会默认在以太坊主网上设置允许转账量值　|
| src | String | 源ERC20 token的合约地址 |
| amount | double | 要设置的允许金额，单位是'ether' |
| walletAddress | String | 该代币所属钱包的钱包地址 |
| password | String | 钱包密码 |
| gasPrice | double | 交易需要花费的ｇａｓ，单位是'gwei' |
| gasLimit | long | 交易所能花费的最大gas，单位是'wei' |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
|| String | 该笔交易的hash |

#### **getContractAllowance**
**`public String getContractAllowance(String walletAddress, String src)`**    
用于获取指定代币允许kyber network合约账户转账的量值，单位是'wei'。    
<font color="#FF0000">该函数有耗时操作，需要在新线程中处理。</font>

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| walletAddress | String | 源代码所属的钱包的地址 |
| src | String | 源ERC20 token的合约地址 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
|| String | 获取到的所允许的转账量值，单位是'wei' |

#### **getContractAllowance**
**`public String getContractAllowance(String networkUrl, String walletAddress, String src)`**    
用于获取指定代币允许kyber network合约账户转账的量值，单位是'wei'。可以在测试网络上进行。    
和函数`public String getContractAllowance(String walletAddress, String src)`相似。    
<font color="#FF0000">该函数有耗时操作，需要在新线程中处理。</font>

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| networkUrl | String | 此处可以输入测试网络便于调试。如果输空值，则会默认从以太坊主网上获取该Token的允许量值　|
| walletAddress | String | 源代码所属的钱包的地址 |
| src | String | 源ERC20 token的合约地址 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
|| String | 获取到的所允许的转账量值，单位是'wei' |

#### **getBitcoinBalance**

获取当前比特币钱包的余额，返回值的单位是Satoshis。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| address | String  | 满足base-58加密格式的比特币钱包主地址。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
| | long | 钱包余额，单位是Satoshis。 |

#### **getBitcoinPendingTxAmount**

获取当前比特币钱包pending的金额，返回值的单位是Satoshis。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| address | String  | 满足base-58加密格式的比特币钱包主地址。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
| | long | 比特币钱包pending的金额，单位是Satoshis。 |

#### **transferBitcoin**

比特币钱包的交易函数，过程不同阶段会发送系统广播`BrahmaIntent.ACTION_TRANSACTION_BROADCAST_COMPLETE`和 `BrahmaIntent.ACTION_TRANSACTION_CONFIDENCE_CHANGED`给需要的应用更新界面。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| address | String  | 满足base-58加密格式的比特币钱包主地址。 |
| receiveAddress | String  | 比特币钱包收款地址。 |
| password | String | 用于验证密码是否正确。 |
| amount | double | 交易金额，单位是**BTC**。　|
| fee | long | 每字节的交易费用，单位是Satoshi。　|
| remark | String | 交易备注信息。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
|| String | 该笔交易对应的hash字串。|

#### **getBitcoinTransactionsByTime**

获取指定比特币钱包的交易详情列表。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| address | String  | 满足base-58加密格式的比特币钱包主地址。 |

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
|| List<`TransactionDetails`> |交易详情列表。 `TransactionDetails`是自定义的数据类，用于记录比特币交易详情。 |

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


### **1.1.２ Public Broadcasts**

#### **brahmaos.content.BrahmaIntent.ACTION_WALLETAPPKIT_SETUP_COMPLETE**
该广播在比特币钱包的WalletAppKit创建后发送。

| Extra | 数据类型 | 描述 |
|:-------:|:-------:|:-------:|
| BrahmaIntent.EXTRA_WALLET_FILE_NAME | String | 传递对应比的特币钱包的钱包文件名称。 |

#### **BrahmaIntent.ACTION_CHAIN_DOWNLOAD_STARTED**
该广播在比特币钱包开始下载区块链信息的时候发送。    

| Extra | 数据类型 | 描述 |
|:-------:|:-------:|:-------:|
| BrahmaIntent.EXTRA_WALLET_FILE_NAME | String | 传递对应的比特币钱包的钱包文件名称。 |
| BrahmaIntent.EXTRA_PEER | String | 传递`org.bitcoinj.core.Peer`的字串内容。 |
| BrahmaIntent.EXTRA_BLOCKS_LEFT | int | 传递剩余要下载区块的数目。 |

#### **BrahmaIntent.ACTION_CHAIN_DOWNLOAD_PROGRESS**
该钱包在比特币钱包下载区块信息有进度更新的时候发送。   

| Extra | 数据类型 | 描述 |
|:-------:|:-------:|:-------:|
| BrahmaIntent.EXTRA_WALLET_FILE_NAME | String | 传递对应的比特币钱包的钱包文件名称。|
| BrahmaIntent.EXTRA_PCT | double | 传递下载比特币区块链区块信息进度的大概百分比。 |
| BrahmaIntent.EXTRA_BLOCKS_SO_FAR | int | 传递目前为止剩余要下载的区块数目。 |
| BrahmaIntent.EXTRA_DATE_STRING | String | 传递当前最新下载的区块信息的时间。 |

#### **BrahmaIntent.ACTION_START_DOWNLOAD**
该广播在比特币区块链区块信息下载初始化后发送。

| Extra | 数据类型 | 描述 |
|:-------:|:-------:|:-------:|
| BrahmaIntent.EXTRA_WALLET_FILE_NAME | String | 传递对应的比特币钱包的钱包文件名称。 |
| BrahmaIntent.EXTRA_BLOCKS | int | 传递要下载的区块的总数据。 |

#### **BrahmaIntent.ACTION_DONE_DOWNLOAD**
该广播在比特币钱包下载完当前区块链上所有区块信息后发送。

| Extra | 数据类型 | 描述 |
|:-------:|:-------:|:-------:|
| BrahmaIntent.EXTRA_WALLET_FILE_NAME | String | 传递对应的比特币钱包的钱包文件名称。 |

#### **BrahmaIntent.ACTION_TRANSACTION_BROADCAST_COMPLETE**
该广播在发送交易后比特币钱包发生改变后发送，此时数据会被快速保存。

| Extra | 数据类型 | 描述 |
|:-------:|:-------:|:-------:|
| BrahmaIntent.EXTRA_TRANSACTION_HASH | String | 传递该笔交易的ｈａｓｈ字串。　|

#### **BrahmaIntent.ACTION_TRANSACTION_CONFIDENCE_CHANGED**
该广播在该笔交易在区块链上有确认区块时发送，当有六个以上区块确认后就不会在发送该广播。

| Extra | 数据类型 | 描述 |
|:-------:|:-------:|:-------:|
| BrahmaIntent.EXTRA_TRANSACTION_HASH | String | 传递该笔交易的ｈａｓｈ字串。　|
| BrahmaIntent.EXTRA_DEPTH_IN_BLOCKS | int | 传递最新确认该笔交易的区块个数。|

# 2. Account Library

# 3. DSN Library

**DSN** SDK 封装于 Framework 层中，为开发者提供了接入 IPFS 等去中心化存储网络的 API。

## *3.1 brahmaos.app.DSNManager*

### **3.1.1 Public Methods**

#### **getDSNManagerStatus** ####

客户端可以调用此接口函数获得DSN的状态，回调给客户端是否开启IPFS服务，未开启则需要手动在Settings开启。

| 返回值 | 类型 | 描述 |
|:-------:|:-------:|:------:|
| | int | 0 表示IPFS服务关闭状态；1 表示IPFS服务开启状态。 |

## *3.2 brahmaos.app.DSNManagerController*

### **3.2.1 Public Methods**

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
| status | String |当上传文件元信息到智能合约中返回给调用客户端上传状态。|

- *onCallbackCompleted*

当AddFile调用完成成功或失败返回给客户端。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| status | boolean | 回调给客户端成功或者失败。 |
| resultMap | Map | 回调给调用的客户端详细的信息。|

#### **getFile** ####

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| cid | String | (必须) 文件的CID来自存储在DSN上的信息。 |
| password | String | (可选) 用户密码，是否对文件进行私钥加密，如果为空则不需要加密。|
| GetFileCallbackListener | Callback | 回调给客户端当成功，失败或者其他状态信息。|

##### **GetFileCallbackListener** #####

- *onGetFileProcess*

回调给客户端当前文件下载的进度。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| filesize | long | 文件的大小，单位为byte |
| uploadsize | long | 文件已经下载的大小，单位为byte.|

- *onCallbackCompleted*

当getFile调用完成成功或失败返回给客户端。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| status | boolean | 回调给客户端成功或者失败状态信息|

#### **listFiles** ####

下载默认Brahma OS账户下文件信息列表。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| cid | String | (必须) 从智能合约上下载给定CID的目录列表 |
| page | Integer | (可选) 加载的页号,默认是0 |
| count | Integer | (可选) 加载文件元信息数目, 默认是 20 |
| ListFileCallbackListener |Callback|从默认Brahma OS账户下文件信息列表回调给调用者|

##### **ListFileCallbackListener** #####

- *onCompleted*

回调给客户端调用listFile是否成功或者失败。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| status | String |回调给客户端调用listFile是否成功或者失败。|

- *OnError*

当从智能合约中下载文件的元信息，是否有错误回调给调用的客户端。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| status | String | 当从智能合约中下载文件的元信息，是否有错误回调给调用的客户端。 |

- *onNext*

当通过默认Brahma OS从智能合约中下载文件的元信息回调给调用者。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| json | String | 当通过默认Brahma OS从智能合约中下载文件的元信息回调给调用者。 |

- *onCallbackCompleted*

当listFile调用完成成功或失败返回给客户端。

| 参数 | 类型 | 描述 |
|:-------:|:-------:|:-------:|
| status | boolean | 当llistFile调用完成成功或失败返回给客户端。 |​
