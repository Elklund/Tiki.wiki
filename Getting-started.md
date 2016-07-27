### Download and install Yowsup-cli

At first, you have to install the yowsup Client. You can find instructions [here](https://github.com/tgalal/yowsup)
### Setup the bot

Now you have to copy and create [layer.py](https://raw.githubusercontent.com/Elklund/Tiki/master/layer.py) and [run.py](https://raw.githubusercontent.com/Elklund/Tiki/master/run.py) and place them into the yowsup-folder

**run.py** ``CREDENTIALS = ("phone number", "password")``

Here you can see two spaces. One for your real phone number and one for the password you've got at the registration process from yowsup-cli.

***

**layer.py** ``allowedPersons=['ALLOWEDNUMBER 1','ALLOWEDNUMBER 2'] #Filter the senders numbers ap = set(allowedPersons)``

In layer.py you can filter numbers. So, If your number doesn't stay in the filter section. The bot won't answer you. So write your number in the spaces!!!

_**Congratulations! Now you can use the bot.**_