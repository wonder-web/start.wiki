## BizSpark
* Apply to the BizSpark program with the startup. They will give you 3 separate accounts with the free MSDN subscription. Each of them will include free $150 Azure Credit monthly. 
* Activate this credit inside the MSDN ([https://msdn.microsoft.com/subscriptions/manage/](https://msdn.microsoft.com/subscriptions/manage/))


## Azure Hosting
* Sign in to the Azure Portal with the same account ([https://portal.azure.com/](https://portal.azure.com/))
* In the portal press + New -> Web + Mobile -> Web App:

![](https://c7.staticflickr.com/9/8558/29344727334_4b6ba68c8c_k.jpg)

* **_Skip this step if you're going to push to prod via Swap only._** Then choose the web app you've just created -> Deployment Options -> Choose source - > Local git repository (if you want to deploy from the local repository, which makes sense for the prod) or GitHub, BitBucket etc.
* **_Only for the Local git repository._** In the Portal go the the Overview of the app. Copy the "Git clone url". Create a folder for the project. In this folder clone the repo with the sources or create a test index.html, then do:
``` 
$git init
$git add .
$git commit -m "1st commit to prod"
$git remote add prod https://... # Past the "Git clone url" from the previous step here
$git push prod master
```
Check the link http://your-project.azurewebsites.net to see if your set up works.

## Azure Domains
* Go to your project -> Custom Domains -> + Add Hostname. Then type your domain address.
* Domain Validation via A Record. In your DNS Settings add an A Record with the provided IP Address. Also add a TXT Record that points to [your-project.azurewebsites.net](your-project.azurewebsites.net)
* Check the your domain link to see if this works

## Azure Dev Environment
* Go to your project -> Deployment slots -> Add Slot -> (ex) Dev
* Then choose this slot -> Deployment Options -> Choose Source -> ...
* Go to the new slot overview and check [your-project-dev.azurewebsites.net](your-project-dev.azurewebsites.net) to see if it works
* In the DNS settings add a CNAME where (ex) dev points to the [your-project-slot.azurewebsites.net](your-project-dev.azurewebsites.net). Also go to the "Custom Domains" for this slot in the Azure portal, and add "dev.your-project.com" there. After several minutes dev.your-project.com should start working.
* Repeat the first 3 steps (4th optional) for the new PreProd slot. (You can copy configuration from the Dev slot in the Portal).

Now whenever you push code to your origin repo, it is being automatically pushed to dev.your-project.com and to the PreProd. During the development phase (and in general) dev.your-project.com always shows the latest version. When the Dev is ready to be pushed to Prod, you do Swap from PreProd to Prod. If the shit happened, PreProd and Prod can be swapped back. Then you continue working with Dev.