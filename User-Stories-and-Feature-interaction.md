## Portfolios
### A user can easily and intuitively interact with the Portfolio feature:

New Users automatically get a portfolio with $100k in simulated buying power when they sign up to the app. Any new portfolio created starts with the same amount. 
* **READ:** On the left side of the app, a "select portfolios" dropdown appears and when a portfolio is selected, the user can view holdings and corresponding data in that portfolio. 
* **CREATE:** A user can create a portfolio by clicking "create portfolio", which reveals an input box. A user can continue to create a portfolio or choose to cancel, which closes the input box. A user can use names under 21 characters in length. 
* **UPDATE:** A user can update an existing portfolio name after selecting the portfolio and clicking on "edit". This name must also be less than 21 characters. Portfolios list a user's stock holdings. A user can buy a stock to add it to the portfolio and then sell the stock to either update its quantity or delete it from the portfolio. A user cannot just delete stocks from portfolios without selling them. However, a user is allowed to delete a portfolio entirely even if there are stocks in them. This is by design, and deleted portfolio data is irrecoverable. 
* **DELETE:** A user can easily delete portfolios by clicking on "delete" next to the edit button, after a portfolio is selected. A modal will appear to confirm deletion. 

## Watchlists
### A user can easily and intuitively interact with the Watchlist feature:

New users automatically get two watchlists pre-filled with the most commonly known stocks. This feature allows users to quickly access the trade feature without having to already know stock symbols to add. Only valid symbols can be added to a watchlist. Once added, entries can easily be deleted.
* **READ:** On the right side of the app, a "select watchlists" dropdown appears and when a watchlist is selected, the user can view the stock symbols and names for each entry in the list. 
* **CREATE:** A user can create a watchlist by clicking "create watchlist", which reveals an input box. A user can continue to create or choose to cancel, which closes the input box. A user can use a name under 21 characters in length. 
* **UPDATE:** A user can update an existing watchlist name after selecting the watchlist and clicking on "edit". This name must also be less than 21 characters. Watchlists are a collection of symbols that a user can keep for easy access. From the Trade section a user can add any valid symbol to the selected watchlist. The user must first input a symbol to view and then click "add to watchlist", which reveals a dropdown of the user's watchlists. Clicking on an option will add that symbol to the corresponding list. A user can easily remove entries from a watchlist through the "remove" button that appears next to a symbol's name in the list. 
* **DELETE:** A user can delete watchlists by clicking on "delete" next to the edit button, after a watchlist is selected. A modal will appear to confirm deletion. Once deleted, data from a watchlist is irrecoverable. 

## Trading
### A user can easily and intuitively trade stocks with the Trading feature:

A user can either input a symbol manually or click on one from a watchlist. If a user enters a symbol, the user can click on "get stock data" to view chart data and if the stock is optionable, options data as well. If the user enters a symbol that doesn't exist in the stock market an error will show, alerting the user that the symbol is invalid. A user can also preview a symbol with the stock chart, which is intuitive and easy to read. Symbols entered into the chart's search feature will not automatically update the rest of the site. 

The trade feature has validated inputs. In order to trade, a user must enter a symbol, select a portfolio to trade in, and enter desired share amounts and price. If any of these selections are left blank and a user tries to submit a transaction, an error will alert the user. 
* **READ:** If a user wants to trade a stock, the user can view the estimated price of that transaction along with the available buying power for the selected portfolio. 
* **CREATE:** A user can create a trade by clicking "Submit Order", which is clickable when all required fields have valid data. A user can buy or sell, and each transaction type will appropriately update the portfolio in which the transaction took place. A user cannot sell more shares than owned. Short selling is not supported at this time and an error will alert the user.  
* **UPDATE/DELETE:** A user cannot update a transaction once it was submitted. This is by design and simulates the transaction speed of a real market. Transactions simulate Market Orders of the Fill or Kill type. There is no support for limit orders or advanced orders. 