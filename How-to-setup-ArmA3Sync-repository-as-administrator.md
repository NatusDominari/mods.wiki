### Prerequisites

* Windows PC accessible from internet (server)
* Installed IIS (guide assumes IIS 7)
* Arma3Sync installed on server

### Steps

1. Open IIS manager.
2. Add virtual folder, name it _repository_. Point it to local folder where your mods are placed.
3. In features view click on directory browsing. Enable it.
4. Go back to features view and click on Mime types. 
5. Add mime handlers as following:
6. Type . in file name extension, application/octet-stream in MIME type. Press Ok.
7. Repeat the step above, this time use .* in file name extension. MIME type is the same.
8. Now check for web.config in virtual folder where your repository is set. It should look like this:
```
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <system.webServer>
        <directoryBrowse enabled="true" />
        <staticContent>
            <mimeMap fileExtension="." mimeType="application/octet-stream" />
			<mimeMap fileExtension=".*" mimeType="application/octet-stream" />
        </staticContent>
    </system.webServer>
</configuration>
```
9. Open up Arma3Sync. Click on Add new repository.
10. Type ND for repository name. Change protocol to HTTP and type in the URL of the repository server (with shared folder). For example http://192.168.200.20/repository/
11. Click anonymous access and make sure port 80 is used. Click Ok.
12. Click on _Administrate repository_.
13. Select the repository main folder location on your server (it's local folder not URL).
14. Press options on _Build or update repository_. Exclude web.config from build.
15. Press _Build_. When Build finishes, you'll have a public auto-config url. That's the url you need to give to users.