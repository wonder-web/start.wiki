## BizSpark
1. Apply to the BizSpark program with the startup. They will give you 3 separate accounts with the free MSDN subscription. Each of them will include free $150 Azure Credit monthly. 
2. Activate this credit inside the MSDN ([https://msdn.microsoft.com/subscriptions/manage/](https://msdn.microsoft.com/subscriptions/manage/))


## Azure Hosting
1. Sign in to the Azure Portal with the same account ([https://portal.azure.com/](https://portal.azure.com/))
2. In the portal press + New -> Web + Mobile -> Web App:

![](https://c7.staticflickr.com/9/8558/29344727334_4b6ba68c8c_k.jpg)

3. Then choose the web app you've just created -> Deployment Options -> Choose source - > Local git repository (if you want to deploy from the local repository, which makes sense for the prod) or GitHub, BitBucket etc.
4. In the Portal go the the Overview of the app. Copy the "Git clone url"
5. For the Local git repository: Create a folder for the project. In this folder clone the repo with the sources or create a test index.html, then do:
``` 
$git init
$git add .
$git commit -m "1st commit to prod"
$git remote add prod https://... # Past the "Git clone url" from the previous step here
$git push prod master
```
6. Check the link http://your-project.azurewebsites.net to see if your set up works.

## Azure Domains
1. Go to your project -> Custom Domains -> + Add Hostname. Then type your domain address.
2. Domain Validation via A Record.