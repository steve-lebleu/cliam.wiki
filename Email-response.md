This section describe the email response format.

## > Table of contents

- [Error](#error)
  - [Bootstrapping discarded](#bootstrapping-discarded)
  - [Process error](#process-error)
- [Success](#success)

<h2 id="error">> Error</h2>

<h3 id="bootstrapping-discarded">Bootstrapping discarded</h3>

If your *.cliamrc.js* contains some errors, the process is exited with code 0 and explicit error message:

```shell
> Error in .cliamrc.js: "consumer.name" is not allowed
```

<h3 id="process-error">Process error</h3>

Returned error have always the same format, regardless used mode or provider:

```javascript
{
  statusCode: Number,
  statusText: String,
  errors: String[]
}
```

#### As validation error

```javascript
{
  statusCode: 400,
  statusText: 'Validation error',
  errors: [ '"meta.to[0].email" must be a valid email' ]
}
```

#### As sending error

```javascript
{
  statusCode: 403,
  statusText: 'Forbidden.',
  errors: [ '' ]
}
```

<h2 id="success">> Success</h2>

Returned success response have always the same format, regardless used mode or provider:

```javascript
{
  mode: 'api',
  provider: 'sendgrid',
  server: 'apache',
  uri: 'https://www.provider.com/send/email',
  timestamp: 213456854,
  headers: {},
  messageId: '<2e89cb3a-9b82-6dc3-9b08-485050d3a2ac@example.com>',
  body: { from: 'george.moe@example.com', to: [ 'john.doe@example.com' ] },
  statusCode: 202,
  statusMessage: '250 2.0.0 Ok: queued as 4F6wl33N22zlh8T2',
}
```
ℹ️ Regarding the provider, some properties can be null.