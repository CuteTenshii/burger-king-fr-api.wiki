With the function `client.createAccount`, you can create an account. You just need to set an email, a password and a birthdate. 

```js
const account = await client.createAccount({
  email: 'myemail@gmail.com',
  password: 'A_VerySecureP@ssword',
  // birthdate can be a string or a Date
  birthdate: new Date(2001, 5, 4),
  birthdate: '04052001',
});
```

Once you've done that, BK will send you an email with an account activation link (see screenshot below). The link contains a token which is tied to the account. At this time, I haven't found a way to get this token via requests, so for now the only way to activate account is to do it manually, or by using a mail library.

![image](https://github.com/JustYuuto/burger-king-fr-api/assets/55290516/b4341123-88be-4930-b5fb-c3488037e8d3)

> [!NOTE]
> The token is the string starting with `eyJhb....`.

To activate the account, you just need to do this:
```js
// The account variable is defined above
await account.activate('eyJhb....');
```