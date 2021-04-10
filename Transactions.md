Here are two ways to work with transactions : [default](#default-transactions) or [custom](#custom-transactions). 

Most part of time, default transactions are suffisant, but if you have a specific need you can define your own transactions. 

Note that the default compiler is not available with custom transactions. In other terms, i you wish define your own transactions, you will compile yourself your templates, or delegate the compilation to your API provider.

## > Table of contents

- [Default transactions](#default-transactions)
  - [default](#default)
  - [event.subscribe](#event.subscribe)
  - [event.unsubscribe](#event.unsubscribe)
  - [event.updated](#event.updated)
  - [user.bye](#user.bye)
  - [user.confirm](#user.confirm)
  - [user.contact](#user.contact)
  - [user.invite](#user.invite)
  - [user.progress](#user.progress)
  - [user.survey](#user.survey)
  - [user.welcome](#user.welcome)
  - [order.invoice](#order.invoice)
  - [order.progress](#order.progress)
  - [order.shipped](#order.shipped)
  - [password.request](#password.request)
  - [password.updated](#password.updated)
- [Custom transactions](#custom-transactions)

<h2 id="default-transactions">> Default transactions</h2>

There transactions working with any mode (api|smtp), and any compiler (provider|self|default).

The example payloads shown here are **strictly required if you want to use the default build**. If you compile your templates yourself or delegate the compilation to your API provider, you are obviously free to adapt these payloads to your needs.

<h3 id="default">default</h3>

He's used as fallback when you fire a non existing transaction, or intentionaly when you fire 'default'.  This is useful if the message you need to send is short and conventional.

#### Payload

```typescript
{
  user: { 
    username: String,
    email: String
  },
  message: String,
  cta: {
    label: String,
    link: String
  }
}
```

<h3 id="event-subscribe">event.subscribe</h3>

Should be fired when a user subscribe to an event.

#### Payload

```typescript
{
  user: { 
    username: String,
    email: String
  },
  message: String,
  cta: {
    label: String,
    link: String
  }
}
```

<h3 id="event-unsubscribe">event.unsubscribe</h3>

Should be fired when a user unsubscribe from an event.

#### Payload

```typescript
{
  user: { 
    username: String,
    email: String
  },
  message: String,
  cta: {
    label: String,
    link: String
  }
}
```

<h3 id="event-updated">event.updated</h3>

Should be fired when an event is updated.

#### Payload

```typescript
{
  user: { 
    username: String,
    email: String
  },
  message: String,
  cta: {
    label: String,
    link: String
  }
}
```

<h3 id="user-bye">user.bye</h3>

Can be fired when a user close her account

#### Payload

```typescript
{
  user: { 
    username: String,
    email: String
  },
  message: String,
  cta: {
    label: String,
    link: String
  }
}
```

<h3 id="user-confirm">user.confirm</h3>

Should be fired when a user must confirm her subscription.

#### Payload

```typescript
{
  user: { 
    username: String,
    email: String
  },
  message: String,
  cta: {
    label: String,
    link: String
  }
}
```

<h3 id="user-contact">user.contact</h3>

Should be fired when a user contact you, or when you contact a user.

#### Payload

```typescript
{
  from: { 
    username: String,
    email: String
  },
  message: String,
  cta: {
    label: String,
    link: String
  }
}
```

<h3 id="user-invite">user.invite</h3>

Should be fired when a user invite another user.

#### Payload

```typescript
{
  from: { 
    username: String,
    email: String,
    picture?: String
  },
  message: String,
  cta: {
    label: String,
    link: String
  }
}
```

<h3 id="user-progress">user.progress</h3>

Can be fired at each step of a complexe registration process.

#### Payload

```typescript
{
  progress: Number,
  cta: {
    label: String,
    link: String
  }
}
```

<h3 id="user-survey">user.survey</h3>

Can be fired when you wish ask an opinion about a particular subject.

#### Payload

```typescript
{
  sentence: String,
  uri: String
}
```

<h3 id="user-welcome">user.welcome</h3>

Should be fired when a user has confirmed her subscription

#### Payload

```typescript
{
  user: { 
    username: String,
    email: String
  },
  message: String,
  cta: {
    label: String,
    link: String
  }
}
```

<h3 id="order-invoice">order.invoice</h3>

Should be fired when you send an invoice to the customer.

#### Payload

```typescript
{
  customer: { 
    name: String,
    street: String,
    zip: String,
    city: String,
    country: String,
    vat_number: String
  },
  order: {
    date: Date,
    reference: String
  },
  invoice: {
    without_vat: Number,
    vat_percentage: Number,
    vat_amount: Number,
    total: Number,
    currency: String
  },
  cta: {
    label: String,
    link: String
  }
}
```

<h3 id="order-progress">order.progress</h3>

Should be fired when an order pass a step in your shipping process.

#### Payload

```typescript
{
  order: {
    date: Date,
    reference: String,
    progress: Number
  },
  cta: {
    label: String,
    link: String
  }
}
```

<h3 id="order-shipped">> order.shipped</h3>

Should be fired when the order has been delivered.

#### Payload

```typescript
{
  customer: { 
    name: String,
    street: String,
    zip: String,
    city: String,
    country: String,
    vat_number: String
  },
  order: {
    date: Date,
    reference: String
  },
  cta?: {
    label: String,
    link: String
  }
}
```

<h3 id="password-request">password.request</h3>

Should be fired when a user request a new password (typicaly when he's forgotten her password).

#### Payload

```typescript
{
  user: { 
    username: String,
    email: String
  },
  message: String,
  cta: {
    label: String,
    link: String
  }
}
```

<h3 id="password-updated">password.updated</h3>

Should be fired as confirmation when user have modified her password.

#### Payload

```typescript
{
  user: { 
    username: String,
    email: String
  },
  message: String,
  cta: {
    label: String,
    link: String
  }
}
```

<h2 id="custom-transactions">> Custom transactions</h2>

**The default compiler is not available with custom transactions. You will compile yourself your templates, or delegate the compilation to your API provider.**

### 1rst step: link your template

If you compile yourself your template, skip this step.

Else, in *cliamrc.json*, add a template entry for your transaction:

```json
{
  "mode": {
    "api": {
      "templates": {
        "my.custom.transaction": "template-id"
      }
    }
  }
}
```

### 2nd step: subscribe

```javascript
import { Cliam } from 'cliam';

// Subscribe to your custom event ...

Cliam.subscribe('my.custom.event');
```

### 3rd step: fire transaction and send email

```javascript
import { Cliam } from 'cliam';

// Do some stuffs ...
  
Cliam.emit('my.custom.event', data)
  .then(res => {
    console.log('Email has been delivered: ', res);
  })
  .catch(err => {
    console.log('Error while mail sending: ', err)
  });
```