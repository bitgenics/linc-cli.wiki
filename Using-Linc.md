### Usage

`linc -h` will show you the available commands. 

```
$ linc help
Commands:
  build              Build & package a site for deployment
  clean              Clean project directory (removes 'dist')
  domain <command>   Manage your domains
  init               Initialise a new site locally             [aliases: create]
  publish            Publish your site                         [aliases: deploy]
  serve              Start local web server
  show               Show information about your site
  site <command>     Manage your site
  slack <command>    Manage your Slack
  user <command>     Manage your user settings
  vcs <command>      Manage your version control system
  webhook <command>  Manage your webhooks

Options:
  --version   Show version number                                      [boolean]
  -h, --help  Show help                                                [boolean]
```

If a command has subcommands, like `linc domain`, 
simply add -h to show the options for the subcommand, like so: 

`linc domain -h`

### Initialising a project

Initialising a project (we call it a site) is easy too. Just run `linc init` (`create` is an alias of `init`, so that works too) in a directory that is set up as an npm package (meaning that at some point you've run `npm init` to create `package.json`). This command will run you through a couple of questions about your site (look at it as a project). At this point, you will only need to provide information that is necessary to use LINC locally. After initialising, you can build your site using `linc build`, and run it locally from your machine using `linc serve`. 

```
$ linc init

If you experience any problems or have any questions 
while using LINC, please email us at help@bitgenics.io.

  _     ___ _   _  ____ 
 | |   |_ _| \ | |/ ___|
 | |    | ||  \| | |    
 | |___ | || |\  | |___ 
 |_____|___|_| \_|\____|
                        

Please provide the directory containing your source code.
We assume the default directory for your source code is 'src'.
Site source directory: (src) 

Please choose a profile:
     A) Generic React Profile (default)
Profile to use for this site: (A) 
```

Once you've entered these settings, you will be shown the information
that will be added to your `package.json`: 

```
The following section will be added to package.json:
{
   "linc": {
      "sourceDir": "src",
      "buildProfile": "linc-profile-generic-react"
   }
}

Is this OK? (Y)
```

If you're happy with the settings, simply press  enter (the default is to accept). Otherwise, 
type `N <enter>` or Ctrl-C and start over.

If you've answered Y, your `package.json` will be updated, and example configuration files
will be copied into your source directory. 


```
Installing profile package. Please wait...
Finished installing profile package.
Copying example config files...
The following files were copied into src/:
+ linc.config.js

Updating package.json.
Done.

Please note we've copied an example configuration file
called 'linc.config.js' into your source directory.
You should change this file to reflect your needs.

In the root directory of your project, we've created a 
file called 'site-settings.json', which contains the 
settings specific for your application, e.g., API 
endpoints that your application calls. Change this file 
as needed.
```

### Building your site

In order to deploy your site, you first need to build it. Inside your project directory,
type `linc build`. It takes a few moments to finish the build, so please be patient. The
result of the build is a directory called `dist`, which contains the information we need
to ultimately deploy your site. 

```
$ linc build

If you experience any problems or have any questions 
while using LINC, please email us at help@bitgenics.io.

Building. Please wait...
Using build profile: linc-profile-generic-react
Creating a client package. This can take a minute or two..
Created client package
Now working on server package
Created server package
Done! The new build can be found in the folder 'dist'.
You can also try your new version locally by running 'linc serve'.
```

### Run your new site locally

You can run your new build using the command `linc serve`. It will start a web server on
your machine, listening on port 3000 (`http://localhost:3000`).

```
$ linc serve

If you experience any problems or have any questions 
while using LINC, please email us at help@bitgenics.io.

Listening on http://localhost:3000
```

### Create a new user

So far, you've been able to use LINC without "going on the internet". This is about to 
change, since you'll want to publish your site. Before you can publish your site, you'll
need to create a new user. Simply type the command `linc user create`. Next, you'll be
asked for your email address. After registering your email address, you'll receive the
credentials you need to use LINC online (these credentials are also saved in 
`~/.linc/credentials`). Please save these credentials in a safe place, since we cannot
retrieve them at any time. 

![alt text](https://cloud.githubusercontent.com/assets/468748/25796953/032889a2-340e-11e7-81c3-1d5fef8f0a9d.png "linc user create")

Should you ever run into trouble, just send and email to `help@bitgenics.io`.)

### Publishing your site

In order to actually use your site, you'll need to publish it. Publishing is as easy as
running `linc publish`. This will create a zip-file of your `dist` directory, and upload 
it to our servers. Depending on your internet connection, this may take a few moments. 

#### When this is the first time you publish

The very first time you run this command, you'll be asked the name of your site. This name
must be unique, but we check anyway.  

![alt text](https://cloud.githubusercontent.com/assets/468748/26051194/03b3ee9e-3994-11e7-92c3-21db73f3cabd.png "linc publish")

LINC will now show you the changes that will be made to `package.json`.

![alt text](https://cloud.githubusercontent.com/assets/468748/26051201/0bc388ba-3994-11e7-9111-44f627b1993c.png "linc publish")

Finally, LINC will ask if this looks okay. If not, press N, No, or Ctrl-C, and the command will terminate. Otherwise, type Y (or Enter). 

![alt text](https://cloud.githubusercontent.com/assets/468748/26051212/12556e8c-3994-11e7-9dfb-6aacc198bc7c.png "linc publish")

LINC will ask you for a description, then contact our servers to set up your site. You'll get
an error message if anything goes wrong, but otherwise it will give you the site URL.

#### When you've published before

If you've published your site before, all we need is a description of your deployment. It is
useful to provide such a description, since it will make the release process much easier.

After authorisation and entering the description, your site will be uploaded immediately. 
When the upload has finished, you'll be given the URL to access your site, exactly as
described before. 

![alt text](https://cloud.githubusercontent.com/assets/468748/26049248/e5bce190-398c-11e7-9900-d68c90b1fc9b.png "linc deploy")

## Advanced LINC options

In order to use more advanced options that LINC offers, you need to set up your site within our back end. 

### Setting up your site for advanced usage

This is achieved by running the command `linc site create`. This will run you through a couple of questions:

![alt text](https://cloud.githubusercontent.com/assets/468748/26186043/6140f71c-3bc1-11e7-9ada-d2e11f091762.png "linc site create")

If you haven't already entered a site name, you will be asked to enter one here. This won't be necessary if you have already published your site in an earlier stage. Other questions you will be asked are a site description, the viewer protocol (http or https), a directory containing error pages, and optional custom domains. If an errors directory doesn't exist yet, we'll create one for you and put templates in there. Please add this directory to your repository. 

When you accept the provided information, a site will be created for you in the back end, and your package.json will be updated if needed. More importantly, you will be given a site-specific URL which you should use for setting up any custom domains you have provided (or will provide). This URL has the form `prod.linc-demo.client.linc.sh`, and you should use it as a CNAME destination for your custom domain in DNS. 

![alt text](https://cloud.githubusercontent.com/assets/468748/26186046/67b30f18-3bc1-11e7-8611-bc13753dbe1a.png "linc site create") 

### Custom domains

You can add custom domains during setup (when you publish your site for the first time)
or at a later time. If you hadn't added custom domains yet, you can use `linc domain add` 
to add one. This command will add a custom domain to your site. Also, it will trigger 
sending an email (or emails if you have multiple custom domains) to validate an SSL 
Certificate. Make sure to validate the SSL Certificate in order to enable a secure 
connection with your site using custom domains. 

![alt text](https://cloud.githubusercontent.com/assets/468748/25605433/53a1a33a-2f3d-11e7-945f-5f837eb3712a.png
 "linc domain add")

To see what domains are available for your site, run `linc domain list`.

### Release a version for your site

Releasing a new version for your site, means coupling a certain deployment (based on its
unique deployment ID) with a custom domain you've added. Simply run `linc site release` and 
answer a few questions: a) the domain(s) to release to and b) which deployment key to use.

Here's an example:

```
$ linc site release

If you experience any problems or have any questions 
while using LINC, please email us at help@bitgenics.io.

Here are the most recent domains for linc-demo:
     A) apps.linc-demo.io
     B) demo.linc-demo.io

You can select one or more domains to release (using the same deployment key).
Simply type the letters associated with all the domains you want to release,
like so: A B E. Simply press <Enter> if you want to release the most recently
added domain name.

Domain name(s) for release: (A) B

Here are the most recent deployments for coffee-bean-ninja:
     A) 8fff3454  Changed title
     B) fd32a680  Test deployment
     C) 9432c41a  Test the spinner functionality
Deployment key for release: (A) A

Release(s) successfully created.
```

Once you've released to a certain custom domain, you can use that domain for your site. 
If you want to release again, simply re-run `linc site release`, and choose a different 
deployment key. 

Please note that the latest deployment of your site can always be found at the special
site url `https://<site-name>.dk.linc-app.co`.

### Integrate LINC in your Slack

If you are using Slack, you might want to consider integration LINC with your Slack. This will
give you updates of what's happening with your site in a channel of your choice. In the future,
it will enable you to control the LINC workflow from within Slack, how cool is that? 

To integrate LINC in your Slack, simply issue the following command:

```linc slack authorise```

This command will fetch a unique URL that will open automatically in your browser and redirects
you to Slack. (In case the link doesn't open automatically, just click it like you would any
other link inside a console.) Choose the channel you want to integrate into, and accept your 
settings. 

![linc-slack](https://user-images.githubusercontent.com/468748/28859545-76019526-778a-11e7-9698-11ffc329e836.png "Start Slack integration")

If you are already authorised, you'll be asked if you want to authorise again. At this time, 
there's not much point in doing so, but there's also no harm. So don't worry if you do authorise
again, it won't break anything.

After you've authorised LINC to be used inside your Slack, you will be directed to a special
web page indicating whether the integration succeeded or not. 

![slack-succeeded](https://user-images.githubusercontent.com/468748/28859599-d8a5dd18-778a-11e7-9e6c-6fbfc7bbf22b.png "Slack integration successful")

From now on, you'll see updates about deployments and releases in your Slack. 

### Integrate LINC with GitHub or Bitbucket (from version 1.3.0)

You can now integrate LINC with your favourite Version Control System (VCS). Well, if your favourite VCS is GitHub or Bitbucket, that is. For most, that will be the case. Integrating LINC with your VCS means you can use the automatic build feature that LINC. By setting up a webhook that triggers upon a `git push` you can tell LINC to start building and deploying a new version immediately. Please note that it is very useful to integrate LINC with Slack first, so you will get messages about its progress.

Integrating LINC with your VCS happens in two steps. First, you authorise (using OAuth2) LINC to access your VCS. Next, you set up a webhook for automatically building and deploying your project.

#### Authorise your VCS

For GitHub, run the following command:

```linc vcs authorise github```

For Bitbucket, run the following command:

```linc vcs authorise bitbucket```

This command will fetch a specially crafted URL that will be opened automatically in your browser. If this doesn't happen, simply use the URL shown in console (either click it or copy-paste into your browser). 

You will now be directed to a page in your VCS asking you to grant LINC access to a) your repositories and b) webhooks. Please note that for Bitbucket we only ask for read access, but for GitHub we unfortunately have to ask for read-write access.

You will have to allow access, then click 'Next'. You will now be directed back to a special LINC page that will show whether or not the integration was successful. After integrating LINC and your VCS, you can easily revoke access for LINC in your VCS. Please follow the pointers your VCS provides. 

Please note that there is no harm in reauthorising LINC while it is already authorised. 

#### Set up a webhook

For GitHub, run the following command:

```linc vcs hook github create```

For Bitbucket, run the following command:

```linc vcs hook bitbucket create```

![slack-succeeded](https://user-images.githubusercontent.com/468748/29305935-c0834886-81cd-11e7-8cd9-e3a6e4b6ba4a.png "Create a new webhook")

You will be asked the URL of your repository. We're fairly flexible with how that should look, but if you use the URL you'd use to clone the repository that will work just fine. Paste it in the console and press `<Enter>`.

After entering your repository's URL, we will automatically set up the webhook. Please note that setting up a new webhook for a site will overwrite the existing one. This should not be a problem however.

#### Deleting a webhook

Deleting an existing webhook is easy. For GitHub, run the following command:

```linc vcs hook github delete```

For Bitbucket, run the following command:

```linc vcs hook bitbucket delete```

![slack-succeeded](https://user-images.githubusercontent.com/468748/29305940-c6c5f84c-81cd-11e7-8821-da70f9a66ea5.png "Delete existing webhook")

### Create a webhook in GitHub (Alternative)

GitHub offers the possibility to create special access credentials if you want to allow someone (or some system) access to your repository. With LINC, you can use these credentials to set up a webhook that will allow automatic building and deploying. 

To create a new webhook, run the following command: 

```linc webhook create```

Next, enter your GitHub username and the special access token. LINC will explain how to get such an access token, but in short you can get it through the GitHub dashboard: create an access token by clicking on your profile picture in GitHub, selecting 'Settings', then 'Personal Access Tokens' at the left. _Make sure to copy your token before closing, you won't be able to see it ever again._ You should allow the scope **repo** for full access. For your peace of mind: you can always delete your token and create a new one. 

To delete the existing webhook, run the following command:

```linc webhook delete```

Please note that it is probably safer to set up your GitHub webhook using OAuth2 authorisation. Also, using OAuth2 prevents having to create your own passwords, and makes for a smoother experience. 

