## > Table of contents

- [Use a custom transaction](#custom-transaction)
- [Customize a default theme](#customize-theme)

<h2 id="custom-transaction">> Use a custom transaction</h2>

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

<h2 id="customize-theme">> Customize a default theme</h2>

You can use the provided default templates if you don't have.

### Configure cliamrc.json

In the *.cliamrc.json* file, fill the exhaustive consumer options. Each of these fields is required when you're using default templates.

```json
{
  "consumer": {
    "company": "John Doe Incorporated",
    "domain": "https://www.john-doe.com",
    "location": {
      "street": "Casino street",
      "num": "7",
      "zip": "10001",
      "city": "New-York",
      "country": "USA"
    },
    "phone": "+18666148152",
    "socials": [
      { "name": "github", "url": "https://github.com/john-doe/" }
    ],
    "theme": {
      "logo": "https://www.john-doe.com/img/design/logo.png",
      "primaryColor": "5bd1d7",
      "secondaryColor": "348498",
      "tertiaryColor": "004d61",
      "quaternaryColor": "ff502f"
    }
  }
}
```

See also:
- [Cliamrc](https://github.com/konfer-be/cliam/wiki/Configuration) configuration instructions.
- [Validation files](https://github.com/konfer-be/cliam/tree/main/src/validations) to know more about fields constraints.

### Send with adapted request payload

When you don't provides templates in *cliamrc.json*, and you don't pass any *content*, the system fallback on default templates and try to compile on the fly.

So, the principal requirement is that you must define your *data* porperty according to the transaction that you wish fire. 

By example, if you wish send a welcome email to an user, you must define following data request payload:

```javascript
{
  meta: { ... },
  data: { 
    message: String,
    cta: {
      label: String,
      link: String
    } 
  }
}
```

See [transactions page](https://github.com/konfer-be/cliam/wiki/Transactions) to learn more about payload settings.