
### Ordering

Burger King has a system that allows you to order it using your browser, with click & collect.

#### Getting the right BK

Go to https://www.burgerking.fr/restaurants, then search the BK you want to order to. For example, I took the BK at Porte de Clichy.
Right-click on it then select "Inspect". In the devtools, search for a string that is in the form "K0000" (in my case it's K0129),
in the ``id`` attribute.

#### Getting the catalog

You just need to do this, replacing "K0129" by yours:
```js
const restaurant = await client.restaurant.fetch('K0129');
const catalog = await restaurant.catalog();
```

#### Creating the order

```js
await client.orders.create({
  restaurantId: restaurant.id,
  pickUpType: PickUpType.OnSite,
  items: [
    new OrderItem()
      .fromMenu(catalog.getMenu('598'))
      .addSubItem(catalog.getProduct('622'))
      .addSubItem(catalog.getProduct('54'), {
        noIce: false
      })
      .addSubItem(catalog.getProduct('759'))
      .applyPromotion(catalog.getPromotion('8495979608750604949'), client),
    new OrderItem()
      .addItem(catalog.getProduct('370'))
      .applyPromotion(catalog.getPromotion('7732099292143942485'), client),
    new OrderItem()
      .addItem(catalog.getProduct('495'), {
        pickUpLater: true
      })
      .applyPromotion(catalog.getPromotion('8117264344847445762'), client)
  ],
});
```