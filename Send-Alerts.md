The application is also a lambda function on AWS which will be triggered to send the Bullish or Bearish indicator's alerts to the users who have subscribed for that. 

> Create lambda function and configure it to be invoked through an SQS message.

> Look for users who have subscribed for this type of alert, and generate SMS or email messages as per user preferences.

> Save sent alerts into the database - record it for the user id.

> The application will also generate another message for auto trade - i.e. for automatically placing the order. Note: this application will not create the order, it would only generate the message.