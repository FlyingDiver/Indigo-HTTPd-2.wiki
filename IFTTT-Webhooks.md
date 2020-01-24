To send data from IFTTT to Indigo, you use a WebHook as the +THAT action. On the "Complete action fields" dialog, the fields should be filled out as follows.

The URL should be something like

`https://username:password@my.domain.org:5555/setvar?foo=bar&zig=zag`

You'll need to put in the username and password from the plugin Configuration dialog.  Change 5555 to the external port you configured in you're router's port forwarding setup.  Change 'my.domain.org' to the domain name for your router (usually a DDNS name from some service). And change the variable names and values as needed.

The Method needs to be GET (the default).

The Content Type needs to be 'text/plain'.

The Body should be empty.

Keep in mind that the plugin protects your existing Indigo variables by prepending "httpd_" to the variable names specified in the URL string.  If the string contains "foo=bar", then the Indigo variable "httpd_foo" will be set to "bar".