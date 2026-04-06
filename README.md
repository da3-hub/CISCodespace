# Ubuntu 22.04 Vagrant Virtual Machine

## Setup Documentation
1. **Install Vagrant**: Download and install Vagrant from the [official website](https://www.vagrantup.com/downloads).
2. **Install VirtualBox**: Ensure you have VirtualBox installed, as it is the default provider for Vagrant.
3. **Create Project Directory**:
   ```bash
   mkdir ubuntu-vagrant
   cd ubuntu-vagrant
   ```
4. **Initialize Vagrant**:
   Run the following command to initialize your Vagrant environment:
   ```bash
   vagrant init ubuntu/22.04
   ```

## Usage Instructions
- **Start the Virtual Machine**:
  ```bash
  vagrant up
  ```
- **SSH into the Virtual Machine**:
  ```bash
  vagrant ssh
  ```
- **Halt the Virtual Machine**:
  ```bash
  vagrant halt
  ```

## Customization Guidance
- **Edit Vagrantfile**: Modify `Vagrantfile` to customize hardware resources (CPU, RAM) and network settings.
- **Provisioning**: Use shell scripts or configuration management tools (like Ansible or Puppet) within the `Vagrantfile` to automate software installation and configuration.

### Example Vagrantfile Customization
```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/22.04"
  config.vm.network "forwarded_port", guest: 80, host: 8080
  config.vm.provider "virtualbox" do |vb|
    vb.memory = "1024"
    vb.cpus = 2
  end
end
```
