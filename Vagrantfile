Vagrant.configure("2") do |config|

  config.vm.box = "debian/bookworm64"

  # Servidor DNS
  config.vm.define "dns" do |dns|
    dns.vm.hostname = "dns"
    dns.vm.network "private_network", ip: "192.168.57.5"
  end

  # Servidor web
  config.vm.define "negocio" do |negocio|
    negocio.vm.hostname = "negocio"
    negocio.vm.network "private_network", ip: "192.168.57.7"
  end

  # Servidor LDAP
  config.vm.define "ldap" do |ldap|
    ldap.vm.hostname = "ldap"
    ldap.vm.network "private_network", ip: "192.168.57.8"
  end

end