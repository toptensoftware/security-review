# It's Time to Review your Online Security

With all the cybercrime data breaches in Australia at the moment you should do a review of your online security.

I'm not a security expert, but I've done some research on current best practice recommendations and tried to
collect it all together in this documemnt.

This guide was written for friends and family as a brief introduction to explain the risk, explain some concepts, 
describe a list of things to check and a list of warning signs you should act on.  It is by no means comprehensive 
but if you cover all or even most of this you will be much safer than doing nothing.

This guide is scary, boring and tedious - but it's all important.  It's also pretty daunting especially if 
you're not technically minded. If any of this is beyond your understanding or you're not sure about something 
reach out to someone you trust.

The point of this is not to scare you into action. Rather, it's to make you aware of what crimials are capable of
and how determined they are.  Once you understand that, it's easier to see why protecting yourself is so important.



## The Risk Posed by Data Breaches

A common reaction to a data breach is: *"They didn't get passwords or
credit card details, so what's the problem?"*

The problem is that personal information is valuable in its own right.
Names, dates of birth, addresses, phone numbers, email addresses and
customer details can help criminals identify you, impersonate you,
target your accounts or build a more complete picture of your life.

Criminals may combine it with information from other breaches, public 
records, social media and other sources. Over time, they hope to build 
a profile that includes enough information to convince an organisation 
that they are you or make it easier to access existing accounts, 
especially when the stolen information is combined with other weaknesses.

Examples include:

-   Open an account or obtain a service in your name.
-   Apply for credit or make fraudulent applications.
-   Take control of an existing account.
-   Change contact or recovery details.
-   Obtain a replacement SIM or transfer your phone number.
-   Answer security questions or convince a service provider to reset an account.
-   Read private correspondence, monitor services you use and attempt password 
    resets for other accounts.
-   Persuade a telco to transfer your number to a SIM they control, they may receive 
    calls and SMS codes intended for you.
-   Steal a session token from a compromised device or browser. This can let
    them use an account without knowing its password or entering a 2FA
    code.

These attacks do not all result directly from a data breach. But exposed
personal information can help an attacker carry them out, and a breach
may be one part of a larger chain of events.



## Two Factor Authentication

One of the main ways to protect yourself is with good two-factor authentication also known as 2FA, multi-factor 
authentication or MFA. This is where you login to an account and you have to perform an additional step (the 
"second factor") to prove who you are. 

Often two factor authentication is done by receiving a code via text message or email that you enter to finish 
the login. The problem is that neither text messages nor email are particularly secure 2FA methods. 

You should be using an Passkeys or an authenticator app for all 2FA authentication.

### Passkeys

Passkeys are the the most secure authentication method that doesn't involve hardware keys. 

* They use strong encryption algorithms
* They are tied to the domain of the account - so phishing attempts don't work
* They require a password manager (see below) to store the Passkeys 

If a site supports Passkeys then use them and disable weaker authentication methods.


### Authenticator App

An authenticator app generates codes that can be used for 2FA.  They provide good authentication
security but not as good as Passkeys.

Authenticator apps are typically installed on your phone.

I recommend 1Password or Google Authenticator.


## Password Manager

A password manager is an essential tool for managing your online security.  It can:

* store your passwords in a strongly encrypted store
* generate new strong random passwords
* store passkeys
* automatically fill out login forms

Not only does a password manager safely store your passwords, it won’t automatically fill in your 
passwords if you’re on the wrong site (eg: a scam site) so you're more protected from phishing scams.

