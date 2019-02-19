This guide will document how to run a pen test against moodytunes using [OWASP ZAP](https://www.owasp.org/index.php/OWASP_Zed_Attack_Proxy_Project)

## Download ZAP

[Download ZAP](https://github.com/zaproxy/zaproxy/wiki/Downloads) from their downloads index for the operating system you are executing ZAP against. Follow the guide on how to setup ZAP as a MITM with your browser, at the very least you'll need to configure your browser to go through the ZAP proxy (running on localhost:8080) and install the ZAP certificate.

NOTE: If you're running ZAP against a local instance of moodytunes, you'll need to enable unsafe SSL/TLS renegotiation in the ZAP application. This is because we use a self-signed SSL certificate in local development which will cause ZAP to fail when connecting to the server unless this setting is enabled.

## Create ZAP Session

In order for ZAP to access the application, it will need a logged-in user session to use in the context of the scan. You can launch a browser through ZAP and log in with your test user through this browser. This should add the session cookies to ZAP under the HTTP Session cookies tab. You need to set this session as the active session in ZAP to use the session cookie in the scan context.

See this [StackOverflow question](https://stackoverflow.com/questions/31516420/adding-authentication-in-zap-tool-to-attack-a-url) for the steps needed to set the session context appropriately.

## Launch Scan

Once you've setup ZAP and created the context session, you can then launch a ZAP scan against your moodytunes instance. Navigate to the Quick Start tab in ZAP and enter the fully qualified domain name (protocol, hostname, and TLD) for the instance of moodytunes you are testing and hit the Attack button. This will start a ZAP spider scan of the instance being targeted to find URLs for the site, and then start an Active Scan of the found URLs. To configure ZAP to send attack traffic data, set the mode in ZAP to ATTACK Mode.