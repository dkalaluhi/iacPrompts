Below is a **demo-safe, production-style Terraform project** for **Cisco DNA Center / Cisco Catalyst Center** using **dummy values only**.

  

Cisco has shifted current Terraform documentation and provider naming toward **Catalyst Center**, including the CiscoDevNet/catalystcenter provider. The provider interacts with Catalyst Center via REST API, and Cisco’s public repo says it has been tested with Catalyst Center 2.3.7.9 and 2.3.7.10. Cisco’s docs and registry snippets also show resources for **sites**, **IP pools**, **discovery**, and credentials objects. 

  

One important caveat for a customer-facing demo: the provider surface is evolving, and exact attribute names can vary a bit by pinned provider version. The structure below is built around the **current provider naming and documented resource patterns**, but you should validate exact arguments against the provider version you pin before using it in a live environment. 

---

## **Example project directory tree**

```
terraform-dnac-demo/
├── versions.tf
├── providers.tf
├── variables.tf
├── locals.tf
├── main.tf
├── outputs.tf
├── terraform.tfvars.example
└── modules/
    ├── common/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    ├── sites/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    ├── network_settings/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    └── device_onboarding/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

---

## **versions.tf**

```
terraform {
  required_version = ">= 1.6.0"

  required_providers {
    catalystcenter = {
      source  = "CiscoDevNet/catalystcenter"
      version = "~> 0.5.6"
    }
  }
}
```

---

## **providers.tf**

```
provider "catalystcenter" {
  # Demo-safe placeholder values only.
  username = var.dnac_username
  password = var.dnac_password
  url      = var.dnac_url
  insecure = var.dnac_insecure
}
```

---

## **variables.tf**

```
variable "dnac_url" {
  description = "Cisco DNAC / Catalyst Center base URL"
  type        = string
  default     = "https://dnac-demo.example.invalid"
}

variable "dnac_username" {
  description = "Cisco DNAC / Catalyst Center username"
  type        = string
  sensitive   = true
}

variable "dnac_password" {
  description = "Cisco DNAC / Catalyst Center password"
  type        = string
  sensitive   = true
}

variable "dnac_insecure" {
  description = "Skip certificate validation in the demo lab"
  type        = bool
  default     = true
}

variable "global_site_root" {
  description = "Top-level site hierarchy root"
  type        = string
  default     = "Global"
}

variable "regions" {
  description = "Small enterprise site model for the demo"
  type = map(object({
    area_name      = string
    building_name  = string
    country        = string
    latitude       = number
    longitude      = number
    floor_name     = string
    floor_number   = number
    rf_model       = string
    width          = number
    length         = number
    height         = number
    units          = string
  }))
}

variable "ip_pools" {
  description = "Demo IP pools for DNAC design workflows"
  type = map(object({
    site_path        = string
    cidr             = string
    gateway          = string
    dhcp_server_ips  = list(string)
    dns_server_ips   = list(string)
  }))
}

variable "design_services" {
  description = "Reusable service settings modeled as inputs for demo design"
  type = object({
    dns_servers    = list(string)
    ntp_servers    = list(string)
    syslog_servers = list(string)
    snmp_ro        = string
    dhcp_servers   = list(string)
    aaa_servers    = list(string)
  })
}

variable "discovery_job" {
  description = "Discovery job definition for onboarding demo devices"
  type = object({
    name             = string
    discovery_type   = string
    ip_address_list  = string
    protocol_order   = list(string)
  })
}

variable "cli_credential" {
  description = "CLI credential used for discovery"
  type = object({
    description = string
    username    = string
    password    = string
  })
  sensitive = true
}

variable "snmpv2_read_credential" {
  description = "SNMPv2 read credential used for discovery"
  type = object({
    description = string
    community   = string
  })
  sensitive = true
}

variable "demo_devices" {
  description = "Inventory-style placeholders to show intent in outputs and handoff"
  type = list(object({
    hostname   = string
    mgmt_ip    = string
    site_path  = string
    role       = string
  }))
}
```

---

## **locals.tf**

```
locals {
  project_name = "dnac-enterprise-demo"

  common_tags = {
    project     = local.project_name
    environment = "demo"
    owner       = "network-automation-team"
    note        = "All values are placeholders only"
  }
}
```

---

## **main.tf**

```
module "common" {
  source = "./modules/common"

