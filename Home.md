## WordPress Behat Extension

[Behat](http://docs.behat.org/en/v3.0/) is an open source Behavior Driven Development framework for PHP. This extension aims to provide a library of "steps" to navigate, manipulate and observe WordPress.

For instance, the following step will log-in you:

    Given I am logged in as "admin" with password "password"

and this step will create posts:

     And there are posts
         | post_title      | post_content              | post_status | post_author |
         | Just my article | The content of my article | publish     | 1           |
         | My draft        | This is just a draft      | draft       | 1           |

and this will check that admin@example.com has just been sent an e-mail containing the specified text

     Then the latest email to admin@example.com should contain "Someone has requested a password reset for the following account"

