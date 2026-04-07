Below is a production-style **demo-safe** Ansible project for a **new Cisco IOS router** using **dummy values only**.

  

> **Important:** every hostname, IP, username, password, community string, ASN/process ID, and server address below is a **placeholder for demonstration only**.

---

# **Example project directory tree**

```
ansible-cisco-router-demo/
├── ansible.cfg
├── inventory/
│   └── hosts.yml
├── group_vars/
│   └── cisco_routers.yml
├── host_vars/
│   └── demo-rtr-01.yml
├── playbooks/
│   └── site-router-baseline.yml
└── roles/
    ├── system/
    │   ├── defaults/
    │   │   └── main.yml
    │   └── tasks/
    │       └── main.yml
    ├── interfaces/
    │   ├── defaults/
    │   │   └── main.yml
    │   └── tasks/
    │       └── main.yml
    ├── routing/
    │   ├── defaults/
    │   │   └── main.yml
    │   └── tasks/
    │       └── main.yml
    ├── security/
    │   ├── defaults/
    │   │   └── main.yml
    │   └── tasks/
    │       └── main.yml
    └── validation/
        └── tasks/
            └── main.yml
```

---

# **Prerequisites**

- Ansible installed on the control node
    
- SSH reachability from the Ansible control node to the router
    
- Cisco IOS device accessible with a bootstrap login
    
- A recent Ansible version that supports network collections cleanly
    
- Python environment with the Cisco collection installed
    

  

## **Required collections**

```
ansible-galaxy collection install cisco.ios ansible.netcommon
```

---

# **Sample** 

# **ansible.cfg**

```
[defaults]
inventory = ./inventory/hosts.yml
roles_path = ./roles
host_key_checking = False
retry_files_enabled = False
timeout = 30
stdout_callback = yaml
interpreter_python = auto_silent

[persistent_connection]
command_timeout = 60
connect_timeout = 60

[ssh_connection]
pipelining = True
```

---

# **Inventory example**

  

## **inventory/hosts.yml**

```
all:
  children:
    cisco_routers:
      hosts:
        demo-rtr-01:
          ansible_host: 198.51.100.10
```

---

# **Group variables example**

  

## **group_vars/cisco_routers.yml**

```
---
# Connection settings for Cisco IOS devices
ansible_connection: ansible.netcommon.network_cli
ansible_network_os: cisco.ios.ios
ansible_user: demo_admin
ansible_password: "DemoPassword123!"
ansible_become: true
ansible_become_method: enable
ansible_become_password: "DemoEnablePassword123!"

# Global demo settings
demo_domain_name: demo.example.invalid
demo_timezone_name: UTC
demo_timezone_offset_hours: 0

# SSH settings
demo_ssh_version: 2
demo_ssh_timeout: 60
demo_ssh_auth_retries: 2

# System services
demo_dns_servers:
  - 203.0.113.53
  - 203.0.113.54

demo_ntp_servers:
  - 192.0.2.100
  - 192.0.2.101

demo_syslog_servers:
  - 192.0.2.200
  - 192.0.2.201

demo_snmp_ro_community: DEMO-RO-COMMUNITY
demo_snmp_rw_community: DEMO-RW-COMMUNITY

# Management ACL sources
demo_mgmt_allowed_sources:
  - 192.0.2.50
  - 192.0.2.51

# Legacy / insecure service suppression
demo_disable_legacy_services:
  - no ip http server
  - no ip http secure-server
  - no service pad
  - no cdp run
  - no ip source-route
  - no ip bootp server
  - service password-encryption
```

---

# **Host variables example**

  

## **host_vars/demo-rtr-01.yml**

```
---
# Device identity
router_hostname: DEMO-RTR-01
router_motd_banner: |
  ******************************************************************
  * WARNING: DEMO DEVICE ONLY                                      *
  * This configuration uses dummy values for customer presentation *
  * Unauthorized access is prohibited                              *
  ******************************************************************

local_admin_user: demo_local_admin
local_admin_password: "DemoLocalAdminPassword!"
enable_secret: "DemoEnableSecretValue!"

# Interfaces
wan_interface:
  name: GigabitEthernet0/0
  description: WAN uplink to demo provider edge
  ip_address: 198.51.100.2
  netmask: 255.255.255.252

lan_interface:
  name: GigabitEthernet0/1
  description: LAN gateway for demo branch users
  ip_address: 10.10.10.1
  netmask: 255.255.255.0

# Routing
default_route:
  next_hop: 198.51.100.1

ospf_enabled: true
ospf_process_id: 100
ospf_router_id: 10.255.255.1
ospf_networks:
  - network: 10.10.10.0
    wildcard: 0.0.0.255
    area: 0
  - network: 198.51.100.0
    wildcard: 0.0.0.3
    area: 0
```

