<table class="wikitable">
<tbody><tr>
<th> Command </th>
<th> Parameters </th>
<th> Description </th>
<th> Requires unlocked wallet? 
</th></tr>
<tr>
<td> addmultisigaddress </td>
<td> &lt;nrequired&gt; &lt;'["key","key"]'&gt; [account] </td>
<td> Add a nrequired-to-sign multisignature address to the wallet. Each key is a bedcoin address or hex-encoded public key. If [account] is specified, assign address to [account]. Returns a string containing the address. </td>
<td> N
</td></tr>
<tr>
<td> addnode </td>
<td> &lt;node&gt; &lt;add/remove/onetry&gt; </td>
<td>  Attempts add or remove &lt;node&gt; from the addnode list or try a connection to &lt;node&gt; once. </td>
<td> N
</td></tr>
<tr>
<td> backupwallet </td>
<td> &lt;destination&gt; </td>
<td> Safely copies wallet.dat to destination, which can be a directory or a path with filename. </td>
<td> N
</td></tr>
<tr>
<td> createmultisig </td>
<td> &lt;nrequired&gt; &lt;'["key,"key"]'&gt; </td>
<td> Creates a multi-signature address and returns a json object </td>
<td>
</td></tr>
<tr>
<td> createrawtransaction </td>
<td> [{"txid":txid,"vout":n},...] {address:amount,...} </td>
<td>  Creates a [raw transaction](/wiki/Raw_Transactions "Raw Transactions") spending given inputs. </td>
<td> N
</td></tr>
<tr>
<td> decoderawtransaction </td>
<td> &lt;hex string&gt; </td>
<td>  Produces a human-readable JSON object for a [raw transaction](/wiki/Raw_Transactions "Raw Transactions"). </td>
<td> N
</td></tr>
<tr>
<td> dumpprivkey </td>
<td> &lt;bedcoinaddress&gt; </td>
<td> Reveals the private key corresponding to &lt;bedcoinaddress&gt; </td>
<td> Y
</td></tr>
<tr>
<td> dumpwallet </td>
<td> &lt;filename&gt; </td>
<td>  Exports all wallet private keys to file </td>
<td> Y
</td></tr>
<tr>
<td> encryptwallet </td>
<td> &lt;passphrase&gt; </td>
<td> Encrypts the wallet with &lt;passphrase&gt;. </td>
<td> N
</td></tr>
<tr>
<td> getaccount </td>
<td> &lt;bedcoinaddress&gt; </td>
<td> Returns the account associated with the given address. </td>
<td> N
</td></tr>
<tr>
<td> getaccountaddress </td>
<td> &lt;account&gt; </td>
<td> Returns the current bedcoin address for receiving payments to this account. If &lt;account&gt; does not exist, it will be created along with an associated new address that will be returned. </td>
<td> N
</td></tr>
<tr>
<td> getaddednodeinfo </td>
<td> &lt;dns&gt; [node] </td>
<td>  Returns information about the given added node, or all added nodes

(note that onetry addnodes are not listed here)
If dns is false, only a list of added nodes will be provided,
otherwise connected information will also be available.

