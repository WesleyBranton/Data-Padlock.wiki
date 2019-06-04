To keep users as secure as possible and include new features in the Secure Send browser extension, it may be necessary for us to change the way that message encryption works on the browser extension. This could involve tweaking some settings that determine how your message is encrypted or it could even involve completely changing the algorithm/library that the extension uses to secure messages.

To limit the overhead and size requirements for the browser extension, each new version only ships with the latest encryption and decryption code. Older versions of this code is not included in newer versions. Therefore, newer versions of Secure Send don't have the code necessary to successfully decrypt a message that was encrypted by an older version.

Starting in Version 2.0 of Secure Send, created messages now contain version information so that Secure Send can more accurately detect and handle messages from older versions of the extension. For example, a message created in Version 2.0 has the version number appended to the shareable link (notice the link ends with *VER2*):

`http://securesend.local?m=F5EB58A151223E592FE120C34371B20EE40C72C9C43F9D4E8BDF6620E794F9A976837E737B8B9EEF4DBFFFF7C9E53EE6VER2`

## Reading old messages
Simply changing the version number at the end of the link will not make it possible to read this message in Version 3. This will likely produce an error or display random text.

Instead, you need to download an older version of the Secure Send browser extension to read older messages. You can download older versions [directly from the Firefox add-ons website](https://addons.mozilla.org/firefox/addon/secure-send/versions/).

### Which version do I use?
If you attempt to load an old message in a newer version of Secure Send, the extension should display an error message stating which version you need to use. Otherwise, you can also tell from the version number appended to the link. If there is no *VER#* at the end of the link, the message was likely created in Version 1 of Secure Send.

The Firefox add-on website will list all versions of Secure Send. You need to select the version that matches your message.

The website may list multiple versions with the same version number. For example, perhaps Version 1.0, Version 1.1 and Version 2.0 are available and you need to open a message from Version 1. You should select the version with the highest number after the dot. In this case, Version 1.1.

> **IMPORTANT NOTE:** You should only use older versions of Secure Send to read old messages. Using old versions to create new messages will not only make it more difficult for the recipient to read the message, but may also leave your message exposed to security flaws.