---

# **Main playbook**

  

## **playbooks/site-router-baseline.yml**

```
---
- name: Build baseline configuration for new Cisco IOS routers
  hosts: cisco_routers
  gather_facts: false

  vars:
    save_config_after_changes: true

  roles:
    - role: system
    - role: interfaces
    - role: routing
    - role: security
    - role: validation

  post_tasks:
    - name: Save running configuration to startup configuration
      cisco.ios.ios_config:
        save_when: modified
      when: save_config_after_changes
      tags:
        - save
```

---

# **Role: system**

  

## **roles/system/defaults/main.yml**

```
---
demo_domain_name: demo.example.invalid
demo_timezone_name: UTC
demo_timezone_offset_hours: 0

demo_dns_servers: []
demo_ntp_servers: []
demo_syslog_servers: []

demo_ssh_version: 2
demo_ssh_timeout: 60
demo_ssh_auth_retries: 2

router_hostname: DEMO-ROUTER
router_motd_banner: |
  Authorized access only.

local_admin_user: demo_admin
local_admin_password: "DemoPassword123!"
enable_secret: "DemoEnableSecret!"
```

## **roles/system/tasks/main.yml**

```
---
# This role handles core system identity, management services,
# and foundational device settings appropriate for a new router.

- name: Configure hostname and domain name
  cisco.ios.ios_config:
    lines:
      - "hostname {{ router_hostname }}"
      - "ip domain name {{ demo_domain_name }}"
  tags:
    - system

- name: Configure MOTD banner
  cisco.ios.ios_config:
    banner: motd
    text: "{{ router_motd_banner }}"
  tags:
    - system

- name: Configure local admin account
  cisco.ios.ios_config:
    lines:
      - "username {{ local_admin_user }} privilege 15 secret {{ local_admin_password }}"
  tags:
    - system
    - aaa

- name: Configure encrypted enable secret
  cisco.ios.ios_config:
    lines:
      - "enable secret {{ enable_secret }}"
  tags:
    - system
    - aaa

- name: Configure timezone
  cisco.ios.ios_config:
    lines:
      - "clock timezone {{ demo_timezone_name }} {{ demo_timezone_offset_hours }}"
  tags:
    - system
    - time

- name: Configure DNS name servers
  cisco.ios.ios_config:
    lines: "{{ demo_dns_servers | map('regex_replace', '^(.*)$', 'ip name-server \\1') | list }}"
  when: demo_dns_servers | length > 0
  tags:
    - system
    - dns

- name: Configure NTP servers
  cisco.ios.ios_config:
    lines: "{{ demo_ntp_servers | map('regex_replace', '^(.*)$', 'ntp server \\1') | list }}"
  when: demo_ntp_servers | length > 0
  tags:
    - system
    - ntp

- name: Configure syslog servers
  cisco.ios.ios_config:
    lines: "{{ demo_syslog_servers | map('regex_replace', '^(.*)$', 'logging host \\1') | list }}"
  when: demo_syslog_servers | length > 0
  tags:
    - system
    - logging

- name: Configure logging behavior
  cisco.ios.ios_config:
    lines:
      - logging buffered 64000 warnings
      - logging trap informational
      - service timestamps debug datetime msec
      - service timestamps log datetime msec
  tags:
    - system
    - logging

- name: Configure SSH prerequisites and hardening
  cisco.ios.ios_config:
    lines:
      - "ip ssh version {{ demo_ssh_version }}"
      - "ip ssh time-out {{ demo_ssh_timeout }}"
      - "ip ssh authentication-retries {{ demo_ssh_auth_retries }}"
      - crypto key generate rsa modulus 2048
    match: none
  tags:
    - system
    - ssh

- name: Enable secure password handling and baseline service settings
  cisco.ios.ios_config:
    lines:
      - login on-failure log
      - login on-success log
      - service tcp-keepalives-in
      - service tcp-keepalives-out
      - no ip domain-lookup
  tags:
    - system
```

> Note: crypto key generate rsa modulus 2048 is included for realism in a demo. In some production teams this is handled separately because key generation can be interactive or platform-specific.

---

# **Role: interfaces**

  

## **roles/interfaces/defaults/main.yml**

```
---
wan_interface:
  name: GigabitEthernet0/0
  description: WAN uplink
  ip_address: 198.51.100.2
  netmask: 255.255.255.252

lan_interface:
  name: GigabitEthernet0/1
  description: LAN gateway
  ip_address: 10.10.10.1
  netmask: 255.255.255.0
```

