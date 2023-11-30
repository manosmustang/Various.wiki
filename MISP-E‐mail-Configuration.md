**Email configuration in MISP on UBUNTU**

**STEP 1**

Install POSTFIX

```#sudo apt install postfix```

And mailutils

```#sudo apt install mailutils```


**STEP 2**

Configure/Edit the file /etc/postfix/main.cf

```#nano /etc/postfix/main.cf
# See /usr/share/postfix/main.cf.dist for a commented, more complete version
# Set your domain and hostname
myhostname = mailserver.home
mydomain = mailserver.home
myorigin = $mydomain
mydestination = $myhostname, localhost.$mydomain, $mydomain
sender_canonical_maps = hash:/etc/postfix/sender_canonical
# Outlook SMTP server
relayhost = [smtp.server.com]:587
# Enable SASL authentication
smtp_sasl_auth_enable = yes
smtp_sasl_security_options = noanonymous
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_sasl_tls_security_options = noanonymous

# Enable TLS encryption
smtp_use_tls = yes
smtp_tls_security_level = encrypt
smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt

# Network settings
inet_interfaces = all
mynetworks = 127.0.0.0/8
```

**STEP 3**

Create the file /etc/postfix/sasl_passwd file

```#nano /etc/postfix/sasl_passwd```

And add the following line:

```[smtp.office365.com]:587 [user@outlook.com:password](mailto:user@outlook.com:password)```


**STEP 4**

Create the /etc/postfix/sender_canonical file

```#nano /etc/postfix/sender_canonical```

And add the following line:

```root@mailserver.home [user@outlook.com](mailto:user@outlook.com)```


**STEP 5**

Run the below commands:

```
#sudo chmod 600 /etc/postfix/sasl_passwd
#sudo postmap /etc/postfix/sasl_passwd
#sudo postmap /etc/postfix/sender_canonical
```

Restart Postfix

```#sudo systemctl reload postfix```


Test that mail is working with the below command

```echo "Test body of email" | mail -s "Test mail from MISP Server" user@something.com```

**STEP 6**

Edit the file /var/www/MISP/app/Config/email.php

```
<?php
/**
 * This is email configuration file.
 *
 * Use it to configure email transports of Cake.
 *
 * PHP 5
 *
 * CakePHP(tm) : Rapid Development Framework (http://cakephp.org)
 * Copyright 2005-2012, Cake Software Foundation, Inc. (http://cakefoundation.org)
 *
 * Licensed under The MIT License
 * Redistributions of files must retain the above copyright notice.
 *
 * @copyright     Copyright 2005-2012, Cake Software Foundation, Inc. (http://cakefoundation.org)
 * @link          http://cakephp.org CakePHP(tm) Project
 * @package       app.Config
 * @since         CakePHP(tm) v 2.0.0
 * @license       MIT License (http://www.opensource.org/licenses/mit-license.php)
 */
/**
 * In this file you set up your send email details.
 *
 * @package       cake.config
 */
/**
 * Email configuration class.
 * You can specify multiple configurations for production, development and testing.
 *
 * transport => The name of a supported transport; valid options are as follows:
 *        Mail        - Send using PHP mail function
 *        Smtp        - Send using SMTP
 *        Debug        - Do not send the email, just return the result
 *
 * You can add custom transports (or override existing transports) by adding the
 * appropriate file to app/Network/Email.  Transports should be named 'YourTransport.php',
 * where 'Your' is the name of the transport.
 *
 * from =>
 * The origin email. See CakeEmail::from() about the valid values
 *
 */
class EmailConfig {
    public $default = array(
        'transport' => 'Mail',
        'from' => array('user@outlook.com' => 'MISP Server'), // Replace with your from address and name
        'charset' => 'utf-8',
        'headers' => array('Precedence' => 'bulk')
    );

    // SMTP configuration (if needed in the future)
    public $smtp = array(
        'transport' => 'Smtp',
        'from' => array(''user@outlook.com' => 'MISP Server'), // Replace with your from address and name
        'host' => 'localhost',
        'port' => 25,
        'timeout' => 30,
        'username' => 'your_username', // SMTP username if needed
        'password' => 'your_password', // SMTP password if needed
        'client' => null,
        'log' => false,
        'tls' => false
    );

    // Fast email configuration
    public $fast = array(
        'from' => 'user@outlook.com',
        'transport' => 'Smtp',
        'host' => 'localhost',
        'port' => 25,
        'timeout' => 30,
        'username' => 'your_username',
        'password' => 'your_password',
        'client' => null,
        'log' => false
    );
}
```

**STEP 7**

Go to Server Settings and Maintenance, on MISP tab, search with “email” and configure the bellow settings.

**Important**: Change MISP.disable_emailing to false

![image](https://github.com/manosmustang/Various/assets/15198539/e0aa4cdd-2742-4c62-98bb-72c0235fc930)

**STEP 8**

Make sure that worker: email is UP and running (from Server Settings and Maintenance, on Workers tab)

![image](https://github.com/manosmustang/Various/assets/15198539/7b3542eb-dc5d-4056-9693-7b8d3336b434)


**STEP 9**

Make sure that the email is assigned to the server you have configured for SYNC in order for MISP to send the email


![image](https://github.com/manosmustang/Various/assets/15198539/12c7f3a5-ce4f-409e-a444-a57200df2589)

For example in the Organisation Manos_Internal the user has the email manos@something.com


**STEP 10**

In application logs you will see if e-mail has been sent successfully or not
