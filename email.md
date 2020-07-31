# Email account and settings

1. [Introduction & Webmail](#introduction)
2. [Recommended e-mail client](#email_client)
3. [Automated configuration with eM Client](#configure_emclient)
4. [Manual IMAP configuration with any e-mail client](#imap)
5. [Redirection and setting](#redirection)
6. [Other Email Account](#others)

<a name="introduction"></a>
## Introduction

The e-mail service is associtated to our domain name subciption at OVH. The company provides us with some server space to host our e-mails. To acces the e-mail account online from the internet, use got to:

[https://www.ovh.com/fr/mail/](https://www.ovh.com/fr/mail/)

The login information are to be collected from the other team members.

<a name="email_client"></a>
## Recommended e-mail client

It can be a very good practice to have two e-mail clients on your computer. One for your personal mail and another for you professional e-mails. We often have one default client (Thunderbird, MS Outlook or OSX Mail), but then, with one should we choose as a second client? Here we make you a suggestion.

We recommend the following e-mail client for Windows and Mac:

[https://www.emclient.com](https://www.emclient.com)

<a name="configure_emclient"></a>
## Automated configuration with eM Client

1. Download the config file (access required)

https://drive.google.com/file/d/1XloQ1UsnJ56l74lKqZyemoHdreuVwzo2/view?usp=sharing

2. Load the config file

```diff
+ Open eM Client. Then go to `File > Import`
```

<img src="./images/em_client_import.png" alt="alt text" width=250>

```diff
+ Select the importation option "Configuration eM Client (.xml)".
```

<img src="./images/em_client_select_xml.png" alt="alt text" width=250>

```diff
+ Find the config file where you have dowloaded it and finish the installation.
```
<a name="imap"></a>
## Manual IMAP configuration with any e-mail client

:rotating_light::rotating_light::rotating_light::rotating_light::rotating_light:
```diff
- Whatever you do, do not use POP protocol! This protocol will erase messages from the server.
```

Go to your favorite e-mail client software (Thunderbird, Outlook or Mail) or use the above mentioned EM Client. Then, add an e-mail account using the following parameters:

- e-mail address: contact@caradoc-paris-saclay.fr
 
- user name: contact@caradoc-paris-saclay.fr

- Password: contact the team 

- Sending server: 
	- Protocol IMAP
	- SSL activated
	- server address: ssl0.ovh.net

- Receiving server:
	- Protocol SMTP
	- SSL activated
	- server address: ssl0.ovh.net

As a **name** for this account (the one used in the e-mails), use: **CARaDOC**

<a name="redirection"></a>
## Redirections and settings

The redirections are managed from the main OVH customer account website:

[https://www.ovh.com/auth/?action=gotomanager&from=https://www.ovh.com/fr/&ovhSubsidiary=fr](https://www.ovh.com/auth/?action=gotomanager&from=https://www.ovh.com/fr/&ovhSubsidiary=fr)

From their, you add e-mail accounts, change redirection rules and add more space to the e-mail account.

<a name="others"></a>
## Other Email Account

We have a few other gmail accounts:

- caradoc.paris.saclay@gmail.com -> used for online services (firebase / OVH)
- noreply.caradoc@gmail.com -> used for automated email services
- caradoc.saclay@gmail.com -> used for Facebook




