To use the HTTPS protocol, the plugin has to have a certificate file.  
## Self-Signed Certificate

To create a self-signed certificate file, run this command in a Terminal session:

    openssl req -new -x509 -keyout httpd_server.pem -out httpd_server.pem -days 365 -nodes

Then move the httpd_server.pem file that's been created to the main Indigo directory, such as '/Library/Application Support/Perceptive Automation/Indigo 7.4'.

This certificate will expire in one year, and will need to be recreated before then.

This is a self-signed certificate, and some clients/services may not work with it.  If you try to test your webhooks from a browser, you will get a warning.  If you use curl in Terminal for testing, you will need to use the '-k' option to suppress the error message.

## Let's Encrypt Certificate

[Let's Encrypt](https://letsencrypt.org) provides "real" certificates for free, but they need to be renewed every three months.  That process can be automated, but initial setup is more complicated.