</td></tr>
<tr>
<td> getaddressesbyaccount </td>
<td> &lt;account&gt; </td>
<td> Returns the list of addresses for the given account. </td>
<td> N
</td></tr>
<tr>
<td> getbalance </td>
<td> [account] [minconf=1] </td>
<td> If [account] is not specified, returns the server's total available balance.
If [account] is specified, returns the balance in the account. </td>
<td> N
</td></tr>
<tr>
<td> getbestblockhash </td>
<td> </td>
<td>  Returns the hash of the best (tip) block in the longest block chain. </td>
<td> N
</td></tr>
<tr>
<td> getblock </td>
<td> &lt;hash&gt; </td>
<td> Returns information about the block with the given hash. </td>
<td> N
</td></tr>
<tr>
<td> getblockcount </td>
<td> </td>
<td> Returns the number of blocks in the longest block chain. </td>
<td> N
</td></tr>
<tr>
<td> getblockhash </td>
<td> &lt;index&gt; </td>
<td> Returns hash of block in best-block-chain at &lt;index&gt;; index 0 is the [genesis block](/wiki/Genesis_block "Genesis block") </td>
<td> N
</td></tr>
<tr>
<td> getblocknumber </td>
<td> </td>
<td> **Deprecated**. Use getblockcount. </td>
<td> N
</td></tr>
<tr>
<td> getblocktemplate </td>
<td> [params] </td>
<td> Returns data needed to construct a block to work on. See [BIP_0022](/wiki/BIP_0022 "BIP 0022") for more info on params.</td>
<td> N
</td></tr>
<tr>
<td> getconnectioncount </td>
<td> </td>
<td> Returns the number of connections to other nodes. </td>
<td> N
</td></tr>
<tr>
<td> getdifficulty </td>
<td> </td>
<td> Returns the proof-of-work difficulty as a multiple of the minimum difficulty. </td>
<td> N
</td></tr>
<tr>
<td> getgenerate </td>
<td> </td>
<td> Returns true or false whether bedcoind is currently generating hashes </td>
<td> N
</td></tr>
<tr>
<td> gethashespersec </td>
<td> </td>
<td> Returns a recent hashes per second performance measurement while generating. </td>
<td> N
</td></tr>
<tr>
<td> getinfo </td>
<td> </td>
<td> Returns an object containing various state info. </td>
<td> N
</td></tr>
<tr>
<td> getmemorypool </td>
<td> [data] </td>
<td> **Replaced in v0.7.0 with getblocktemplate, submitblock, getrawmempool** </td>
<td> N
</td></tr>
<tr>
<td> getmininginfo </td>
<td> </td>
<td> Returns an object containing mining-related information:

*   blocks
*   currentblocksize
*   currentblocktx
*   difficulty
*   errors
*   generate
*   genproclimit
*   hashespersec
*   pooledtx
*   testnet
</td>
<td> N
</td></tr>
<tr>
<td> getnewaddress </td>
<td> [account] </td>
<td> Returns a new bedcoin address for receiving payments. If [account] is specified payments received with the address will be credited to [account]. </td>
<td> N
</td></tr>
<tr>
<td> getpeerinfo </td>
<td> </td>
<td>  Returns data about each connected node. </td>
<td> N
</td></tr>
<tr>
<td> getrawchangeaddress </td>
<td> [account]</td>
<td>  Returns a new bedcoin address, for receiving change. This is for use with raw transactions, NOT normal use. </td>
<td> N
</td></tr>
<tr>
<td> getrawmempool </td>
<td> </td>
<td>  Returns all transaction ids in memory pool </td>
<td> N
</td></tr>
<tr>
<td> getrawtransaction </td>
<td> &lt;txid&gt; [verbose=0] </td>
<td>  Returns [raw transaction](/wiki/Raw_Transactions "Raw Transactions") representation for given transaction id. </td>
<td> N
</td></tr>
<tr>
<td> getreceivedbyaccount </td>
<td> [account] [minconf=1] </td>
<td> Returns the total amount received by addresses with [account] in transactions with at least [minconf] confirmations. If [account] not provided return will include all transactions to all accounts. </td>
<td> N
</td></tr>
<tr>
<td> getreceivedbyaddress </td>
<td> &lt;bedcoinaddress&gt; [minconf=1] </td>
<td> Returns the amount received by &lt;bedcoinaddress&gt; in transactions with at least [minconf] confirmations. It correctly handles the case where someone has sent to the address in multiple transactions. Keep in mind that addresses are only ever used for receiving transactions. Works only for addresses in the local wallet, external addresses will always show 0. </td>
<td> N
</td></tr>
<tr>
<td> gettransaction </td>
<td> &lt;txid&gt; </td>
<td> Returns an object about the given transaction containing:

