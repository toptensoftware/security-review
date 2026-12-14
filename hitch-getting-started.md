# Getting Started With Hitch

This page describes a few basics on getting started with Hitch.

## Identities

Identities control how your emails are sent and are configured in Settings -> Identities.

The first time you login, Hitch will create your default identity by scanning your sent mail folder
to extract your `from name`.

After your first login check the `from name` of your default identity - this controls how your name appears 
to people you email.

You can configure multiple identities however the server might reject messages if the `from address` if not 
a configured as an allowed sender domain.


## Security Setup

Hitch supports various security features, but by default they're all turned off and need to be manually enabled.

### Two Factor Authentication

Hitch supports two factor authentication (2fa) via Passkeys and Authenticator apps:

* For maximum security you should use Passkeys and only use Hitch for email
* For good security you can use Authenticator app and only use Hitch for email

If you need to use another email app (RoundCube, phone mail app, Outlook, Thunderbird etc...) you can:

* Leave 2fa turned off - not recommended
* Configure two-factor authentications and use App Passwords for other applications (see below).

### PassKeys

Passkeys are the most secure form of authentication that Hitch supports but require browser support and 
a password manager.  To setup a pass key:

1. Go to Hitch -> Settings
2. In the Security section click the "Add a passkey..." button
3. Enter a name for the passkey (can be anything you like), your password and click Continue
4. Hitch will check your password then prompt you to create the passkey which will be saved
   in your password manager.

To login:

1. Login as normal using your email address and password
2. You'll be taken to the Two Factor Authentication page
3. Click the "Use a passkey" button.
4. Complete the login in your password manager (usually this just means clicking a button)


### Authenticator App

Authenticator apps don't need browser or password manager support, but do require you have 
an authenticator app such as Google Authenticator or Microsoft Authenticaor (typically installed
on your phone).

1. Go to Hitch -> Settings
2. In the Security section click "Add authenticator app..."
3. Scan the QR code in the authenticator app on your phone
4. Enter the displayed code from the app and your password

To login:

1. Login as normal using your email address and password
2. You'll be taken to the Two Factor Authentication page
3. Enter the code from your authenticator app


### App Passwords

App passwords let you create passwords to be used for applications that don't support 2fa.  The
idea here is to create a separate password for each other application and use that password only
there.  Each app password can be restricted to a subset of protocols.

eg: 

* RoundCube requires IMAP and SMTP
* Desktop mail client typically need POP and SMTP
* A script that sends emails only needs SMTP

To setup an App Password:

1. Go to Hitch -> Settings
2. In the App Passwords section, click the New App Password button
3. Enter a name for the password, choose which protocols the password will work for and enter your
   main password.
4. Click Create
5. You'll be shown the password - copy it immediately as it can't be viewed later.
6. Update your other email progrom with the new password.

If you suspect an app password has been comprimised, delete it by clicking the trash icon next
to it in settings and create a new one to replace the compromised one.


### Backup Codes

Backup (or recovery) codes are codes that you can save somewhere safe and let you regain access to 
your account should be accidentally (or fradulently) locked out.

Click the "New backup codes" button to generate a set of single use recovery codes and save
them somewhere safe.


### Allow My Main Password in Other Apps

This option lets other email programs login using just your email address and password even when 2fa
is enabled.  This is a temporary option to be used only while transitioning to 2fa.  Without it, if 
other programs continue to try to login after you've enabled 2fa they will be blocked.  After too many 
failed attempts your account will be locked. This helps prevent that.

* If you're not using email programs other than Hitch turn this off immediately
* If you're using other email programs then create an App Passwords for each (see below) and once
  you've confirmed they work, turn this option off.


### Forget Remembered Devices

Hitch can remember devices where you've logged in previously and will log you in automatically
next time on those devices.  If you suspect a previously logged in machine has been compromised, 
or if you accidentally logged in with "Remember me" option on a non-secure PC, click the
"Forget Remembered Devices" button to log out on those other machines.


## Hitch Mobile App Setup

Hitch can be installed on your mobile phone so it works like a regular phone app.

### Installation on iOS

1. Open Safari and navigate to the Hitch login page
2. Click the Share button (location depends on iOS version)
3. Tap "Add to Home Screen" and confirm.

See also: [Apple's guide to installing web page as an app](https://support.apple.com/en-au/guide/iphone/iphea86e5236/ios)

### Installation on Android

1. Open Chrome and navigate to the Hitch login page
2. Tap the three-dot menu (More) next to the address bar, 
3. Select Install (not Create Shortcut) and confirm.

See also [Google's guide on installing web page as an app](https://support.google.com/chrome/answer/9658361?hl=en&co=GENIE.Platform%3DAndroid&ai1hc=1)

### Notifications

To get notifications of new emails on your phone:

1. Open the app from your home screen.
2. Login (if not already logged in)
3. Go to the settings page (tap the Hitch icon at top left to open side panel and scroll down to Settings)
4. Turn on "Notify me of new mail on this device" in the "Notifications" section of settings.

