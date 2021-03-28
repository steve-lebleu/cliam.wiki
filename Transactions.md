# Default transactions

Here's the list of the default transactions supported. 

For each of there transactions, you can fallback on a customisable template if you don't have.

## > Table of contents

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

<h2 id="default">> Default</h2>

This is a particular transaction. He's used as fallback when you fire a non existing transaction, or intentionaly when you fire 'default'.

Note that the default template / payload is used by many other transactions.

### Payload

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

<h2 id="event-subscribe">> event.subscribe</h2>

Should be fired when a user subscribe to an event.

### Payload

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

<h2 id="event-unsubscribe">> event.unsubscribe</h2>

Should be fired when a user unsubscribe from an event.

### Payload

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

<h2 id="event-updated">> event.updated</h2>

Should be fired when an event is updated.

### Payload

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

<h2 id="user-bye">> user.bye</h2>

Can be fired when a user close her account

### Payload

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

<h2 id="user-confirm">> user.confirm</h2>

Should be fired when a user must confirm her subscription.

### Payload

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

<h2 id="user-contact">> user.contact</h2>

Should be fired when a user contact you, or when you contact a user.

### Payload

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

<h2 id="user-invite">> user.invite</h2>

Should be fired when a user invite another user.

### Payload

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

<h2 id="user-progress">> user.progress</h2>

Can be fired at each step of a complexe registration process.

### Payload

```typescript
{
  progress: Number,
  cta: {
    label: String,
    link: String
  }
}
```

<h2 id="user-survey">> user.survey</h2>

Can be fired when you wish ask an opinion about a particular subject.

### Payload

```typescript
{
  sentence: String,
  uri: String
}
```

<h2 id="user-welcome">> user.welcome</h2>

Should be fired when a user has confirmed her subscription

### Payload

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

<h2 id="order-invoice">> order.invoice</h2>

Should be fired when you send an invoice to the customer.

### Payload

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

<h2 id="order-progress">> order.progress</h2>

Should be fired when an order pass a step in your shipping process.

### Payload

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

<h2 id="order-shipped">> order.shipped</h2>

Should be fired when the order has been delivered.

### Payload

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

<h2 id="password-request">> password.request</h2>

Should be fired when a user request a new password (typicaly when he's forgotten her password).

### Payload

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

<h2 id="password-updated">> password.updated</h2>

Should be fired as confirmation when user have modified her password.

### Payload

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