*   "amount"&nbsp;: total amount of the transaction
*   "confirmations"&nbsp;: number of confirmations of the transaction
*   "txid"&nbsp;: the transaction ID
*   "time"&nbsp;: time associated with the transaction<sup id="cite_ref-1" class="reference">[[1]](#cite_note-1)</sup>.
*   "details" - An array of objects containing:

    *   "account"
    *   "address"
    *   "category"
    *   "amount"
    *   "fee"
</td>
<td> N
</td></tr>
<tr>
<td> gettxout </td>
<td> &lt;txid&gt; &lt;n&gt; [includemempool=true] </td>
<td> Returns details about an [unspent transaction output (UTXO)](/wiki/UTXO "UTXO") </td>
<td> N
</td></tr>
<tr>
<td> gettxoutsetinfo </td>
<td> </td>
<td> Returns statistics about the unspent transaction output (UTXO) set </td>
<td> N
</td></tr>
<tr>
<td> [getwork](/wiki/Getwork "Getwork") </td>
<td> [data] </td>
<td> If [data] is not specified, returns formatted hash data to work on:

*   "midstate"&nbsp;: precomputed hash state after hashing the first half of the data
*   "data"&nbsp;: block data
*   "hash1"&nbsp;: formatted hash buffer for second hash
*   "target"&nbsp;: little endian hash target

If [data] is specified, tries to solve the block and returns true if it was successful.

</td>
<td> N
</td></tr>
<tr>
<td> help </td>
<td> [command] </td>
<td> List commands, or get help for a command. </td>
<td> N
</td></tr>
<tr>
<td> importprivkey </td>
<td> &lt;bedcoinprivkey&gt; [label] [rescan=true]</td>
<td> Adds a private key (as returned by dumpprivkey) to your wallet. This may take a while, as a [rescan](/wiki/How_to_import_private_keys#Import_Private_key.28s.29 "How to import private keys") is done, looking for existing transactions. **Optional [rescan] parameter added in 0.8.0.** Note: There's no need to import public key, as in [ECDSA](/wiki/Elliptic_Curve_Digital_Signature_Algorithm "Elliptic Curve Digital Signature Algorithm") (unlike RSA) this can be computed from private key. </td>
<td> Y
</td></tr>
<tr>
<td> invalidateblock </td>
<td> &lt;hash&gt; </td>
<td> Permanently marks a block as invalid, as if it violated a consensus rule.</td>
<td> N
</td></tr>
<tr>
<td> keypoolrefill </td>
<td> </td>
<td> Fills the keypool, requires wallet passphrase to be set. </td>
<td> Y
</td></tr>
<tr>
<td> listaccounts </td>
<td> [minconf=1] </td>
<td> Returns Object that has account names as keys, account balances as values. </td>
<td> N
</td></tr>
<tr>
<td> listaddressgroupings </td>
<td> </td>
<td>  Returns all addresses in the wallet and info used for coincontrol. </td>
<td> N
</td></tr>
<tr>
<td> listreceivedbyaccount </td>
<td> [minconf=1] [includeempty=false] </td>
<td> Returns an array of objects containing:

*   "account"&nbsp;: the account of the receiving addresses
*   "amount"&nbsp;: total amount received by addresses with this account
*   "confirmations"&nbsp;: number of confirmations of the most recent transaction included
</td>
<td> N
</td></tr>
<tr>
<td> listreceivedbyaddress </td>
<td> [minconf=1] [includeempty=false] </td>
<td> Returns an array of objects containing:

*   "address"&nbsp;: receiving address
*   "account"&nbsp;: the account of the receiving address
*   "amount"&nbsp;: total amount received by the address
*   "confirmations"&nbsp;: number of confirmations of the most recent transaction included

To get a list of accounts on the system, execute bedcoind listreceivedbyaddress 0 true

</td>
<td> N
</td></tr>
<tr>
<td> listsinceblock </td>
<td> [blockhash] [target-confirmations] </td>
<td> Get all transactions in blocks since block [blockhash], or all transactions if omitted. [target-confirmations] intentionally **does not** affect the list of returned transactions, but only affects the returned "lastblock" value.[[1]](https://github.com/bedcoin/bedcoin/pull/199#issuecomment-1514952) </td>
<td> N
</td></tr>
<tr>
<td> listtransactions </td>
<td> [account] [count=10] [from=0] </td>
<td> Returns up to [count] most recent transactions skipping the first [from] transactions for account [account]. If [account] not provided it'll return recent transactions from all accounts.
</td>
<td> N
</td></tr>
<tr>
<td> listunspent </td>
<td> [minconf=1] [maxconf=999999] </td>
<td>  Returns array of unspent transaction inputs in the wallet. </td>
<td> N
</td></tr>
<tr>
<td> listlockunspent </td>
<td> </td>
<td>  Returns list of temporarily unspendable outputs
</td></tr>
<tr>
<td> lockunspent </td>
<td> &lt;unlock?&gt; [array-of-objects] </td>
<td>  Updates list of temporarily unspendable outputs
</td></tr>
<tr>
<td> move </td>
<td> &lt;fromaccount&gt; &lt;toaccount&gt; &lt;amount&gt; [minconf=1] [comment] </td>
<td> Move from one account in your wallet to another </td>
<td> N
</td></tr>
<tr>
<td> sendfrom </td>
<td> &lt;fromaccount&gt; &lt;tobedcoinaddress&gt; &lt;amount&gt; [minconf=1] [comment] [comment-to] </td>
<td> &lt;amount&gt; is a real and is rounded to 8 decimal places. Will send the given amount to the given address, ensuring the account has a valid balance using [minconf] confirmations. Returns the transaction ID if successful (not in JSON object). </td>
<td> Y
</td></tr>
<tr>
<td> sendmany </td>
<td> &lt;fromaccount&gt; {address:amount,...} [minconf=1] [comment] </td>
<td> amounts are double-precision floating point numbers </td>
<td> Y
</td></tr>
<tr>
<td> sendrawtransaction </td>
<td> &lt;hexstring&gt; </td>
<td>  Submits [raw transaction](/wiki/Raw_Transactions "Raw Transactions") (serialized, hex-encoded) to local node and network. </td>
<td> N
</td></tr>
<tr>
<td> sendtoaddress </td>
<td> &lt;bedcoinaddress&gt; &lt;amount&gt; [comment] [comment-to] </td>
<td> &lt;amount&gt; is a real and is rounded to 8 decimal places. Returns the transaction ID &lt;txid&gt; if successful. </td>
<td> Y
</td></tr>
<tr>
<td> setaccount </td>
<td> &lt;bedcoinaddress&gt; &lt;account&gt; </td>
<td> Sets the account associated with the given address. Assigning address that is already assigned to the same account will create a new address associated with that account. </td>
<td> N
</td></tr>
<tr>
<td> setgenerate </td>
<td> &lt;generate&gt; [genproclimit] </td>
<td> &lt;generate&gt; is true or false to turn generation on or off.
Generation is limited to [genproclimit] processors, -1 is unlimited. </td>
<td> N
</td></tr>
<tr>
<td> settxfee </td>
<td> &lt;amount&gt; </td>
<td> &lt;amount&gt; is a real and is rounded to the nearest 0.00000001 </td>
<td> N
</td></tr>
<tr>
<td> signmessage </td>
<td> &lt;bedcoinaddress&gt; &lt;message&gt; </td>
<td> Sign a message with the private key of an address. </td>
<td> Y
</td></tr>
<tr>
<td> signrawtransaction </td>
<td> &lt;hexstring&gt; [{"txid":txid,"vout":n,"scriptPubKey":hex},...] [&lt;privatekey1&gt;,...] </td>
<td>  Adds signatures to a [raw transaction](/wiki/Raw_Transactions "Raw Transactions") and returns the resulting raw transaction. </td>
<td> Y/N
</td></tr>
<tr>
<td> stop </td>
<td> </td>
<td> Stop bedcoin server. </td>
<td> N
</td></tr>
<tr>
<td> submitblock </td>
<td> &lt;hex data&gt; [optional-params-obj] </td>
<td> Attempts to submit new block to network. </td>
<td> N
</td></tr>
<tr>
<td> validateaddress </td>
<td> &lt;bedcoinaddress&gt; </td>
<td> Return information about &lt;bedcoinaddress&gt;. </td>
<td> N
</td></tr>
<tr>
<td> verifymessage </td>
<td> &lt;bedcoinaddress&gt; &lt;signature&gt; &lt;message&gt; </td>
<td> Verify a signed message. </td>
<td> N
</td></tr>
<tr>
<td> walletlock </td>
<td> </td>
<td> Removes the wallet encryption key from memory, locking the wallet. After calling this method, you will need to call walletpassphrase again before being able to call any methods which require the wallet to be unlocked. </td>
<td> N
</td></tr>
<tr>
<td> walletpassphrase </td>
<td> &lt;passphrase&gt; &lt;timeout&gt; </td>
<td> Stores the wallet decryption key in memory for &lt;timeout&gt; seconds. </td>
<td> N
</td></tr>
<tr>
<td> walletpassphrasechange </td>
<td> &lt;oldpassphrase&gt; &lt;newpassphrase&gt; </td>
<td> Changes the wallet passphrase from &lt;oldpassphrase&gt; to &lt;newpassphrase&gt;. </td>
<td> N
</td></tr></tbody></table>