  project_name     = local.project_name
  global_site_root = var.global_site_root
  design_services  = var.design_services
  common_tags      = local.common_tags
}

module "sites" {
  source = "./modules/sites"

  global_site_root = module.common.global_site_root
  regions          = var.regions
}

module "network_settings" {
  source = "./modules/network_settings"

  ip_pools        = var.ip_pools
  design_services = module.common.design_services
  site_paths      = module.sites.site_paths
}

module "device_onboarding" {
  source = "./modules/device_onboarding"

  discovery_job            = var.discovery_job
  cli_credential           = var.cli_credential
  snmpv2_read_credential   = var.snmpv2_read_credential
  demo_devices             = var.demo_devices
  site_paths               = module.sites.site_paths
}
```

---

## **outputs.tf**

```
output "site_paths" {
  description = "Full site hierarchy paths created by the sites module"
  value       = module.sites.site_paths
}

output "building_paths" {
  description = "Building paths created for the demo"
  value       = module.sites.building_paths
}

output "floor_paths" {
  description = "Floor paths created for the demo"
  value       = module.sites.floor_paths
}

output "ip_pool_names" {
  description = "IP pools defined for the design workflow"
  value       = module.network_settings.ip_pool_names
}

output "design_services_summary" {
  description = "Service settings modeled for downstream DNAC workflows"
  value       = module.common.design_services
}

output "discovery_job_summary" {
  description = "Discovery configuration summary"
  value       = module.device_onboarding.discovery_job_summary
}

output "demo_inventory" {
  description = "Demo device placeholders associated with the onboarding module"
  value       = module.device_onboarding.demo_inventory
}
```

---

## **terraform.tfvars.example**

```
dnac_url      = "https://dnac-demo.example.invalid"
dnac_username = "demo_dnac_admin"
dnac_password = "DemoPassword123!"
dnac_insecure = true

global_site_root = "Global"

regions = {
  east = {
    area_name      = "AMER-EAST"
    building_name  = "NEW-YORK-HQ"
    country        = "United States"
    latitude       = 40.7128
    longitude      = -74.0060
    floor_name     = "FLOOR-01"
    floor_number   = 1
    rf_model       = "Drywall Office Only"
    width          = 120
    length         = 180
    height         = 12
    units          = "feet"
  }

  west = {
    area_name      = "AMER-WEST"
    building_name  = "SAN-JOSE-BRANCH"
    country        = "United States"
    latitude       = 37.3382
    longitude      = -121.8863
    floor_name     = "FLOOR-01"
    floor_number   = 1
    rf_model       = "Cubes And Walled Offices"
    width          = 100
    length         = 160
    height         = 12
    units          = "feet"
  }
}

ip_pools = {
  east_users = {
    site_path       = "Global/AMER-EAST/NEW-YORK-HQ"
    cidr            = "10.110.0.0/24"
    gateway         = "10.110.0.1"
    dhcp_server_ips = ["192.0.2.10"]
    dns_server_ips  = ["192.0.2.53", "192.0.2.54"]
  }

  west_users = {
    site_path       = "Global/AMER-WEST/SAN-JOSE-BRANCH"
    cidr            = "10.120.0.0/24"
    gateway         = "10.120.0.1"
    dhcp_server_ips = ["192.0.2.11"]
    dns_server_ips  = ["192.0.2.53", "192.0.2.54"]
  }
}

design_services = {
  dns_servers    = ["192.0.2.53", "192.0.2.54"]
  ntp_servers    = ["192.0.2.123", "192.0.2.124"]
  syslog_servers = ["192.0.2.200", "192.0.2.201"]
  snmp_ro        = "DEMO-SNMP-RO"
  dhcp_servers   = ["192.0.2.10", "192.0.2.11"]
  aaa_servers    = ["192.0.2.250", "192.0.2.251"]
}

discovery_job = {
  name            = "demo-campus-discovery"
  discovery_type  = "Range"
  ip_address_list = "198.51.100.10-198.51.100.30"
  protocol_order  = ["ssh", "snmpv2c"]
}

