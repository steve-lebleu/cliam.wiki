The *.cliamrc.json* is the cornerstone of Cliam. Each implementation start with the definition of this simple and small configuration file, and it's thanks to this way of doing things that it is so easy to work without change the implementation.

## > Table of contents

- [Resume properties](#resume-properties)
- [Properties details](#properties-details)
  - [sandbox](#sandbox)
  - [variables](#variables)
  - [placeholders](#placeholders)
  - [transporters](#transporters)
- [Examples](#examples)

<h2 id="resume-properties">> Resume properties</h2>

| Property      | Type          | Properties | Description  | Default |
| ------------- |:-------------:| ---------- | ------------ | ------- |
| sandbox       | boolean       | / | Enable / disable sandbox mode   | false |
| variables     | object        | domain: string <br> [ addresses: object ] |  TLD <br> From and Reply-to default addresses | / <br> / |
| [ placeholders ]  | object    | [ company: object ] <br> [ theme: object ] | Values who's can be used as placeholders in Cliam default templates | / |
| transporters | object[]       | id: string <br> mode: string <br> [provider]: string <br> auth: object <br> options: object | Unique id of the transporter <br /> Sending mode: api or smtp <br /> Name of the provider if mode api <br /> Credentials as API key or username/pwd <br /> Options according to the mode | / |

<h2 id="properties-details">> Properties details</h2>

### sandbox

The sandbox property enable / disable a sandbox environment, and define the specifc addresses used in this mode. This option is not required, and sandbox is disabled by default.

```json
{
  "sandbox": true|false
}
```

When the sandbox is active, some providers does'nt distribute really the mail, but returns a success or an error message as they would in a real situation.

**Some remarks about sandbox mode:**

- Mailgun sandbox mode requires that the domain must be sandboxXXX_YOUR_SANDBOX_DOMAIN_ID_XXX.mailgun.org.
- Postmark open test@blackhole.postmarkapp.com as target address for your tests, and some other stub addresses if you want to test bouncing.
- Sparkpost open @sparkpostbox.com as target domain for your tests.
- Mailersend doesn't expose any sandbox
- Mandril play with test api keys instead of separated environment
- Actually the only way to test SMTP is to define test credentials directly in cliamrc.json.

### variables

#### Basics

Values needed for some transporters, in some situations.

```json
{
  "variables": {
    "domain": "https://www.john-doe.com",
  }
}
```

#### With default addresses

You can specify *from* and *reply-to* default informations in *addresses* property:

```json
{
  "values": {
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

### placeholders

If you wish to use the templates exposed by Cliam, you'll need to fill the placeholders property.

```json
{
  "placeholders": {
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

### transporters

The transporters property is required and can take all the transporters you want to use in your project, using *api* or *smtp*. 

#### Web API

If you work with a web API provider, your transporter should look like this:

```json
    {
      "id": "unique-id-sendgrid-api",
      "mode": "api",
      "provider": "sendgrid",
      "auth": {
        "apiKey": "API_KEY"
      },
      "options": {
        "templates": {
          "default": "d-321bb40f548e4db8a628b4d6464ebacc",
          "event.subscribe": "d-321bb40f548e4db8a628b4d6464ebacc",
          "event.unsubscribe": "d-321bb40f548e4db8a628b4d6464ebacc",
          "event.updated": "d-321bb40f548e4db8a628b4d6464ebacc",
          "user.bye": "d-321bb40f548e4db8a628b4d6464ebacc",
          "user.confirm": "d-321bb40f548e4db8a628b4d6464ebacc",
          "user.contact": "d-321bb40f548e4db8a628b4d6464ebacc",
          "user.invite": "d-321bb40f548e4db8a628b4d6464ebacc",
          "user.progress": "d-321bb40f548e4db8a628b4d6464ebacc",
          "user.survey": "d-321bb40f548e4db8a628b4d6464ebacc",
          "user.welcome": "d-321bb40f548e4db8a628b4d6464ebacc",
          "order.invoice": "d-321bb40f548e4db8a628b4d6464ebacc",
          "order.progress": "d-321bb40f548e4db8a628b4d6464ebacc",
          "order.shipped": "d-321bb40f548e4db8a628b4d6464ebacc",
          "password.request": "d-321bb40f548e4db8a628b4d6464ebacc",
          "password.updated": "d-321bb40f548e4db8a628b4d6464ebacc"
        }
      }
    },
```

Property *provider* is required and must be one of following supported providers:

```typescript
type Transporter = 'sparkpost' | 'sendgrid' | 'mailgun' | 'mailjet' | 'mandrill' | 'amazon-ses' | 'mailersend' | 'sendinblue' | 'postmark' | 'brevo';
```
Property *auth.apiKey* is obviously required. *auth.apiSecret* - is required by Mailjet only.

Property *options.templates* is a map between Cliam transactional events and templates references from the provider. She's required if you wish use your provider templates. In this case, the key of a *templates* children property **must be** one of [supported transactions](https://github.com/steve-lebleu/cliam/wiki/Transactions) (it can be a custom transaction), or *default*. The value **must be** the reference of the template at your supplier.

#### SMTP server

If you work with a SMTP server, your *mode* should look like this:

```json
{
      "id": "unique-id-hosted-smtp",
      "mode": "smtp",
      "auth": {
        "username": "USERNAME",
        "password": "PASSWORD"
      },
      "options": {
        "host": "mail.host.com",
        "port": 587,
        "secure": true
      }
    }
```

All properties are required.

<h2 id="examples">> Examples</h2>

:point_right: See [use cases examples](https://github.com/steve-lebleu/cliam/wiki/Use-cases)