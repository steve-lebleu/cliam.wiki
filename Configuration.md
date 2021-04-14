The *.cliamrc.json* is the cornerstone of Cliam. Each implementation start with the definition of this simple and small configuration file, and it's thanks to this way of doing things that it is so easy to work without change the implementation.

## > Table of contents

- [Resume members](#resume-members)
- [Properties details](#properties-details)
  - [sandbox](#sandbox)
  - [consumer](#consumer)
  - [mode](#mode)
- [Web API or SMTP ?](#web-api-or-smtp)
- [Examples](#examples)

<h2 id="resume-members">> Resume members</h2>

| Property      | Type          | Properties | Description  | Default |
| ------------- |:-------------:| ---------- | ------------ | ------- |
| [ sandbox ]   | object        | active: boolean <br> from: object <br> to: object | Enable / disable sandbox mode <br> Sender settings <br> Recipient settings | true \| false <br> / <br> / | false <br> / <br> / |
| consumer      | object        | domain: string <br> [ company: string ] <br> [ addresses: object ] <br> [ email: string ] <br> [ phone: string ] <br> [ location: object ] <br> [ theme: object] <br> [ socials: object[] ]  |  TLD <br> Company name <br> From & Reply-to settings <br> Brand email <br> Phone number <br> Physical address <br> Theme settings <br> Social networks | / <br> / <br> / <br> / <br> / <br> / <br> / <br> / |
| mode          | object        | api: object \| smtp: object | Web API settings \| SMTP settings | / |

<h2 id="properties-details">> Properties details</h2>

### sandbox

The sandbox property enable / disable a sandbox environment, and define the specifc addresses used in this mode. This option is not required, and sandbox is disabled by default.

```json
{
  "sandbox": {
    "active": false,
    "from": {
      "name": "John Doe",
      "email": "john.doe@example.com"
    },
    "to": {
      "name": "George Moe",
      "email": "george.moe@example.com"
    }
  }
}
```

When the sandbox is active, some providers does'nt distribute really the mail, but returns a success or an error message as they would in a real situation.

Some remarks about sandbox mode:

- Mailgun sandbox mode requires that the domain must be sandboxXXX_YOUR_SANDBOX_DOMAIN_ID_XXX.mailgun.org.
- Postmark open test@blackhole.postmarkapp.com as target address for your tests.
- Sendinblue don't expose any sandbox.

### consumer

#### Basics

If you compile yourself your templates, or if your external provider do that for you, the basic *consumer* property can keep very very light as well:

```json
{
  "consumer": {
    "domain": "https://www.john-doe.com",
  }
}
```

#### With default addresses

You can specify *from* and *reply-to* default informations in *addresses* property:

```json
{
  "consumer": {
    "domain": "https://www.john-doe.com",
    "addresses": {
      "from": {
        "name": "John Doe",
        "email": "john.doe@example.com"
      },
      "replyTo": {
        "name": "John Doe",
        "email": "john.doe@example.com"
      }
    }
  }
}
```
This is not a requirement. When you put this information in cliamrc.json, you don't have to do it anymore during your queries, but you can. By example to manage a one shot case.

#### With custom theme informations

However, if you wish to use the templates exposed by Cliam, then these will be compiled on the fly and you must provide some additional information:

```json
{
  "consumer": {
    "domain": "https://www.john-doe.com",
    "company": "John Doe Incorporated",
    "location": {
      "street": "Casino street",
      "num": "7",
      "zip": "10001",
      "city": "New-York",
      "country": "USA"
    },
    "email": "contact@john-doe.com",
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

In this use case, all fields are required. 

Property *socials* should be an array of objects for wich each entry name must be one of following supported social networks:

```typescript
type SocialNetwork = 'github' | 'facebook' | 'twitter' | 'linkedin' | 'youtube' | 'instagram' | 'pinterest'
```

### mode

Mode property is required and can take only one value from *api* or *smtp* as mode of use. 

#### Web API

If you work with a web API provider, you must indicates some informations about that, and your *mode* should look like this:

```json
{
  "mode": {
    "api": {
      "name": "PROVIDER_NAME",
      "credentials": {
        "apiKey": "YOUR_API_KEY",
        "token": "YOUR_PROVIDER_TOKEN"
      },
      "templates" : {
        "user.created": "YOUR_TEMPLATE_ID",
        "user.registered": "YOUR_OTHER_TEMPLATE_ID",
      }
    }
  }
}
```

Property *name* is required and must be one of following supported providers:

```typescript
type Transporter = 'sparkpost' | 'sendgrid' | 'mailgun' | 'mailjet' | 'mandrill' | 'amazon-ses' | 'mailersend' | 'sendinblue' | 'postmark';
```
Property *mode.api.credentials.apiKey* is obviously required. *mode.api.credentials.token* - is required by Mailjet only.

Property *mode.api.templates* is a map between Cliam transactional events and templates references from the provider. She's required if you wish use your provider templates. In this case, the key of a *templates* children property **must be** one of [supported transactions](https://github.com/konfer-be/cliam/wiki/Transactions) (it can be a custom transaction), or *default*. The value **must be** the reference of the template at your supplier.

#### SMTP server

If you work with a SMTP server, your *mode* should look like this:

```json
{
  "mode": {
    "smtp": {
      "host": "mail.john-doe.com",
      "port": 587,
      "secure": false,
      "username": "info@john-doe.com",
      "password": "security is my priority"
    }
  }
}
```

All properties are required.

<h2 id="web-api-or-smtp">> Web API or SMTP ?</h2>

If you have one account, according to web API suppliers recommandations, we suggest that you use the Web API when possible for several reasons:

- SMTP relay creates multiple points of potential failure.
- Web API is faster.
- Web API keys allow significantly lowers the chance of someone using your account to send spam or phish.

That being said, SMTP is an email standard and used universally. Web API was created to connect with provider system more efficiently and might not be a viable option for all users. SMTP relay can also be used to connect with an existing application like a CRM system or a mail client like Outlook.

**So the idea is that if you have an API key from a web API provider, use it and define *mode.api*.** 

With this mode, you can:

- Use online templates stored by your supplier.
- Use your own compiled templates passed as buffers.
- Use Cliam default templates compiled on the fly.

**If you don't have web API access, or because you meet a particular use case, use *mode.smtp*.**

With this mode, you can:

- Use your own compiled templates passed as buffers.
- Use Cliam default templates compiled on the fly.

<h2 id="examples">> Examples</h2>

:point_right: See [use cases examples](https://github.com/konfer-be/cliam/wiki/Use-cases)