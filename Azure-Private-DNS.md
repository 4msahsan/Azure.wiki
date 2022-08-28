Azure Private Dns
<pre>
mahsan@lnxmint:~/Downloads$ az network vnet create --name myAzureVNet --resource-group myResourceGroup \
> --location westus3 \
> --address-prefix 10.2.0.0/16 \
> --subnet-name backendSubnet \
> --subnet-prefixes 10.2.0.0/24
{
  "newVNet": {
    "addressSpace": {
      "addressPrefixes": [
        "10.2.0.0/16"
      ]
    },
    "bgpCommunities": null,
    "ddosProtectionPlan": null,
    "dhcpOptions": {
      "dnsServers": []
    },
    "enableDdosProtection": false,
    "enableVmProtection": null,
    "etag": "W/\"cff21189-d176-4261-acf7-1f512fcdc1c1\"",
    "id": "/subscriptions/2f1c5134-8ec1-4472-a3cc-8c30fc0372c8/resourceGroups/myResourceGroup/providers/Microsoft.Network/virtualNetworks/myAzureVNet",
    "location": "westus3",
    "name": "myAzureVNet",
    "provisioningState": "Succeeded",
    "resourceGroup": "myResourceGroup",
    "resourceGuid": "085d0356-681d-423f-aaf6-1fd4817420e0",
    "subnets": [
      {
        "addressPrefix": "10.2.0.0/24",
        "addressPrefixes": null,
        "delegations": [],
        "etag": "W/\"cff21189-d176-4261-acf7-1f512fcdc1c1\"",
        "id": "/subscriptions/2f1c5134-8ec1-4472-a3cc-8c30fc0372c8/resourceGroups/myResourceGroup/providers/Microsoft.Network/virtualNetworks/myAzureVNet/subnets/backendSubnet",
        "ipConfigurationProfiles": null,
        "ipConfigurations": null,
        "name": "backendSubnet",
        "natGateway": null,
        "networkSecurityGroup": null,
        "privateEndpointNetworkPolicies": "Disabled",
        "privateEndpoints": null,
        "privateLinkServiceNetworkPolicies": "Enabled",
        "provisioningState": "Succeeded",
        "purpose": null,
        "resourceGroup": "myResourceGroup",
        "resourceNavigationLinks": null,
        "routeTable": null,
        "serviceAssociationLinks": null,
        "serviceEndpointPolicies": null,
        "serviceEndpoints": null,
        "type": "Microsoft.Network/virtualNetworks/subnets"
      }
    ],
    "tags": {},
    "type": "Microsoft.Network/virtualNetworks",
    "virtualNetworkPeerings": []
  }
}
mahsan@lnxmint:~/Downloads$ 



mahsan@lnxmint:~/Downloads$ az network private-dns zone create -g myResourceGroup -n private.contoso.com
{
  "etag": "ed93f072-1b39-4b5a-8841-68e76b833abd",
  "id": "/subscriptions/2f1c5134-8ec1-4472-a3cc-8c30fc0372c8/resourceGroups/myresourcegroup/providers/Microsoft.Network/privateDnsZones/private.contoso.com",
  "location": "global",
  "maxNumberOfRecordSets": 25000,
  "maxNumberOfVirtualNetworkLinks": 1000,
  "maxNumberOfVirtualNetworkLinksWithRegistration": 100,
  "name": "private.contoso.com",
  "numberOfRecordSets": 1,
  "numberOfVirtualNetworkLinks": 0,
  "numberOfVirtualNetworkLinksWithRegistration": 0,
  "provisioningState": "Succeeded",
  "resourceGroup": "myresourcegroup",
  "tags": null,
  "type": "Microsoft.Network/privateDnsZones"
}

