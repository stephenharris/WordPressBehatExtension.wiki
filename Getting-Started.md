## Installation

**For the time being this project has not been submitted to packagist.org. You will need to specify the repository**

```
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