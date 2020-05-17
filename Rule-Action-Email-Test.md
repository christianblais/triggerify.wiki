# Rule Action Email Test

The email test integration allow delivery of emails via their platform.

Only intended for testing purposes, once comfortable with the outcome please transition to the [free SendGrid integration](/christianblais/triggerify/wiki/Rule-Action-Email-SendGrid) for increased delivery guaranties.

## Configuration

### List of recipient email addresses

You can add a single recipient by entering his email.

Example:
```
test@example.com
```

Or multiples by separating them with comas.

Example:
```
test1@example.com,test2@example.com,test3@example.com
```

### Email address this email is sent from

You can add a single recipient by entering his email.

Example:
```
my.name@something.com
```

### Title of the email

Example: 
```
New customer account created
```


### Content of the email

Example: 
```
New customer account created for {{ first_name }} {{ last_name }} ({{ email }})
```

[back to rules](/christianblais/triggerify/wiki/Actions)