mahsan@lnxmint:~/Downloads$ az network private-dns link vnet create -g myresourcegroup -n MyDNSLink \
>    -z private.contoso.com -v myAzureVNet -e true
{
  "etag": "\"0200c8cc-0000-0100-0000-62e850690000\"",
  "id": "/subscriptions/2f1c5134-8ec1-4472-a3cc-8c30fc0372c8/resourceGroups/myresourcegroup/providers/Microsoft.Network/privateDnsZones/private.contoso.com/virtualNetworkLinks/mydnslink",
  "location": "global",
  "name": "mydnslink",
  "provisioningState": "Succeeded",
  "registrationEnabled": true,
  "resourceGroup": "myresourcegroup",
  "tags": null,
  "type": "Microsoft.Network/privateDnsZones/virtualNetworkLinks",
  "virtualNetwork": {
    "id": "/subscriptions/2f1c5134-8ec1-4472-a3cc-8c30fc0372c8/resourceGroups/myresourcegroup/providers/Microsoft.Network/virtualNetworks/myAzureVNet",
    "resourceGroup": "myresourcegroup"
  },
  "virtualNetworkLinkState": "InProgress"
}
mahsan@lnxmint:~/Downloads$ 


ahsan@lnxmint:~/Downloads$ az network private-dns zone list
[
  {
    "etag": "ed93f072-1b39-4b5a-8841-68e76b833abd",
    "id": "/subscriptions/2f1c5134-8ec1-4472-a3cc-8c30fc0372c8/resourceGroups/myresourcegroup/providers/Microsoft.Network/privateDnsZones/private.contoso.com",
    "location": "global",
    "maxNumberOfRecordSets": 25000,
    "maxNumberOfVirtualNetworkLinks": 1000,
    "maxNumberOfVirtualNetworkLinksWithRegistration": 100,
    "name": "private.contoso.com",
    "numberOfRecordSets": 1,
    "numberOfVirtualNetworkLinks": 0,
    "numberOfVirtualNetworkLinksWithRegistration": 0,
    "provisioningState": "Succeeded",
    "resourceGroup": "myresourcegroup",
    "tags": null,
    "type": "Microsoft.Network/privateDnsZones"
  }
]
mahsan@lnxmint:~/Downloads$ az network private-dns zone list -o table
ZoneName             ResourceGroup    RecordSets    MaxRecordSets    VirtualNetworkLinks    MaxVirtualNetworkLinks    VirtualNetworkLinksWithRegistration    MaxVirtualNetworkLinksWithRegistration    ProvisioningState
-------------------  ---------------  ------------  ---------------  ---------------------  ------------------------  -------------------------------------  ----------------------------------------  -------------------
private.contoso.com  myresourcegroup  1             25000            0                      1000                      0                                      100                                       Succeeded
mahsan@lnxmint:~/Downloads$ 

mahsan@lnxmint:~/Downloads$ az network private-dns zone list -g myresourcegroup
[
  {
    "etag": "ed93f072-1b39-4b5a-8841-68e76b833abd",
    "id": "/subscriptions/2f1c5134-8ec1-4472-a3cc-8c30fc0372c8/resourceGroups/myresourcegroup/providers/Microsoft.Network/privateDnsZones/private.contoso.com",
    "location": "global",
    "maxNumberOfRecordSets": 25000,
    "maxNumberOfVirtualNetworkLinks": 1000,
    "maxNumberOfVirtualNetworkLinksWithRegistration": 100,
    "name": "private.contoso.com",
    "numberOfRecordSets": 1,
    "numberOfVirtualNetworkLinks": 0,
    "numberOfVirtualNetworkLinksWithRegistration": 0,
    "provisioningState": "Succeeded",
    "resourceGroup": "myresourcegroup",
    "tags": null,
    "type": "Microsoft.Network/privateDnsZones"
  }
]

## Create VM CLI
mahsan@lnxmint:~/Downloads$ az vm create  -n myVM02  --admin-username mahsan  -g myresourcegroup  -l westus3  --subnet backendSubnet  --vnet-name myAzureVnet  --generate-ssh-keys --image Debian
{
  "fqdns": "",
  "id": "/subscriptions/2f1c5134-8ec1-4472-a3cc-8c30fc0372c8/resourceGroups/myresourcegroup/providers/Microsoft.Compute/virtualMachines/myVM02",
  "location": "westus3",
  "macAddress": "60-45-BD-C7-33-77",
  "powerState": "VM running",
  "privateIpAddress": "10.2.0.4",
  "publicIpAddress": "20.163.90.227",
  "resourceGroup": "myresourcegroup",
  "zones": ""
}
mahsan@lnxmint:~/Downloads