cli_credential = {
  description = "Demo CLI credential for onboarding"
  username    = "demo_device_admin"
  password    = "DemoDevicePassword123!"
}

snmpv2_read_credential = {
  description = "Demo SNMPv2 read community"
  community   = "DEMO-RO-COMMUNITY"
}

demo_devices = [
  {
    hostname  = "edge-sw-01.demo.example.invalid"
    mgmt_ip   = "198.51.100.11"
    site_path = "Global/AMER-EAST/NEW-YORK-HQ/FLOOR-01"
    role      = "access-switch"
  },
  {
    hostname  = "edge-sw-02.demo.example.invalid"
    mgmt_ip   = "198.51.100.12"
    site_path = "Global/AMER-WEST/SAN-JOSE-BRANCH/FLOOR-01"
    role      = "access-switch"
  }
]
```

---

# **Module:** 

# **modules/common**

  

## **modules/common/variables.tf**

```
variable "project_name" {
  type = string
}

variable "global_site_root" {
  type = string
}

variable "design_services" {
  type = object({
    dns_servers    = list(string)
    ntp_servers    = list(string)
    syslog_servers = list(string)
    snmp_ro        = string
    dhcp_servers   = list(string)
    aaa_servers    = list(string)
  })
}

variable "common_tags" {
  type = map(string)
}
```

## **modules/common/main.tf**

```
locals {
  normalized_project_name = lower(replace(var.project_name, "_", "-"))
}

# This module intentionally contains no provider resources.
# It centralizes reusable naming, service intent, and metadata
# so other modules stay clean and easier to scale.

output "project_name" {
  value = local.normalized_project_name
}

output "global_site_root" {
  value = var.global_site_root
}

output "design_services" {
  value = var.design_services
}

output "common_tags" {
  value = var.common_tags
}
```

## **modules/common/outputs.tf**

```
output "project_name" {
  value = local.normalized_project_name
}

output "global_site_root" {
  value = var.global_site_root
}

output "design_services" {
  value = var.design_services
}

output "common_tags" {
  value = var.common_tags
}
```

---

# **Module:** 

# **modules/sites**

  

## **modules/sites/variables.tf**

```
variable "global_site_root" {
  type = string
}

variable "regions" {
  type = map(object({
    area_name      = string
    building_name  = string
    country        = string
    latitude       = number
    longitude      = number
    floor_name     = string
    floor_number   = number
    rf_model       = string
    width          = number
    length         = number
    height         = number
    units          = string
  }))
}
```

## **modules/sites/main.tf**

```
resource "catalystcenter_area" "region" {
  for_each = var.regions

  name        = each.value.area_name
  parent_name = var.global_site_root
}

resource "catalystcenter_building" "building" {
  for_each = var.regions

  name        = each.value.building_name
  parent_name = "${var.global_site_root}/${each.value.area_name}"
  country     = each.value.country
  latitude    = each.value.latitude
  longitude   = each.value.longitude
}

resource "catalystcenter_floor" "floor" {
  for_each = var.regions

  name             = each.value.floor_name
  parent_name      = "${var.global_site_root}/${each.value.area_name}/${each.value.building_name}"
  floor_number     = each.value.floor_number
  rf_model         = each.value.rf_model
  width            = each.value.width
  length           = each.value.length
  height           = each.value.height
  units_of_measure = each.value.units
}
```

## **modules/sites/outputs.tf**

```
output "site_paths" {
  value = {
    for key, region in var.regions :
    key => {
      area_path     = "${var.global_site_root}/${region.area_name}"
      building_path = "${var.global_site_root}/${region.area_name}/${region.building_name}"
      floor_path    = "${var.global_site_root}/${region.area_name}/${region.building_name}/${region.floor_name}"
    }
  }
}

output "building_paths" {
  value = {
    for key, region in var.regions :
    key => "${var.global_site_root}/${region.area_name}/${region.building_name}"
  }
}

output "floor_paths" {
  value = {
    for key, region in var.regions :
    key => "${var.global_site_root}/${region.area_name}/${region.building_name}/${region.floor_name}"
  }
}

output "area_ids" {
  value = {
    for key, resource in catalystcenter_area.region :
    key => resource.id
  }
}

