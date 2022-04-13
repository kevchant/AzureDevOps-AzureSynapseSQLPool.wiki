Instead of using this repository you can create your own database project based on a dedicated SQL Pool and just use the YAML code in the template folder instead.

You find out how to create your own database project for an existing dedicated SQL Pool in a blog post I wrote called [Create a dacpac for an Azure Synapse Analytics dedicated SQL Pool using Azure Data Studio](https://www.kevinrchant.com/2021/06/03/create-a-dacpac-for-an-azure-synapse-analytics-dedicated-sql-pool-using-azure-data-studio/).

From there, you can look to synchronize the repository with a new repository in Azure DevOps. I covered this in detail in another blog post I wrote called [Create a dacpac for an Azure Synapse Analytics dedicated SQL Pool using Azure DevOps](https://www.kevinrchant.com/2021/06/10/create-a-dacpac-for-an-azure-synapse-analytics-dedicated-sql-pool-using-azure-devops/).

You can then add the yaml file in the **AzureDevOpsTemplates** folder in this repository to your new one. From there you can select it when creating a new pipeline. I go into more detail about how to do this in a blog post called [Connect a Database Project in Azure Repos to Azure Pipelines](https://www.kevinrchant.com/2022/03/28/connect-a-database-project-in-azure-repos-to-azure-pipelines/).

From there you can change the pipeline to deploy to your own environment.