## **roles/interfaces/tasks/main.yml**

```
---
# This role configures routed interfaces for WAN and LAN connectivity.
# It keeps interface logic separate from system and routing domains.

- name: Configure WAN interface
  cisco.ios.ios_interfaces:
    config:
      - name: "{{ wan_interface.name }}"
        description: "{{ wan_interface.description }}"
        enabled: true
  tags:
    - interfaces

- name: Configure WAN interface IP address
  cisco.ios.ios_l3_interfaces:
    config:
      - name: "{{ wan_interface.name }}"
        ipv4:
          - address: "{{ wan_interface.ip_address }}/30"
  tags:
    - interfaces

- name: Configure LAN interface
  cisco.ios.ios_interfaces:
    config:
      - name: "{{ lan_interface.name }}"
        description: "{{ lan_interface.description }}"
        enabled: true
  tags:
    - interfaces

- name: Configure LAN interface IP address
  cisco.ios.ios_l3_interfaces:
    config:
      - name: "{{ lan_interface.name }}"
        ipv4:
          - address: "{{ lan_interface.ip_address }}/24"
  tags:
    - interfaces
```

> For presentation clarity, the example uses /30 and /24 CIDR notation in the L3 module. You could also derive prefixes from masks if you wanted a more abstract data model.

---

# **Role: routing**

  

## **roles/routing/defaults/main.yml**

```
---
default_route:
  next_hop: 198.51.100.1

ospf_enabled: false
ospf_process_id: 100
ospf_router_id: 10.255.255.1
ospf_networks: []
```

## **roles/routing/tasks/main.yml**

```
---
# This role handles routing policy separately from interface state.
# That makes it easier to swap static, OSPF, BGP, or site-specific logic later.

- name: Configure default static route
  cisco.ios.ios_static_routes:
    config:
      - address_families:
          - afi: ipv4
            routes:
              - dest: 0.0.0.0/0
                next_hops:
                  - forward_router_address: "{{ default_route.next_hop }}"
  tags:
    - routing
    - static

- name: Configure OSPF process and router ID
  cisco.ios.ios_config:
    parents: "router ospf {{ ospf_process_id }}"
    lines:
      - "router-id {{ ospf_router_id }}"
      - passive-interface default
      - "no passive-interface {{ lan_interface.name }}"
      - "no passive-interface {{ wan_interface.name }}"
  when: ospf_enabled | bool
  tags:
    - routing
    - ospf

- name: Configure OSPF network statements
  cisco.ios.ios_config:
    parents: "router ospf {{ ospf_process_id }}"
    lines: >-
      {{
        ospf_networks
        | map(attribute='network')
        | list
        | zip(
            ospf_networks | map(attribute='wildcard') | list,
            ospf_networks | map(attribute='area') | list
          )
        | map('join', ' ')
        | map('regex_replace', '^(.*) (.*) (.*)$', 'network \\1 \\2 area \\3')
        | list
      }}
  when:
    - ospf_enabled | bool
    - ospf_networks | length > 0
  tags:
    - routing
    - ospf
```

---

# **Role: security**

  

## **roles/security/defaults/main.yml**

```
---
demo_mgmt_allowed_sources: []
demo_disable_legacy_services: []
demo_snmp_ro_community: DEMO-RO-COMMUNITY
demo_snmp_rw_community: DEMO-RW-COMMUNITY
```

## **roles/security/tasks/main.yml**

```
---
# This role applies management plane protections, access controls,
# and turns off services that are often unnecessary or legacy.

- name: Disable unnecessary legacy services
  cisco.ios.ios_config:
    lines: "{{ demo_disable_legacy_services }}"
  when: demo_disable_legacy_services | length > 0
  tags:
    - security
    - hardening

- name: Configure standard ACL for management access
  cisco.ios.ios_config:
    parents: ip access-list standard MGMT-ACL
    lines: >-
      {{
        demo_mgmt_allowed_sources
        | map('regex_replace', '^(.*)$', 'permit \\1')
        | list
        + ['deny any log']
      }}
  tags:
    - security
    - acl

- name: Configure console line
  cisco.ios.ios_config:
    parents: line console 0
    lines:
      - exec-timeout 10 0
      - logging synchronous
      - login local
  tags:
    - security
    - lines

- name: Configure vty lines for SSH-only management
  cisco.ios.ios_config:
    parents: line vty 0 4
    lines:
      - exec-timeout 10 0
      - logging synchronous
      - login local
      - transport input ssh
      - access-class MGMT-ACL in
  tags:
    - security
    - lines

- name: Configure additional vty lines for SSH-only management
  cisco.ios.ios_config:
    parents: line vty 5 15
    lines:
      - exec-timeout 10 0
      - logging synchronous
      - login local
      - transport input ssh
      - access-class MGMT-ACL in
  tags:
    - security
    - lines

- name: Configure SNMP communities for demo monitoring integration
  cisco.ios.ios_config:
    lines:
      - "snmp-server community {{ demo_snmp_ro_community }} RO MGMT-ACL"
      - "snmp-server community {{ demo_snmp_rw_community }} RW MGMT-ACL"
  tags:
    - security
    - snmp
```