output "building_ids" {
  value = {
    for key, resource in catalystcenter_building.building :
    key => resource.id
  }
}

output "floor_ids" {
  value = {
    for key, resource in catalystcenter_floor.floor :
    key => resource.id
  }
}
```

---

# **Module:** 

# **modules/network_settings**

  

## **modules/network_settings/variables.tf**

```
variable "ip_pools" {
  type = map(object({
    site_path        = string
    cidr             = string
    gateway          = string
    dhcp_server_ips  = list(string)
    dns_server_ips   = list(string)
  }))
}

variable "design_services" {
  type = object({
    dns_servers    = list(string)
    ntp_servers    = list(string)
    syslog_servers = list(string)
    snmp_ro        = string
    dhcp_servers   = list(string)
    aaa_servers    = list(string)
  })
}

variable "site_paths" {
  type = map(any)
}
```

## **modules/network_settings/main.tf**

```
# This module demonstrates design-oriented resources.
# Exact schema details can vary by provider version, so this keeps
# the example readable and presentation-friendly.

resource "catalystcenter_ip_pool" "pool" {
  for_each = var.ip_pools

  name           = each.key
  site_path      = each.value.site_path
  ip_pool_cidr   = each.value.cidr
  gateway        = each.value.gateway
  dhcp_server_ips = each.value.dhcp_server_ips
  dns_server_ips  = each.value.dns_server_ips
}

# Service settings are modeled here as reusable intent, which can later feed
# templates, provisioning workflows, or additional DNAC resources as the
# provider surface expands.
locals {
  service_design_summary = {
    dns_servers    = var.design_services.dns_servers
    ntp_servers    = var.design_services.ntp_servers
    syslog_servers = var.design_services.syslog_servers
    dhcp_servers   = var.design_services.dhcp_servers
    aaa_servers    = var.design_services.aaa_servers
    snmp_ro        = var.design_services.snmp_ro
  }
}
```

## **modules/network_settings/outputs.tf**

```
output "ip_pool_names" {
  value = [for pool in catalystcenter_ip_pool.pool : pool.name]
}

output "ip_pool_ids" {
  value = {
    for key, resource in catalystcenter_ip_pool.pool :
    key => resource.id
  }
}

output "service_design_summary" {
  value = local.service_design_summary
}
```

---

# **Module:** 

# **modules/device_onboarding**

  

## **modules/device_onboarding/variables.tf**

```
variable "discovery_job" {
  type = object({
    name            = string
    discovery_type  = string
    ip_address_list = string
    protocol_order  = list(string)
  })
}

variable "cli_credential" {
  type = object({
    description = string
    username    = string
    password    = string
  })
  sensitive = true
}

variable "snmpv2_read_credential" {
  type = object({
    description = string
    community   = string
  })
  sensitive = true
}

variable "demo_devices" {
  type = list(object({
    hostname   = string
    mgmt_ip    = string
    site_path  = string
    role       = string
  }))
}

variable "site_paths" {
  type = map(any)
}
```

## **modules/device_onboarding/main.tf**

```
resource "catalystcenter_credentials_cli" "cli" {
  description = var.cli_credential.description
  username    = var.cli_credential.username
  password    = var.cli_credential.password
}

resource "catalystcenter_credentials_snmpv2_read" "snmpv2_ro" {
  description = var.snmpv2_read_credential.description
  community   = var.snmpv2_read_credential.community
}

resource "catalystcenter_discovery" "campus_discovery" {
  name            = var.discovery_job.name
  discovery_type  = var.discovery_job.discovery_type
  ip_address_list = var.discovery_job.ip_address_list
  protocol_order  = var.discovery_job.protocol_order

  # In a real project, these IDs would be wired to the exact credential fields
  # required by the provider version you pin.
  cli_credential_id         = catalystcenter_credentials_cli.cli.id
  snmpv2_read_credential_id = catalystcenter_credentials_snmpv2_read.snmpv2_ro.id
}

locals {
  inventory_index = {
    for device in var.demo_devices :
    device.hostname => {
      mgmt_ip   = device.mgmt_ip
      role      = device.role
      site_path = device.site_path
    }
  }
}
```

## **modules/device_onboarding/outputs.tf**

```
output "discovery_job_summary" {
  value = {
    name            = var.discovery_job.name
    discovery_type  = var.discovery_job.discovery_type
    ip_address_list = var.discovery_job.ip_address_list
    protocol_order  = var.discovery_job.protocol_order
  }
}

