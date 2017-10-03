![Options](https://github.com/FFMG/myoddweb.classifier/blob/master/media/options/magnets.0.7.png)

Magnets are used to force the engine to classify a message based on certain rules. The message is not evaluated, the message is directly sent to the category.

You can go further and use that magnet to 'train' the engine to always classify a similar message using that magnet.
Check the [Options](/FFMG/myoddweb.classifier/wiki/Options) for more information.

## Magnets

- **From Address**: if the exact 'From' email address is matched then the engine will classify to the given category.
For example, an email from *test@example.com*, would classify to a category if the senders exact email address is *test@example.com*
- **From Host**: if the 'From' host matches, the engine will classify to the given category.
For example, a host name  *@example.com*, would classify to a category if the email address is *test@example.com* or *anything@example.com*

## Category

This is the category the engine will classify the message as soon as it arrives, (it will not be evaluated).
