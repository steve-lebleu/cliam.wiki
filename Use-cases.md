## > Table of contents

- [Send with web API provider](#send-with-web-api)
  - [Using provider template](#send-with-web-api-template)
  - [Using your own template](#send-with-web-api-and-your-template)
  - [Using cliam template](#send-with-web-api-and-cliam-template)
- [Send with SMTP](#send-with-smtp)
  - [Using your own template](#send-with-smtp-and-your-template)
  - [Using cliam template](#send-with-smtp-and-cliam-template)
- [Customization](#customization)
  - [Using a custom transaction](#custom-transaction)
  - [Using a custom theme](#customize-theme)

<h2 id="send-with-web-api">> Send with web API provider</h2>

Most common use case is email sending with your API provider. For all examples below, we start with the idea to send a welcome email to an user.

<h3 id="send-with-web-api-template">Using provider template</h3>

#### 1rst step: configure .cliamrc.json

In *[cliamrc.json](https://github.com/konfer-be/cliam/wiki/Configuration)*, define *mode* property with *api*:

```json
    {
      "id": "provider-api",
      "mode": "api",
      "provider": "mailgun",
      "auth": {
        "apiKey": "API_KEY"
      },
      "options": {
        "templates": {
          "default": "welcome",
          "event.subscribe": "welcome",
          "event.unsubscribe": "welcome",
          "event.updated": "welcome",
          "user.bye": "welcome",
          "user.confirm": "welcome",
          "user.contact": "welcome",
          "user.invite": "welcome",
          "user.progress": "welcome",
          "user.survey": "welcome",
          "user.welcome": "welcome",
          "order.invoice": "welcome",
          "order.progress": "welcome",
          "order.shipped": "welcome",
          "password.request": "welcome",
          "password.updated": "welcome"
        }
      }
    },
```

#### 2nd step: adapt your input, fire transaction and send email

```javascript
import { Cliam } from 'cliam';

// Do some stuffs ...

const payload = {
  transporter: 'provider-api',
  meta: {...},
  data: {...}
};

Cliam.emit('user.welcome', payload)
  .then(res => {
    console.log('Email has been delivered: ', res);
  })
  .catch(err => {
    console.log('Error while mail sending: ', err)
  });
```

<h3 id="send-with-web-api-and-your-template">Using your own template</h3>

#### 1rst step: configure .cliamrc.json

In *[cliamrc.json](https://github.com/konfer-be/cliam/wiki/Configuration)*, define *mode* property with *api*:

```json
    {
      "id": "provider-api",
      "mode": "api",
      "provider": "mailgun",
      "auth": {
        "apiKey": "API_KEY"
      },
    },
```

#### 2nd step: adapt your input, fire transaction and send email

The only thing that you must do, is to fill the *content* property instead of *data* in your payload. 

```javascript
import { Cliam } from 'cliam';

// Do some stuffs ...

const payload = {
  transporter: 'provider-api',
  meta: {...},
  content: [
    { type: 'text/html', value: '' }
  ]
};
  
Cliam.emit('user.welcome', payload)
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

<h3 id="send-with-web-api-and-cliam-template">Using cliam template</h3>

#### 1rst step: configure .cliamrc.json

In *[cliamrc.json](https://github.com/konfer-be/cliam/wiki/Configuration)*, define *mode* property with *api*:

```json
    {
      "id": "provider-api",
      "mode": "api",
      "provider": "mailgun",
      "auth": {
        "apiKey": "API_KEY"
      },
    },
```

#### 2nd step: adapt your input, fire transaction and send email

Set the *compiler* property to 'default' in your payload, and assign values with the structure that goes well in *data* property:

```javascript
import { Cliam } from 'cliam';

// Do some stuffs ...

const payload = {
  compiler: 'default',
  transporters: 'provider-api',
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
  
Cliam.emit('user.welcome', payload)
  .then(res => {
    console.log('Email has been delivered: ', res);
  })
  .catch(err => {
    console.log('Error while mail sending: ', err)
  });
```

See [transactions](https://github.com/konfer-be/cliam/wiki/Transactions) definitions to know more about available transactions and associated inputs.

<h2 id="send-with-smtp">> Send with SMTP</h2>

Other common way to send email is to use directly a SMTP server.

<h3 id="send-with-smtp-and-your-template">Using your own template</h3>

#### 1rst step: configure .cliamrc.json

In *[cliamrc.json](https://github.com/konfer-be/cliam/wiki/Configuration)*, define *mode* property with *smtp*:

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
  
Cliam.emit('user.welcome', payload)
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

<h3 id="send-with-smtp-and-cliam-template">Using cliam template</h3>

#### 1rst step: configure .cliamrc.json

In *[cliamrc.json](https://github.com/konfer-be/cliam/wiki/Configuration)*, define *mode* property with *smtp*:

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
  
Cliam.emit('user.welcome', payload)
  .then(res => {
    console.log('Email has been delivered: ', res);
  })
  .catch(err => {
    console.log('Error while mail sending: ', err)
  });
```

See [transactions](https://github.com/steve-lebleu/cliam/wiki/Transactions) definitions to know more about available transactions and associated inputs.

<h2 id="customization">> Customization</h2>

<h3 id="custom-transaction">Using a custom transaction</h3>

This option is not available with Cliam default templates, so with the compiler as default.

#### 1rst step: link your template

If you compile yourself your template, skip this step.

Else, in *[cliamrc.json](https://github.com/steve-lebleu/cliam/wiki/Configuration)*, as option of your transporter, add a template entry for your transaction:

```json
{
  "options": {
      "templates": {
        "my.custom.transaction": "template-id"
      }
    }
}
```

#### 2nd step: fire transaction and send email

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

<h3 id="customize-theme">Customize a default theme</h3>

You can use the provided default templates if you don't have.

#### 1rst step: configure cliamrc.json

In the *[.cliamrc.json](https://github.com/konfer-be/cliam/wiki/Configuration)* file, fill the exhaustive consumer options. Each of these fields is required when you're using default templates.

```json
  "placeholders": {
    "company": {
      "name": "My Company",
      "url": "https://www.my-website.com",
      "location": {
        "street": "Baker street",
        "num": "221B",
        "zip": "NW1 6XE",
        "city": "Marylebone",
        "country": "United Kingdom"
      },
      "email": "contact@john-doe.com",
      "phone": "+44 20 7224 3688",
      "socials": [
        {
          "name": "github",
          "url": "https://github.com/steve-lebleu/cliam"
        }
      ]
    },
    "theme": {
      "logo": "https://cdn.konfer.be/images/cliam/assets/logo-cliam.png",
      "primaryColor": "5bd1d7",
      "secondaryColor": "348498",
      "tertiaryColor": "004d61",
      "quaternaryColor": "ff502f"
    }
  },
```

See also:
- [Cliamrc](https://github.com/konfer-be/cliam/wiki/Configuration) configuration instructions.
- [Validation files](https://github.com/konfer-be/cliam/tree/main/src/validations) to know more about fields constraints.

#### 2nd step: adapt your request payload

So, the principal requirements are that you must define *compiler* and *data* properties according to the transaction that you wish fire. 

By example, if you wish send a welcome email to an user, you must define following data request payload:

```javascript
{
  compiler: 'default',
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

Note that when you don't provides templates in *[cliamrc.json](https://github.com/konfer-be/cliam/wiki/Configuration)*, and you don't pass any *content*, the system fallback on default templates and try to compile on the fly.

#### 3rd step: fire transaction and send email

```javascript
import { Cliam } from 'cliam';

// Do some stuffs ...
  
Cliam.emit('my.event', data)
  .then(res => {
    console.log('Email has been delivered: ', res);
  })
  .catch(err => {
    console.log('Error while mail sending: ', err)
  });
```

See [transactions page](https://github.com/konfer-be/cliam/wiki/Transactions) to learn more about payload settings.