oot@myVM03:~# nslookup myVM02.private.contoso.com
Server:		168.63.129.16
Address:	168.63.129.16#53

Non-authoritative answer:
Name:	myVM02.private.contoso.com
Address: 10.2.0.4

###
Create an additional DNS record

###
mahsan@lnxmint:~/Downloads$ az network private-dns record-set a add-record -g myresourcegroup -z private.contoso.com -n db -a 10.2.0.4
{
  "aRecords": [
    {
      "ipv4Address": "10.2.0.4"
    }
  ],
  "etag": "1b69e0f9-46b8-4d37-a186-29f48851e532",
  "fqdn": "db.private.contoso.com.",
  "id": "/subscriptions/2f1c5134-8ec1-4472-a3cc-8c30fc0372c8/resourceGroups/myresourcegroup/providers/Microsoft.Network/privateDnsZones/private.contoso.com/A/db",
  "isAutoRegistered": false,
  "metadata": null,
  "name": "db",
  "resourceGroup": "myresourcegroup",
  "ttl": 3600,
  "type": "Microsoft.Network/privateDnsZones/A"
}
mahsan@lnxmint:~/Downloads$ 

hsan@lnxmint:~/Downloads$ az network private-dns record-set list -g myresourcegroup -z private.contoso.com
[
  {
    "etag": "503112ad-c268-4af3-8b45-d9fb2d800dad",
    "fqdn": "private.contoso.com.",
    "id": "/subscriptions/2f1c5134-8ec1-4472-a3cc-8c30fc0372c8/resourceGroups/myresourcegroup/providers/Microsoft.Network/privateDnsZones/private.contoso.com/SOA/@",
    "isAutoRegistered": false,
    "metadata": null,
    "name": "@",
    "resourceGroup": "myresourcegroup",
    "soaRecord": {
      "email": "azureprivatedns-host.microsoft.com",
      "expireTime": 2419200,
      "host": "azureprivatedns.net",
      "minimumTtl": 10,
      "refreshTime": 3600,
      "retryTime": 300,
      "serialNumber": 1
    },
    "ttl": 3600,
    "type": "Microsoft.Network/privateDnsZones/SOA"
  },
  {
    "aRecords": [
      {
        "ipv4Address": "10.2.0.4"
      }
    ],
    "etag": "1b69e0f9-46b8-4d37-a186-29f48851e532",
    "fqdn": "db.private.contoso.com.",
    "id": "/subscriptions/2f1c5134-8ec1-4472-a3cc-8c30fc0372c8/resourceGroups/myresourcegroup/providers/Microsoft.Network/privateDnsZones/private.contoso.com/A/db",
    "isAutoRegistered": false,
    "metadata": null,
    "name": "db",
    "resourceGroup": "myresourcegroup",
    "ttl": 3600,
    "type": "Microsoft.Network/privateDnsZones/A"
  },
  {
    "aRecords": [
      {
        "ipv4Address": "10.2.0.4"
      }
    ],
    "etag": "fb2db3e7-1c73-49a6-8f52-a6f5604e2e94",
    "fqdn": "myvm02.private.contoso.com.",
    "id": "/subscriptions/2f1c5134-8ec1-4472-a3cc-8c30fc0372c8/resourceGroups/myresourcegroup/providers/Microsoft.Network/privateDnsZones/private.contoso.com/A/myvm02",
    "isAutoRegistered": true,
    "metadata": null,
    "name": "myvm02",
    "resourceGroup": "myresourcegroup",
    "ttl": 10,
    "type": "Microsoft.Network/privateDnsZones/A"
  },
  {
    "aRecords": [
      {
        "ipv4Address": "10.2.0.5"
      }
    ],
    "etag": "f625b16d-8b72-4ab9-9d43-01698fdd032a",
    "fqdn": "myvm03.private.contoso.com.",
    "id": "/subscriptions/2f1c5134-8ec1-4472-a3cc-8c30fc0372c8/resourceGroups/myresourcegroup/providers/Microsoft.Network/privateDnsZones/private.contoso.com/A/myvm03",
    "isAutoRegistered": true,
    "metadata": null,
    "name": "myvm03",
    "resourceGroup": "myresourcegroup",
    "ttl": 10,
    "type": "Microsoft.Network/privateDnsZones/A"
  }
]
mahsan@lnxmint:~/Downloads$ 

