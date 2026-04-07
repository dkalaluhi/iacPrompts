Create a production-style Ansible playbook for a **demo** that configures a **new Cisco router** using **dummy values only**. The goal is to show a customer what a clean, modular, enterprise-friendly automation approach looks like.

  

This should be built using a **role-based Ansible structure** to make the solution as modular, reusable, and maintainable as possible. Prefer separating configuration domains into logical roles rather than putting everything into one large playbook.

  

Requirements:

- Target a Cisco router platform using Ansible network automation best practices
    
- Assume the router is newly deployed and needs an initial baseline configuration
    
- Use clearly fake placeholder values for:
    
    - hostnames
        
    - IP addresses
        
    - usernames
        
    - passwords
        
    - SNMP communities
        
    - NTP servers
        
    - DNS servers
        
    - syslog servers
        
    - routing peers
        
    
- Make the playbook look realistic, but safe for demonstration purposes
    

  

Include the following configuration areas:

1. **System basics**
    
    - hostname
        
    - domain name
        
    - MOTD banner
        
    - local admin user
        
    - encrypted enable secret
        
    - DNS configuration
        
    - NTP configuration
        
    - syslog configuration
        
    - timezone
        
    - SSH enablement and basic hardening
        
    
2. **Interface configuration**
    
    - WAN interface with dummy public IP
        
    - LAN interface with dummy private IP
        
    - descriptions
        
    - no shutdown where appropriate
        
    
3. **Routing**
    
    - default static route
        
    - optional example OSPF configuration with dummy values
        
    
4. **Security and access**
    
    - console and vty line configuration
        
    - transport input ssh
        
    - sample ACL for management access
        
    - disable unnecessary legacy services where appropriate
        
    
5. **Operational polish**
    
    - idempotent task design
        
    - save configuration at the end
        
    - include validation tasks using show commands
        
    - include comments explaining what each section is doing
        
    

  

Use a structure such as:

- inventory/
    
- group_vars/
    
- host_vars/
    
- playbooks/
    
- roles/system/
    
- roles/interfaces/
    
- roles/routing/
    
- roles/security/
    
- roles/validation/
    

  

For each role, include examples of:

- tasks/main.yml
    
- defaults/main.yml or vars/main.yml where appropriate
    
- templates if needed
    

  

Structure the output as follows:

- example project directory tree
    
- inventory example
    
- group_vars or host_vars example
    
- main playbook
    
- role task files
    
- optionally templates
    
- brief explanation of why the playbook is organized this way
    

  

Technical preferences:

- Use modern Ansible practices for network devices
    
- Prefer modules from the Cisco IOS Ansible collection where appropriate
    
- Assume SSH-based connectivity
    
- Make the result readable and presentation-friendly
    
- Use YAML formatting that is clean enough to show directly to a customer in a demo
    
- Emphasize modularity, reuse, and separation of concerns
    

  

Also provide:

- a short explanation of the prerequisites
    
- the Ansible collections required
    
- a sample ansible.cfg if helpful
    
- a note calling out that all values are placeholders for demo purposes
    
- a short explanation of how this modular structure could scale to additional routers, sites, or configuration domains in a real environment