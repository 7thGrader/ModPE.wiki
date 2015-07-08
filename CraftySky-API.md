CraftySky API is a massive economy script-pack project.
## How to use it?
Note that most of things are not done right now. So you might feel like to make your own stuffs.

So How? That's easy. just put some codes in the API.JS FILE.(DO NOT MAKE NEW JS FILE)
## Functions Available
There is some of available functions.
### Economy Namespace
In economy namespace. You can use some basic money managing methods.

    Economy.giveMoney(money);

Gives money to player's wallet.

    Economy.takeMoney(money);

Takes money from player's wallet. Checks Minimum Money after 0.2.3a.

    Economy.setMoney(money);

Set the player's Money.

    Economy.getMoney();

Returns Player's money.

### Currency Namespace
If you need multiple currency, use this.

    Currency.addNewCurrency(unit);

Adds new currency with unit.

    Currency.setNewCurrency(id, value);

Sets a defined userspace currency by id.

    Currency.getNewCurrency(id);

returns a defined userspace currency by id.