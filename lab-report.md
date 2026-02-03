<!--
SPDX-License-Identifier: CC-BY-SA-4.0
Copyright © 2026 Nico Raag
-->

---
author: Nico Raag <n.raag@proton.me>
title: "Lab 1: Shared Dev Environment"
subject: Lab Report
date: 2026-01-28
---

# Lab Report

Some initial comments on my approach:

- For this lab, I assume Vagrant will be used for **development and testing**, while
  Docker will handle **production deployment**.
- Some of my setup decisions are based on that assumption.

## Task 1: Vagrant

- **Create/Initialize Vagrantfile:**
  - Discover the official AlmaLinux version 9 box by searching for "almalinux" on
    Hashicorp's [Discover Vagrant Boxes](https://portal.cloud.hashicorp.com/vagrant/discover?query=almalinux).
  - The required box is
    [almalinux/9](https://portal.cloud.hashicorp.com/vagrant/discover/almalinux/9).
  - As a starting point I use the `Vagrantfile` as provided by the vagrant box
    almalinux/9
  - This file is downloaded automatically to the current working directory by
    running:
    ```bash
    vagrant init almalinux/9
    ```

- **Edit Vagrantfile to configure guest system:**
  - Since I am using libvirt + KVM + QEMU, I adjust the provider in the `Vagrantfile`
    and install the `vagrant-libvirt` plugin on the host system (not included by
    default):
    ```bash
    vagrant plugin install vagrant-libvirt
    ```
  - Most of what I did in this section is documented as comments directly in the
    Vagrantfile, so for readability, I am cleaning up the Vagrantfile by deleting
    comments and commented settings that were originally in the downloaded file.

  - Open the Vagrantfile in the (only) editor of choice: `nvim Vagrantfile`
  - The following settings/configurations are applied in the Vagrantfile and
    documented as comments in said file (attached):
    - **VM provider configuration**: 2 GB RAM, 2 CPU cores
    - **Synced folder:** Share the folder "app-src" with the guest at "/app"
    - **Vagrant provisioner:** Install application dependencies (FIGlet, Python 3 and
      pip). For details on the python dependencies (Flask, psycopg and requests) see below on setting up a virtual development environment)
      libraries/modules and dependencies: Flask >=2, psycopg >= 3, requests >= 2)
    - **Setting up forwarded ports:** Expose guest port 1338/TCP to host port
      1337/TCP
  - **Virtual Development Environment**
    - In this scenario, I treat the Vagrant box as a development/testing environment
      and the Docker image as the production environment.
    - I decided to create a virtual environment for the development of the python
      app. As this virtual environment is located in the "./app-src"-folder on the
      host and the "/app"-folder on the guest the same venv is available on both the
      host and the guest. This has the advantage for the developer that they can have
      consistent environments over their development and testing machines, both
      locally and on the VM.
    - The project dependencies (for `mixologyfy.py`) are defined in `pyproject.toml`
      and installed in the virtual environment:
      ```bash
      source .venv/bin/activate
      pip -e install .
      ```
    - pip will autodetect the toml-file and install all dependencies along with the
      project
    - The use of the virtual environment brings with it some quirks that have to be
      taken care of in the Vagrantfile provisioning-section and are documented there.
    - The attached `pyproject.toml` is adjusted for the Docker-part of the lab so
      here is the content of `pyproject.toml` as I used it for the Vagrant part:
      ```toml
      [project]
      name = "mixologyfy"
      version = "0.1.0"
      description = "Next-generation cocktail application!"
      requires-python = ">=3.9"
      dependencies = [
          "Flask>=2.0",
          "psycopg>=3.0",
          "requests>=2.0",
      ]
      
      [project.optional-dependencies]
      dev = ["pytest"]
      ```
    - I set the Python version to 3.9 as AlmaLinux 9 provides Python 3.9.25.
    - Note: Python 3.9 is EOL, so for production it should be considered
      to use a supported version that still receives bugfixes and security updates,
      e.g. 3.13 or 3.14. (Switching fully into scenario mode I might suggest
      to use a more up to date vagrant box for development/testing so we can make use
      of the same versions we want to use for production already here).

