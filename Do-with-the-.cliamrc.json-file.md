# Do with the .cliamrc.json file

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

| Property      | Type          | Properties | Description  | Values | Default |
| ------------- |:-------------:| ---------- | ------------ | ------ | ------- |
| [ sandbox ]   | object        | active: boolean <br> from: object <br> to: object | Enable / disable sandbox mode <br> Sandbox from settings <br> Sandbox to settings | true \| false <br> { name, address } <br> { name, address } | false <br> / <br> / |
| consumer      | object        | domain: string <br> [ company: string ] <br> [ addresses: object ] <br> [ phone: string ] <br> [ location: object ] <br> [ theme: object] <br> [ socials: object[] ]  |  TLD <br> Company name <br> From & Reply-to settings <br> Phone number <br> Physical address <br> Theme settings <br> Social networks | * <br> * <br> { from: { name, email }, to: { name, email } } <br> * <br> { street, num, zip, city, country } <br> { logo, primaryColor, secondaryColor, tertiaryColor, quaternaryColor } <br> [ { name, url } ] | / <br> / <br> / <br> / <br> / <br> / <br> / |
| mode          | object        | api: object \| smtp: object | Web API settings \| SMTP settings | { api } \| { smtp } | / |

<h2 id="properties-details">> Properties details</h2>

### sandbox

The sandbox property enable / disable a sandbox environment, and define the specifc recipients used in this mode.

```json
{
  "sandbox": {
    "active": false,
    "from": {
      "name": "John Doe",
      "address": "john.doe@example.com"
    },
    "to": {
      "name": "George Moe",
      "address": "george.moe@example.com"
    }
  }
}
```

When the sandbox is active, some providers does'nt distribute really the mail, but returns a success or an error message as they would in a real situation.

This option is not required, and sandbox is disabled by default.

! Mailgun sandbox mode require that the domain must be sandboxXXX.mailgun.org.

### consumer

If you compile yourself your templates, or if your external provider do that for you, the *consumer* property can keep very light 

```json
{
  "consumer": {
    "domain": "https://www.john-doe.com"
  }
}
```

However, if you wish to use the templates offered by cliam, then these will be compiled on the fly and you must provide some additional information:

```json
{
  "consumer": {
    "company": "John Doe Incorporated",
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
    },
    "location": {
      "street": "Casino street",
      "num": "7",
      "zip": "10001",
      "city": "New-York",
      "country": "USA"
    },
    "phone": "+18666148152",
    "socials": [
      { "name": "github", "url": "https://github.com/john-doe/" } // github | facebook | twitter | linkedin | youtube | instagram | pinterest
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

### mode

Mode property is required and can take only one value from *api* or *smtp* as mode of use. 

#### Web API

If you work with an exernal provider, you must indicates some informations about that, and your *mode* should look like this:

```json
{
  "mode": {
    "api": {
      "name": "sparkpost", // sparkpost | sendgrid | mailgun | mailjet | mandrill | amazon-ses | mailersend | sendinblue | postmark
      "credentials": {
        "apiKey": "c3441fdb49167f78fd983d0c682b863998238180",
        "token": "" // Required by Mailjet only
      },
      "templates" : {
        "user.created": "123465798123456789",
        "user.registered": "my-first-email",
      }
    }
  }
}
```

An important thing here is the composition of the *templates* property, who's a map between Cliam transactional events and templates references from the provider.

So the key of a *templates* children property must be one of [supported transactions](), or *default*. And the value is the reference of the template at your supplier.

Apart from *mode.api.credentials.token* - required only by Mailjet, all keys are required and must be defined when you use an external web API to send your emails.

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

<h2 id="web-api-or-smtp">> Web API or SMTP ?</h2>

If you have one account, according to web API suppliers recommandations, we suggest that you use the Web API when possible for several reasons:

- SMTP relay creates multiple points of potential failure, meaning that there are more places in the conversation between the sender and the provider that could cause one of those “not okay” messages.
- Web API is faster. The extra back and forth necessary in SMTP relay can cause some (minimal) latency for customers who are outside of country location from provider.
- Web API keys allow you to generate an authentication credential separate from your username password, which significantly lowers the chance of someone using your account to send spam or phish.

That being said, SMTP is an email standard and used universally. Web API was created to connect with provider system more efficiently and might not be a viable option for all users. SMTP relay can also be used to connect with an existing application like a CRM system or a mail client like Outlook.

In all cases, the idea is that if you have an API key from a web API provider, use it and define *mode.api*. With this mode, you can:

- Use online templates stored by your supplier
- Use your own compiled templates passed as buffers
- Use Cliam default templates compiled on the fly

If you don't have web API access, or because you wish use a specific SMTP server to meet a particular use case, use *mode.smtp*. With this mode, you can:

- Use your own compiled templates passed as buffers
- Use Cliam default templates compiled on the fly

If you want to use your web API provider's SMTP relay, you can technically do so but it is not recommended for the reasons given above. Also note that **you cannot** - for the time being - **use the templates hosted by your provider if you use smtp mode**.

<h2 id="examples">> Examples</h2>

:point_right: See [use cases examples]()