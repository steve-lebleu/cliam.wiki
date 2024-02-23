This section describes how to customize your branding and the default templates provided by Cliam.

## > Table of contents

- [Using a custom theme](#customize-theme)
- [Using a custom transaction](#custom-transaction)

<h3 id="customize-theme">Customize the default theme</h3>

You can use the provided default templates if you don't have.

#### 1rst step: configure cliamrc.js

In the *[.cliamrc.js](https://github.com/konfer-be/cliam/wiki/Configuration-with-cliamrc.js)* file, fill in the placeholder property. Each of these fields is required when you're using default templates.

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
- [Cliamrc](https://github.com/steve-lebleu/cliam/wiki/Configuration-with-cliamrc.js) configuration instructions.
- [Validation files](https://github.com/steve-lebleu/cliam/tree/main/src/validations) to know more about fields constraints.

#### 2nd step: adapt your request payload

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

Note that when you don't provides templates in *[cliamrc.js](https://github.com/steve-lebleu/cliam/wiki/Configuration-with-cliamrc.js)*, and you don't pass any *content*, the system fallback on default templates and try to compile on the fly.

#### 3rd step: fire transaction and send email

```javascript
import { Cliam } from 'cliam';

// Do some stuffs ...
  
Cliam.mail('my.event', data)
  .then(res => {
    console.log('Email has been delivered: ', res);
  })
  .catch(err => {
    console.log('Error while mail sending: ', err)
  });
```

<h2 id="custom-transaction">Using a custom transaction</h2>

This option is not available with Cliam default templates, so with the compiler as default.

#### 1rst step: link your template

If you compile yourself your template, skip this step.

Else, in *[cliamrc.js](https://github.com/steve-lebleu/cliam/wiki/Configuration-with-cliamrc.js)*, as option of your transporter, add a template entry for your transaction:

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
  
Cliam.mail('my.custom.event', data)
  .then(res => {
    console.log('Email has been delivered: ', res);
  })
  .catch(err => {
    console.log('Error while mail sending: ', err)
  });
```

See [transactions page](https://github.com/steve-lebleu/cliam/wiki/Transactions) to learn more about payload settings.