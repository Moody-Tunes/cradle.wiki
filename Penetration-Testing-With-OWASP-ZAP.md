This guide will document how to run a pen test against moodytunes using [OWASP ZAP](https://www.owasp.org/index.php/OWASP_Zed_Attack_Proxy_Project)

## Download ZAP

[Download ZAP](https://github.com/zaproxy/zaproxy/wiki/Downloads) from their downloads index for the operating system you are executing ZAP against. Follow the guide on how to setup ZAP as a MITM with your browser, at the very least you'll need to configure your browser to go through the ZAP proxy (running on localhost:8080) and install the ZAP certificate.

NOTE: If you're running ZAP against a local instance of moodytunes, you'll need to enable unsafe SSL/TLS renegotiation in the ZAP application. This is because we use a self-signed SSL certificate in local development which will cause ZAP to fail when connecting to the server unless this setting is enabled.

## Create ZAP Session

## Launch Scan