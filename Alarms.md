# User documentation #
## Installing alarm ##
1. Install jaratoolbox as described in the jaratoolbox README
2. Clone this repository and CD into the alarm directory
```
git clone https://github.com/sjara/jaraviewer.git
cd jaraviewer/alarm
```
3. Move alarm_conf_EXAMPLE.py to alarm_conf.py, auth_EXAMPLE.txt to auth.txt, and user_alarms_EXAMPLE.py to user_alarms.py
```
mv alarm_conf_EXAMPLE.py alarm_conf.py
mv auth_EXAMPLE.txt auth.txt
mv user_alarms_EXAMPLE.py user_alarms.py
```
4. Go to alarm_conf.py and fill in the location to auth.txt, as well as the filename of the logging file
5. Test to see if alarm is working by opening up user_alarms.py, uncommenting the examples, and running user_alarms.py. If everything went correctly, you should see at the very least an alert that there is no data for "thisAnimalDoesn'tExist" (you could potentially see more than that, depending on the data you're working with).

```
jaraviewer/alarm$ python user_alarms.py 
...
To: missingDataAlert@uoregon.edu
From: username@uoregon.edu
Subject: Alert: Missing data
Body: Missing data for thisAnimalDoesn'tExist.
...
```

## Creating an Alarm ##
1. Create an Alarm object, passing in the relevant subjects, the "subscribers" (or those to email) of the alarm, whether to log the alarm, and the types of alerts you want into the constructor. Example:
    
    ```Python
    # Create an alarm that alerts foo@uoregon.edu when adap021's
    #  average performance is below the passed in threshold of 0.5. 
    belowAlarm = Alarm(threshold = 0.5, belowThreshold = True, subjects = ["adap021"], subscribers = ["foo@uoregon.edu"])

    # Create an alarm that alerts bar@uoregon.edu and baz@uoregon.edu when adap021 or adap022's average 
    # performance is above the passed in threshold of 0.5.
    aboveAlarm = Alarm(threshold = 0.5, aboveThreshold = True, subjects = ["adap021", "adap022"], subscribers = ["bar@uoregon.edu", "baz@uoregon.edu"])

    # Create an alarm with logging that alerts foo@uoregon.edu when you have no data for adap033
    missingAlarm = Alarm(missingData = True, subjects = ["adap033"], log = True, subscribers = ["foo@uoregon.edu"])

    # Create an alarm that does all of the above
    multiAlarm = Alarm(threshold = 0.5, belowThreshold = True, aboveThreshold = True, missingData = True, subjects = ["adap021, adap022, adap033"], subscribers = ["foo@uroegon.edu", "bar@uoregon.edu", "baz@uoregon.edu"])
    ```

2. After the alarm object is created, call "alert()" to have it search through the data and send out alerts as necessary. Full example below:

    ```Python
    # Create a basic alarm object
    alarm = Alarm(threshold = 0.85, aboveThreshold = True, missingData = True, subjects = ["adap021"], subscribers = ["me@uoregon.edu"])

    # Have the alarm search for and send out any and all alerts.
    alarm.alert()
    ```

## Examples ##
Working examples of the alarms are in user_alarms.py. To run the examples, uncomment them, and simply call "alarms.py", like so;
    ```
    $ python user_alarms.py
    ```

Note: This example requires alarm_conf.py to be properly setup, along with jaratoolbox.

## Securing password file ##
To send an email for the alerts, the alarm needs both a username and a password to send the email from. This leads to an issue with how to secure the file containing the password, as the both password and email need to be in plaintext for the email sending methods to work. I've created a list of options below, detailing a list of pros and cons for each:

* No security:
    * Pros - Easiest method to implement and use
    * Cons - No security of the password, allowing anyone who has access to the server to gain access to the email account. 

* Hashing:
    * Pros - Most secure way to store a password
    * Cons - No way to retrieve the password after it's been hashed

* Encryption:
     * Pros - Second most secure way to store the password
     * Cons - Because we would eventually need a decrypted version of the password, we would be forced to have the encrypt/decrypt keys somewhere, and since this is running on the server, there's really no other secure place to put the keys. This means that an attacker would simply have to jump through one extra hoop to decrypt the password, making encrypting it rather pointless in the end.

* Permissions:
    * Pros - Still fairly trivial to implement and assuming nobody else has admin access on the server (and that there's no privilege escalation attack that the server is vulnerable to), is still fairly secure.
    * Cons - The password would still be in plaintext in the file itself, and the alarm script would have to run as admin.

In the end, the decision was reached to simply protect the file by making it accessible by the admin only. 

## Settings file ##

All flags in the settings file are documented below:
* PATH_TO_AUTH - The full path to auth.txt
* LOG_FILENAME - The full path (including the filename) to the logging file

## Logging ##
If you want logging on for a certain alarm, pass in ```log = True``` to a given alarm constructor (make sure LOG_FILENAME in alarm_conf.py is setup properly). Logging writes information to a file as the program executes -- things such as debug messages, errors, and general information notices.    

# Developer documentation #
## Dependencies ##
* Jaratoolbox - Used for finding and reading in data.
* Alarm_settings.py - Used for getting the animals to check for data for, and the emails for who to alert.
* auth.txt - Contains the user/pass for email sending account

## Module contents ##
Below each module relevant to the Alarm class is listed out, along with a description of what it does;

* _alarm.py_ - Contains the Alarm class
* _user_alarms.py_ - Contains and runs the user defined alarms
* _auth.txt_ - Contains the username/password for the email account that the sendEmail method in the Alarm class uses
* _alarm_conf.py_ - Contains the path to auth.txt and the path to a logging file (if logging is enabled)

## Changing email messages ##
The body and subject of each email are passed in when sendEmail is called. Simply changing the parameters when they are passed in would allow you to change the body/subject. If you want to always have the emails have the same body/subject, you can set them to a fixed string in the sendEmail function in the Alarm class.

## Adding a new alarm ##
To add a new alarm, a new boolean flag for the new alarm (that is by default set to False), the method to do the calculation, and then add the method call the the ```alert()``` method. Below is an example of adding a new alarm that sends an email when the average performance equals exactly 0.71:

    <alarm.py>   
    ...
    def __init__(..., exactlyPoint71 = False, ...):
        ...
        self.exactlyPoint71 = exactlyPoint71
        ...
    ...
    def exactlyPoint71Alarm(self, data):
        if(self.calculateAverage(data) == 0.71):
            message = "Average performance is exactly 0.71"
            sendToAllSubscribers(message, "Alert: Average performance is exactly 0.71.")
    ...
    def alert(self):
        ...
        for path, data in self.behavData:
            ...
            if(self.subjectName in self.subjects):
                ...
                self.exactlyPoint71Alarm(data)
    ...

After the alarm is implemented in the alarm class, the only thing left to do is create a new alarm that uses it, as shown below.  

    <alarms.py>
    ...
    exactAlarm = Alarm(exactlyPoint71 = True, subjects = ["animal1", "animal2"], subscribers = ["me@uoregon.edu"])
    ...

## Extension ideas ##
Below is a (non-comprehensive) list of ideas for extending the functionality of alarms:
* Sending only one email per alarm, rather than one email per alert detected. This idea was scrapped due to time constraints, but is seemingly trivial to implement. It would simply require keeping a list of alerts generated and then sending them all out in one email once execution has finished. 

## Things to include in the developer's documentation

Below are some examples of what should be included in the developer's documentation. This is **not an exhaustive list**, you should add whatever else you think is relevant:
* How to install the system and set up the sender's email information?

