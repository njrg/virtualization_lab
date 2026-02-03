# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # Choosing the official box for AlmaLinux version 9 (see
  # https://portal.cloud.hashicorp.com/vagrant/discover/almalinux/9 and
  # https://wiki.almalinux.org/installation/vagrant-boxes.html)
  config.vm.box = "almalinux/9"

  # Setting the hostname because nerdy hostnames are of utter importance for fully
  # functioning testing environments!
  config.vm.hostname = "sword-of-amaat"

  # Network and port forearding
  # ---------------------------
  # The built-in Flask web server of the app listens on port 1338 as defined in the
  # python source file (./app-src/mixologyfy.py), line 266
  # ```
  # app.run(host='0.0.0.0', port=1338)
  # ```
  # We are mapping this port 1338/TCP on the guest to port 1337/TCP on the host so
  # the web app is reachable over localhost:1337. As this is a development
  # environment for testing purposes it is sufficient if the developer only can reach
  # the web app on their local machine so for increased security we are limiting
  # access to be allowed only via localhost by setting the host_ip to 127.0.0.1, thus
  # disabling public access.
  config.vm.network "forwarded_port", guest: 1338, host: 1337, host_ip: "127.0.0.1"

  # Shared folder setup
  # -------------------
  # The web app is developed on the host system (or via some git repo, but still
  # synced locally to the host system). For it to be accessible on the guest system
  # we are sharing the "app-src"-folder and mounting it as "/app" on the guest VM.
  # The first argument "./app-src" is the path on the host to the actual folder, the
  # second arument "/app" is the path on the guest to mount the folder.
  #  The default sync method for the libvirt provider (and maybe others as well) is
  # "rsync" which only syncs the folder on `vagrant up` but does not reflect changes
  # to files in the folder after the VM is up and running. In a development/testing
  # environment it might be desirable to reflect changes made to the code directly in
  # the testing environment to help with e.g. debugging or implementation of new
  # features.
  # To enable live sync (i.e., so that the folders are synced live and reflect e.g.
  # file changes on either the host or guest system) I set the type to "sshfs". This
  # requires that the vagrant-sshfs plugin is installed and that sshfs is installed
  # on the host. I also tested the types "virtiofs" and teh legacy "9p". Virtiofs
  # returned an error as shared memory was required, it needs to be setup on the host
  # and requires installation of `virtiofsd`. "9p" did not work either out of the
  # box, as the kernel module was not installed/loaded on AlmaLinux. It also is
  # slower and less reliable than the other two options.
  # So I choose sshfs for reliability and ease of setup. It turned out to slow down
  # startup time significantly, so I might want to look into getting viriofs to work
  # later on, if I find the time (TODO).
  # Even though sshfs requires openssh to be installed on the host this seems to be
  # less cumbersome as most linux users should be fairly familiar with ssh and might
  # have it installed already (more likely than having setup virtiofs and shared
  # memory) so I deemed it to be the most most portable option for linux, the
  # protability outweighing the performance advantages that virtiofs might have in a
  # setup where just a small python application and som text-files need to be kept in
  # sync (not taking the startup time into account).
  # Well, the most portable option? -- That's what I thought ... But as I am using
  # NixOS on my host nothing is ever easy, especially when it comes to portability,
  # and of course vagrant/sshfs couldn't find the sftp-server executable because it
  # is hidden away in the nixos-store and not made available in PATH. So I wrote a
  # neat if-condition here in the Vagrantfile, checking whether the host is running
  # NixOS and if so telling sshfs via the sftp_server-option where to look for the
  # executable, but that still didn't help. Somhow vagrant doesn't correctly pass
  # this option on. So I decided to go for the ugly way in order to get it up and
  # running on my host and symlinked the sftp-server executable in
  # `/usr/lib/openssh/` which is of course imperative and thus the most un-nixos way
  # to do it but it solved my problem quick and dirty... (even though it is likely to
  # break in the future when the corresponding sftp-server is cleaned up by a garbage
  # collect, also on any update of sftp-server I would have to intervene manually and
  # recreate the link pointing it to the new destination). Here is my non-working
  # if-condition
  # for reference:
  #   if File.exist?("/etc/NIXOS") # Check for NixOS
  #     sftp_server = `nix-build '<nixpkgs>' -A openssh --no-out-link`.strip +
  #       "/libexec/sftp-server"
  #     #sftp_server = "/nix/store/wf1b666cp6ahn165bjidlxidnpkrkswx-openssh-10.2p1/libexec/sftp-server"
  #     config.vm.synced_folder "app-src", "/app",
  #       type: "sshfs",
  #       sshfs_opts: [
  #         "-o", "reconnect",
  #         "-o", "cache=no",
  #         "-o", "sftp_server=#{sftp_server}"
  #       ]
  #  else
  #    config.vm.synced_folder "app-src", "/app",
  #      type: "sshfs",
  #      sshfs_opts: ["-o", "reconnect", "-o", "cache=no"]
  #  end
  config.vm.synced_folder "app-src", "/app",
    type: "sshfs",
    sshfs_opts: ["-o", "reconnect", "-o", "cache=no"]

  # The Vagrantfile provided by almalinux/9 suggests: "Disable the default share of
  # the current code directory. Doing this provides improved isolation between the
  # vagrant box and your host by making sure your Vagrantfile isn't accessible to the
  # vagrant box. If you use this you may want to enable additional shared subfolders
  # as shown above." As we are already sharing the relevant subfolder "./app-src" I
  # am doing this to increase isolation.
  config.vm.synced_folder ".", "/vagrant", disabled: true

  # Provider configuration
  # ----------------------
  # I am choosing the libvirt provider (as the standard provider for vagrant is
  # VirtualBox I had to install the libvirt provider manually via libvirt's plugin
  # system (see Lab Report).
  config.vm.provider "libvirt" do |libvirt|
      libvirt.driver = "kvm" # Specify KVM driver
      libvirt.memory = 2048  # Allocate 2GiB of RAM to the guest system
      libvirt.cpus = 2       # Allocate 2 CPU cores
      libvirt.disk_bus = "virtio"       # Use para-virtualised virtio devices for better disk 
      libvirt.nic_model_type = "virtio" # and network performance
  end

  # Provisioning
  # ------------
  # **File Provisioner**:
  # For ease of use I am providing the run-mixologyfy script (as documented in
  # lab-report-nraag.md). The script is copied by the file-provisioner to the guest.
  # The file provisioner is not run by a user with elevated permissions. Therefore
  # the file is copied to a temporary location. By the shell provisioner further down
  # the file will then be copied to the appropriate location
  # (`/usr/local/bin/run-mixologyfy`) and file permissions will be set to executable.
  config.vm.provision "file",
    run: "always",
    source: "run-mixologyfy",
    destination: "/tmp/run-mixologyfy"

  # **Shell Provisioners**: The following shell script (the heredoc below) is run
  # everytime `vagrant up` or `vagrant provision` is called on the host, so we use it
  # to install the dependencies for mixologyfy.py. With `run: "always"` we are
  # setting the provisioner to run on every time `vagrant up` is called, even if the
  # box has been provisioned on a previous run (we want this in our reproducable
  # dev/testing environment, especially in respect to the virtual environment.
  #
  # AlmaLinux aims to be binary compatible with RHEL and uses `dnf` as its package
  # manager. The packages we need to install with the distro's package manager are
  # FIGlet, Python 3, pip and libpq (which is needed by psycopg), the python
  # dependencies in turn are installed via pip. FIGlet is available in the Extra
  # Packages for Enterprise Linux repository (EPEL) so we have to enable it first.
  #
  # The shell-provisioner is run as a priviledged user by default (i.e. `root` on
  # linux; this can be changed by setting `privileged: "false"`), so commands like
  # `dnf` do not need to be run by `sudo` (as they already are run as root,
  # obviously).
  #
  # I am choosing to not run a system update on every `vagrant up`/`vagrant reload`
  # or `vagrant provision` to keep startup time of the testing environment as short
  # as possible and to keep a consistent testing environment. Instead I am putting
  # the `dnf upgrade`-command into it's own shell provisioner that I call "upgrade"
  # that is set to run "never" by default. If the developer wants to test on an up to
  # date system, they have to call this provisioner explicitely by running `vagrant
  # provision --provision-with upgrade` (or when starting the VM `vagrant up
  # --provision-with upgrade). Alternativly they can of course call `dnf upgrade`
  # directily in an already running VM. Another option for a conditional system
  # upgrade would have been to implement it via an environment variable and keep the
  # `dnf upgrade -y` command in the main provisioner, but I wanted to test another
  # approach and the environment variable apporach I had already tested with the
  # conditional installation of developer dependencies (DEVDEPS).

  config.vm.provision "upgrade", type: "shell",
    run: "never",
    inline: "dnf upgrade -y"

  config.vm.provision "shell",
    run: "always",
    inline: <<-SHELL
    # Set the provisioning script to immediately exit on any error (-e) and if any
    # command in a pipeline fails (-o pipefail) to prevent "half installed" VMs and
    # make debugging easier. Often it is recommended to even set the -u flag to exit
    # the script on undefined variables but in this case this throws an error
    # (obviously) when the DEVDEPS-variable is not set, so were sticking with:
    set -eo pipefail 

    # Install FIGlet
    # --------------
    dnf install -y epel-release # install EPEL repo
    dnf install -y figlet
    
    # Install Python 3 and pip
    # ------------------------
    dnf install -y python3 python3-pip libpq

    # Python dependencies and virtual environment
    # -------------------------------------------
    cd /app # Change into the project root folder (the shared app-src-folder)
    
    # Create the virtual environment if missing:
    if [ ! -d .venv ]; then
        python3 -m venv .venv
    fi
    # Activate the virtual environment
    source .venv/bin/activate

    # Upgrade the packaging tools as the versions provided by AlmaLinux 9 are quite
    # old.
    pip install --upgrade pip setuptools wheel
    
    # Install the app including it's main dependencies as defined in pyproject.toml
    # The -e/--editable flag ensures that changes made in the projects source code
    # are immediately available in the environment, which is desirable in a
    # dev/testing environment.
    pip install -e .

    # Conditionally install dev dependencies (if environment varialble DEVDEPS is set
    # to true when starting VM: `DEVDEPS=true vagrant up`
    # Now, this was not in the task description, but the (hypothetical) developers
    # might appreciate it to have pytest available and the possibility to add other
    # modules needed for development in the pyproject.toml-file.
    if [ "${DEVDEPS}" = "true" ]; then
        pip install -e .[dev]
    fi

    # Copy the wrapper script to /usr/local/bin and set executable permissions.
    # The script is used to start the web app (and copied into the guest by the file
    # provisioner earlier). I use the `install`-command instead of `cp` because it
    # can create the parent directories if they don't exist (-D: create all leading
    # components) and set the file permissions (-m), all in one go! (The
    # /usr/local/bin-directory should exist on AlmaLinux, but better save than
    # sorry!)
    install -D -t /usr/local/bin -m 755 /tmp/run-mixologyfy
  SHELL
end
