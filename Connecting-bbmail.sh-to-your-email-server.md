Installation
------------
 
1. Copy `bbmail.sh` to your blog directory, next to `bb.sh`
2. Set the `mail_*` variables on `.config`
3. Run `./bbmail.sh list` once. It creates `.bbmail/`
4. Make sure [your server can send mail that reaches inboxes](https://github.com/cfenollosa/bashblog/wiki/How-to-set-up-your-own-email-server-and-have-emails-arrive-to-their-destination): SPF, DKIM, DMARC, reverse DNS.
5. Connect the incoming mail to bbmail, as described below
6. Send a post to yourself: `./bbmail.sh send post.html you@example.com`
### Connecting your mail server
 
Every mail server does this differently, but the recipe is always the same.
Mail to `mail_from` must be piped to `bbmail.sh receive subscribe`, and mail to
`mail_unsubscribe` to `bbmail.sh receive unsubscribe`. Bounces go to a human (or postmaster@)
 
Whatever you use, check these:
 
- **Run it as the owner of the blog directory.** Otherwise it can't read `.bbmail/`.
  This is the tricky part: on most systems, pipes on `/etc/aliases` run as some
  unprivileged mail user
- **Call it with its full path**, and don't symlink it. bbmail moves to its own directory
  to find `.config`
- **The envelope sender must be on `$SENDER`.** Exim and postfix do it for you
- **Exit code 75 must mean "try again later".** bbmail uses it when `.bbmail/` is missing
  or has wrong permissions, so no mail is lost while you fix it. Both exim and postfix
  handle it that way by default
- **`mail_bounces` must reach your mailbox.** A plain alias is enough
#### exim
 
Add a router and a transport. Routers are tried in order, so the router goes before the
others, right after `begin routers`. On Debian that means `/etc/exim4/exim4.conf.template`,
or a new file such as `/etc/exim4/conf.d/router/150_bbmail` if you use the split configuration.
 
    bbmail:
      driver = accept
      domains = mail.example.com
      local_parts = blog : unsubscribe
      transport = bbmail_pipe
 
And after `begin transports`, or on `/etc/exim4/conf.d/transport/30_bbmail`:
 
    bbmail_pipe:
      driver = pipe
      command = /var/www/example.com/blog/bbmail.sh receive \
                ${if eq{$local_part}{blog}{subscribe}{unsubscribe}}
      user = me
 
Change the domain, the local parts, the path and the user to yours. Then:
 
    update-exim4.conf && systemctl restart exim4
    exim -bt blog@mail.example.com      # must say: router = bbmail, transport = bbmail_pipe
 
The bounces address is just an alias on `/etc/aliases`, e.g. `bounces: me`.
 
#### postfix
 
Postfix runs the pipes of an alias file as the owner of that file. So give bbmail an alias
file of its own, owned by you:
 
    # /etc/postfix/bbmail-aliases, owned by me
    blog:         "|/var/www/example.com/blog/bbmail.sh receive subscribe"
    unsubscribe:  "|/var/www/example.com/blog/bbmail.sh receive unsubscribe"
    bounces:      me
 
Add it to `main.cf`, and make sure your domain is on `mydestination`:
 
    alias_maps = hash:/etc/aliases, hash:/etc/postfix/bbmail-aliases
    alias_database = hash:/etc/aliases, hash:/etc/postfix/bbmail-aliases
 
Then build it, give both files to your user, and reload. The database is what counts:
if root owns it, the pipes run as `nobody`.
 
    postalias /etc/postfix/bbmail-aliases
    chown me /etc/postfix/bbmail-aliases /etc/postfix/bbmail-aliases.db
    postfix reload
 
#### Anything else
 
Look for "deliver to a command" or "pipe" on your server's docs, and check the list above.
If it doesn't set `$SENDER`, wrap the call in a tiny script that does.
 
### Testing
 
Pretend to be your mail server:
 
    printf 'Subject: hi\n\n' | SENDER=you@example.com ./bbmail.sh receive subscribe
    tail -1 .bbmail/log         # request    you@example.com
 
You should get the confirmation mail. Then do it for real: write to `blog@` from
another account, reply to the confirmation, and check `./bbmail.sh list`.
If nothing happens, the first places to look are your mail server's log and `.bbmail/log`.