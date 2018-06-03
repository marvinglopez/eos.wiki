**This tutorial assumes that you have completed tutorials [Getting Started With Contracts](https://github.com/EOSIO/eos/wiki/Tutorial-Getting-Started-With-Contracts) and [Eosio.token, Exchange, and Eosio.msig Contracts](https://github.com/EOSIO/eos/wiki/Tutorial-eosio-token-Contract) and [working EOSIO local environment](https://github.com/EOSIO/eos/wiki/Local-Environment).**

We will now create our "Rolex Inventory" contract. Clone this EOSIO fork in your local repository. Rolex inventory files will be created under folder eos/contracts/inventory with the following contents:

### inventory/inventory.cpp
```
#include <eosiolib/eosio.hpp>
#include "inventory.hpp"
using namespace eosio;

void inventory::create( account_name issuer,
                    asset        maximum_supply )
{
    require_auth( _self );

    auto sym = maximum_supply.symbol;
    eosio_assert( sym.is_valid(), "invalid symbol name" );
    eosio_assert( maximum_supply.is_valid(), "invalid supply");
    eosio_assert( maximum_supply.amount > 0, "max-supply must be positive");

    stats statstable( _self, sym.name() );
    auto existing = statstable.find( sym.name() );
    eosio_assert( existing == statstable.end(), "token with symbol already exists" );

    statstable.emplace( _self, [&]( auto& s ) {
       s.supply.symbol = maximum_supply.symbol;
       s.max_supply    = maximum_supply;
       s.issuer        = issuer;
    });
}

void inventory::issue( account_name to, asset quantity, string memo )
{
    auto sym = quantity.symbol;
    eosio_assert( sym.is_valid(), "invalid symbol name" );
    eosio_assert( memo.size() <= 256, "memo has more than 256 bytes" );

    auto sym_name = sym.name();
    stats statstable( _self, sym_name );
    auto existing = statstable.find( sym_name );
    eosio_assert( existing != statstable.end(), "token with symbol does not exist, create token before issue" );
    const auto& st = *existing;

    require_auth( st.issuer );
    eosio_assert( quantity.is_valid(), "invalid quantity" );
    eosio_assert( quantity.amount > 0, "must issue positive quantity" );

    eosio_assert( quantity.symbol == st.supply.symbol, "symbol precision mismatch" );
    eosio_assert( quantity.amount <= st.max_supply.amount - st.supply.amount, "quantity exceeds available supply");

    statstable.modify( st, 0, [&]( auto& s ) {
       s.supply += quantity;
    });

    add_balance( st.issuer, quantity, st.issuer );

    if( to != st.issuer ) {
       SEND_INLINE_ACTION( *this, transfer, {st.issuer,N(active)}, {st.issuer, to, quantity, memo} );
    }
}

void inventory::transfer( account_name from,
                      account_name to,
                      asset        quantity,
                      string       memo )
{
    eosio_assert( from != to, "cannot transfer to self" );
    require_auth( from );
    eosio_assert( is_account( to ), "to account does not exist");
    auto sym = quantity.symbol.name();
    stats statstable( _self, sym );
    const auto& st = statstable.get( sym );

    require_recipient( from );
    require_recipient( to );

    eosio_assert( quantity.is_valid(), "invalid quantity" );
    eosio_assert( quantity.amount > 0, "must transfer positive quantity" );
    eosio_assert( quantity.symbol == st.supply.symbol, "symbol precision mismatch" );
    eosio_assert( memo.size() <= 256, "memo has more than 256 bytes" );


    sub_balance( from, quantity );
    add_balance( to, quantity, from );
}

void inventory::sub_balance( account_name owner, asset value ) {
   accounts from_acnts( _self, owner );

   const auto& from = from_acnts.get( value.symbol.name(), "no balance object found" );
   eosio_assert( from.balance.amount >= value.amount, "overdrawn balance" );


   if( from.balance.amount == value.amount ) {
      from_acnts.erase( from );
   } else {
      from_acnts.modify( from, owner, [&]( auto& a ) {
          a.balance -= value;
      });
   }
}

void inventory::add_balance( account_name owner, asset value, account_name ram_payer )
{
   accounts to_acnts( _self, owner );
   auto to = to_acnts.find( value.symbol.name() );
   if( to == to_acnts.end() ) {
      to_acnts.emplace( ram_payer, [&]( auto& a ){
        a.balance = value;
      });
   } else {
      to_acnts.modify( to, 0, [&]( auto& a ) {
        a.balance += value;
      });
   }
}

void inventory::count( account_name owner, asset value ) {

   accounts from_acnts( _self, owner );

   const auto& from = from_acnts.get( value.symbol.name(), "no balance object found" );		
	print( "Quantity: ", from.balance.amount);

}

EOSIO_ABI( inventory, (create)(issue)(transfer)(count) )
```

### inventory/inventory.hpp
```
/**
 *  @file
 *  @copyright defined in eos/LICENSE.txt
 */
#pragma once

#include <eosiolib/asset.hpp>
#include <eosiolib/eosio.hpp>

#include <string>

namespace eosiosystem {
   class system_contract;
}

using namespace eosio;

//namespace eosio {

   using std::string;

   class inventory : public contract {
      public:
         inventory( account_name self ):contract(self){}
			//@abi action
         void create( account_name issuer,
                      asset        maximum_supply);

         void issue( account_name to, asset quantity, string memo );

         void transfer( account_name from,
                        account_name to,
                        asset        quantity,
                        string       memo );

			void count( account_name owner, asset sym);

      private:

         friend eosiosystem::system_contract;

         inline asset get_supply( symbol_name sym )const;
         
         inline asset get_balance( account_name owner, symbol_name sym )const;

      private:
         struct account {
            asset    balance;

            uint64_t primary_key()const { return balance.symbol.name(); }
         };

         struct currency_stats {
            asset          supply;
            asset          max_supply;
            account_name   issuer;

            uint64_t primary_key()const { return supply.symbol.name(); }
         };

         typedef eosio::multi_index<N(accounts), account> accounts;
         typedef eosio::multi_index<N(stat), currency_stats> stats;

         void sub_balance( account_name owner, asset value );
         void add_balance( account_name owner, asset value, account_name ram_payer );

      public:
         struct transfer_args {
            account_name  from;
            account_name  to;
            asset         quantity;
            string        memo;
         };
   };

   asset inventory::get_supply( symbol_name sym )const
   {
      stats statstable( _self, sym );
      const auto& st = statstable.get( sym );
      return st.supply;
   }

   asset inventory::get_balance( account_name owner, symbol_name sym )const
   {
      accounts accountstable( _self, owner );
      const auto& ac = accountstable.get( sym );
      return ac.balance;
   }

//} /// namespace eosio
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

Create necessary accounts.

```
cleos create account eosio inventory EOS7dJ9WBvVPk9D9JKpzMfNDMfbGQtp1MJBy6jYoFr8DWanNrZZi7 EOS7dJ9WBvVPk9D9JKpzMfNDMfbGQtp1MJBy6jYoFr8DWanNrZZi7

cleos create account eosio rlx.root EOS7dJ9WBvVPk9D9JKpzMfNDMfbGQtp1MJBy6jYoFr8DWanNrZZi7 EOS7dJ9WBvVPk9D9JKpzMfNDMfbGQtp1MJBy6jYoFr8DWanNrZZi7

cleos create account eosio rlx.ph EOS7dJ9WBvVPk9D9JKpzMfNDMfbGQtp1MJBy6jYoFr8DWanNrZZi7 EOS7dJ9WBvVPk9D9JKpzMfNDMfbGQtp1MJBy6jYoFr8DWanNrZZi7

cleos create account eosio rlx.makati EOS7dJ9WBvVPk9D9JKpzMfNDMfbGQtp1MJBy6jYoFr8DWanNrZZi7 EOS7dJ9WBvVPk9D9JKpzMfNDMfbGQtp1MJBy6jYoFr8DWanNrZZi7

cleos create account eosio marvs EOS7dJ9WBvVPk9D9JKpzMfNDMfbGQtp1MJBy6jYoFr8DWanNrZZi7 EOS7dJ9WBvVPk9D9JKpzMfNDMfbGQtp1MJBy6jYoFr8DWanNrZZi7
```

Upload the contract:
```
cleos set contract inventory build/contracts/inventory -p inventory
```

Now we can run the contract:

Create total rolex supply for certain model.
```
cleos push action inventory create '[ "rlx.root", "1000 ROLEX"]' -p inventory

executed transaction: b7a6ae93cdf111d7a141565d4e1c6ba98556b9670dcc927b5596894edaf3f9ae  120 bytes  18725 us
#     inventory <= inventory::create            {"issuer":"rlx.root","maximum_supply":"1000 ROLEX"}
```

Issue 100 rolex to Philippines.
```
cleos push action inventory issue '[ "rlx.ph", "100 ROLEX", "Rolex-PH" ]' -p rlx.root

executed transaction: 55587dc415e812cdc765993ffbcda42abd3614e36b24962a405b6d19a8376696  128 bytes  1029 us
#     inventory <= inventory::issue             {"to":"rlx.ph","quantity":"100 ROLEX","memo":"Rolex-PH"}
#     inventory <= inventory::transfer          {"from":"rlx.root","to":"rlx.ph","quantity":"100 ROLEX","memo":"Rolex-PH"}
#      rlx.root <= inventory::transfer          {"from":"rlx.root","to":"rlx.ph","quantity":"100 ROLEX","memo":"Rolex-PH"}
#        rlx.ph <= inventory::transfer          {"from":"rlx.root","to":"rlx.ph","quantity":"100 ROLEX","memo":"Rolex-PH"}
```

Transfer 20 pieces to Makati branch.
```
cleos push action inventory transfer '[ "rlx.ph", "rlx.makati", "20 ROLEX", "Rolex-Makati" ]' -p rlx.ph

executed transaction: 266d0c8361023128b3307bd91472e4513b8e4419ffcec41fdd0a51b28d2bad11  144 bytes  641 us
#     inventory <= inventory::transfer          {"from":"rlx.ph","to":"rlx.makati","quantity":"20 ROLEX","memo":"Rolex-Makati"}
#        rlx.ph <= inventory::transfer          {"from":"rlx.ph","to":"rlx.makati","quantity":"20 ROLEX","memo":"Rolex-Makati"}
#    rlx.makati <= inventory::transfer          {"from":"rlx.ph","to":"rlx.makati","quantity":"20 ROLEX","memo":"Rolex-Makati"}
```

Someone bought 1 piece from Makati branch.
```
cleos push action inventory transfer '[ "rlx.makati", "marvs", "1 ROLEX", "Rolex-Makati" ]' -p rlx.makati

executed transaction: 6920c38a26de041b8a8f398c748278eea3700d5e191bf46ad136f670c87678cb  144 bytes  1696 us
#     inventory <= inventory::transfer          {"from":"rlx.makati","to":"marvs","quantity":"1 ROLEX","memo":"Rolex-Makati"}
#    rlx.makati <= inventory::transfer          {"from":"rlx.makati","to":"marvs","quantity":"1 ROLEX","memo":"Rolex-Makati"}
#         marvs <= inventory::transfer          {"from":"rlx.makati","to":"marvs","quantity":"1 ROLEX","memo":"Rolex-Makati"}
```

Count inventory of Makati branch.
```
cleos push action inventory count '[ "rlx.makati", "0 ROLEX" ]' -p rlx.makati

executed transaction: afd7857494e971e3bfdd7e7464f599476f2d7ea4fcc3d58b41c659d818273de5  120 bytes  30168 us
#     inventory <= inventory::count             {"owner":"rlx.makati","sym":"0 ROLEX"}
>> Quantity: 19
```

Count inventory of client.
```
cleos push action inventory count '[ "marvs", "0 ROLEX" ]' -p marvs
executed transaction: 5ae496d5bb09d6e4c66bc87c3625e19efe44baa3de487aba8c8dd8770796c2cd  120 bytes  444 us
#     inventory <= inventory::count             {"owner":"marvs","sym":"0 ROLEX"}
>> Quantity: 1
```
