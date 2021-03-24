# Usage problems

## Problem: **`401 Unauthorized`**

When try use any **.NET** command like `dotnet restore` or `nuget restore`, you've got an error similar to this:

```bash
error: Response status code does not indicate success: 401 (Unauthorized).
```

To fix this, try to do the steps below:

1. Generate a **personal access token** (PAT) 

> Follow the steps like described in [Microsoft: Use personal access tokens](https://docs.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate?view=azure-devops&tabs=preview-page)

After generate a personal token, probably you will have something like this in the grid list: 

- A token generated automatically by Azure pipeline, and...
- Your created token. In this example below, it's called: `Azure Artifacts Local Desktop`

![azure-token.png](/.attachments/azure-token-b01f83dc-d50f-46f1-971d-8bb83fbab0bb.png)


2. Register a FEED with personal access token

> Follow the steps like described in [Microsoft: Add a feed to NuGet 2](https://docs.microsoft.com/en-us/azure/devops/artifacts/nuget/nuget-exe?view=azure-devops#add-a-feed-to-nuget-2)

After that, you will se these changes stored in a file in your **USER** scope called `nuget.config`, in the path:

- **Windows:** %appdata%\NuGet\NuGet.Config
- **Mac/Linux:** ~/.config/NuGet/NuGet.Config

### nuget.config file
![image.png](/.attachments/image-5ce297f3-136a-4be1-a26c-007a2233d490.png)

### References

- **Link 1:** [Use private Azure DevOps NuGet package feeds with the .NET Core CLI](https://blog.rsuter.com/how-to-use-a-private-vsts-nuget-package-feed-with-the-net-core-cli/)
- **Link 2:** [Use NuGet with Azure DevOps Services feeds](https://docs.microsoft.com/en-us/azure/devops/artifacts/nuget/nuget-exe?view=azure-devops)
- **Link 3:** [Use personal access token](https://docs.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate?view=azure-devops&tabs=preview-page)
- Link 4: [Common NuGet configurations](https://docs.microsoft.com/en-us/nuget/consume-packages/configuring-nuget-behavior)