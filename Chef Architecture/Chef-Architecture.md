# Chef Architecture

Chef is a **configuration management tool** used to automate infrastructure provisioning and application deployment.

It follows a **client-server architecture** and uses the concept of **infrastructure as code (IaC)**.


![alt text](image.png)

---

## Components of Chef Architecture

### 1. Chef Server

- Central hub storing cookbooks, recipes, environments, roles, and node data.
- Handles:
  - Requests from Nodes
  - Uploads from Workstation
  - Policies and Run-lists

### 2. Chef Workstation

- Local machine where DevOps engineers:
  - Write cookbooks and recipes
  - Use `knife` to interact with the Chef Server
  - Use tools like Test Kitchen and Ohai

### 3. Chef Node (Client)

- Managed machine with **Chef Client** installed.
- Pulls configurations from Chef Server.
- Applies recipes to reach the desired state.

### 4. Cookbooks and Recipes

- **Cookbooks**: Bundles of configuration.
- **Recipes**: Contain the actual code to configure resources.

### 5. Resources

- Basic elements like:
  - Packages
  - Services
  - Files
  - Users

Example:

```ruby
package 'nginx' do
  action :install
end
``` 
