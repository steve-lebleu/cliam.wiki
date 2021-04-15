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