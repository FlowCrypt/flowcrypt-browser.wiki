Below is a list of known technical limitations that we plan to address in the near future (excluding feature requests):

1) **Decryption is slow.** This is especially true for large key sizes (eg 4096 bits). We have tested improvements that make FlowCrypt run 2-10x faster when decrypting. The difference is VERY noticeable. To be released on or before **April 2018**

2) **Loss of local extension storage during browser or system upgrade**. When this happens, user has to re-install the plugin and set it up again. Happens rarely, only on some systems. But where it does happen, it tends to happen repeatedly. We will stop relying on html5 storage and transition fully to extension storage during **February and March 2018**

3) **Forwarded messages do not include attachments** - planned fix, no set date

4) **inbox.google.com implementation** is not as smooth and missing some features compared to mail.google.com. Will not run in old-style html-only Gmail

5) **Cannot replace primary private key** without reinstalling plugin - planned fix, no set date

6) **Previous message not quoted** when replying - planned fix, no set date

7) **Gmail tab has to be reloaded after Firefox extension update**. This is not affecting Chrome users. It's due to the way Firefox handles extension updates.

8) **Does not support ECC keys** planned **February or March 2018**