---

# **Role: validation**

  

## **roles/validation/tasks/main.yml**

```
---
# This role performs lightweight post-change validation.
# In a real environment, you could extend this with assertions,
# parsing, compliance checks, or integration with testing frameworks.

- name: Collect interface summary
  cisco.ios.ios_command:
    commands:
      - show ip interface brief
  register: validation_interfaces
  tags:
    - validation

- name: Collect routing table summary
  cisco.ios.ios_command:
    commands:
      - show ip route
  register: validation_routes
  tags:
    - validation

- name: Collect SSH configuration summary
  cisco.ios.ios_command:
    commands:
      - show running-config | section line vty
      - show running-config | include ip ssh
  register: validation_ssh
  tags:
    - validation

- name: Collect ACL summary
  cisco.ios.ios_command:
    commands:
      - show access-lists MGMT-ACL
  register: validation_acl
  tags:
    - validation

- name: Display validation outputs
  ansible.builtin.debug:
    msg:
      - "Interface validation:"
      - "{{ validation_interfaces.stdout }}"
      - "Routing validation:"
      - "{{ validation_routes.stdout }}"
      - "SSH validation:"
      - "{{ validation_ssh.stdout }}"
      - "ACL validation:"
      - "{{ validation_acl.stdout }}"
  tags:
    - validation
```

---

# **Why this is organized this way**

  

This layout is designed to look like something an enterprise team could actually grow over time:

- **roles/system** isolates platform baseline and management services
    
- **roles/interfaces** owns physical and L3 interface intent
    
- **roles/routing** separates forwarding behavior from interface config
    
- **roles/security** groups access control and hardening controls
    
- **roles/validation** keeps operational verification explicit and reusable
    

  

That separation makes it much easier to:

- reuse the same baseline across many routers
    
- test or change one configuration domain without touching others
    
- swap in different routing models for different sites
    
- assign ownership by team domain
    
- scale from a single demo router to a larger fleet
    

---

# **Notes on modern Ansible network practices used here**

  

This example follows current Ansible network automation patterns by using:

- ansible.netcommon.network_cli
    
- cisco.ios.ios network OS setting
    
- Cisco IOS collection modules such as:
    
    - cisco.ios.ios_config
        
    - cisco.ios.ios_interfaces
        
    - cisco.ios.ios_l3_interfaces
        
    - cisco.ios.ios_static_routes
        
    - cisco.ios.ios_command
        
    

  

It also keeps:

- **inventory** focused on connectivity
    
- **group_vars** for shared platform settings
    
- **host_vars** for per-device intent
    
- **roles** for modular separation of concerns
    

---

# **How to run it**

```
ansible-playbook playbooks/site-router-baseline.yml
```

For a demo, you can also run specific domains:

```
ansible-playbook playbooks/site-router-baseline.yml --tags system
ansible-playbook playbooks/site-router-baseline.yml --tags interfaces
ansible-playbook playbooks/site-router-baseline.yml --tags routing
ansible-playbook playbooks/site-router-baseline.yml --tags security
ansible-playbook playbooks/site-router-baseline.yml --tags validation
```

---

# **How this scales in a real environment**

  

In a real deployment, this structure could scale by:

- adding more routers under inventory/ and host_vars/
    
- creating site-level or region-level variable files
    
- adding new roles such as:
    
    - roles/snmp/
        
    - roles/aaa/
        
    - roles/bgp/
        
    - roles/qos/
        
    - roles/vpn/
        
    - roles/compliance/
        
    
- separating baseline roles from service-specific roles
    
- introducing CI/CD validation, linting, and pre-deployment testing
    
- storing secrets in Ansible Vault or an enterprise secret manager instead of plain text variables
    

---

# **Demo safety note**

  

This is intentionally built to **look realistic** while remaining **safe for presentation**:

- all values are non-production placeholders
    
- example IPs use documentation ranges like 192.0.2.0/24, 198.51.100.0/24, and 203.0.113.0/24
    
- usernames, passwords, communities, and peers are all fake
    

  

If you want, I can also turn this into a single downloadable project bundle or provide a version tailored for Cisco IOS-XE with a more structured resource-module approach.