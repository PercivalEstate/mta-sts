# mta-sts

The MTA-STS policy for percivalestate.com, served by GitHub Pages at https://mta-sts.percivalestate.com/.well-known/mta-sts.txt.

MTA-STS tells other mail servers how to deliver email to percivalestate.com: only over an encrypted connection with a valid certificate, and only to the mail servers the policy lists (Mailgun: `mxa.mailgun.org`, `mxb.mailgun.org`). Mail servers learn that the policy exists from the `_mta-sts.percivalestate.com` TXT record, then fetch it from the address above.

The policy is in `testing` mode: mail servers that support MTA-STS check it and report problems, but still deliver email when a check fails. In `enforce` mode they would refuse to deliver instead, so switch only once the reports have shown no failures for a few weeks.

Mail servers that support TLS reporting send daily reports to tls-reports@percivalestate.com, as set by the `_smtp._tls.percivalestate.com` TXT record.

The site serves nothing but the policy, so https://mta-sts.percivalestate.com/ shows a 404. That is expected.

## Changing the policy

1. Edit `.well-known/mta-sts.txt` and push.
2. Change the `id` in the `_mta-sts.percivalestate.com` TXT record. The ids are the date and a counter, such as `20261201T1`. Mail servers keep a copy of the policy for up to `max_age` seconds (now 86400, which is 1 day), and fetch a new one sooner only if the `id` changes.

Keep `CNAME`, which gives the site its address, and `.nojekyll`: without it, GitHub Pages leaves out the `.well-known` folder, since Jekyll skips folders whose names start with a dot.
