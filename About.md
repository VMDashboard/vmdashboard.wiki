

OpenVM is an open source HTML5 and PHP based web interface for the KVM and QEMU hypervisor. The web-based virtualization management software began development in March 2018. It is designed to be a easy-to-use management platform allowing users to create and manage virtual machines (VMs) using the KVM/QEMU hypervisor.

Using the software, users can create and manage storage pools. Storage pools can be created from multiple locations on the physical server. In addition to creating and deleting storage volumes, OpenVM allows the storage volumes to be cloned with the storage pool.

When it comes to networking, there are multiple options available. Users create private networks for there VMs and have the option to control DHCP within the private network. In addition to private networks, VMs can also use bridged connections, connecting them directly to the network interfaces on the physical server.

OpenVM utilizes the libvirt API, allowing virtual machines to be created and managed through the web interface. All of the actions you would expect from a virtualization management tool are included in the software. For example, user can create new VMs, power VMs on and off, take snapshots of VMs, delete the machines, pause and resume the VMs, and modify the XML data of the VM directly from OpenVM.

With the use of noVNC, the display of each virtual machine can be accessed directly from OpenVM. There is no need to install additional VNC software.
