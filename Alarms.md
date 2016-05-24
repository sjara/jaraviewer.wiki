# Developer documentation #
## Dependencies ##
* Jaratoolbox - Used for finding and reading in data.
* Alarm_settings.py - Used for getting the animals to check for data for, and the emails for who to alert.
* auth.txt - Contains the user/pass for email sending account

## Changing email messages ##
The body and subject of each email are passed in when sendEmail is called. Simply changing the parameters when they are passed in would allow you to change the body/subject. If you want to always have the emails have the same body/subject, you can set them to a fixed string in the sendEmail function in the Alarm class.

## Adding a new alarm ##
To add a new alarm, you currently have to add your code for the alarm to the ``` alert() ``` function in the Alarm class in alarm.py. In the future, the alert method _should_ be abstracted out, although it is currently not.

## Things to include in the developer's documentation

Below are some examples of what should be included in the developer's documentation. This is **not an exhaustive list**, you should add whatever else you think is relevant:
* How to install the system and set up the sender's email information?
* What files are part of your module and what does each one of them do?
* How could one add a new type of alarm besides the ones already implemented? what file/function to change? Give a brief example.


# User documentation #
## Setting up alarm ##
1. Install jaratoolbox as described in the jaratoolbox README
2. Go to alarm_settings.py and fill in the contact_dict as described below. Currently all animal that you have data for must be in the dictionary, or it will cause a KeyError.
    * Fill in the list_of_animals with the animals that you want an alert when they have no data.
3. Create an Alarm object, passing in all of the types of alerts you want into the constructor. Example:
    ```Python
    # Create an alarm that alerts you when an animal's average performance is below the passed in 
    # threshold. 
    belowAlarm = Alarm(threshold = 0.5, belowThreshold = True)

    # Create an alarm that alerts you when an animal's average performance is above the passed in
    # threshold.
    aboveAlarm = Alarm(threshold = 0.5, aboveThreshold = True)

    # Create an alarm that alerts you when you have no data for any animal in the list_of_animals set
    # in alarm_settings.py
    missingAlarm = Alarm(missingData = True)

    # Create an alarm that does all of the above
    multiAlarm = Alarm(threshold = 0.5, belowThreshold = True, aboveThreshold = True, missingData = True)
    ```

4. After the alarm object is created, call "loadData()" on the alarm, and then call "alert()" to have it search through the data and send out alerts as necessary. Full example below:
    ```Python
    # Create a basic alarm object
    alarm = Alarm(threshold = 0.85, belowThreshold = True, missingData = True)

    # Load the data into the alarm
    alarm.loadData()

    # Have the alarm search for and send out any and all alerts.
    alarm.alert()
    ```

## Examples ##
A working example of the alarms is in alarms.py. To run the example, simply call "alarms.py", like so;
    ```
    $ python alarms.py
    ```

Note: This example requires alarm_settings.py to be properly setup, along with jaratoolbox.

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

The settings file is simply a file that contains certain dictionaries and lists that the code requires. Each needed dictionary/list is described below:

* contact_dict - As the name implies, this is the dictionary full of contact information for the alarm to use. The keys of the dictionary are animal names and the values are a list of researcher's emails to send an alert to when something with that animal is detected.

* list_of_animals - Once again, as the name implies, this is a list of animals to check the data for. If any animal in this list has no data associated with it, the researchers whose emails are associated with that animal (as setup in contact_dict) will be alerted.  