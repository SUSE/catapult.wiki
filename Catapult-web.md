

Catapult has a simple web interface which can be used to deploy and connect to remote clusters.
It works by polling the EKCP api and it can be deployed with:

    EKCP_HOST=ip:port make module-extra-catapult-web

Catapult will create two docker containers, one for the webui, and one for syncing the data with EKCP (`catapult-sync` and `catapult-web`). 

After the build  is done, you can access with your browser to [the Catapult-web dashboard on http://127.0.0.1:7060](http://127.0.0.1:7060).