output "credential_ids" {
  value = {
    cli_id         = catalystcenter_credentials_cli.cli.id
    snmpv2_read_id = catalystcenter_credentials_snmpv2_read.snmpv2_ro.id
  }
  sensitive = true
}

output "demo_inventory" {
  value = local.inventory_index
}
```

---

## **Why this Terraform project is organized this way**

  

This layout keeps the project readable in a demo and scalable in real life:

- providers.tf and versions.tf isolate platform and provider lifecycle concerns.
    
- variables.tf and terraform.tfvars.example separate data from logic.
    
- modules/sites owns hierarchy.
    
- modules/network_settings owns design intent like IP pools and service values.
    
- modules/device_onboarding owns discovery and credentials.
    
- modules/common centralizes shared naming and reusable service inputs.
    

  

That kind of separation is exactly what makes Terraform easier to reuse across multiple sites, multiple business units, or multiple controller-managed domains.

---

## **Prerequisites**

  

You need Terraform and a Cisco Catalyst Center-compatible provider. Cisco’s current public provider naming is CiscoDevNet/catalystcenter, and Cisco’s repo says the provider has been tested with Catalyst Center 2.3.7.9 and 2.3.7.10. Registry snippets show provider configuration with username, password, url, and optional insecure HTTPS handling. 

  

A practical demo workflow is:

```
terraform init
terraform fmt
terraform validate
terraform plan -var-file=terraform.tfvars
```

For secure handling, prefer environment variables or a non-committed .tfvars file for secrets. Cisco’s older DNAC provider docs and SDK docs reference environment-variable patterns for controller URL, username, password, debug, and SSL verification, which is a useful pattern to preserve even in demo projects. 

---

## **Provider configuration notes**

  

The current public provider ecosystem around DNAC/Catalyst Center has both older and newer naming conventions. Cisco DevNet now publishes a CiscoDevNet/catalystcenter provider, while older documentation and repos also reference dnacenter and cisco-en-programmability provider namespaces. For a clean modern demo, I used the current CiscoDevNet/catalystcenter naming. 

---

## **Placeholder-values note**

  

Everything in the example is fake on purpose:

- DNAC URL / hostname
    
- usernames and passwords
    
- site hierarchy names
    
- IP pools and gateways
    
- DNS, NTP, syslog, SNMP, DHCP, AAA values
    
- discovery ranges
    
- device hostnames and IPs
    

  

The addresses use documentation-style or clearly non-production placeholder patterns suitable for customer presentations.

---

## **How this scales in a real environment**

  

The same structure can scale by adding:

- more regions in terraform.tfvars
    
- more buildings and floors per region
    
- environment overlays for dev / test / prod controllers
    
- remote state and CI/CD
    
- additional modules for templates, SDA, image management, credentials domains, and policy objects
    

  

Cisco’s public material and ecosystem examples already show site hierarchy, IP pool, and larger Network-as-Code style abstractions around Catalyst Center, which fits well with a modular Terraform operating model. 

---

## **Terraform vs. Ansible in a Cisco automation practice**

  

Terraform is best when you want **declarative lifecycle management** of controller-managed objects: “this site exists,” “this pool exists,” “this discovery object exists,” and Terraform tracks those objects in state.

  

Ansible is best when you want **procedural workflows and orchestration**: device-by-device actions, ordered changes, validation steps, day-0/day-1 runbooks, and multi-step operational automation.

  

A clean rule of thumb is:

- use **Terraform** for controller object models and resource lifecycle
    
- use **Ansible** for configuration workflows, orchestration, compliance runs, and operational tasks
    

  

In a mature Cisco practice, they often complement each other: Terraform defines the DNAC/Catalyst Center intent model, while Ansible handles execution-heavy workflows around devices and services. Cisco’s platform docs explicitly position Terraform, Ansible, and SDKs as repeatable automation options around Catalyst Center. 

  

If you want, I can also turn this into a **zipped project artifact** with the files laid out exactly as shown.