I recommend 1Password. I do not recommend LastPass or any app that’s free.  I do not recommend the password 
management in your browser or operating system (although these are secure, they're less convenvient as they 
often don't work across devices or platforms).  Its worth paying for the security and the ability to use it everywhere.

You need a password manager because:

* using the same password everywhere is not safe
* using variations on a password across multiple sites it not safe
* having a little black book of passwords is not safe
* having an email or text file with passwords is not safe
* manually typing strong random passwords is tedious
* manually typing passwords risks falling for a phishing attack
  
A password manager will come with a browser extension that you install on your desktop PC and a phone 
app you install on your phone.  Combined, this lets you use it anywhere you need to authenticate yourself.


## Check List

Here's a list of things you should check/update right now:

1. Check that your mobile phone provider account (Telstra, Optus, Aldi, Amaysim etc…) has any and all two-factor 
   authentication enabled. This is the only place where text messages for 2FA is acceptable.

2. Check all your important accounts (bank accounts, myGov, Services NSW etc…) have 2FA enabled using an authenticator
   app or Passkeys - not text message or email. If these accounts are currently configured with text message or email 
   for 2FA then disable those options after setting up an authenticator or Passkey.  For banks, the authenticator app 
   is often the bank app itself.

3. Make sure your email has 2FA enabled for web login. 

4. If you use a desktop or mobile phone email program (eg Office Outlook, Thunderbird, mobile phone email app etc) 
   enable OAuth2 authentication where possible.  Where not possible, use app specific passwords, but be aware these 
   are less secure so make sure the devices using those passwords are physically secure and protected by secure login.

5. For sites that support it, generate and save recovery codes. If you lose your authenticator app or device this is 
   your way back in. I recommend storing these in your password manager as an encrypted note. Alternatively they can 
   be stored on printed paper or an encrypted USB drive that’s physically secured. They should not be stored in an 
   email or plain text file on your computer.

6. Make sure your phone is secure - strong pin, facial recognition and other biometrics are all helpful.  Turn off lock 
   screen notification previews for sensitive data (you should have to unlock your phone to read anything sensitive - 
   especially 2FA codes).  Enable theft protection and remote wipe features.  Make sure your phone auto-locks itself 
   on a short timeout. Install all latest updates.

7. Reduce the daily limits on your bank accounts to the minimum.  Not only does this reduce what someone can steal 
   it also improves your chances of the bank compensating any loss.  (Note that if you reduce limits to zero you may 
   not be able to restore them without a call to the bank.  eg: with CommBank if you set all your daily limits to 
   zero you can’t lift them again without calling the bank - this is a good safety net if you suspect a breach since 
   crimials can’t increase it again)

8. Turn on transaction notifications on all bank accounts for all outgoing transactions and card payments - this gives 
   both peace of mind and timeliness to act if something goes bad.

9. Make sure your PC is fully updated - this means Windows 11 with all security patches and operating system updates. 
   Windows 7, 8 and 10 are no longer considered secure.  For other operating systems, check they're still providing 
   security updates. Also make sure your browser (Chrome, Edge, Firefox) is up to date.  All the 2FA in the world can’t 
   protect you if something else on your PC can get access once you’ve logged in.  (eg: a rogue script that watches for 
   when you login to your bank and then initiates a transfer).  Note: it’s the security holes in the old version of 
   software that crimials are most likely exploit - because those security holes are known.  "Day zero" attacks using 
   previously unknown weaknesses are actually quite rare.  If you must run old software, don't use that device for 
   banking or anything else important. 

10. Stop using your physical credit card in physical stores - instead use Apple Pay or Google Wallet on your phone. When 
    you use your physical card the vendor gets your card number and details.  When you use your phone they get a token 
    that can't be used on any other transactions.  If the store suffers a data breach your card can't be leaked because 
    they don't have it - just a useless token. 

11. Make sure you have multiple backups of anything important, ideally offline/disconnected so it can't be ransomed.

12. If you have registered domains, make sure you have 2FA on your domain registrar  - especially domains used for email.

13. Once you've installed your password manager, it's worth going through all the sites you login into and changing the
    password by generating one in the password manager, setting up 2FA if it's an option and storing recovery codes.

## What to Watch Out For

* **The number #1 rule: don't click links!** 

    Be extremely suspicious of any and all links in emails, links in text messages and unsolicited phone calls – aka 
    phishing.  This is probably the weakest point - we’re human and it’s all too easy to accidentally click a link that 
    looks legit. 
    
    Be particularly wary when a message seems relevant or timely as this is an approach crimials rely on - 
    send enough phishing messages and by chance, some will land with someone where the timing seems that it must be 
    real.  Password managers help here too because they’ll recognize you’re on the wrong site and won’t fill out
    login forms. 

* **If your phone suddenly goes to SOS-only mode**

  Treat this as an emergency. Contact your phone provider immediately 
  using another phone: ask whether a SIM replacement or number port has been requested and if so, ask them to suspend 
  the replacement SIM and restore your number.

* **If you get any notification about SIM or eSIM replacement**

  Contact your phone provider immediately.

* **If you get unrecognized transaction notifications from your bank**

  Contact the bank immediately.

* **If you get a notification about a new login from an unrecognized device for any account**

  Check the account immediately and change the password.

* **If your computer starts encrypting files or display ransom warning**

  Disconnect from the network immediately.

