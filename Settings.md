# AzureStorageConnectionString
Create a new (or using an existing) Azure storage account. This connection string can be obtained from the Azure portal -> Storage Account -> Access Keys.  Copy the connection string and paste it into the AzureStorageConnectionString setting.

`<add key="AzureStorageConnectionString" value="DefaultEndpointsProtocol=https;AccountName=**your storage account name **;AccountKey=**your storage account key**;EndpointSuffix=core.windows.net"/>`

# AzureStorageContainerName
you can make up any container name (e.g. awsbilling).  this should be a valid container name (e.g. lowercase).  If you change this setting (e.g. awsbillingnew) then none of the files will exist in the container, and all files will be copied again.  This is useful for testing.

`<add key="AzureStorageContainerName" value="awsbilling"/>`
 
# AWS_SETTINGS
The AWS settings are complex it was a bad design decision on my part to store the AWS config as a json string, and then deserialize the string to get hold of the settings - Visual studio objects to quote symbols and therefore the json is punctuated with &quot; yuk.  that's just the way it is at the moment.  I will raise an issue to change this.

The AWS settings are described by example below:

`{`

`"Accounts": [{`

		"AccountId": "**AWS Account 1**",

		"AccessKey": "**AWS Access Key 1**",

		"SecretAccessKey": "**AWS Secret Access Key 1**",

		"Buckets": [{

			"Name": "**account 1 bucket name 1**",

			"Region": "EUWest1",

			"Patterns": ["-aws-billing-detailed-line-items-with-resources-and-tags-AWSMarketplace-", "-aws-billing-detailed-line-items-with-resources-and-tags-"]
		}, {
			"Name": "**account 1 bucket name 2**",
			"Region": "EUWest2",
			"Patterns": ["aws-billing-detailed-line-items-with-resources-and-tags", "aws-billing-csv"]
		}]
	}, {
		"AccountId": "**AWS Account 2**",
		"AccessKey": "**AWS Access Key 2**",
		"SecretAccessKey": "**AWS Secret Access Key 2**",
		"Buckets": [{
			"Name": "**account 2 bucket name 1**",
			"Region": "EUWest1",
			"Patterns": ["aws-billing-detailed-line-items-with-resources-and-tags"]
		}]
	}],
	"Description": "AWSBillingtoAzureBlob AWS Settings for testing using Nicks AWS account"} 

