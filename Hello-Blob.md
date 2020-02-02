```ps
#Create subscription
New-AzResourceGroup -Name $($Name='HelloBlob';$Name) -Location $($Location='NorthCentralUS';$Location) -Verbose  #Create Resource Group 
#Create App service domain
```

<details>
  <summary>Storage</summary>
   
```ps
$Storage=New-AzStorageAccount -ResourceGroupName $Name -AccountName $Name.ToLower() -Location $Location -SkuName Standard_LRS -Verbose #Create storage account
Enable-AzStorageStaticWebsite -Context $Storage.Context -IndexDocument Index.HTML -ErrorDocument404Path Error.HTML -Verbose  #Enable static website hosting.
Set-AzStorageBlobContent -File C:\Temp\Index.HTML -Container `$web -Blob Index.HTML -Context $Storage.Context -Verbose  #Upload objects to the $web container from a source directory.
```
 </details>

<details>
  <summary>CDN</summary>

```ps
New-AzCdnProfile -ResourceGroupName $Name -ProfileName $Name -Location $Location -Sku Standard_Microsoft -Verbose  #CDN. create cdn profile. create cdn endpoint
$Hostname=$([System.Uri]$($Storage.PrimaryEndpoints.Web)).Host
New-AzCdnEndpoint -ResourceGroupName $Name -ProfileName $Name -Location $Location -EndpointName $Name -OriginName storagesite -OriginHostName $Hostname -OriginHostHeader $Hostname `
                  -IsHttpAllowed $false -IsHttpsAllowed $true -HttpsPort 443 -OptimizationType GeneralWebDelivery -Verbose
```
 </details>