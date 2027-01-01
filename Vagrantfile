BOX_IMAGE="bento/ubuntu-26.04"
NODE_COUNT=2

# Workaround: Ubuntu 26.04 takes one DHCP lease in the initramfs and a different
# one after switching to the real root, so the VM's IP changes during boot. If
# Vagrant connects at that moment it gets EPIPE, which 2.4.9 doesn't catch while
# waiting for boot. Report it as a connection reset so Vagrant retries (and looks
# up the new IP) instead of crashing and destroying the VMs.
require Vagrant.source_root.join("plugins/communicators/ssh/communicator").to_s

module RetrySSHBrokenPipe
  protected

  def connect(**opts)
    super
  rescue Errno::EPIPE
    raise Vagrant::Errors::SSHConnectionReset
  end
end
VagrantPlugins::CommunicatorSSH::Communicator.prepend(RetrySSHBrokenPipe)

# Workaround: on macOS with VirtualBox 7+, Vagrant 2.4.9 creates the host-only
# network for static IPs with the range x.x.x.0 - x.x.x.0. macOS can't start a
# network with that range, so "Booting VM..." hangs for 60 seconds and fails.
# Use .1 (the host) to .8 instead, which keeps DHCP clear of the VMs' static IPs
# (.9 and up). Networks that already exist are reused as they are, so a broken
# one has to be fixed or removed with "VBoxManage hostonlynet".
module ValidHostOnlyRange
  def create_host_only_network(options)
    if use_host_only_nets? && options[:type] != :dhcp
      network = IPAddr.new(options[:adapter_ip]).mask(options[:netmask] || "255.255.255.0")
      options = options.merge(
        type: :dhcp,
        dhcp_lower: (network | 1).to_s,
        dhcp_upper: (network | 8).to_s
      )
    end
    super(options)
  end
end
VagrantPlugins::ProviderVirtualBox::Driver::Version_7_0.prepend(ValidHostOnlyRange)

Vagrant.configure("2") do |config|
  config.vm.define "control" do |subconfig|
    subconfig.vm.box = BOX_IMAGE
    # subconfig.vbguest.auto_update = false
    subconfig.vm.hostname = "control"
    subconfig.vm.network "private_network", ip: "192.168.56.9"
    # subconfig.vm.disk :dvd, name: "installer0", file: "/Program\ Files/Oracle/VirtualBox/VBoxGuestAdditions.iso"
  end

  config.vm.define "k8s-master" do |subconfig|
    subconfig.vm.box = BOX_IMAGE
    # subconfig.vbguest.auto_update = false
    subconfig.vm.hostname = "k8s-master"
    subconfig.vm.network "private_network", ip: "192.168.56.10"
    # subconfig.vm.disk :dvd, name: "installer0", file: "/Program\ Files/Oracle/VirtualBox/VBoxGuestAdditions.iso"
  end

  (1..NODE_COUNT).each do |i|
    config.vm.define "k8s-node-#{i}" do |subconfig|
      subconfig.vm.box = BOX_IMAGE
      # subconfig.vbguest.auto_update = false
      subconfig.vm.hostname = "k8s-node-#{i}"
      subconfig.vm.network "private_network", ip: "192.168.56.#{i + 10}"
      # subconfig.vm.disk :dvd, name: "installer#{i}", file: "/Program\ Files/Oracle/VirtualBox/VBoxGuestAdditions.iso"
    end
  end
  config.vm.provision "shell", path: "bootstrap.sh"
  config.vm.provider "virtualbox" do |vb|
    vb.gui = false
    vb.memory = "4096"
    vb.cpus = 2
    vb.customize ["modifyvm", :id, "--vram", "33"]
    vb.customize ["modifyvm", :id, "--graphicscontroller", "VMSVGA"]
  end
end
