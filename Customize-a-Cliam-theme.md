# How to use default templates ?

You can use the provided default templates if you don't have.

## > Configure

In the *.cliamrc.json* file, fill the exhaustive consumer options:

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

Don't hesitate to test many colors configurations and switch between one or other depending on the outcome.

## > Send

You must explicitely indicates that you wish use Cliam as compiler. So, in your request payload, add the compiler property with "cliam" value:

```javascript
{
  compiler: 'cliam',
  meta: { ... },
  data: { ... }
}
```

See the transactions page to learn more about the payloads settings according to the different transactions.

