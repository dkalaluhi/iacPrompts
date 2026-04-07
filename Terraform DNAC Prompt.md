Create a production-style Terraform project for a **demo** that interacts with **Cisco DNA Center (DNAC)** using **dummy values only**. The goal is to show a customer what a clean, modular, enterprise-friendly Infrastructure as Code approach looks like when managing Cisco DNAC through Terraform.

  

This should be built using a **modular Terraform structure** to make the solution as reusable, maintainable, and scalable as possible. Prefer separating resources into logical modules rather than putting everything into a single flat configuration.

  

Requirements:

- Target Cisco DNA Center using Terraform best practices
    
- Assume this is a demo environment and all values should be clearly fake and safe for presentation
    
- Use dummy values for:
    
    - DNAC URL / hostname
        
    - usernames
        
    - passwords
        
    - site names
        
    - area/building/floor names
        
    - IP pools
        
    - network settings
        
    - device hostnames
        
    - SNMP, syslog, NTP, and DNS values if referenced
        
    
- Make the Terraform project look realistic, but safe for demonstration purposes
    

  

The project should demonstrate how Terraform can be used to define and manage core Cisco DNAC objects in a structured way. Include examples such as:

1. **Provider and authentication**
    
    - Terraform provider configuration for Cisco DNAC
        
    - variables for controller URL and credentials
        
    - secure handling patterns for sensitive values
        
    
2. **Sites and hierarchy**
    
    - global/site hierarchy example
        
    - area, building, and floor objects with dummy values
        
    
3. **Network settings / design-related examples**
    
    - IP pool examples
        
    - DNS, NTP, syslog, DHCP, or AAA settings if supported by the provider/resources you choose
        
    - any other realistic DNAC-managed settings appropriate for a demo
        
    
4. **Device onboarding or inventory-related examples**
    
    - sample device discovery or inventory-related resources if appropriate
        
    - realistic placeholder values for devices and credentials
        
    
5. **Operational polish**
    
    - readable variables and outputs
        
    - comments explaining what each section is doing
        
    - organization that supports reuse across multiple sites or environments
        
    - example terraform.tfvars using fake values
        
    - outputs that help demonstrate what was created
        
    

  

Use a structure such as:

- providers.tf
    
- versions.tf
    
- variables.tf
    
- outputs.tf
    
- terraform.tfvars.example
    
- main.tf
    
- modules/sites/
    
- modules/network_settings/
    
- modules/device_onboarding/
    
- modules/common/
    

  

For each module, include examples of:

- main.tf
    
- variables.tf
    
- outputs.tf
    

  

Structure the output as follows:

- example project directory tree
    
- versions.tf
    
- providers.tf
    
- root module files
    
- module files
    
- sample terraform.tfvars.example
    
- brief explanation of why the Terraform project is organized this way
    

  

Technical preferences:

- Use modern Terraform practices
    
- Prefer reusable modules with clear input/output boundaries
    
- Use variables and locals where appropriate
    
- Mark sensitive values properly
    
- Make the result readable and presentation-friendly
    
- Use formatting clean enough to show directly to a customer in a demo
    
- Emphasize modularity, reuse, and separation of concerns
    

  

Also provide:

- a short explanation of the prerequisites
    
- the Terraform provider(s) required
    
- any provider configuration notes
    
- a note calling out that all values are placeholders for demo purposes
    
- a short explanation of how this modular structure could scale to additional sites, buildings, or controller-managed domains in a real environment
    

  

Where possible, make the demo feel realistic by modeling a small enterprise example, such as:

- one global hierarchy
    
- two regions
    
- one building per region
    
- sample network settings
    
- sample onboarding/discovery configuration
    

  

Finally, include a short explanation of how this Terraform approach differs from an Ansible approach:

- Terraform for declarative resource management and lifecycle
    
- Ansible for procedural configuration workflows and orchestration
    
- when each approach makes the most sense in a Cisco automation practice