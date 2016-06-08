## Installation

### Install the extension via Composer

**For the time being this project has not been submitted to packagist.org. You will need to specify the repository**

```json
{
  ...
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/stephenharris/WordPressBehatExtension.git"
    }
  ],
  "require-dev": {
    "behat/behat": "~3.0",
    "behat/mink": "~1.4",
    "behat/mink-extension": "~2.0",
    "behat/mink-goutte-driver": "~1.1",
    "behat/mink-selenium2-driver": "*",
    "stephenharris/wordpress-behat-extension": "dev-develop"
  },
  ...
}
```

Additionally, this project is still in it's alpha false, and so until it reaches 1\.0\.0 there will likely be breaking changes. You may wish to specify a version number rather than the develop branch.

### Configuration

You will need to add this extension to your Behat configuration file (`behat.yml`). In addition you'll need to specify any contexts you wish to use (remember, you can create your own contexts which extend the ones provided instead of just using those contexts directly - below `FeatureContext` extends `WordPressContext`, while `WordPressMailContext` is used directly).

```yml
# behat.yml
default:
  suites:
    default:
      contexts:
        - FeatureContext # extends \StephenHarris\WordPressBehatExtension\Context\WordPressContext
        - \StephenHarris\WordPressBehatExtension\Context\WordPressMailContext

  extensions:
        StephenHarris\WordPressBehatExtension:
          path: '/tmp/wordpress' # Absolute path to your WordPress install. You can use %paths.base%
          connection: # Database credentials of your WordPress install.
            db: 'wordpress' 
            username: 'root'
            password: ''
          mail: # Absolute path to directory used for storing emails sent for testing.
            directory: '/tmp/mail'
        Behat\MinkExtension:
            base_url: http://localhost:8000
            files_path: '%paths.base%/features/files/'
            goutte:
              guzzle_parameters:
                             curl.options:
                                CURLOPT_SSL_VERIFYPEER: false
                                CURLOPT_CERTINFO: false
                                CURLOPT_TIMEOUT: 120
                             ssl.certificate_authority: false
            selenium2: ~
```

