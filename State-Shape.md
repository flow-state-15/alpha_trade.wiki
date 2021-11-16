## STATE

## session
* user {}
> this slice contains user data

***

## user_watchlists
* user_watchlists { <watchlist_id>: { watchlist_entries: {} } }
> this slice contains joins object for all user watchlists

***

## portfolios
* portfolios { 
current_portfolio: { ...{portfolio_entries} },
<portfolio_id>: { ...{portfolio_entries} },
...
}
> this slice contains current transacting portfolio.  
> this slice also contains joins object for all user portfolios
>> note: portfolio entries object will be spread under portfolio id to avoid nesting

***

## transactions
* transactions {}
> this slice contains all user transactions for all portfolios