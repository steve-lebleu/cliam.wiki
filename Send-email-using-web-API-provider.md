This section deescribes the email sending using web API provder through concrete examples.

Most common use case is email sending with your API provider. For all examples below, we start with the idea to send a welcome email.

## > Table of contents

- [Using provider template](#send-with-web-api-template)
- [Using your own template](#send-with-web-api-and-your-template)
- [Using cliam template](#send-with-web-api-and-cliam-template)

<h2 id="send-with-web-api-template">> Using provider template</h2>

Configure .cliamrc.js

In *[cliamrc.js](https://github.com/konfer-be/cliam/wiki/Configuration-with-cliamrc.js)*, define your transporter like this:

```json
    {
      "id": "provider-api",
      "provider": "mailgun",
      "auth": {
        "apiKey": "API_KEY"
      },
      "options": {},
      "templates": {
        "default": "default",
        "user.welcome": "welcome",
      }
    },
```

Adapt your input, fire transaction and send email:

```javascript
import { Cliam } from 'cliam';

// Do some stuffs ...

const payload = {
  transporterId: 'provider-api',
  renderEngine: 'provider',
  meta: {...},
  data: {...}
};

Cliam.mail('user.welcome', payload)
  .then(res => {
    console.log('Email has been delivered: ', res);
  })
  .catch(err => {
    console.log('Error while mail sending: ', err)
  });
```

<h2 id="send-with-web-api-and-your-template">> Using your own template</h2>

Configure .cliamrc.js:

In *[cliamrc.js](https://github.com/konfer-be/cliam/wiki/Configuration-with-cliamrc.js)*, define your transporter like this:

```json
    {
      "id": "provider-api",
      "provider": "mailgun",
      "auth": {
        "apiKey": "API_KEY"
      },
    },
```

Adapt your input, fire transaction and send email:

```javascript
import { Cliam } from 'cliam';

// Do some stuffs ...

const payload = {
  transporterId: 'provider-api',
  renderEngine: 'self',
  meta: {...},
  content: [
    { type: 'text/html', value: '<html><p>Your content</p></html>' }
  ]
};
  
Cliam.mail('user.welcome', payload)
  .then(res => {
    console.log('Email has been delivered: ', res);
  })
  .catch(err => {
    console.log('Error while mail sending: ', err)
  });
```

The *content* property accept an object array as value:

- Min 1 object with type text/html.
- Max 2 objects (type text/html and type text/plain).
- Type text/plain is optionnal and will be generated from text/html if not present.

<h2 id="send-with-web-api-and-cliam-template">> Using cliam template</h2>

Configure .cliamrc.js:

In *[cliamrc.js](https://github.com/konfer-be/cliam/wiki/Configuration-with-cliamrc.js)*, define your transporter like this:

```json
    {
      "id": "provider-api",
      "provider": "mailgun",
      "auth": {
        "apiKey": "API_KEY"
      },
    },
```

Adapt your input, fire transaction and send email:

```javascript
import { Cliam } from 'cliam';

// Do some stuffs ...

const payload = {
  transporterId: 'provider-api',
  renderEngine: 'cliam',
  meta: {...},
  data: {
    user: { 
      username: 'John Doe',
      email: 'john.doe@example.com'
    },
    message: 'Hi John ! \n\n Welcome on board !',
    cta: {
      label: 'Go to your profile',
      link: 'https://www.example.com/profile'
    }
  }
};
  
Cliam.mail('user.welcome', payload)
  .then(res => {
    console.log('Email has been delivered: ', res);
  })
  .catch(err => {
    console.log('Error while mail sending: ', err)
  });
```

See [transactions](https://github.com/steve-lebleu/cliam/wiki/Transactions) definitions to know more about available transactions and associated inputs.
