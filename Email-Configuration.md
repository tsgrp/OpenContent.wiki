OpenContent can send email via the `IEmail` interface, commonly accessed via `RESTEmail`

## Email Configuration
Email properties are defaulted in `core-defaults.properties`.  Projects should override these properties in a `project-placeholders.properties` or `override-placeholders.properties` file appropriately.  See [[OC Configuration Files]] for more information on how these properties files work.  

Email properties available to set are as follows:

```properties
universal.smtpServer=
universal.emailUser=
universal.emailPassword=
universal.emailPort=
universal.emailProtocol=
universal.emailAuth=
universal.emailTLS=
universal.emailTLSRequired=
```

If your SMTP does not require authentication, the only property that you must set is the `smtpServer`.  All other properties are available as needed.

## Configuring for GMail SMTP
If you are attempting to use `smtp.gmail.com` to send emails, the following settings should be used.  Replace the `emailuser` and `emailPassword` appropriately.  You may also want to double check that the port below is correct for your Gmail server as well.

```properties
universal.smtpServer=smtp.gmail.com
universal.emailUser=gmail-address-here
universal.emailPassword=gmail-password-here
universal.emailPort=465
universal.emailProtocol=smtps
universal.emailAuth=true
universal.emailTLS=true
universal.emailTLSRequired=true
```
