**This tutorial assumes that you have completed tutorials [Getting Started With Contracts](https://github.com/EOSIO/eos/wiki/Tutorial-Getting-Started-With-Contracts) and [Eosio.token, Exchange, and Eosio.msig Contracts](https://github.com/EOSIO/eos/wiki/Tutorial-eosio-token-Contract) and [working EOSIO local environment](https://github.com/EOSIO/eos/wiki/Local-Environment).**

We will now create our first "hello world" contract. Clone this EOSIO fork in your local repository. helloWorld files will be created under folder eos/contracts/helloWorld. "helloWorld.cpp" will have the following contents:

### helloWorld/helloWorld.cpp
```
#include <eosiolib/eosio.hpp>
using namespace eosio;

class helloWorld : public eosio::contract {
  public:
      using contract::contract;

      /// @abi action 
      void hi( account_name user ) {
         print( "Hello World! Blockhain Rocks!!!, ", name{user} );
      }
};

EOSIO_ABI( hello, (hi) )
```
cd to eos directory then compile your code:
```
$ cd ~/Git/eosfork/eos/

$ ./eosio_build.sh
```
**NOTE:**  The compiler might generate warnings.  These can be safely ignored.

Now run the nodeos application:

```
$ ./nodeos -e -p eosio --plugin eosio::chain_api_plugin --plugin eosio::history_api_plugin --plugin eosio::wallet_api_plugin --max-irreversible-block-age -1 --contracts-console
```

Create an account and upload the contract:

```
$ cleos create account eosio helloworld EOS7dJ9WBvVPk9D9JKpzMfNDMfbGQtp1MJBy6jYoFr8DWanNrZZi7 EOS7dJ9WBvVPk9D9JKpzMfNDMfbGQtp1MJBy6jYoFr8DWanNrZZi7
...
$ cleos set contract helloworld build/contracts/helloWorld -p helloworld
...
```

Now we can run the contract:

```
$ cleos push action helloworld hi '["user"]' -p helloworld
executed transaction: f7f08cb2f9766ea8274fcf2a12e66782127d77610957b109ec14e98aebc830d1  104 bytes  306 us
#    helloworld <= helloworld::hi               {"user":"user"}
>> Hello World! Blockhain Rocks!!!, user
```
