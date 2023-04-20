# Zip deployment

Create a project using dotnet cli

compress-archive -Path .\bin\Release\net6.0\publish\* -DestinationPath release1.zip

az webapp deployment source config-zip --resource-group deployment-demos --name deployment-from-zip-windows --src release1.zip

I found a issue when create a linux app service because I zip using powershell so I created windows App Service instead of linux one to resolve the issue.
Then it worked. 
