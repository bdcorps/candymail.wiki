Candymail supports all SMTP email services. Mailgun is a good one to use. 

#### Set up
- Sign up for a Mailgun account here [here](https://signup.mailgun.com/new/signup)
- From the right side, select `Sending` > `Domain Settings`  > [Add a new SMTP user](https://app.mailgun.com/app/sending/domains). This will be your `user` and `pass`.

#### Add to Candymail config
Initialize Candymail config with Mailgun STMP. 

```
candymail.init(automation.workflows, {
  mail: {
    host: 'smtp.mailgun.org',
    port: 465,
    secure: true,
    auth: {
      user: process.env.MAIL_USER,
      pass: process.env.MAIL_PASSWORD,
    },
    tls: {
      rejectUnauthorized: true,
    },
  },
  hosting: { url: process.env.HOSTING_URL },
  db: { reset: true },
  debug: { trace: true },
})
```