- **Verify that setup works as intended** 
  - Execute `vagrant ssh -c 'python3 /app/mixologyfy.py'` on the host to start the
    lab application
    - The first test run fails with the following error message:
      ```plaintext
      ERROR: The configured Jinja2 HTML template file
      "/opt/mixologyfy/index.html.jinja" does not exist or is not readable -
      exiting!
      ```
    - This is the standard location of the jinja-template as coded into
      mixologyfy.py. In our case the jinja-template is in the app-src-folder on the
      host and thus in the "/app"-folder on the guest.
    - As stated in mixologyfy.py the jinja-template-location can be changed by
      setting the environment variable APP_TEMPLATE_PATH to the correct location.
    - So for the second test run I am calling:
      `vagrant ssh -c 'APP_TEMPLATE_PATH="/app/index.html.jinja" python3
      /app/mixologyfy.py` and this time I am getting the following error message:
      ```plaintext
      ERROR: Failed to import third-party Python module: No module named 'flask'
      ```
    - The pip output shows `Successfully installed Flask-3.1.2`, but since the
      command ran inside the virtual environment, Flask is not globally available
      when using `vagrant ssh -c`.
    - I confirm this by entering the VM shell:
      ```bash
      vagrant ssh
      source /app/.venv/bin/activate
      APP_TEMPLATE_PATH=/app/index.html.jinja python3 /app/mixologyfy.python3
      ```
    - Sure enough, the app starts and the web app is reachable from to host system on
      http://localhost:1337/
    - To streamline the process for the (hypothetical) developers I decide to write a
      wrapper script to start the web app. The script will set the app specific
      environment variables, in this case only APP_TEMPLATE_PATH is relevant, but
      other variables could be implemented as is demonstrated by implementing
      APP_DEBUG_LOGGING via the "-d"-flag. It then starts the mixologyfy app from the
      virtual environment. 
    - This wrapper script helps to directly start the mixologyfy-app from the host by
      running `vagrant ssh -c 'run-mixologyfy'`, it is written to the guest system
      by the file provisioner, and copied to PATH (/usr/local/bin) and made
      executable via the shell provisioner. (On details, how, see comments in the
      Vagrantfile.)
    - At first I wrote the script to the guest via the shell provisioner using `cat`
      and a heredoc:
      ```bash
      cat << 'EOF' > /usr/local/bin/run-mixologyfy
      #!/bin/bash
      <script content here>
      EOF
      ```
    - However, this approach is less maintainable and visually inconsistent due to
      heredoc indentation limitations. So I decided to separate the script content
      and the shell provisioning. I move the wrapper script to a separate file that I
      put into the Vagrant root directory as `run-mixologyfy` (file attached).
    - This way I keep the provisioner clean and I separate the script from the
      `Vagrantfile`. The script can now easily be maintained, edited,
      version-controlled and reused for other projects.
    - Then I write a file provisioner to the `Vagrantfile` that copies this script to
      a temporary location on the guest that is writable to a unprivileged user
      (because file provisioners are run as an unprivileged user in vagrant).
    - In the shell provisioner (that is run as root) I
      later copy this file to a location in the PATH (/usr/local/bin) and set its
      permissions to executable. This way it can be easily called directly form the
      host just by its scriptname: `vagrant ssh -c run-mixologyfy` without the need
      to log into the guest or even give the exact path.
    - The wrapper script `run-mixologyfy` sets the (app specific) environmental
      variable for the jinja-template to the appropriate location and runs the
      mixologyfy-python-app from the virtual environment (by calling it with the
      corresponding `python3` in `/opt/venv/bin`.
    - Note: Alternatives include:
      - Creating a symlink at the expected location.
      - Exporting the variable in .bashrc (e.g.,` echo
        'APP_TEMPLATE_PATH=/app/index.html.jinja' >> /home/vagrant/.bashrc`).
        Initially, I dismissed this option because I assumed `vagrant ssh -c` would
        not source `.bashrc` (like `ssh user@host <COMMANDS>`). However, Vagrant does
        source `.bashrc` by starting an interactive shell in the background. 
      - For the convenience of being able to set other shell variables via flags and
        entering the virtual environment I am sticking with my wrapper script
        approach.

  - Open a web browser on the host and access the lab web application at
    "http://localhost:1337/"
    - I started the app via the wrapper script called by `vagrant ssh -c
      run-mixologyfy` and it is up and running
    - Opening "http://localhost:1337/" in a browser shows the web app is working.

      ![Screenshot 1: Web-app up and running](./screenshots/task1-01-web_app_up.png){ width=98% }

  - Modify something visual in the HTML template ("app-src/index.html.jinja") via the
    host system
    - So lets both make a statement and add some style. I am adding some css code
      in the html-<head> of the jinja-template and apply it to the marquee-heading by
      adjusting the h1-tag accordingly: `<h1 class=rainbow-text>`: This creates a
      rainbow gradient effect.
      ```css
      <style>
          .rainbow-text {
              font-size: 3rem;
              background: linear-gradient(
                  to right,
                  red, orange, yellow, green, blue, indigo, violet
              );
              -webkit-background-clip: text;
              background-clip: text;
              color: transparent;
              display: inline;
          }
      </style>
      ```
    - Some comments on the css style sheet, if anybody is interested:
      - CSS does not support the gradient effect for letters directly.
      - The effect is achieved by applying the gradient effect to the background of
        the textbox: `background: linear-gradient(...);`
       - Then the background is clipped to the shape of the letters, so it is only
         visible (i.e. hidden) behind the text: `background-clip: text;` and for
         Chromium- and Webkit-bases browsers `-webkit-background-clip: text;`
       - Finally the text color is set to be transparent so the rainbow-colored
         background becomes really visible: `color: transparent;`

    - Refresh the lab web application in the host web browser and observe the
      template modification
      - Of course at first nothing happened after I changed the template and pressed
        the r-key in my browser to reload the page! I had to run `vagrant reload` for
        the changes to take effect.
      - The reason for this turned out to be that the shared folder is only synced
        once by using `rsync` and only refreshed when the VM is restarted or
        reloaded. This is the standard behavior for the vagrant-libvirt provider.
      - Since this vagrant VM is for development/testing, manual reloads are tedious. I
        enable live sync for the shared folder.
      - How this was done is documented in the `Vagrantfile`.
      - After enabling live sync via the sshfs method refreshing the browser window
        reflects changes to the source files, e.g. the jinja-template, immediately. 

        ![Screenshot 2: Template update](./screenshots/task1-02-template_update.png){ width=98% }
        ![Screenshot 3: Template update reflected live](./screenshots/task1-03-template_update2.png){ width=98% }

## Task 2: Docker

- I start by sharing the project root folder (./lab) from my host to Ubuntu VM using
  sshfs (really have to look into getting virtiofs to work) by running the
  following command on the guest:
  ```bash
  mkdir ~/lab
  sshfs njrg@192.168.122.1:/path/to/directory/lab ~/lab
  ```
- Note: I actually forgot that I recently wanted to test `endlessh` and it thus
  is not the ssh server listening on port 22, and I run into my own tarpot. After
  patiently waiting for far to long I realize what happened, and retry with the
  correct port :P – also this reminds me of that I should deactivate endlessh again,
  on my laptop the ssh service is only listening on my virtual networks shared with
  the VMs anyways.

- Build image from the Dockerfile and execute the container using "docker run"
  command and utilize the "publish" feature to expose guest port 1338/TCP to port
  1339/TCP on the Ubuntu VM.
  - I start with a simple `Dockerfile` that I put in the project root directory
    (`lab`). Here I choose `alpine:3.20.3` as base image, install the necessary
    packages, copy the entire `app-src`-directory over to the container, install the
    app dependencies, set the environment variable for the template file, drop the
    root privileges and define the start command for the app. I want to get the app
    up and running first and fine tune the build process later on.
  - I build the docker container and start it up with
    ```bash
    docker build --tag mixologyfy:0.1.0 .
    docker run --publish 1338:1339 mixologyfy:0.1.0
    ```
  - Everything seems to start fine but I cannot reach the web app from a browser on
    my host with the Ubuntu VM's IP address http://192.168.122.139:1339 but my
    browser just shows me that "This site can't be reached". I checked my firewall
    rules on the host, but they seemed fine. I try to forward port 1339 from the VM
    to my host with `ssh` and try localhost:1339 in the browser, even that to no
    avail. So I enter the VM (an Ubuntu server without a graphical environment) and I
    try to `curl` 127.0.0.1:1339, but even here, `curl` reports "couldn't connect to
    server". I check the firewall rules on the VM as well, but everything seems fine
    here as well. I even ended up installing a TUI browser and finally a minimal
    graphical environment (openbox and Firefox) on the Ubuntu VM but nothing worked.
    I tried to tamper with the `Dockerfile` but the only thing I managed was to not
    getting it to start anymore, so I reverted to the original state.
  - After spending far too much time debugging, I realize the issue: I reversed the
    ports in `docker run --publish`. The correct command is:
    ```bash
    docker run --publish 1339:1338 mixologyfy:0.1.4
    ```
  - Initially, I planned a multi-stage build to separate build-time and runtime
    dependencies, keeping the final image minimal.
  - I had installed `postgresql-dev` in the build-time image and `libpq` in the runtime
    image, but then I found out that psycopg version 3 actually is pre-compiled and
    installed via `wheel`, so `postgresql-dev` and all its dependencies are not
    needed. Thus there is no real difference between build-time and runtime image
    anymore (the only thing that I installed in build-time but not in runtime was
    then `pip` but that was copied over to runtime anyways when copying the virtual
    environment).
  - Thus, I switched to a single-stage build. (I also revisited the `Vagrantfile` and
    updated it to use `libpq` instead of `postgresql-dev`.)
  - *Note on upgrading:* In my Vagrantfile I made upgrading optional, in Docker I am
    not implementing upgrading at all. I chose a specific base image, namely
    alpine:3.20.3, if I would run `apk upgrade` I could have chosen 3.20.8 in the
    first place. Running a system upgrade in the Docker build process would lead to
    different container images when building from the same Dockerfile on different
    days, thus braking consistency and reproducibility. An upgrade of the container
    image should be achieved by bumping the base image version, if a security fix is
    available (so in our case it should actually be bumped to alpine:3.20.8)

  ![Screenshot 4: Web-app running inside a Docker container](./screenshots/task2-05-web_app_up_docker.png){ width=98% }

- So now I am ready to move on to the next step and implement a docker compose setup
  to deploy the mixologyfy web app and to fine tune the `Dockerfile` as I go along:
- Create a Docker Compose file to setup lab application and associated database.

- I start with putting a first version of a `docker-compose.yml`-file into the
  project root directory alongside the `Dockerfile`. I start with a very simple file,
  just setting up the application image:
  ```yaml
  services:
    application:
      build: .
      ports:
        - "1339:1338"
   ```
- Actually, the app is brought up successfully by `docker compose up --build` and
  runs (without the favorites functionality).
- Before I move on to implementing the PostgreSQL-database I decide to clean up the
  build process, as I am copying a lot of unnecessary stuff (e.g. the entire virtual
  environment form the Vagrant part of the lab) to the Docker image. I am aiming at
  keeping the Docker image as minimal as possible.
- I could use a clean directory for Docker, but I choose to reuse the same directory
  as Vagrant to simulate packaging an app from a developer’s environment (including a
  virtual environment and other artifacts that should not be in production).
- To achieve this I thought of several approaches:
  - I could use a clean directory to which I only sync the files needed for the image
    (e.g. using `rsync`) and build the docker image from there
  - I could explicitly just copy over the files actually needed instead of the whole directory.
  - I could use a `.dockerignore` file in the project root directory (alongside the
    Dockerifle) where I specify what should be excluded from the Docker image, like
    `.venv`, `__pycache__`, tests, test artifacts, build artifacts such as
    `*.egg.info` and so on. (The `.dockerignore` file of course does more than just
    specify what is not to be copied to the image, it tell Docker which files are to
    be excluded from the build context entirely.)
- At first I chose `.dockerignore` over the first approach of creating a clean
  directory. The `.dockerignore`-file is included as an attachment. This file-based,
  declarative approach lets me define what I want to exclude and Docker handle the
  rest. I do not need to manually invoke scripts or commands to sync the files, thus
  reducing complexity and potential for (human) error ... and it aligns well with my
  personal preferences for declarative approaches over imperative ones.
- My choice of using `.dockerignore` over just specifying the files to be copied was 
  less clear from the start. The approaches are similar, one defining what to copy,
  the other, what not.
- I chose `.dockerignore` to keep the `Dockerfile` clean and reduce maintenance as
  the project grows.
- A well-designed `.dockerignore`-file, excluding patterns instead of explicit files,
  should be more future-proof and requires less manual intervention should the
  project grow.
- This however turned out to complicate things. At first I kept the `Dockerfile` and
  `.dockerignore` in the project root folder. In the `Dockerfile` I specified to `COPY
  ./app-src /app` which copied the entire content of `app-src` to the container
  even things that I thought I had excluded in `.dockerignore`. What I didn't
  account for was that everything in `.dockerignore` is interpreted relative to the
  build context (which was the project root directory where the `Dockerfile` and
  `.dockerignore` were situated. 
- Here I had several options, either I could give the exact path to things I wanted
  to exclude, e.g. `app-src/.venv` or I could specify to exclude everything
  everywhere by prepending the patterns with two asterisks, e.g. `**/.venv`. 
- The first option defeats the purpose of `.dockerignore` (overspecifying), while the
  second (`**/.venv`) introduces complex glob patterns, making maintenance harder.
- So I went for a third option. I decided to put the build context into `app-src`,
  moving the `Dockerfile` and `.dockerignore` to that directory and specifying the
  build context in `docker-compose.yml`:
  ```yaml
  build:
    context: "./app-src"
    dockerfile: "Dockerfile"
  ```
- I keep the `docker-compose.yml` in the project root, this way separating
  application development and build (in `app-src`) from deployment and infrastructure
  (in the project root, here lives even the `Vagrantfile`, my script, `.git`, the lab
  instructions and so on). To specify `app-src` as build context makes much more
  sense than using the project root, because everything needed inside the Docker
  image lives inside this subfolder, nothing from the project root is needed.
- I can now even simplify `.dockeringore` by removing Vagrant-related exclusions
  (since they are now outside the build context) .
- Even my `Dockerfile` can be simplified now, I don't have to specify the
  `app-src`-directory in the copy command anymore: `COPY . .`
- But, alas, now I end up with `Dockerfile` and `.dockerignore` inside the Docker
  container, which I of course want to avoid, aiming for a minimal image.
- I could of course simply add `Dockerfile` and `.dockerignore` to `.dockerignore`
  which is technically even possible and leads (at least in my case) to the desired
  outcome. But conceptually it does not make sense at all to exclude those files from
  the build context because they are inherently part of the build process:
  `.dockerignore` describes what is part of the build, and `Dockerfile` practically
  is still part of the build because docker explicitly processes it, but it is
  ignored for commands like `COPY` or `ADD`. 
- Therefore putting `.dockerignore` and `Dockerfile` in `.dockerignore` is considered
  bad practice, as it would treat files that are fundamental to the build process as
  ignored artifacts, introducing a conceptual inconsistency. This approach just hides
  a malformed, underspecified `COPY`-expression in the `Dockerfile` instead of fixing
  it.
- So, even though it leads to a more specific `Dockerfile` that needs more
  maintenance attention should the project grow, I finally land on the conclusion
  that it makes most sense to explicitly state which files exactly should be copied
  to the Docker image, thus making sure really only necessary files end up there.
- Actually, forcing the maintainer to revisit the `Dockerfile` every once in a while
  might not be such a bad thing after all, as it ensures that the build process stays
  up to date with the app's evolution.

- So finally, it is time to implement the favorites feature of the mixologyfy app and
  add a PostgreSQL-database to the project.
- This is relatively straight forward. In addition to `application` I add another
  service, naming it `database`, choose the `postgres:15.5` base image, add a named
  volume to make the database persistent over container rebuilds, and define
  environment variables to set the database credentials.
- I also configure the `application` to use the database via:
  ```yaml
  environment:
    APP_DATABASE_URI: "postgresql://mixologyfy:secr3t@database/mixologyfydb"
  ```
- I ensure the correct startup order (database before application) and fine
  tune the `docker-compose.yml` by adding health checks and restart rules to the
  services. 
- The reasoning for the final `Dockerfile`, `docker-compose.yml`, and `.dockerignore`
  is documented in their comments (attached).
  
- I bring the mixologyfy app up with `docker compose up --build` and test the
  favorites-feature, which is working perfectly.
  
  ![Screenshot 5: Favorites-functinality – Number of favorites](./screenshots/task2-05-number_of_favs.png){ width=98% }
  ![Screenshot 6: Favorites-functionality – Favorite colored green](./screenshots/task2-06-fav_green.png){ width=98% }
