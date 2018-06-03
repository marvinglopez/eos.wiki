**This tutorial assumes that you have completed tutorials [Getting Started With Contracts](https://github.com/EOSIO/eos/wiki/Tutorial-Getting-Started-With-Contracts) and [Eosio.token, Exchange, and Eosio.msig Contracts](https://github.com/EOSIO/eos/wiki/Tutorial-eosio-token-Contract).**

We will now create our first "hello world" contract.  Create a new folder called "hello", cd into the folder, then create a file "hello.cpp" with the following contents:

### hello/hello.cpp
```
#include <eosiolib/eosio.hpp>
#include <eosiolib/print.hpp>
using namespace eosio;

class hello : public eosio::contract {
  public:
      using contract::contract;

      /// @abi action 
      void hi( account_name user ) {
         print( "Hello, ", name{user} );
      }
};

EOSIO_ABI( hello, (hi) )
```

You can compile your code to web assembly (.wast) as follows:
```
$ eosiocpp -o hello.wast hello.cpp
```
**NOTE:**  The compiler might generate warnings.  These can be safely ignored.

Now generate the abi:

```
$ eosiocpp -g hello.abi hello.cpp
Generated hello.abi
```

Create an account and upload the contract:

```
$ cleos create account eosio hello.code EOS7ijWCBmoXBi3CgtK7DJxentZZeTkeUnaSDvyro9dq7Sd1C3dC4 EOS7ijWCBmoXBi3CgtK7DJxentZZeTkeUnaSDvyro9dq7Sd1C3dC4
...
$ cleos set contract hello.code ../hello -p hello.code
...
```

Now we can run the contract:

```
$ cleos push action hello.code hi '["user"]' -p user
executed transaction: 4c10c1426c16b1656e802f3302677594731b380b18a44851d38e8b5275072857  244 bytes  1000 cycles
#    hello.code <= hello.code::hi               {"user":"user"}
>> Hello, user
```
