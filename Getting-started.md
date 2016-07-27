### Download and install Yowsup-cli
At first you have to install the yowsup Client. You can find instructions [here](https://github.com/tgalal/yowsup)

### Setup the bot
Now you have to copy [layer.py](https://raw.githubusercontent.com/Elklund/Tiki/master/layer.py) and [run.py](https://raw.githubusercontent.com/Elklund/Tiki/master/run.py) and place them into the yowsup-folder

**run.py**
`CREDENTIALS = ("phone number", "password")`

Here you can see two spaces. One for your real phone numer and one for the password you've got at the registrationprocess from yowsup-cli.

**layer.py**
``allowedPersons=['ALLOWEDNUMBER 1','ALLOWEDNUMBER 2'] #Filter the senders numbers
ap = set(allowedPersons)``

In layer.py you can filter numbers. If your number doesn't stays in the filter section. The bot won't answer you. So write you number in the spaces.