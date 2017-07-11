# Running from Visual Studio

If you want to download the project and run it from Visual Studio (recommended for debugging to confirm your settings are correct), then simply download clone, fork or download the code and open the solution within Visual Studio.

Open app.config and you will find all settings are referenced externally in a text file.  I keep this file in a dropbox folder to ensure it is never added to my project (and is also available when I create a new development machine.

`<appSettings file="C:\Users\nhill\Dropbox\Settings Files\AWSBillingToAzureBlob.settings.config">`

`<add key="runMode" value="INTERACTIVE"/>  `

`</appSettings>`

You can choose any location and name for your settings file.

(The runMode setting simply controls the degree of console interaction.  This is useful when debugging.  Any value other than INTERACTIVE signifies that the job is running in batch)
