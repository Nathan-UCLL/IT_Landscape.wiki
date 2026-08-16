# Software Parafigma's
## Higher Order Functions
### isPrime

```
var cart=[
  {"name":"Biscuits", "type":"regular", "category":"food", "price": 2.0},
  {"name":"Monitor", "type":"prime", "category":"tech", "price": 119.99},
  {"name":"Mouse", "type":"prime", "category":"tech", "price": 25.50},
  {"name":"dress", "type":"regular", "category":"clothes", "price": 49.90},
]

function isPrime(item){
    return item.type === 'prime'
}

function primeItems(cart){
    return cart.filter(item => isPrime(item))
}

// {
module.exports = {
  primeItems: primeItems,
  isPrime: isPrime
};
// }
```

### isNotPrime

```
const _ = require('underscore'); // needed to have support for the reject function
const isPrime = require('./isPrime.js'); // our previous snippet

function notPrimeItems(cart){
  return _.reject(cart, isPrime)
}

// {
module.exports = {
  notPrimeItems: notPrimeItems
};
// }
```

### Coupon

```
function applyCoupon(cart){
  return cart.map(item => {
    if (item.type === 'tech') {
      return { ...item, price: item.price * 0.8 };
    }
    return item;
  });
}

// {
module.exports = {
  applyCoupon: applyCoupon
};
// }
```

### totalCost

```
function totalCost(cart){
  return cart.reduce((acc, item) => acc + item.price, 0);
}

// {
module.exports = {
  totalCost: totalCost
};
// }
```

## Currying
### Coupon

```
const applyDiscount = discount => price => price - (price * discount / 100);

// {
module.exports = {
  applyCoupon: applyCoupon
};
// }
```

## Recursion
### Tree Building

```
const buildTree = (list, parent) => {
        var node = {}
        list
            .filter(x => x.parent === parent)
            .forEach(x => {
                node[x.id] = buildTree(list, x.id)
            })
        return node
    }
// {
module.exports = {
    buildTree: buildTree
};
// }
```