mahsan@lnxmint:~/Downloads$ az network private-dns record-set list -g myresourcegroup -z private.contoso.com -o table
Name    ResourceGroup    Ttl    Type    AutoRegistered    Metadata
------  ---------------  -----  ------  ----------------  ----------
@       myresourcegroup  3600   SOA     False
db      myresourcegroup  3600   A       False
myvm02  myresourcegroup  10     A       True
myvm03  myresourcegroup  10     A       True
mahsan@lnxmint:~/Downloads$ 

### 
Create an Azure DNS zone and record using Azure CLI

$ az group create --name msaResourceGroup --location westus3
{
  "id": "/subscriptions/2f1c5134-8ec1-4472-a3cc-8c30fc0372c8/resourceGroups/msaResourceGroup",
  "location": "westus3",
  "managedBy": null,
  "name": "msaResourceGroup",
  "properties": {
    "provisioningState": "Succeeded"
  },
  "tags": null,
  "type": "Microsoft.Resources/resourceGroups"
}

###
mahsan@lnxmint:~/Downloads$ az network dns zone create -g msaResourceGroup -n contoso.xyz
{
  "etag": "add07d7b-b3f1-48cd-a1ec-ab945b0d979b",
  "id": "/subscriptions/2f1c5134-8ec1-4472-a3cc-8c30fc0372c8/resourceGroups/msaresourcegroup/providers/Microsoft.Network/dnszones/contoso.xyz",
  "location": "global",
  "maxNumberOfRecordSets": 10000,
  "name": "contoso.xyz",
  "nameServers": [
    "ns1-38.azure-dns.com.",
    "ns2-38.azure-dns.net.",
    "ns3-38.azure-dns.org.",
    "ns4-38.azure-dns.info."
  ],
  "numberOfRecordSets": 2,
  "registrationVirtualNetworks": null,
  "resolutionVirtualNetworks": null,
  "resourceGroup": "msaresourcegroup",
  "tags": {},
  "type": "Microsoft.Network/dnszones",
  "zoneType": "Public"
}
mahsan@lnxmint:~/Downloads$ 


az network dns record-set a add-record -g msaresourcegroup -z contoso.xyz -n www -a 10.10.10.10
The record set doesn't exist and is automatically created. In the future, an extra argument will be supported to confirm this auto creation.
{
  "arecords": [
    {
      "ipv4Address": "10.10.10.10"
    }
  ],
  "etag": "45526c1b-7366-43e3-b51a-fdef1a2c38c2",
  "fqdn": "www.contoso.xyz.",
  "id": "/subscriptions/2f1c5134-8ec1-4472-a3cc-8c30fc0372c8/resourceGroups/msaresourcegroup/providers/Microsoft.Network/dnszones/contoso.xyz/A/www",
  "metadata": null,
  "name": "www",
  "provisioningState": "Succeeded",
  "resourceGroup": "msaresourcegroup",
  "targetResource": {
    "id": null
  },
  "ttl": 3600,
  "type": "Microsoft.Network/dnszones/A"
}
mahsan@lnxmint:~/Downloads$ 

