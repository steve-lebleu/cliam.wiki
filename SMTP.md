This section describes how to send emails using SMTP relay through concrete examples.

## > Table of contents

- [Using your own template](#send-with-smtp-and-your-template)
- [Using cliam template](#send-with-smtp-and-cliam-template)

<h2 id="send-with-smtp-and-your-template">Using your own template</h2>

#### 1rst step: configure .cliamrc.js

In *[cliamrc.js](https://github.com/steve-lebleu/cliam/wiki/Configuration-with-cliamrc.js)*, define *mode* property with *smtp*:

```json
{
      "id": "hosting-smtp",
      "mode": "smtp",
      "auth": {
        "username": "USERNAME",
        "password": "¨PASSWORD"
      },
      "options": {
        "host": "mail.host.com",
        "port": 587,
        "secure": true
      }
    }
}
```

#### 2nd step: adapt your input, fire transaction and send email

The only thing that you must do, is to fill the *content* property instead of *data* in your payload. 

```javascript
import { Cliam } from 'cliam';

// Do some stuffs ...

const payload = {
  transporter: 'hosting-smtp',
  meta: {...},
  content: [
    { type: 'text/html', value: '' }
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

<h2 id="send-with-smtp-and-cliam-template">Using cliam template</h2>

#### 1rst step: configure .cliamrc.js

In *[cliamrc.js](https://github.com/steve-lebleu/cliam/wiki/Configuration-with-cliamrc.js)*, define *mode* property with *smtp*:

```json
{
      "id": "hosting-smtp",
      "mode": "smtp",
      "auth": {
        "username": "USERNAME",
        "password": "¨PASSWORD"
      },
      "options": {
        "host": "mail.host.com",
        "port": 587,
        "secure": true
      }
    }
}
```

#### 2nd step: adapt your input, fire transaction and send email

Set the *compiler* property to 'default' in your payload, and assign values with the structure that goes well in *data* property:

```javascript
import { Cliam } from 'cliam';

// Do some stuffs ...

const payload = {
  compiler: 'default',
  transporter: 'hosting-smtp',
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
