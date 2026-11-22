The technical part of setting up an email server is easy! The hard part is deliverability.

Email is supposed to be a decentralized service, but [most big email providers block small providers](https://cfenollosa.com/blog/after-self-hosting-my-email-for-twenty-three-years-i-have-thrown-in-the-towel-the-oligopoly-has-won.html)

I do not necessarily recommend to set up your own email server for `bbmail.sh` but, if you do, here are some tips which worked for me (Debian VPS with exim)

**This is not a tutorial on how to set up an email server on Linux**. You are supposed to have the mailserver already running. If you don't yet, please follow some of the thousands of tutorials that are available online.

_(Examples use `example.com` and the documentation IP `203.0.113.10`. Replace them with yours.)_

## VERY IMPORTANT, before you start:

**⚠️⚠️ 1. Check whether your IP is blacklisted before investing any time in your setup.** VPS IPs get recycled, and yours may come with a bad history. [MXToolbox](https://mxtoolbox.com/blacklists.aspx) and the like will tell you in a second. 

If your IP appears on any blacklist, any! ABANDON THE IP. Do not believe for a moment that "it's just *one* blacklist, or it's just a *warning*, not a full block". Blacklists are a racket, read the article linked above. I wrote it. I suffered them for decades. You can send removal requests but they WILL get ignored. The IP is already lost. That is the world that we live in. Just ask your provider to give you a new IP, or switch providers. I know this sucks. I had to switch providers due to this issue. I cannot stress this enough. ABANDON BLACKLISTED IPs!


**2. Check that you can send on port 25.** Most providers block it by default to prevent spam. Open a shell on your VPS and run:

    nc -vz alt1.gmail-smtp-in.l.google.com 25

If it times out, open a ticket. Providers usually unblock it if you explain what it's for and your DNS is already set up.

**3. Have patience.** Don't send anything real until everything is in place. Warm up your IP before you burn it.

## Use a subdomain

If your personal mail (`me@example.com`) is handled by another provider, don't mix it with your server. Send from a subdomain, e.g. `mail.example.com`.

Gmail and Microsoft keep a reputation per domain. If someone marks a mail from your server as spam, you want the subdomain to pay for it, not your personal inbox. Companies do the same with their newsletters: `news.`, `em.`, `mail.`.

Bonus: your main domain's MX keeps pointing to your usual provider, and nothing that already works is touched.

## Identity: PTR, A and HELO

Your server must be able to prove who it is, and these three must match:

- The IP's **PTR** (reverse DNS) points to `mail.example.com`. You set it on your VPS provider's panel, not on your DNS.
- The **A record** of `mail.example.com` points to that IP.
- The server introduces itself (**HELO**) as `mail.example.com`.

Check it:

    dig -x 203.0.113.10 +short
    dig +short A mail.example.com

**Watch out for IPv6.** If your VPS has IPv6 and no PTR for it, Gmail will reject you. Disable it on the mail server, or set it up properly. On exim it's one line: `disable_ipv6 = true`.

## SPF, DKIM and DMARC

All three are TXT records. These "text" records appear with quotes when you query them, but you do NOT need to include them in your web panel.

**SPF** says which IPs may send on behalf of your domain:

    mail.example.com  TXT  v=spf1 ip4:203.0.113.10 -all

There can only be **one** SPF record per name. If you already have one, add the IP to it.

**DKIM** signs every mail. You generate a key pair. The private key stays on the server and the public one goes to DNS:

    openssl genrsa -out dkim.key 2048
    openssl rsa -in dkim.key -pubout -outform PEM | grep -v '^-' | tr -d '\n'

    s1._domainkey.mail.example.com  TXT  v=DKIM1; k=rsa; p=MIIBIjAN...

A 2048 bit key doesn't fit in a 255 character TXT string. Most panels split it for you. To check that the server key and the DNS key match:

    opendkim-testkey -d mail.example.com -s s1 -k dkim.key -vvv

**DMARC** says what to do with mail that fails, and where to send you the reports:

    _dmarc.mail.example.com  TXT  v=DMARC1; p=none; rua=mailto:dmarc@mail.example.com

Start with `p=none`. Move to `quarantine` and then `reject` after a few weeks of clean reports. If you go `reject` too early and get something wrong, you will lose legitimate mail without noticing.

**Subdomains inherit the parent domain's policy.** If `example.com` has `p=reject` and your subdomain has no DMARC record of its own, any failure becomes an outright rejection. Always publish one for the subdomain.

**DNS caches take a long time to refresh.** Create **all** the records before sending the first mail. If you make a mistake or need to change something, expect DNS caches to last for a few hours. I had to leave it for the night and continue the next day.

## You need to receive mail too

Even if you only want to send, you need working `postmaster@` and `abuse@` addresses. Reputation portals send their verification there, and it's where people write when something goes wrong. Give your subdomain an MX:

    mail.example.com  MX  10 mail.example.com

On Debian, exim **never delivers mail to `root`**. If `/etc/aliases` has `root: root`, or `root:` points to a user that doesn't exist, everything for `postmaster` is lost. Redirect it to a real user:

    root: my_username

Check it with `exim -bt postmaster@mail.example.com`.

**Don't be an open relay.** If your server forwards mail from anyone to anyone, your IP will be on every blacklist within hours. You don't need to install anything to check: exim can simulate an outside connection.

    exim -bh 198.51.100.7
    EHLO test
    MAIL FROM:<x@gmail.com>
    RCPT TO:<someone@gmail.com>

It must answer `550 relay not permitted`.


### Be careful with the server name

My server is called `example.com` because it hosts the website. But exim treats the domain of its own hostname as local. So mail the server sent to `me@example.com` stayed on the server, and never reached my real inbox.

The fix is to separate the system's name from the mail identity. The server can be called `example.com`, but exim must introduce itself as `mail.example.com`, and `/etc/mailname` must say `mail.example.com` too. Then `example.com` is no longer a local domain, and its mail goes out to its real MX.

## TLS

Receivers expect you to speak TLS. A Let's Encrypt certificate is enough. If Apache already listens on port 80, don't use `certbot --standalone`, or renewals will fail. Use the Apache plugin:

    certbot certonly --apache -d mail.example.com

Exim can't read `/etc/letsencrypt`. Copy the certificate with a renewal hook to a directory it can read.


## Sign up to the portals

- **Google Postmaster Tools**: verify your domain. It shows your reputation and spam rate.
- **Microsoft SNDS and JMRP**: register your IP. With JMRP you get a copy of every complaint from an Outlook user.
- **Yahoo Complaint Feedback Loop**: same, for Yahoo.

None of them shows data until you send some volume, but it's better to have them ready.

## Test

- **mail-tester.com** gives you an address and a score out of 10.
- **check-auth@verifier.port25.com** mails you back a report with SPF, DKIM and DMARC.
- Send a mail to a Gmail account of yours and look at the original. Look for `spf=pass`, `dkim=pass` and `dmarc=pass`.


## Your first emails WILL go to spam

I got a 10/10 on mail-tester and three `pass`. My first mails still landed in spam on Gmail, Outlook and Yahoo. Ask your subscribers to check their spam folders until your newsletter gets some reputation.

Email providers check for these signals:

- **Mark "not spam"** on your test accounts, and add the sender to your contacts.
- **Send real mail.** A subject saying "test" with one line of text is exactly what gets filtered the most.
- **Low, steady volume** during the first weeks, to people who will open it.

## Extra tips for running mailing lists

- **Always double opt-in.** The sender of a mail is trivial to forge, and you don't want to mail people who didn't ask for it.
- **Bounces to a different address.** The sender the reader sees (`From`) and the envelope sender (`Return-Path`) can differ. If bounces reach your subscription address, you'll treat them as new requests.
- **Don't answer robots.** Ignore mail with `Auto-Submitted`, `Precedence: bulk` or an empty sender, and limit how many automatic replies you send per day. Otherwise you'll end up mailing the victims of forged senders (*backscatter*), and that burns your IP as well.
- **A `List-Unsubscribe` header.** Mail clients show it as an unsubscribe button. Below 5,000 mails a day, a `mailto:` is enough.
- **Have people subscribe by writing to the mailing list address.** Once a reader has sent a mail to your address, their provider will trust the replies that come from it.
- **Always let people unsubscribe without friction**. People subscribe and forget, then get angry because you emailed them. Do not risk users reporting you for spam, because you will lose the fight. Make unsubscribe easier than reporting as spam! Let subscribers reply to an address that a human will read (you) and manually delete them if necessary.