mahsan@lnxmint:~/Downloads$ az network dns record-set list -g msaresourcegroup -z contoso.xyz
[
  {
    "etag": "844de651-3b75-4937-a629-21f74ec28aa6",
    "fqdn": "contoso.xyz.",
    "id": "/subscriptions/2f1c5134-8ec1-4472-a3cc-8c30fc0372c8/resourceGroups/msaresourcegroup/providers/Microsoft.Network/dnszones/contoso.xyz/NS/@",
    "metadata": null,
    "name": "@",
    "nsRecords": [
      {
        "nsdname": "ns1-38.azure-dns.com."
      },
      {
        "nsdname": "ns2-38.azure-dns.net."
      },
      {
        "nsdname": "ns3-38.azure-dns.org."
      },
      {
        "nsdname": "ns4-38.azure-dns.info."
      }
    ],
    "provisioningState": "Succeeded",
    "resourceGroup": "msaresourcegroup",
    "targetResource": {
      "id": null
    },
    "ttl": 172800,
    "type": "Microsoft.Network/dnszones/NS"
  },
  {
    "etag": "32a830ae-602d-43eb-99ba-8141ade42d96",
    "fqdn": "contoso.xyz.",
    "id": "/subscriptions/2f1c5134-8ec1-4472-a3cc-8c30fc0372c8/resourceGroups/msaresourcegroup/providers/Microsoft.Network/dnszones/contoso.xyz/SOA/@",
    "metadata": null,
    "name": "@",
    "provisioningState": "Succeeded",
    "resourceGroup": "msaresourcegroup",
    "soaRecord": {
      "email": "azuredns-hostmaster.microsoft.com",
      "expireTime": 2419200,
      "host": "ns1-38.azure-dns.com.",
      "minimumTtl": 300,
      "refreshTime": 3600,
      "retryTime": 300,
      "serialNumber": 1
    },
    "targetResource": {
      "id": null
    },
    "ttl": 3600,
    "type": "Microsoft.Network/dnszones/SOA"
  },
  {
    "arecords": [
      {
        "ipv4Address": "10.10.10.10"
      }
    ],
    "etag": "45526c1b-7366-43e3-b51a-fdef1a2c38c2",
    "fqdn": "www.contoso.xyz.",
    "id": "/subscriptions/2f1c5134-8ec1-4472-a3cc-8c30fc0372c8/resourceGroups/msaresourcegroup/providers/Microsoft.Network/dnszones/contoso.xyz/A/www",
    "metadata": null,
    "name": "www",
    "provisioningState": "Succeeded",
    "resourceGroup": "msaresourcegroup",
    "targetResource": {
      "id": null
    },
    "ttl": 3600,
    "type": "Microsoft.Network/dnszones/A"
  }
]
mahsan@lnxmint:~/Downloads$ 

mahsan@lnxmint:~/Downloads$ az network dns record-set list -g msaresourcegroup -z contoso.xyz -o table
Fqdn              Name    ProvisioningState    ResourceGroup     Ttl
----------------  ------  -------------------  ----------------  ------
contoso.xyz.      @       Succeeded            msaresourcegroup  172800
contoso.xyz.      @       Succeeded            msaresourcegroup  3600
www.contoso.xyz.  www     Succeeded            msaresourcegroup  3600
mahsan@lnxmint:~/Downloads$ 


mahsan@lnxmint:~/Downloads$ az network dns record-set ns show --resource-group msaresourcegroup --zone-name contoso.xyz --name @ -o table
Fqdn          Name    ProvisioningState    ResourceGroup     Ttl
------------  ------  -------------------  ----------------  ------
contoso.xyz.  @       Succeeded            msaresourcegroup  172800
mahsan@lnxmint:~/Downloads$ 

###
mahsan@lnxmint:~/Downloads$ az network dns record-set ns show --resource-group msaresourcegroup --zone-name contoso.xyz --name @ -o table
Fqdn          Name    ProvisioningState    ResourceGroup     Ttl
------------  ------  -------------------  ----------------  ------
contoso.xyz.  @       Succeeded            msaresourcegroup  172800
mahsan@lnxmint:~/Downloads$ nslookup www.contoso.xyz ns1-38.azure-dns.com
Server:		ns1-38.azure-dns.com
Address:	150.171.10.38#53

Name:	www.contoso.xyz
Address: 10.10.10.10

mahsan@lnxmint:~/Downloads$ 

</pre>















