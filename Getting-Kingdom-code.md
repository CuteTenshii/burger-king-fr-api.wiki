The "kingdom code" that I'm talking about is the code used when you order Burger King at an order terminal.

First you need to fetch kingdom data:

```js
new BKClient({
  fetchAtStartup: ['KINGDOM']
});
```

Then, in your code, you just need to use `client.kingdom.code`.