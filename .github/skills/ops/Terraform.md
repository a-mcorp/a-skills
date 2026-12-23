<!-- This skills bundle has been generated using 'A-Skills' (https://github.com/a-mcorp/a-skills). -->
# Terraform Conventions

- Give new Resources locals for their names or groups of objects, following the patterns established in the working directory's files, repository or notes.
- Default Azure Terraform providers to AzureRM. Only consider AzAPI when AzureRM lacks significant feature coverage compared to AzAPI, or when switching to AzAPI requires little effort, because the object schemas of both providers are similar.
- Do not generate comments in the files 'outputs.tf', 'versions.tf' and 'variables.tf'.
