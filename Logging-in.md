To log in your account, you can use ether a bearer token (JWT) or an email and a password. I'll recommend using a bearer token as BK will likely send you an OTP code.

## Login with a bearer token (JWT)

```js
client.login('bearer token');
```

## Login with an email and a password

BK added some security to your account! They added OTP codes, which they send you via an email. I'll explain how to login to your account, including the OTP code step.

```js
client.login('email@gmail.com', 'password');
```

The result of the `login()` function is a Promise, which will likely fail if you have to receive an OTP code. Here's the process, in full version:

```js
client.login('email@gmail.com', 'password')
  .then(() => {
    console.log('Logged in, no OTP was required');
  })
  .catch(async () => {
    console.log('OTP required');
    await client.sendOtp(); // Will send a BK email to your email address which will contain a code.
                            // This is this code which you'll need to give for the following function.
    await client.verifyOtp('123456');

    // If the code if valid you're logged in!
  });