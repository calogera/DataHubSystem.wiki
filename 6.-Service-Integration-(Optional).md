DHuS is using a non-privileged user; application cannot start services listening on ports below 1024. Services are started on ports 8081 and 2121 by default. In addition HTTPS traffic is not managed natively by DHuS. 
To protect public traffic using encryption and to use standard ports, a Reverse Proxy layer is recommended.
By setting up the following rules in an Apache web server configurations, all requests to the url ending by /dhus are redirected to port 443 and then proxied toward the DHuS server: 
`<VirtualHost *:80>`   
   `Redirect /dhus https://<myWebServerIP>:443/`   
`</VirtualHost> `   
`<VirtualHost *:443>`   
   `[…]`   
   `ProxyPass /dhus http://<dhusServerIP>:8081/  `   
   `ProxyPassReverse /dhus http://<dhusServerIP>:8081/`   
`</VirtualHost>`    
 So requesting the URL: http://<myWebSite>/dhus will access the DHuS server in a secure way, using standard ports.   