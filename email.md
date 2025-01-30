[Hands-on: implementing SPF, DKIM and DMARC in Postfix](https://www.sidn.nl/en/modern-internet-standards/hands-on-implementing-spf-dkim-and-dmarc-in-postfix)

После разворачивания сервера нужно убедится что PTR записью о хосте сущестувет:

```bash
dig -x <host_ip>
```

Дальше устанавливаем необходимый софт (демон для DKIM подписей, утилиту для получения сертификатов, почтовый сервер и утилиты для аутентификации):

```bash
sudo apt update
sudo apt-get install mailutils opendkim opendkim-tools certbot sasl2-bin net-tools
```

Дальше подготавливем к настрайке OpenDKIM, а также получаем сертификаты:
 
```bash
sudo mkdir -p /etc/opendkim
sudo mkdir /etc/opendkim/<email_domain>
cd /etc/opendkim/email.bond.ua
sudo opendkim-genkey -b 1024 -d email.bond.ua -D /etc/opendkim/email.bond.ua -s mail -v
sudo chown opendkim:opendkim /etc/opendkim/email.bond.ua -R 
```

Меняем конфиг OpenDKIM (`sudo nano /etc/opendkim.conf`) (вместо example_domain.com написать реальный домен):

```conf
main@email:~$ sudo cat /etc/opendkim.conf
# This is a basic configuration for signing and verifying. It can easily be
# adapted to suit a basic installation. See opendkim.conf(5) and
# /usr/share/doc/opendkim/examples/opendkim.conf.sample for complete
# documentation of available configuration parameters.


Syslog                  yes
SyslogSuccess           yes
LogWhy                  yes

# Common signing and verification parameters. In Debian, the "From" header is
# oversigned, because it is often the identity key used by reputation systems
# and thus somewhat security sensitive.
Canonicalization        relaxed/simple
Mode                    sv
#SubDomains             no
#OversignHeaders                From

# Signing domain, selector, and key (required). For example, perform signing
# for domain "example.com" with selector "2020" (2020._domainkey.example.com),
# using the private key stored in /etc/dkimkeys/example.private. More granular
# setup options can be found in /usr/share/doc/opendkim/README.opendkim.
#Domain                 example.com
#Selector               2020
#KeyFile                /etc/dkimkeys/example.private

# In Debian, opendkim runs as user "opendkim". A umask of 007 is required when
# using a local socket with MTAs that access the socket as a non-privileged
# user (for example, Postfix). You may need to add user "postfix" to group
# "opendkim" in that case.
UserID                  opendkim
UMask                   007

# Socket for the MTA connection (required). If the MTA is inside a chroot jail,
# it must be ensured that the socket is accessible. In Debian, Postfix runs in
# a chroot in /var/spool/postfix, therefore a Unix socket would have to be
# configured as shown on the last line below.
#Socket                 local:/run/opendkim/opendkim.sock
Socket                  inet:8891@localhost
#Socket                 inet:8891
#Socket                 local:/var/spool/postfix/opendkim/opendkim.sock

PidFile                 /run/opendkim/opendkim.pid

# Hosts for which to sign rather than verify, default is 127.0.0.1. See the
# OPERATION section of opendkim(8) for more information.
#InternalHosts          192.168.0.0/16, 10.0.0.0/8, 172.16.0.0/12

# The trust anchor enables DNSSEC. In Debian, the trust anchor file is provided
# by the package dns-root-data.
TrustAnchorFile         /usr/share/dns/root.key
#Nameservers            127.0.0.1

Domain                 <<email_domain>>
KeyFile                refile:/etc/opendkim/<email_domain>/mail.private
Selector               mail
RequireSafeKeys        false

KeyTable               refile:/etc/opendkim/KeyTable
SigningTable           refile:/etc/opendkim/SigningTable

ExternalIgnoreList     refile:/etc/opendkim/TrustedHosts
InternalHosts          refile:/etc/opendkim/TrustedHosts
```

Меняем SigningTable (`sudo nano /etc/opendkim/SigningTable`) (вместо `<email_domain>` написать реальный домен):

```conf
*@<email_domain> mail._domainkey.<email_domain>
```

Меняем KeyTable (`sudo nano /etc/opendkim/KeyTable`) (вместо `<email_domain>` написать реальный домен):

```conf
mail._domainkey.<email_bond> email.bond.ua:mail:/etc/opendkim/<email_bond>/mail.private
```

Меняем TrustedHosts (`sudo nano /etc/opendkim/TrustedHosts`) (вместо `<domain>` написать реальный домен с которого будет отправляться почта):

```conf
127.0.0.0.1
::1
*.<domain>
```

Вставляем содержимое файла `sudo cat /etc/opendkim/<email_domain>mail.txt` в DNS (уберите лишние пробелы и переносы на другую строку), например:
```conf
mail._domainkey.email.bond.ua IN      TXT     ( "v=DKIM1; h=sha256; k=rsa; "
          "p=MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQDxl1OQRf0M/CfNDYrfSw6Av9TTOlhulcAFHAJUfiRVR4/IEh+iOWTB/o+uXPnhhw1yTd+u2RnlFymiBUm9a9PsQL2ELRtjZsofams91SmETyzWL2c3W7DasAyN7IbxJ9A2FP6KJNnwPjKldZEFaWFJ7KZ3b/S3z4CtYTA4EJHgJQIDAQAB" )  ; ----- DKIM key mail for email.bond.ua
```

Вставляем в DNS запись SPF (замените `<email_host_domaim>` и  `<email_host_ip>`):

```conf
<email_host_domaim> IN TXT "v=spf1" "a:<email_host_domain>" "mx" "ip4:<email_host_ip>" "-all"
```

Вставляем DMARC запись (замените `<email_host_domaim>` и `<admin_email>`):

```conf
_dmarc.<email_host_domaim> IN TXT "v=DMARC1; p=reject; rua=mailto:<admin_email>; ruf=mailto:<admin_email>"
```

Дальше настраиваем postfix (`sudo nano /etc/postfix/main.cf`) (замените `<email_domain>` на реальный домен):

```conf
# See /usr/share/postfix/main.cf.dist for a commented, more complete version

# Debian specific:  Specifying a file name will cause the first
# line of that file to be used as the name.  The Debian default
# is /etc/mailname.
#myorigin = /etc/mailname

smtpd_banner = $myhostname ESMTP $mail_name (Ubuntu)
biff = no

# appending .domain is the MUA's job.
append_dot_mydomain = no

# Uncomment the next line to generate "delayed mail" warnings
#delay_warning_time = 4h

readme_directory = no

# See http://www.postfix.org/COMPATIBILITY_README.html -- default to 3.6 on
# fresh installs.
compatibility_level = 3.6

# Per Debian policy, default to /etc/postfix for Cyrus SASL config
cyrus_sasl_config_path = /etc/postfix/sasl

# TLS parameters
smtp_tls_CApath=/etc/ssl/certs
smtp_tls_session_cache_database = btree:${data_directory}/smtp_scache
smtp_tls_security_level = may
smtpd_tls_cert_file=/etc/letsencrypt/live/<email_domain>/fullchain.pem
smtpd_tls_key_file=/etc/letsencrypt/live/<email_domain>/privkey.pem

smtpd_relay_restrictions = permit_mynetworks permit_sasl_authenticated defer_unauth_destination
myhostname = <email_domain>
alias_maps = hash:/etc/aliases
alias_database = hash:/etc/aliases
myorigin = /etc/mailname
mydestination = $myhostname, <email_domain>, , localhost
relayhost = 
mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128 206.189.4.30/32
mailbox_size_limit = 0
recipient_delimiter = +
inet_interfaces = all
inet_protocols = all

# OpenDKIM
smtpd_milters = inet:127.0.0.1:8891
non_smtpd_milters = $smtpd_milters
milter_default_action = accept

# SASL auth
smtpd_sasl_auth_enable = yes
smtpd_sasl_security_options = noanonymous
smtpd_sasl_local_domain = $myhostname
```

Получаем сертификаты для TLS и создаем учетную запись для аутентификации в postfix (замените `<email_domain>` на реальный домен и `<email_user>` на реального пользователя который будет использоаться при отправке почты):

```bash
sudo certbot certonly --standalone -d <email_domain>
sudo saslpasswd2 -c -u <email_domain> <email_user>
```


Дальше включаем TLS соединение в postfix  (`sudo nano /etc/postfix/master.cf`) (замените `<email_domain>` на реальный домен) добавляя код ниже:
```conf
submission inet n       -       n       -       -       smtpd
  -o syslog_name=postfix/submission
  -o smtpd_tls_security_level=may
  -o smtpd_tls_cert_file=/etc/letsencrypt/live/<email_domain>/fullchain.pem
  -o smtpd_tls_key_file=/etc/letsencrypt/live/<email_domain>/privkey.pem
  -o smtpd_tls_auth_only=yes
  -o smtpd_sasl_auth_enable=yes
  -o smtpd_relay_restrictions=permit_mynetworks,permit_sasl_authenticated,reject_unauth_destination
  -o smtpd_recipient_restrictions=permit_mynetworks,permit_sasl_authenticated,reject_unauth_destination
  -o smtpd_tls_loglevel=1
  -o smtpd_tls_session_cache_database=btree:${data_directory}/smtpd_scache
```

Перезагружаем все сервисы:

```bash
sudo systemctl restart postfix opendkim saslauthd
```

После этого проверить правильность настройки можна через [Mail tester] (https://www.mail-tester.com/) :

```bash
echo "Test email body" | mail -s "Test Subject" <mail_tester_email>
```

Если что-то пошло не так, можно посмотреть логи через:

```bash
sudo tail -f /var/log/mail.log
```
 

Deploy-EMAIL-serve.md
Displaying Deploy-EMAIL-serve.md.
